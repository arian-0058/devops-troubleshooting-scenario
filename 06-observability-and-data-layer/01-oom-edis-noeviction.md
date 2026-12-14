# سناریو ۰۱: اختلال در عملیات نوشتن Redis به دلیل پر شدن حافظه و سیاست `noeviction`

* **شناسه تیکت:** `INC-2026-041`
* **سطح اولویت (Severity):** `SEV-2 (High)`
* **حوزه تخصصی:** لایه داده و کش (Redis / Data Layer)
* **محیط اجرا:** `unified-prod-sandbox` (`sandbox-redis`)

---

## ۱. صورت مسئله و تیکت پروداکشن

تیم بک‌اند و پشتیبانی گزارش داده‌اند که از ۱۰ دقیقه پیش، بخشی از درخواست‌های API که نیاز به ثبت یا به‌روزرسانی داده در کش (Redis) دارند با خطا مواجه می‌شوند.
نکته گمراه‌کننده اینجاست که هیچ هشداری مبنی بر قطعی سرویس صادر نشده، وضعیت تمام کانتینرها در `docker compose ps` روی `Up (healthy)` است و درخواست‌های خواندنی (`GET`) همچنان بدون مشکل پاسخ می‌دهند.

* **محدودیت عملیاتی (Constraint):** ریستارت کردن کانتینر Redis ممنوع است (در محیط پروداکشن باعث Cold Cache و هجوم ناگهانی ترافیک به MariaDB می‌شود). مشکل باید به‌صورت زنده (Live) ریشه‌یابی و اصلاح شود.

---

## ۲. اسکریپت شبیه‌سازی خرابی (Failure Injection)

برای بازتولید دقیق خطا روی کانتینر `sandbox-redis` (مسیر پیشنهادی: `scenarios/s01_inject.sh`):

```bash
#!/usr/bin/env bash
set -euo pipefail
export MSYS_NO_PATHCONV=1

PROJECT_DIR="${1:-/i/probs/project/sib/unified-prod-sandbox}"
cd "$PROJECT_DIR" 2>/dev/null || true

CID=$(docker ps --filter "ancestor=redis:7.4-alpine" -q | head -n 1)
if [ -z "$CID" ]; then
  CID=$(docker ps --format '{{.ID}} {{.Names}}' | grep -i redis | grep -iv exporter | awk '{print $1}' | head -n 1)
fi

if [ -z "$CID" ]; then
  echo "[!] کانتینر هدف پیدا نشد. مطمئن شو استک بالاست."
  exit 1
fi

ORIG_MAXMEM=$(docker exec "$CID" redis-cli CONFIG GET maxmemory | tail -n 1 | tr -d '\r')
ORIG_POLICY=$(docker exec "$CID" redis-cli CONFIG GET maxmemory-policy | tail -n 1 | tr -d '\r')
cat <<EOF > /tmp/.sandbox_s1_backup
ORIG_MAXMEM=${ORIG_MAXMEM}
ORIG_POLICY=${ORIG_POLICY}
EOF

docker exec "$CID" redis-cli CONFIG SET maxmemory-policy noeviction >/dev/null
docker exec "$CID" redis-cli CONFIG SET maxmemory 2mb >/dev/null

docker exec "$CID" sh -c '
i=1
while [ $i -le 60 ]; do
  OUT=$(head -c 50000 /dev/zero | tr "\0" "A" | redis-cli -x SET "session:cache:blob:$i" 2>&1)
  echo "$OUT" | grep -q "OOM" && break
  i=$((i + 1))
done
'

echo "[✓] سناریو ۱ تزریق شد. تیکت INC-2026-041 باز شد!"
```

---

## ۳. علائم بالینی و لاگ‌ها (Symptoms)

با اجرای دستور `docker exec -it sandbox-redis redis-cli INFO` شواهد زیر مشاهده شد:

```text
# Memory
used_memory_human:1.92M
maxmemory:2097152
maxmemory_human:2.00M
maxmemory_policy:noeviction

# Stats
evicted_keys:0
total_error_replies:1

# Errorstats
errorstat_OOM:count=1

# Keyspace
db0:keys=13,expires=0,avg_ttl=0,subexpiry=0
```

* کانتینر همچنان `healthy` است و پاسخ `PING` مثبت است، اما هنگام ثبت کلیدهای جدید (به‌ویژه داده‌های بزرگ‌تر از فضای باقی‌مانده) Redis خطای `OOM command not allowed when used memory > 'maxmemory'` برمی‌گرداند.

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

