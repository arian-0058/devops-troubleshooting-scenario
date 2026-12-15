# سناریو `08` (`INC-3227`): خطای ۴۰۴ سراسری روی اندپوینت‌های API با وجود سلامت سرویس (Nginx + Flask + Host OS)

* **شناسه تیکت:** `INC-3227`
* **سطح اولویت:** `P1 - Critical`
* **ابزارها و لایه‌های درگیر:** `Nginx`، `Flask API`، `Linux Host Networking (ss/systemd)`، `Prometheus`
* **وضعیت:** حل‌شده (Resolved & Verified)

---

## ۱. شرح حادثه و علائم (Incident Symptoms)

تمامی درخواست‌های کلاینت به مسیرهای API (مانند `GET /api/items`) با خطای **`404 Not Found`** مواجه می‌شوند و عملاً عملکرد CRUD اپلیکیشن از دسترس خارج شده است:
* کانتینرهای `sandbox-nginx` و `sandbox-flask` هر دو در وضعیت `Up (healthy)` قرار دارند و تست پیکربندی `nginx -T` داخل کانتینر کاملاً سالم است.
* با وجود از کار افتادن کامل API، هیچ هشدار بحرانی (`High5xxErrorRate`) در Alertmanager یا تلگرام صادر نشده است.
* هیچ تغییر کدی روی سرویس Flask اعمال نشده است.

---

## ۲. بازتولید خطا (Failure Injection)

این رخداد می‌تواند در اثر دو عامل رخ دهد: تداخل پورت `80` توسط سرویس Nginx بومی روی میزبان (Host OS / WSL) یا تغییر اشتباه `proxy_pass` در `nginx.conf`. برای شبیه‌سازی اختلال مسیریابی در لایه Reverse Proxy از اسکریپت زیر استفاده می‌شود:

```bash
#!/usr/bin/env bash
set -euo pipefail

PROJECT_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
CFG=$(find "$PROJECT_ROOT" -maxdepth 4 -name "nginx.conf" 2>/dev/null | head -n 1)
NGX_CID=$(docker ps --format "{{.Names}}" | grep -i "nginx" | grep -vi "exporter" | head -n 1)

if [ -z "$CFG" ] || [ -z "$NGX_CID" ]; then
  echo "Error: Target Nginx config or container not found."
  exit 1
fi

BAK="$(dirname "$CFG")/.nginx.conf.s4.bak"
if [ ! -f "$BAK" ]; then
  cp "$CFG" "$BAK"
fi

UPSTREAM=$(grep -E "proxy_pass[[:space:]]+http://" "$BAK" | head -n 1 | sed -E 's/.*proxy_pass[[:space:]]+(http:\/\/[^;\/]+).*/\1/')
UPSTREAM="${UPSTREAM:-http://flask_backend}"

awk -v up="$UPSTREAM" '
/location[[:space:]]+\/[[:space:]]*\{/ && !done {
  match($0, /^[ ]*/)
  ind = substr($0, RSTART, RLENGTH)
  print ind "location /api/ {"
  print ind "    proxy_pass " up "/;"
  print ind "    proxy_set_header Host $host;"
  print ind "    proxy_set_header X-Real-IP $remote_addr;"
  print ind "}"
  print ""
  done=1
}
{ print }
' "$BAK" > "$CFG"

docker exec "$NGX_CID" nginx -t >/dev/null
docker exec "$NGX_CID" nginx -s reload >/dev/null
echo "[+] INC-3227 injected. Start troubleshooting!"
```

---

## ۳. گزارش عیب‌یابی (Troubleshooting Steps)

### گام ۱: بررسی کانفیگ داخل کانتینر Nginx و هدرهای پاسخ HTTP
ابتدا کانفیگ فعال داخل کانتینر با `docker exec sandbox-nginx nginx -T` بررسی و سالم تایید شد. سپس با ارسال درخواست `curl -i` هدرهای پاسخ بررسی گردید:

```bash
curl -i http://localhost/api/items
```

خروجی کلیدی:
```http
HTTP/1.1 404 Not Found
Server: nginx/1.18.0 (Ubuntu)
Content-Type: text/html
```

