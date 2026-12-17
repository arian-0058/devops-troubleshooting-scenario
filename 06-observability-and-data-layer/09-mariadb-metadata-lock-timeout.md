# سناریو ۰۹: قفل شدن جدول دیتابیس (Metadata Lock) و خطای 504 با CPU پایین

## ۱. صورت مسئله و تیکت پروداکشن (Incident Ticket)

* **Incident ID:** `INC-2026-4091`
* **Severity:** `P1 - Critical`
* **Service:** Core Web API (`unified-prod-sandbox` — Nginx + Flask/Gunicorn + MariaDB 11.4 + Redis 7.4)
* **Reported by:** On-Call Monitoring / Customer Support

**شرح مشکل:**
از دقایقی پیش کاربران گزارش می‌دهند که اپلیکیشن کاملاً فریز شده و پس از انتظار طولانی خطای `504 Gateway Time-out` دریافت می‌کنند. بررسی‌های اولیه تیم عملیات نشان می‌دهد تمامی کانتینرها در وضعیت `Up (healthy)` قرار دارند، هیچ OOM Kill یا کرشی ثبت نشده و مصرف CPU کل سیستم و کانتینر `sandbox-mariadb` به‌شکل غیرعادی پایین است. ریستارت کردن کانتینرهای `sandbox-nginx` و `sandbox-flask` نیز مشکل را برطرف نکرده و بلافاصله درخواست‌ها مجدداً صف می‌بندند و تایم‌اوت می‌شوند.

---

## ۲. اسکریپت شبیه‌سازی خرابی (Failure Injection)

فایل `s09-inject.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

DB_CONT=$(docker ps --format '{{.Names}} {{.Image}}' | grep -iE 'mariadb|mysql' | grep -vi 'exporter\|backup' | head -n1 | awk '{print $1}')
REDIS_CONT=$(docker ps --format '{{.Names}} {{.Image}}' | grep -i 'redis' | grep -vi 'exporter' | head -n1 | awk '{print $1}')
NGINX_CONT=$(docker ps --format '{{.Names}} {{.Image}}' | grep -i 'nginx' | grep -vi 'exporter' | head -n1 | awk '{print $1}')

if [[ -z "$DB_CONT" || -z "$NGINX_CONT" ]]; then
  echo "[!] کانتینرهای MariaDB یا Nginx در حال اجرا نیستند."
  exit 1
fi

DB_CLI=$(docker exec "$DB_CONT" sh -c 'command -v mariadb || command -v mysql')
DB_PASS=$(docker exec "$DB_CONT" sh -c 'printf "%s" "${MARIADB_ROOT_PASSWORD:-${MYSQL_ROOT_PASSWORD:-}}"')

TARGET_TABLE=$(docker exec "$DB_CONT" "$DB_CLI" -uroot ${DB_PASS:+-p"$DB_PASS"} -N -B -e   "SELECT CONCAT(table_schema, '.', table_name) FROM information_schema.tables
   WHERE table_schema NOT IN ('mysql','information_schema','performance_schema','sys')
   LIMIT 1;" 2>/dev/null || true)

# ۱. پاکسازی کش برای ایجاد موج Cache Miss همزمان
if [[ -n "$REDIS_CONT" ]]; then
  REDIS_PASS=$(docker exec "$REDIS_CONT" sh -c 'printf "%s" "${REDIS_PASSWORD:-}"')
  if [[ -n "$REDIS_PASS" ]]; then
    docker exec "$REDIS_CONT" redis-cli -a "$REDIS_PASS" --no-auth-warning FLUSHALL >/dev/null 2>&1 || true
  else
    docker exec "$REDIS_CONT" redis-cli FLUSHALL >/dev/null 2>&1 || true
  fi
fi

# ۲. ایجاد سشن قفل‌کننده جدول (شبیه‌سازی جاب نگهداری یا بکاپ معیوب)
if [[ -n "$TARGET_TABLE" ]]; then
  SQL_PAYLOAD="SET SESSION lock_wait_timeout=3600; LOCK TABLES ${TARGET_TABLE} WRITE; SELECT SLEEP(3600) AS nightly_consistency_check; UNLOCK TABLES;"
else
  SQL_PAYLOAD="FLUSH TABLES WITH READ LOCK; SELECT SLEEP(3600) AS nightly_consistency_check; UNLOCK TABLES;"
fi

docker exec -d "$DB_CONT" "$DB_CLI" -uroot ${DB_PASS:+-p"$DB_PASS"} -e "$SQL_PAYLOAD"

# ۳. تولید ترافیک پیوسته روی اندپوینت واقعی اپلیکیشن
NGINX_NET=$(docker inspect -f '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}' "$NGINX_CONT" | awk '{print $1}')
docker rm -f sandbox-chaos-load-09 >/dev/null 2>&1 || true
docker run -d --name sandbox-chaos-load-09 --network "$NGINX_NET" alpine:3.20 sh -c "
  apk add --no-cache curl >/dev/null 2>&1
  while true; do
    for i in 1 2 3 4; do
      curl -s -m 15 -o /dev/null http://${NGINX_CONT}/api/items &
    done
    wait
    sleep 1
  done
" >/dev/null

echo "[+] سناریو ۰۹ با موفقیت فعال شد."
```

---

## ۳. علائم بالینی و لاگ‌ها (Symptoms & Diagnostics)

1. **وضعیت کانتینرها:** تمام کانتینرها در خروجی `docker compose ps` در وضعیت `Up (healthy)` هستند.
2. **تست اندپوینت API:**
   ```bash
   curl -i http://localhost/api/items
   # HTTP/1.1 504 Gateway Time-out
   ```
