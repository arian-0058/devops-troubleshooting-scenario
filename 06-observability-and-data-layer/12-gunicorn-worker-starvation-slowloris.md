# سناریو ۱۲: قفل شدن ورکرهای Gunicorn (Worker Starvation) ناشی از اتصال کند مستقیم در شبکه داخلی

## ۱. صورت مسئله و تیکت پروداکشن (Incident Ticket)

* **Incident ID:** `INC-2026-4239`
* **Severity:** `P1 - Critical`
* **Service:** Core Web API (`unified-prod-sandbox` — Nginx + Gunicorn/Flask)
* **Reported by:** External Healthcheck / 504 Alert

**شرح مشکل:**
اپلیکیشن از بیرون کاملاً از دسترس خارج شده و درخواست‌های کاربران روی `/api/items` پس از انتظار طولانی خطای `504 Gateway Time-out` می‌گیرند. بررسی‌های اولیه تیم عملیات نشان می‌دهد:
* لاگ‌های Access در `sandbox-nginx` هیچ ترافیک غیرعادی یا حمله‌ای نشان نمی‌دهند و حجم ترافیک ورودی کاملاً عادی است.
* مصرف CPU و RAM تمام کانتینرها تقریباً صفر است و هیچ CFS CPU Throttlingی نیز رخ نداده است.
* MariaDB و Redis هیچ کوئری فعال، Lock یا Slowlog ندارند.
* حتی پس از ریستارت کردن `sandbox-flask`، سرویس تنها حدود ۲ ثانیه پاسخ می‌دهد و بلافاصله مجدداً قفل شده و خطای `504` برمی‌گرداند.

---

## ۲. اسکریپت شبیه‌سازی خرابی (Failure Injection)

فایل `s12-inject.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

FLASK_CONT=$(docker ps --format '{{.Names}}' | grep -i 'flask' | head -n1)
NGINX_CONT=$(docker ps --format '{{.Names}}' | grep -i 'nginx' | grep -vi 'exporter' | head -n1)

if [[ -z "$FLASK_CONT" || -z "$NGINX_CONT" ]]; then
  echo "[!] کانتینرهای sandbox-flask یا sandbox-nginx در حال اجرا نیستند."
  exit 1
fi

FLASK_IMG=$(docker inspect -f '{{.Config.Image}}' "$FLASK_CONT")
FRONT_NET=$(docker inspect -f '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}' "$NGINX_CONT" | awk '{print $1}')

# ۱. اجرای یک سرویس داخلی معیوب روی شبکه frontend-net (اتصال مستقیم به پورت 5000 بدون عبور از Nginx)
docker rm -f sandbox-internal-webhook >/dev/null 2>&1 || true
docker run -d --name sandbox-internal-webhook --network "$FRONT_NET"   -e TARGET_HOST="$FLASK_CONT"   -e TARGET_PORT="5000"   --entrypoint python3   "$FLASK_IMG" -c '
import os, socket, threading, time

host = os.environ["TARGET_HOST"]
port = int(os.environ.get("TARGET_PORT", "5000"))

def trickle():
    while True:
        s = None
        try:
            s = socket.create_connection((host, port), timeout=5)
            payload = (
                f"POST /api/items HTTP/1.1
"
                f"Host: {host}:{port}
"
                f"Content-Type: application/json
"
                f"Content-Length: 50000
"
                f"User-Agent: internal-webhook-relay/1.2

"
            ).encode()
            s.sendall(payload)
            for _ in range(12):
                time.sleep(2)
                s.sendall(b" ")
        except Exception:
            time.sleep(1)
        finally:
            if s:
                try:
                    s.close()
                except Exception:
                    pass

for _ in range(8):
    threading.Thread(target=trickle, daemon=True).start()

while True:
    time.sleep(60)
' >/dev/null

# ۲. ترافیک سبک و عادی کاربران روی Nginx
docker rm -f sandbox-chaos-load-12 >/dev/null 2>&1 || true
docker run -d --name sandbox-chaos-load-12 --network "$FRONT_NET" alpine:3.20 sh -c "
  apk add --no-cache curl >/dev/null 2>&1
  while true; do
    curl -s -m 10 -o /dev/null http://${NGINX_CONT}/api/items
    sleep 2
  done
" >/dev/null

echo "[+] سناریو ۱۲ با موفقیت فعال شد."
```

---

## ۳. علائم بالینی و لاگ‌ها (Symptoms & Diagnostics)

1. **خطای Nginx هنگام فوروارد به Upstream:**
   در لاگ خطای `sandbox-nginx` پیام `upstream timed out (110: Operation timed out) while reading response header from upstream` ثبت می‌شود، در حالی که تعداد درخواست‌های Access Log کاملاً عادی است.