از آنجا که کانتینر پروژه از ایمیج `nginx:1.27-alpine` با تنظیم `server_tokens off;` استفاده می‌کند (و باید صرفاً `Server: nginx` برگرداند)، وجود هدر `Server: nginx/1.18.0 (Ubuntu)` اثبات کرد که ترافیک اصلاً به کانتینر `sandbox-nginx` نمی‌رسد.

### گام ۲: شناسایی پروسه اشغال‌کننده پورت در لایه سیستم‌عامل میزبان
با بررسی سوکت‌های در حال شنود روی پورت `80` در سیستم‌عامل میزبان (WSL/Ubuntu)، سرویس بومی Nginx شناسایی شد:

```bash
sudo ss -tulpn | grep :80
```

خروجی نشان داد که سرویس `nginx` سیستم‌عامل میزبان پورت‌های `80` و `8080` را اشغال کرده است.

### گام ۳: رفع تداخل پورت و تایید بازیابی زنجیره کامل
سرویس Nginx بومی متوقف و غیرفعال شد، کانتینر `sandbox-nginx` بازآفرینی گردید و سلامت زنجیره کامل (`Nginx -> Flask -> MariaDB -> Redis`) تایید شد:

```bash
sudo systemctl stop nginx && sudo systemctl disable nginx
docker compose up -d --force-recreate nginx
curl -i http://localhost/api/items
curl -i http://localhost/api/items
```

خروجی تایید:
* درخواست اول: `HTTP/1.1 200 OK` با `Server: nginx` و `X-Cache: MISS` (`"source":"database"`)
* درخواست دوم: `HTTP/1.1 200 OK` با `Server: nginx` و `X-Cache: HIT` (`"source":"cache"`)

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

* **علت ریشه‌ای (Root Cause):** فعال بودن سرویس `nginx/1.18.0` به صورت بومی روی سیستم‌عامل میزبان (Host OS) باعث اشغال پورت `80` (`0.0.0.0:80`) و ربایش ترافیک ورودی `localhost` پیش از رسیدن به کانتینر `sandbox-nginx` شده بود. از آنجا که سایت پیش‌فرض Nginx میزبان مسیری برای `/api/items` نداشت، تمامی درخواست‌ها با `404 Not Found` برگشت می‌خوردند.
* **چرا آلرت `High5xxErrorRate` فعال نشد؟** علاوه بر اینکه کد `404` در دسته خطاهای `4xx` قرار می‌گیرد، ترافیک اصلاً به کانتینر `sandbox-flask` نرسیده بود تا شمارنده `flask_http_request_total` را افزایش دهد.
* **درس آموخته شده (Lesson Learned):**
  1. بررسی هدرهای پاسخ HTTP (مانند `Server` و هدرهای امنیتی سفارشی) سریع‌ترین راه برای تشخیص اینکه دقیقاً کدام لایه شبکه پاسخ را تولید کرده است.
  2. پیش از استقرار سرویس‌های Edge روی پورت‌های استاندارد (`80`/`443`)، بررسی سوکت‌های فعال میزبان با `ss -tulpn` از تداخل خاموش سرویس‌های بومی و کانتینری جلوگیری می‌کند.

---

## ۵. بازگشت به حالت اولیه (Cleanup / Revert)

در صورت استفاده از اسکریپت تزریق خطای `nginx.conf`، اسکریپت زیر تنظیمات اولیه را بازگردانی می‌کند:

```bash
#!/usr/bin/env bash
set -euo pipefail

PROJECT_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
BAK=$(find "$PROJECT_ROOT" -maxdepth 4 -name ".nginx.conf.s4.bak" 2>/dev/null | head -n 1)

if [ -z "$BAK" ]; then
  echo "Nothing to clean up for INC-3227."
  exit 0
fi

CFG="$(dirname "$BAK")/nginx.conf"
mv "$BAK" "$CFG"

NGX_CID=$(docker ps --format "{{.Names}}" | grep -i "nginx" | grep -vi "exporter" | head -n 1)
if [ -n "$NGX_CID" ]; then
  docker exec "$NGX_CID" nginx -s reload >/dev/null
fi

echo "[+] INC-3227 cleaned up and restored."
```