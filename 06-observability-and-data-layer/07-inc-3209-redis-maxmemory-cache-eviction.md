# سناریو `07` (`INC-3209`): افت کامل نرخ ضربه کش و افزایش فشار روی دیتابیس (Redis + Flask + Prometheus)

* **شناسه تیکت:** `INC-3209`
* **سطح اولویت:** `P2 - High`
* **ابزارها و لایه‌های درگیر:** `Redis`، `Flask API`، `Prometheus` (`Data Tier & Observability`)
* **وضعیت:** حل‌شده (Resolved & Verified)

---

## ۱. شرح حادثه و علائم (Incident Symptoms)

در مانیتورینگ سیستم مشخص شده که **Cache Hit Ratio به صفر درصد سقوط کرده** و تمامی درخواست‌های خواندن (`GET /api/items`) مستقیماً به دیتابیس MariaDB اصابت می‌کنند:
* تمامی ۱۵ کانتینر (از جمله `sandbox-redis`، `sandbox-flask` و `sandbox-mariadb`) در وضعیت `Up` و `healthy` قرار دارند.
* اندپوینت‌های اپلیکیشن بدون خطای `500` یا `503` کار می‌کنند و در لاگ‌های Flask هیچ خطای ارتباطی با Redis ثبت نشده است.
* تمام اکسپورترهای Prometheus سبز (`UP`) هستند و هیچ آلرت قطعی (`ServiceDown` یا `DatabaseDown`) فعال نشده است.

---

## ۲. بازتولید خطا (Failure Injection)

برای شبیه‌سازی این رخداد در محیط `unified-prod-sandbox`، اسکریپت زیر را از داخل پوشه `scenarios/` اجرا کنید:

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
STATE_FILE="$SCRIPT_DIR/.s3.state"
RD_CID=$(docker ps --format "{{.Names}}" | grep -i "redis" | grep -vi "exporter" | head -n 1)

if [ -z "$RD_CID" ]; then
  echo "Error: Target Redis container not found."
  exit 1
fi

if [ ! -f "$STATE_FILE" ]; then
  ORIG_MAXMEM=$(docker exec "$RD_CID" redis-cli CONFIG GET maxmemory | tail -n 1 | tr -d '\r')
  ORIG_POLICY=$(docker exec "$RD_CID" redis-cli CONFIG GET maxmemory-policy | tail -n 1 | tr -d '\r')
  printf "ORIG_MAXMEM=%s\nORIG_POLICY=%s\n" "${ORIG_MAXMEM:-0}" "${ORIG_POLICY:-noeviction}" > "$STATE_FILE"
fi

docker exec "$RD_CID" redis-cli CONFIG SET maxmemory 1024 >/dev/null
docker exec "$RD_CID" redis-cli CONFIG SET maxmemory-policy allkeys-lru >/dev/null
docker exec "$RD_CID" redis-cli FLUSHALL >/dev/null

echo "[+] INC-3209 injected. Start troubleshooting!"
```

---

## ۳. گزارش عیب‌یابی (Troubleshooting Steps)

### گام ۱: بررسی لاگ‌های سرویس Redis
با بررسی لاگ‌های کانتینر `sandbox-redis`، هشدار مستقیم موتور Redis درباره تغییر داینامیک سقف حافظه مشاهده شد:

```bash
docker logs --tail 15 sandbox-redis
```

خروجی کلیدی:
```text
WARNING: the new maxmemory value set via CONFIG SET (1024) is smaller than the current memory usage (1214000).
This will result in key eviction and/or the inability to accept new write commands depending on the maxmemory-policy.
```

### گام ۲: بازرسی پیکربندی زنده و آمار حافظه
برای تایید وضعیت فعال و مقایسه آن با آرگومان‌های اولیه کانتینر (`docker inspect sandbox-redis` که مقدار استاندارد را `32mb` نشان می‌داد)، تنظیمات زنده و آمار حافظه بررسی شد:

```bash
docker exec sandbox-redis redis-cli CONFIG GET maxmemory maxmemory-policy
docker exec sandbox-redis redis-cli INFO memory | grep -E "used_memory_human|maxmemory_human"
docker exec sandbox-redis redis-cli INFO stats | grep -E "keyspace_hits|keyspace_misses|evicted_keys"
```

خروجی نشان داد که `used_memory_human: 1.20M` است، در حالی که `maxmemory_human: 1.00K` (۱۰۲۴ بایت) تنظیم شده بود.

### گام ۳: اصلاح داینامیک بدون ری‌استارت و تایید عملکرد کش
سقف حافظه به صورت زنده (Runtime) بدون نیاز به ری‌استارت کانتینر به مقدار استاندارد پروژه (`32mb`) بازگردانده شد و با ارسال دو درخواست متوالی `GET /api/items` تغییر هدر از `X-Cache: MISS` به `X-Cache: HIT` تایید گردید:

```bash
docker exec sandbox-redis redis-cli CONFIG SET maxmemory 32mb
curl -i http://localhost/api/items
curl -i http://localhost/api/items
```

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

* **علت ریشه‌ای (Root Cause):** تغییر مقدار `maxmemory` به `1024` بایت (کوچک‌تر از حافظه پایه خود فرآیند Redis که حدود `1.20MB` است) در کنار سیاست `allkeys-lru` باعث می‌شد هر کلید جدیدی که اپلیکیشن Flask در کش می‌نوشت، بلافاصله Evict شده و عملاً هیچ داده‌ای در کش نگهداری نشود.
* **چرا اپلیکیشن خطا نداد؟** الگوی Cache-Aside در Flask و سیاست `allkeys-lru` به گونه‌ای عمل می‌کنند که دستور `SET` بدون خطای OOM اجرا می‌شود؛ در نتیجه درخواست‌ها با کد `200 OK` اما مستقیماً از دیتابیس پاسخ داده می‌شوند.
* **درس آموخته شده (Lesson Learned):**
  1. پایش متریک‌های `redis_evicted_keys_total` و نرخ `Cache Hit Ratio` در Prometheus برای تشخیص خرابی‌های خاموش لایه کش ضروری است.
  2. محدود کردن دستور `CONFIG` در محیط‌های پروداکشن (از طریق ACL یا `rename-command`) از تغییرات ناخواسته Runtime جلوگیری می‌کند.

---

## ۵. بازگشت به حالت اولیه (Cleanup / Revert)

```bash
#!/usr/bin/env bash
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
STATE_FILE="$SCRIPT_DIR/.s3.state"
RD_CID=$(docker ps --format "{{.Names}}" | grep -i "redis" | grep -vi "exporter" | head -n 1)

if [ -z "$RD_CID" ]; then
  echo "Error: Target Redis container not found."
  exit 1
fi

ORIG_MAXMEM="32mb"
ORIG_POLICY="allkeys-lru"
if [ -f "$STATE_FILE" ]; then
  # shellcheck disable=SC1090
  source "$STATE_FILE"
  rm -f "$STATE_FILE"
fi

docker exec "$RD_CID" redis-cli CONFIG SET maxmemory "$ORIG_MAXMEM" >/dev/null
docker exec "$RD_CID" redis-cli CONFIG SET maxmemory-policy "$ORIG_POLICY" >/dev/null

echo "[+] INC-3209 cleaned up and restored."
```