2. **بررسی وضعیت سوکت‌های TCP روی پورت `5000` کانتینر `sandbox-flask`:**
   ```bash
   docker exec sandbox-flask python3 -c '
   import socket
   with open("/proc/net/tcp") as f:
       for line in f.readlines()[1:]:
           p = line.split()
           if p[1].endswith(":1388"): # 0x1388 = 5000
               ip = socket.inet_ntoa(bytes.fromhex(p[2].split(":")[0])[::-1])
               port = int(p[2].split(":")[1], 16)
               print(f"state={p[3]} remote={ip}:{port}")
   '
   ```
   مشاهده چندین اتصال همزمان `ESTABLISHED` (کد `01`) از یک IP ناشناس روی شبکه `frontend-net` (متفاوت از IP کانتینر `sandbox-nginx`) مستقیم به پورت `5000` کانتینر `sandbox-flask`.
3. **نگاشت IP به کانتینر مقصر در شبکه `frontend-net`:**
   ```bash
   docker network inspect unified-prod-sandbox_frontend-net      --format '{{range .Containers}}{{.Name}} -> {{.IPv4Address}}{{"
"}}{{end}}'
   # sandbox-internal-webhook -> 172.20.0.x/16
   ```

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

وب‌سرور **Gunicorn** در حالت پیش‌فرض از مدل **Sync Worker** استفاده می‌کند که در آن هر Worker در یک لحظه فقط می‌تواند یک اتصال TCP/HTTP را مدیریت کند. طراحی استاندارد این است که Nginx به‌عنوان Reverse Proxy تمام بدنه درخواست (Request Body) را بافر کرده و سپس درخواست کامل را سریعاً تحویل Gunicorn دهد.

در این رخداد، سرویس داخلی معیوب `sandbox-internal-webhook` روی شبکه مشترک `frontend-net` قرار گرفته و **با دور زدن Nginx به‌طور مستقیم به پورت `5000` متصل شده است**. این سرویس ۸ اتصال همزمان با هدر `Content-Length: 50000` باز می‌کند و هر ۲ ثانیه فقط یک بایت ارسال می‌کند (الگوی **Slowloris / Slow POST**). در نتیجه تمام Sync Workerهای Gunicorn در انتظار تکمیل بدنه درخواست قفل می‌شوند (Worker Starvation)، هیچ ورکر آزادی برای پاسخ به Nginx باقی نمی‌ماند، و درخواست‌های کاربران پس از اتمام `proxy_read_timeout` خطای `504` می‌گیرند. به دلیل حلقه اتصال مجدد در کلاینت مخرب، ریستارت `sandbox-flask` نیز بلافاصله دوباره به همین وضعیت منتهی می‌شود.

---

## ۵. مراحل اصلاح و رفع ایراد (Remediation & Fix)

1. شناسایی و متوقف کردن کانتینر مزاحم که به‌طور مستقیم به پورت `5000` متصل شده است:
   ```bash
   docker rm -f sandbox-internal-webhook
   ```
2. تایید آزاد شدن Workerها و بازگشت فوری سرویس:
   ```bash
   curl -o /dev/null -s -w "HTTP %{http_code} | Time: %{time_total}s
" http://localhost/api/items
   # HTTP 200 | Time: 0.008s
   ```

---

## ۶. درس‌آموخته مهندسی و اسکریپت بازگشت (Lesson Learned & Revert)

### درس‌آموخته و پیشگیری دائمی
* **عدم دسترسی مستقیم به Gunicorn (Network Segmentation):** کانتینر اپلیکیشن باید پشت Reverse Proxy (Nginx) ایزوله شود و هیچ سرویس داخلی یا بیرونی نباید بدون عبور از Nginx و لایه بافرینگ/Rate Limit به پورت `5000` دسترسی مستقیم داشته باشد.
* **تنظیم Worker Class و Timeout در Gunicorn:**
  * استفاده از مدل `gthread` (`--worker-class gthread --threads 4`) یا مدل‌های Async (`gevent` / `uvicorn`) در صورت نیاز به مدیریت همزمان کانکشن‌های کند.
  * تنظیم صریح `--timeout` و `--graceful-timeout` متناسب با SLA سرویس.
* **محافظت در لایه Nginx:** تنظیم صریح `client_body_timeout`، `client_header_timeout` و `limit_conn` در Nginx برای قطع خودکار کانکشن‌های کند (Slowloris Protection).
* **مشاهده‌پذیری (Observability):** پایش تعداد کانکشن‌های فعال، نرخ خطاهای `504` و متریک `nginx_connections_waiting` در کنار لاگ‌های خطای Upstream در Loki.

### اسکریپت بازگشت به حالت اول (`s12-revert.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "[*] Reverting Scenario 12..."
docker rm -f sandbox-internal-webhook sandbox-chaos-load-12 >/dev/null 2>&1 || true
echo "[+] محیط کاملاً پاکسازی شد و به حالت اولیه برگشت."
```
