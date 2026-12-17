# سناریو ۱۰: جهش موجی Latency و خفگی تک‌ترد Redis ناشی از اجرای Lua Script و KEYS

## ۱. صورت مسئله و تیکت پروداکشن (Incident Ticket)

* **Incident ID:** `INC-2026-4118`
* **Severity:** `P2 - High (Degraded Performance)`
* **Service:** Core Web API (`unified-prod-sandbox` — Redis 7.4 Cache Layer)
* **Reported by:** APM / Latency Alert

**شرح مشکل:**
سرویس کاملاً قطع نشده و اغلب درخواست‌ها در نهایت کد `200 OK` دریافت می‌کنند، اما زمان پاسخ‌دهی (Latency) از زیر ۲۰ میلی‌ثانیه به چند صد میلی‌ثانیه تا چند ثانیه جهش کرده و به‌صورت موجی (Spiky) سیستم دچار کندی شدید می‌شود. بررسی تیم دیتابیس نشان می‌دهد هیچ Slow Query یا Lockی روی MariaDB وجود ندارد و حجم ترافیک ورودی کاربران در Nginx کاملاً عادی است.

---

## ۲. اسکریپت شبیه‌سازی خرابی (Failure Injection)

فایل `s10-inject.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

REDIS_CONT=$(docker ps --format '{{.Names}} {{.Image}}' | grep -i 'redis' | grep -vi 'exporter' | head -n1 | awk '{print $1}')
NGINX_CONT=$(docker ps --format '{{.Names}} {{.Image}}' | grep -i 'nginx' | grep -vi 'exporter' | head -n1 | awk '{print $1}')

if [[ -z "$REDIS_CONT" || -z "$NGINX_CONT" ]]; then
  echo "[!] کانتینرهای Redis یا Nginx در حال اجرا نیستند."
  exit 1
fi

REDIS_IMG=$(docker inspect -f '{{.Config.Image}}' "$REDIS_CONT")
REDIS_NET=$(docker inspect -f '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}' "$REDIS_CONT" | awk '{print $1}')
NGINX_NET=$(docker inspect -f '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}' "$NGINX_CONT" | awk '{print $1}')
REDIS_PASS=$(docker exec "$REDIS_CONT" sh -c 'printf "%s" "${REDIS_PASSWORD:-}"')

# ۱. اجرای کلاینت مزاحم داخل شبکه داخلی دیتابیس
docker rm -f sandbox-analytics-worker >/dev/null 2>&1 || true
docker run -d --name sandbox-analytics-worker --network "$REDIS_NET"   -e REDIS_HOST="$REDIS_CONT"   -e REDIS_PASS="$REDIS_PASS"   "$REDIS_IMG" sh -c '
    AUTH_ARGS=""
    [ -n "$REDIS_PASS" ] && AUTH_ARGS="-a $REDIS_PASS --no-auth-warning"

    awk "BEGIN { for(i=1;i<=15000;i++) printf "SET analytics:tmp:%d %0512d
", i, i }"       | redis-cli -h "$REDIS_HOST" $AUTH_ARGS --pipe >/dev/null 2>&1

    while true; do
      redis-cli -h "$REDIS_HOST" $AUTH_ARGS -n 0 <<EOF >/dev/null 2>&1
CLIENT SETNAME legacy-analytics-sync
KEYS analytics:tmp:*
EVAL "local s=0; for i=1,1200000 do s=s+i end; return s" 0
EOF
      sleep 0.2
    done
  ' >/dev/null

# ۲. ترافیک سبک و مداوم روی Nginx
docker rm -f sandbox-chaos-load-10 >/dev/null 2>&1 || true
docker run -d --name sandbox-chaos-load-10 --network "$NGINX_NET" alpine:3.20 sh -c "
  apk add --no-cache curl >/dev/null 2>&1
  while true; do
    curl -s -m 10 -o /dev/null http://${NGINX_CONT}/api/items
    sleep 0.3
  done
" >/dev/null

echo "[+] سناریو ۱۰ با موفقیت فعال شد."
```

---

## ۳. علائم بالینی و لاگ‌ها (Symptoms & Diagnostics)

1. **وضعیت حافظه و کلیدهای Redis:**
   ```bash
   docker exec sandbox-redis redis-cli INFO memory | grep -E "used_memory_human|maxmemory_human|mem_fragmentation_ratio"
   # used_memory_human:17.10M
   # maxmemory_human:32.00M
   # mem_fragmentation_ratio:1.29

   docker exec sandbox-redis redis-cli INFO keyspace
   # db0:keys=15000,expires=0,avg_ttl=0,subexpiry=0
   ```
2. **شکار دستورات کند با Slowlog:**
   ```bash
   docker exec sandbox-redis redis-cli SLOWLOG GET 10
   ```
   خروجی ثبت‌شده نشان می‌دهد کلاینت `legacy-analytics-sync` از آدرس `172.19.0.8` به‌طور مداوم دستور `EVAL` با زمان اجرای `28ms` تا `44ms` (حدود ۴۰٬۰۰۰ میکروثانیه) ارسال می‌کند:
   ```text
   2087 | 40451 us | EVAL "local s=0; for i=1,1200000 do s=s+i end; return s" 0 | 172.19.0.8:44588 | legacy-analytics-sync
   ```
3. **نگاشت IP کلاینت به کانتینر مقصر در شبکه داخلی:**
   ```bash
   docker network inspect unified-prod-sandbox_backend-net      --format '{{range .Containers}}{{.Name}} -> {{.IPv4Address}}{{"
"}}{{end}}'
   # sandbox-analytics-worker -> 172.19.0.8/16
   ```

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

