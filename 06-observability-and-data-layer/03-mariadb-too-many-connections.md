# سناریو ۰۳: اختلال در اتصال اپلیکیشن به MariaDB به دلیل اشباع ظرفیت `max_connections`

* **شناسه تیکت:** `INC-2026-043`
* **سطح اولویت (Severity):** `SEV-1 (Critical)`
* **حوزه تخصصی:** لایه دیتابیس رابطه‌ای (MariaDB / Data Layer)
* **محیط اجرا:** `unified-prod-sandbox` (`sandbox-mariadb`)

---

## ۱. صورت مسئله و تیکت پروداکشن

از چند دقیقه پیش، درخواست‌های API که به دیتابیس رابطه‌ای نیاز دارند (مانند `http://localhost/api/items`) با خطا مواجه می‌شوند و متریک‌های اکسپورتر دیتابیس نیز دچار اختلال شده است.
با وجود این اختلال، وضعیت کانتینر `sandbox-mariadb` در `docker compose ps` همچنان `Up (healthy)` است و هیچ کرش یا `OOMKilled` در لاگ‌های کانتینر ثبت نشده است.

* **محدودیت عملیاتی (Constraint):** ریستارت کردن کانتینر دیتابیس ممنوع است (باعث قطع تراکنش‌های فعال و تخلیه Buffer Pool می‌شود). مشکل باید به‌صورت زنده (Live) ریشه‌یابی و برطرف شود.

---

## ۲. اسکریپت شبیه‌سازی خرابی (Failure Injection)

برای بازتولید دقیق خطا روی کانتینر `sandbox-mariadb` (مسیر پیشنهادی: `scenarios/s03_inject.sh`):

```bash
#!/usr/bin/env bash
set -euo pipefail
export MSYS_NO_PATHCONV=1

PROJECT_DIR="${1:-/mnt/i/probs/project/sib/unified-prod-sandbox}"
cd "$PROJECT_DIR" 2>/dev/null || true

CID=$(docker ps --filter "name=sandbox-mariadb" -q | head -n 1)
if [ -z "$CID" ]; then
  CID=$(docker ps --format '{{.ID}} {{.Names}}' | grep -iE 'mariadb|mysql' | grep -ivE 'exporter|backup' | awk '{print $1}' | head -n 1)
fi

if [ -z "$CID" ]; then
  echo "[!] کانتینر دیتابیس پیدا نشد. مطمئن شو استک بالاست."
  exit 1
fi

DB_CLI=$(docker exec "$CID" sh -c 'command -v mariadb || command -v mysql' | tr -d '\r')
ROOT_PW=$(docker exec "$CID" sh -c 'printf "%s" "${MARIADB_ROOT_PASSWORD:-${MYSQL_ROOT_PASSWORD:-}}"' | tr -d '\r')

run_sql() {
  if [ -n "$ROOT_PW" ]; then
    docker exec "$CID" "$DB_CLI" -uroot -p"$ROOT_PW" -N -B -e "$1"
  else
    docker exec "$CID" "$DB_CLI" -uroot -N -B -e "$1"
  fi
}

ORIG_MAX=$(run_sql "SHOW GLOBAL VARIABLES LIKE 'max_connections';" | awk '{print $2}' | tr -d '\r')
CUR_CONN=$(run_sql "SHOW GLOBAL STATUS LIKE 'Threads_connected';" | awk '{print $2}' | tr -d '\r')

TARGET_MAX=8
if [ "$CUR_CONN" -ge "$TARGET_MAX" ]; then
  TARGET_MAX=$((CUR_CONN + 4))
fi

cat <<EOF > /tmp/.sandbox_s3_backup
ORIG_MAX=${ORIG_MAX}
EOF

run_sql "SET GLOBAL max_connections = ${TARGET_MAX};" >/dev/null

LOOPS=0
while [ "$LOOPS" -lt 15 ]; do
  NOW_CONN=$(run_sql "SHOW GLOBAL STATUS LIKE 'Threads_connected';" | awk '{print $2}' | tr -d '\r')
  ACTIVE=$((NOW_CONN - 1))
  if [ "$ACTIVE" -ge "$TARGET_MAX" ]; then
    break
  fi
  if [ -n "$ROOT_PW" ]; then
    docker exec -d "$CID" "$DB_CLI" -uroot -p"$ROOT_PW" -e "SELECT SLEEP(3600);" >/dev/null 2>&1
  else
    docker exec -d "$CID" "$DB_CLI" -uroot -e "SELECT SLEEP(3600);" >/dev/null 2>&1
  fi
  sleep 0.25
  LOOPS=$((LOOPS + 1))
done

echo "[✓] سناریو ۳ تزریق شد. تیکت INC-2026-043 باز شد!"
```