دو عامل به‌صورت هم‌زمان باعث این اختلال شدند:
1. **سقف حافظه بسیار محدود (`maxmemory: 2.00M`):** کلیدهای بزرگِ بدون زمان انقضا (`expires=0`) با الگوی `session:cache:blob:*` تقریباً تمام ۲ مگابایت ظرفیت مجاز را پر کرده بودند (`1.92M`).
2. **سیاست حذف حافظه نامناسب برای کش (`maxmemory-policy: noeviction`):** در حالت `noeviction`، زمانی که حافظه به سقف `maxmemory` می‌رسد، Redis هیچ کلید قدیمی‌ای را پاک نمی‌کند (`evicted_keys: 0`) و تمام دستورات نوشتنی جدید را با خطای `OOM` رد می‌کند.

---

## ۵. مراحل اصلاح و رفع ایراد (Remediation & Fix)

اصلاح زنده (Live) بدون ریستارت کانتینر:

```bash
# ۱. افزایش سقف حافظه متناسب با mem_limit کانتینر (64MB)
docker exec -it sandbox-redis redis-cli CONFIG SET maxmemory 32mb

# ۲. تغییر سیاست مدیریت حافظه به allkeys-lru برای حذف خودکار کلیدهای کم‌استفاده
docker exec -it sandbox-redis redis-cli CONFIG SET maxmemory-policy allkeys-lru

# ۳. تایید اعمال تنظیمات جدید
docker exec -it sandbox-redis redis-cli CONFIG GET "maxmemory*"

# ۴. تست عملیات نوشتن
docker exec -it sandbox-redis redis-cli SET test_key 1
```

*(اختیاری در پروداکشن: شناسایی و پاکسازی کلیدهای حجیم بدون TTL با `redis-cli --bigkeys` و `SCAN`)*

---

## ۶. درس‌آموخته مهندسی و اسکریپت بازگشت (Lesson Learned & Revert)

### درس‌آموخته‌ها (Lessons Learned)
* **تفاوت Healthcheck با سلامت عملیاتی:** پاسخ مثبت `PING` و وضعیت `healthy` کانتینر به معنای توانایی سرویس در پذیرش عملیات نوشتن (Write) نیست؛ مانیتورینگ متریک‌های داخلی مانند `evicted_keys` و `errorstat_OOM` حیاتی است.
* **تناسب `maxmemory` با `mem_limit`:** قرار دادن `maxmemory` روی حدود ۵۰ تا ۷۰ درصدِ `mem_limit` کانتینر (مثلاً `32mb` برای کانتینر `64MB`) فضای کافی برای سربار `jemalloc` و RSS fragmentation باقی می‌گذارد و از `OOMKilled` شدن کانتینر جلوگیری می‌کند.
* **جلوگیری از Config Drift:** دستورات `CONFIG SET` فقط در حافظه موقت اعمال می‌شوند. برای ماندگاری پس از ریستارت، این پارامترها باید در فایل `docker-compose.yml` یا `redis.conf` ثبت شوند.

### اسکریپت بازگشت به حالت اولیه (`scenarios/s01_revert.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail
export MSYS_NO_PATHCONV=1

PROJECT_DIR="${1:-/i/probs/project/sib/unified-prod-sandbox}"
cd "$PROJECT_DIR" 2>/dev/null || true

CID=$(docker ps --filter "ancestor=redis:7.4-alpine" -q | head -n 1)
if [ -z "$CID" ]; then
  CID=$(docker ps --format '{{.ID}} {{.Names}}' | grep -i redis | grep -iv exporter | awk '{print $1}' | head -n 1)
fi

if [ -z "$CID" ]; then
  echo "[!] کانتینر پیدا نشد."
  exit 1
fi

ORIG_MAXMEM="0"
ORIG_POLICY="allkeys-lru"
if [ -f /tmp/.sandbox_s1_backup ]; then
  source /tmp/.sandbox_s1_backup
fi

docker exec "$CID" redis-cli CONFIG SET maxmemory "${ORIG_MAXMEM}" >/dev/null
docker exec "$CID" redis-cli CONFIG SET maxmemory-policy "${ORIG_POLICY}" >/dev/null
docker exec "$CID" sh -c 'redis-cli --scan --pattern "session:cache:blob:*" | xargs -r redis-cli DEL >/dev/null'
rm -f /tmp/.sandbox_s1_backup

echo "[✓] محیط سناریو ۱ به حالت اولیه برگشت."
```