موتور پردازش دستورات Redis به‌صورت **تک‌ترد (Single-Threaded Event Loop)** عمل می‌کند. در این حادثه یک سرویس متفرقه (`sandbox-analytics-worker`) بدون احراز هویت به شبکه `backend-net` متصل شده و دو رفتار مخرب ایجاد کرده است:

1. تزریق ۱۵٬۰۰۰ کلید بدون TTL (`analytics:tmp:*`) که بیش از نیمی از سقف حافظه `32MB` ردیس را اشغال کرده است.
2. اجرای پیوسته دستورات مسدودکننده `KEYS analytics:tmp:*` (با پیچیدگی زمانی $O(N)$) و اسکریپت سنگین `EVAL` (با حلقه ۱٫۲ میلیون‌تایی). تا زمانی که اجرای هر دستور `EVAL` یا `KEYS` کامل نشود، Redis هیچ درخواست دیگری (از جمله `GET` اپلیکیشن Flask) را پردازش نمی‌کند و درخواست‌ها در صف می‌مانند که باعث جهش‌های موجی Latency می‌شود.

*(نکته: دستور `KEYS` روی ۱۵ هزار کلید حدود ۳ تا ۵ میلی‌ثانیه طول می‌کشد و چون آستانه `slowlog-log-slower-than` روی `10000` میکروثانیه بود در Slowlog دیده نشد، اما با رشد تعداد کلیدها به گلوگاه بحرانی تبدیل می‌شود.)*

---

## ۵. مراحل اصلاح و رفع ایراد (Remediation & Fix)

1. **ایزوله‌سازی و حذف منبع مزاحم:**
   ```bash
   docker rm -f sandbox-analytics-worker
   ```
2. **پاکسازی امن و غیربلاک‌کننده کلیدهای اضافی (با `SCAN` و `UNLINK` به جای `KEYS` و `DEL`):**
   ```bash
   docker exec sandbox-redis sh -c      "redis-cli --scan --pattern 'analytics:tmp:*' | xargs -r -n 500 redis-cli UNLINK"
   ```
3. **محدودسازی زنده دستورات خطرناک و اسکریپتینگ با Redis ACL:**
   ```bash
   docker exec sandbox-redis redis-cli ACL SETUSER default -@scripting -@dangerous
   docker exec sandbox-redis redis-cli EVAL "return 1" 0
   # NOPERM User default has no permissions to run the 'eval' command
   ```
4. **پاکسازی Slowlog و تایید بازگشت Latency:**
   ```bash
   docker exec sandbox-redis redis-cli SLOWLOG RESET
   curl -o /dev/null -s -w "HTTP %{http_code} | Time: %{time_total}s
" http://localhost/api/items
   # HTTP 200 | Time: 0.011121s
   ```

---

## ۶. درس‌آموخته مهندسی و اسکریپت بازگشت (Lesson Learned & Revert)

### درس‌آموخته و پیشگیری دائمی
* **احراز هویت اجباری (Auth & ACL):** فعال‌سازی `--requirepass` یا تعریف فایل دائمی `aclfile` در Redis و تنظیم آن در اپلیکیشن Flask تا هیچ کانتینر غیرمجازی (حتی درون `backend-net`) نتواند بدون احراز هویت متصل شود. (تغییرات `ACL SETUSER` بدون `aclfile` یا `ACL SAVE` پس از ریستارت از بین می‌روند.)
* **مسدودسازی دستورات مخرب در پروداکشن:** غیرفعال کردن دستورات دسته‌های `-@dangerous` (مثل `KEYS`, `FLUSHALL`, `FLUSHDB`, `DEBUG`) و `-@scripting` برای کاربر پیش‌فرض.
* **جایگزین استاندارد:** استفاده از `SCAN` به جای `KEYS` و `UNLINK` (حذف غیرهمزمان) به جای `DEL` برای کلیدهای بزرگ.
* **محدود کردن تایم‌اوت Lua:** تنظیم مقدار کم برای `--lua-time-limit` و پایش متریک‌های `redis_commands_duration_seconds_total` و `redis_slowlog_length` در Grafana.

### اسکریپت بازگشت به حالت اول (`s10-revert.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "[*] Reverting Scenario 10..."
docker rm -f sandbox-analytics-worker sandbox-chaos-load-10 >/dev/null 2>&1 || true

REDIS_CONT=$(docker ps --format '{{.Names}} {{.Image}}' | grep -i 'redis' | grep -vi 'exporter' | head -n1 | awk '{print $1}')
if [[ -n "$REDIS_CONT" ]]; then
  REDIS_PASS=$(docker exec "$REDIS_CONT" sh -c 'printf "%s" "${REDIS_PASSWORD:-}"')
  if [[ -n "$REDIS_PASS" ]]; then
    docker exec "$REDIS_CONT" sh -c "redis-cli -a '$REDIS_PASS' --no-auth-warning --scan --pattern 'analytics:tmp:*' | xargs -r -n 500 redis-cli -a '$REDIS_PASS' --no-auth-warning UNLINK" >/dev/null 2>&1 || true
  else
    docker exec "$REDIS_CONT" sh -c "redis-cli --scan --pattern 'analytics:tmp:*' | xargs -r -n 500 redis-cli UNLINK" >/dev/null 2>&1 || true
  fi
fi

echo "[+] محیط کاملاً پاکسازی شد و به حالت اولیه برگشت."
```