---

## ۳. علائم بالینی و لاگ‌ها (Symptoms)

۱. بررسی نشست‌های فعال با `SHOW FULL PROCESSLIST;` (از طریق ظرفیت رزرو ادمین `root`):

```text
+------+------+-----------+------+---------+------+------------+-----------------------+----------+
| Id   | User | Host      | db   | Command | Time | State      | Info                  | Progress |
+------+------+-----------+------+---------+------+------------+-----------------------+----------+
| 1662 | root | localhost | NULL | Query   |  684 | User sleep | SELECT SLEEP(3600)    |    0.000 |
| 1664 | root | localhost | NULL | Query   |  683 | User sleep | SELECT SLEEP(3600)    |    0.000 |
| ...  | ...  | ...       | ...  | ...     |  ... | ...        | ...                   |    ...   |
| 1678 | root | localhost | NULL | Query   |  678 | User sleep | SELECT SLEEP(3600)    |    0.000 |
+------+------+-----------+------+---------+------+------------+-----------------------+----------+
```

۲. بررسی متغیر سقف کانکشن و تعداد اتصالات هم‌زمان:

```text
+-----------------+-------+
| Variable_name   | Value |
+-----------------+-------+
| max_connections | 10    |
+-----------------+-------+

+-------------------+-------+
| Variable_name     | Value |
+-------------------+-------+
| Threads_connected | 9     |
+-------------------+-------+
```

* با وجود تنظیم `--max-connections=50` در `docker-compose.yml`، مقدار زنده `max_connections` به `10` کاهش یافته و ۸ نشست معلق (`SELECT SLEEP(3600)`) کل ظرفیت اتصال کاربران عادی را اشغال کرده بودند.

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

دو عامل هم‌زمان باعث اشباع کامل لایه اتصال دیتابیس شدند:
1. **کاهش سقف زنده کانکشن‌ها (`max_connections`):** مقدار `max_connections` به‌صورت زنده (Runtime) از ۵۰ به ۱۰ کاهش پیدا کرده بود.
2. **انباشت نشست‌های معلق و طولانی (`User sleep`):** تعدادی کوئری طولانی `SELECT SLEEP(3600)` تمام اسلات‌های آزاد را اشغال کرده بودند و باعث رد شدن اتصالات جدید اپلیکیشن (`app_user`) و اکسپورتر با خطای `Too many connections` می‌شدند. کاربر `root` صرفاً به دلیل مکانیزم ظرفیت رزرو اختصاصی (+1 اتصال برای ادمین با دسترسی `CONNECTION ADMIN`) توانست برای عیب‌یابی متصل شود.

---

## ۵. مراحل اصلاح و رفع ایراد (Remediation & Fix)

اصلاح زنده (Live) بدون ریستارت کانتینر به همراه اقدامات پیشگیرانه (Hardening):