3. **بررسی لاگ MariaDB:** در `docker logs sandbox-mariadb` هیچ خطای کرش یا OOM دیده نمی‌شود و سرویس روی پورت `3306` آماده پاسخ‌گویی است.
4. **بررسی پروسس‌های زنده دیتابیس:**
   ```bash
   docker exec sandbox-mariadb mariadb -uroot -p"${MYSQL_ROOT_PASSWORD}" -e "SHOW FULL PROCESSLIST;"
   ```
   خروجی کلیدی:
   ```text
   Id   User      Host              db          Command  Time  State                            Info
   353  root      localhost         NULL        Query    883   User sleep                       SELECT SLEEP(3600) AS nightly_consistency_check
   521  app_user  172.19.0.6:57556  sandbox_db  Query    236   Waiting for table metadata lock  SELECT id, title, url, created_at FROM items ORDER BY id DESC
   ```
5. **بررسی متغیرها و وضعیت قفل‌ها:**
   * `lock_wait_timeout = 86400` (پیش‌فرض بسیار بالا برای Metadata Lock)
   * `Innodb_row_lock_current_waits = 0` (چون قفل در سطح جدول/Metadata است نه ردیف InnoDB)

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

در این رخداد، یک سشن مدیریتی با کاربر `root` (شبیه‌سازی اسکریپت بکاپ یا جاب نگهداری معیوب) با اجرای دستور `LOCK TABLES sandbox_db.items WRITE` قفل انحصاری در سطح جدول و Metadata ایجاد کرده و سپس وارد حالت `SLEEP` طولانی شده است.

از آنجایی که همزمان کش Redis خالی شده (Cache Miss)، تمامی درخواست‌های `GET /api/items` از طریق Flask به MariaDB هدایت می‌شوند. کوئری‌های `app_user` برای خواندن جدول `items` در وضعیت `Waiting for table metadata lock` معلق می‌مانند. به دلیل اینکه پروسس‌ها در حالت **Wait (انتظار)** هستند و محاسبه‌ای انجام نمی‌دهند، مصرف CPU نزدیک به صفر می‌ماند؛ اما تمام Workerهای Gunicorn اشغال شده و در نهایت Nginx پس از اتمام `proxy_read_timeout` خطای `504 Gateway Time-out` برمی‌گرداند.

---

## ۵. مراحل اصلاح و رفع ایراد (Remediation & Fix)

بدون نیاز به ریستارت کردن دیتابیس (Zero-Downtime):

1. شناسایی `Id` سشن قفل‌کننده در خروجی `SHOW FULL PROCESSLIST;` (در این مثال `353`).
2. خاتمه دادن به سشن مخرب:
   ```bash
   docker exec sandbox-mariadb mariadb -uroot -p"${MYSQL_ROOT_PASSWORD}" -e "KILL 353;"
   ```
3. تایید بازگشت سرویس و پر شدن مجدد کش:
   ```bash
   curl -i http://localhost/api/items
   # HTTP/1.1 200 OK
   # X-Cache: HIT
   ```

---

## ۶. درس‌آموخته مهندسی و اسکریپت بازگشت (Lesson Learned & Revert)

### درس‌آموخته و پیشگیری دائمی
* **تنظیم `lock_wait_timeout`:** مقدار پیش‌فرض `86400` ثانیه (۲۴ ساعت) برای محیط پروداکشن خطرناک است و باید در کانفیگ MariaDB به مقدار منطقی (مثلاً `30` تا `60` ثانیه) کاهش یابد تا کوئری‌ها به‌صورت نامحدود معلق نمانند.
* **بکاپ‌گیری بدون قفل:** برای بکاپ‌گیری از جداول InnoDB همیشه از فلگ `--single-transaction` در `mariadb-dump` / `mysqldump` استفاده کنید تا نیازی به `LOCK TABLES` نباشد.
* **ایزوله‌سازی متغیرهای محیطی (Least Privilege):** هر کانتینر در `docker-compose.yml` باید فقط متغیرهای محیطی مرتبط با خودش را دریافت کند و از تزریق کل فایل `.env` به تمام سرویس‌ها خودداری شود.
* **مانیتورینگ و آلرتینگ:** تعریف قانون هشدار روی متریک‌های صف انتظار و تعداد سشن‌های فعال/قفل‌شده در `mysqld-exporter`.

### اسکریپت بازگشت به حالت اول (`s09-revert.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "[*] Reverting Scenario 09..."
docker rm -f sandbox-chaos-load-09 >/dev/null 2>&1 || true

DB_CONT=$(docker ps --format '{{.Names}} {{.Image}}' | grep -iE 'mariadb|mysql' | grep -vi 'exporter\|backup' | head -n1 | awk '{print $1}')
if [[ -n "$DB_CONT" ]]; then
  DB_CLI=$(docker exec "$DB_CONT" sh -c 'command -v mariadb || command -v mysql')
  DB_PASS=$(docker exec "$DB_CONT" sh -c 'printf "%s" "${MARIADB_ROOT_PASSWORD:-${MYSQL_ROOT_PASSWORD:-}}"')

  PIDS=$(docker exec "$DB_CONT" "$DB_CLI" -uroot ${DB_PASS:+-p"$DB_PASS"} -N -B -e     "SELECT ID FROM information_schema.processlist WHERE INFO LIKE '%nightly_consistency_check%';" 2>/dev/null || true)

  for pid in $PIDS; do
    docker exec "$DB_CONT" "$DB_CLI" -uroot ${DB_PASS:+-p"$DB_PASS"} -e "KILL $pid;" >/dev/null 2>&1 || true
    echo "[+] Killed blocking DB session ID: $pid"
  done
fi

echo "[+] محیط به حالت اولیه و سالم برگشت."
```