```bash
# ۱. بازگرداندن سقف کانکشن به مقدار استاندارد پروژه (50)
docker exec -it sandbox-mariadb mariadb -u root -pChangeMeRoot123! \
  -e "SET GLOBAL max_connections = 50;"

# ۲. بستن نشست‌های معلق و سرکش
docker exec -it sandbox-mariadb mariadb -u root -pChangeMeRoot123! \
  -e "KILL 1662; KILL 1664; KILL 1666; KILL 1670; KILL 1672; KILL 1674; KILL 1676; KILL 1678;"

# ۳. تایید وضعیت کانکشن‌ها
docker exec -it sandbox-mariadb mariadb -u root -pChangeMeRoot123! \
  -e "SHOW VARIABLES LIKE 'max_connections'; SHOW GLOBAL STATUS LIKE 'Threads_connected';"

# ۴. تایید End-to-End از سمت اپلیکیشن
curl -i http://localhost/api/items

# ۵. اقدامات پیشگیرانه (Hardening): محدود کردن سقف کانکشن کاربر اپلیکیشن
docker exec -it sandbox-mariadb mariadb -u root -pChangeMeRoot123! \
  -e "ALTER USER 'app_user'@'%' WITH MAX_USER_CONNECTIONS 35; FLUSH PRIVILEGES;"
```

---

## ۶. درس‌آموخته مهندسی و اسکریپت بازگشت (Lesson Learned & Revert)

### درس‌آموخته‌ها (Lessons Learned)
* **ایزوله‌سازی سهمیه کاربران (`MAX_USER_CONNECTIONS`):** با محدود کردن سقف اتصال کاربر اپلیکیشن (مثلاً ۳۵ از ۵۰)، حتی در صورت بروز Connection Leak در کد بک‌اند، ظرفیت کافی برای اکسپورتر مانیتورینگ و عملیات اضطراری ادمین باقی می‌ماند.
* **هشداردهی پیشگیرانه در Prometheus:** تعریف قانون هشدار روی نسبت اشغال کانکشن‌ها (مثلاً عبور از ۸۰٪) پیش از رسیدن به خطای `Too many connections` جلوی قطعی کامل را می‌گیرد:
  ```yaml
  expr: (mysql_global_status_threads_connected / mysql_global_variables_max_connections) > 0.8
  for: 1m
  ```
* **احتیاط در استفاده از `max_statement_time` سراسری:** تنظیم سقف زمانی سراسری برای کوئری‌ها (مثلاً ۳۰ ثانیه) می‌تواند جلوی کوئری‌های سرکش را بگیرد، اما در محیط واقعی باید برای نشست‌های `mysqldump` (بکاپ‌گیری) به‌صورت Session-level غیرفعال (`0`) شود تا فرآیند بکاپ قطع نشود.

### اسکریپت بازگشت به حالت اولیه (`scenarios/s03_revert.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail
export MSYS_NO_PATHCONV=1

PROJECT_DIR="${1:-/mnt/i/probs/project/sib/unified-prod-sandbox}"
cd "$PROJECT_DIR" 2>/dev/null || true

CID=$(docker ps --filter "name=sandbox-mariadb" -q | head -n 1)
if [ -z "$CID" ]; then
  CID=$(docker ps --format '{{.ID}} {{.Names}}' | grep -iE 'mariadb|mysql' | grep -ivE 'exporter|backup' | awk '{print $1}' | head -n 1)
fi

DB_CLI=$(docker exec "$CID" sh -c 'command -v mariadb || command -v mysql' | tr -d '\r')
ROOT_PW=$(docker exec "$CID" sh -c 'printf "%s" "${MARIADB_ROOT_PASSWORD:-${MYSQL_ROOT_PASSWORD:-}}"' | tr -d '\r')

run_sql() {
  if [ -n "$ROOT_PW" ]; then
    docker exec "$CID" "$DB_CLI" -uroot -p"$ROOT_PW" -N -B -e "$1"
  else
    docker exec "$CID" "$DB_CLI" -uroot -N -B -e "$1"
  fi
}

ORIG_MAX="50"
if [ -f /tmp/.sandbox_s3_backup ]; then
  source /tmp/.sandbox_s3_backup
fi

run_sql "SET GLOBAL max_connections = ${ORIG_MAX};" >/dev/null

IDS=$(run_sql "SELECT id FROM information_schema.processlist WHERE info LIKE 'SELECT SLEEP(3600)%';" | tr -d '\r')
for id in $IDS; do
  run_sql "KILL ${id};" 2>/dev/null || true
done

rm -f /tmp/.sandbox_s3_backup
echo "[✓] محیط سناریو ۳ به حالت اولیه برگشت."
```