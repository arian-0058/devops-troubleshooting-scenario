# سناریو ۱۱: افت شدید سرعت API و Unhealthy شدن کانتینر به دلیل CFS CPU Throttling

## ۱. صورت مسئله و تیکت پروداکشن (Incident Ticket)

* **Incident ID:** `INC-2026-4205`
* **Severity:** `P1 - Critical`
* **Service:** Core Web API (`unified-prod-sandbox` — `sandbox-flask`)
* **Reported by:** SLO Burn-Rate Alert / Users

**شرح مشکل:**
زمان پاسخ‌دهی اندپوینت‌های `/` و `/api/items` به‌شدت افت کرده و زیر ترافیک کاملاً عادی، کاربران با لگ چندثانیه‌ای و تایم‌اوت مواجه می‌شوند. بررسی اولیه نشان می‌دهد:
* دیتابیس MariaDB و کش Redis کاملاً سالم و بیکار هستند.
* مصرف CPU کل هاست و کانتینر `sandbox-flask` در `docker stats` به‌شدت پایین (زیر ۵٪) است و حافظه RAM نیز فضای خالی کافی دارد.
* با این حال کانتینر `sandbox-flask` به وضعیت `unhealthy` می‌رود و ریستارت کردن کانتینر هیچ تاثیری در رفع مشکل ندارد.

---

## ۲. اسکریپت شبیه‌سازی خرابی (Failure Injection)

فایل `s11-inject.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

FLASK_CONT=$(docker ps --format '{{.Names}}' | grep -i 'flask' | head -n1)
NGINX_CONT=$(docker ps --format '{{.Names}}' | grep -i 'nginx' | grep -vi 'exporter' | head -n1)

if [[ -z "$FLASK_CONT" || -z "$NGINX_CONT" ]]; then
  echo "[!] کانتینرهای sandbox-flask یا sandbox-nginx در حال اجرا نیستند."
  exit 1
fi

# اعمال محدودیت شدید زمان‌بندی CFS کرنل به‌صورت زنده روی کانتینر اپلیکیشن (۴٪ از یک هسته)
docker update --cpu-period=100000 --cpu-quota=4000 "$FLASK_CONT" >/dev/null

# تولید ترافیک سبک روی اندپوینت‌های واقعی
NGINX_NET=$(docker inspect -f '{{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}' "$NGINX_CONT" | awk '{print $1}')
docker rm -f sandbox-chaos-load-11 >/dev/null 2>&1 || true
docker run -d --name sandbox-chaos-load-11 --network "$NGINX_NET" alpine:3.20 sh -c "
  apk add --no-cache curl >/dev/null 2>&1
  while true; do
    for i in 1 2 3 4 5; do
      curl -s -m 15 -o /dev/null http://${NGINX_CONT}/api/items &
      curl -s -m 15 -o /dev/null http://${NGINX_CONT}/ &
    done
    wait
    sleep 0.2
  done
" >/dev/null

echo "[+] سناریو ۱۱ با موفقیت فعال شد."
```

---

## ۳. علائم بالینی و لاگ‌ها (Symptoms & Diagnostics)

1. **وضعیت کانتینر در `docker compose ps`:**
   ```text
   sandbox-flask   unified-prod-sandbox-flask-app   Up 2 hours (unhealthy)   5000/tcp
   ```
2. **بررسی تنظیمات محدودیت CPU در داکر:**
   ```bash
   docker inspect sandbox-flask --format      'NanoCpus={{.HostConfig.NanoCpus}} CpuQuota={{.HostConfig.CpuQuota}} CpuPeriod={{.HostConfig.CpuPeriod}}'
   # NanoCpus=0 CpuQuota=4000 CpuPeriod=100000
   ```
3. **خواندن آمار واقعی Throttling از cgroup v2 کرنل داخل کانتینر:**
   ```bash
   docker exec sandbox-flask cat /sys/fs/cgroup/cpu.max /sys/fs/cgroup/cpu.stat
   ```
   خروجی کلیدی:
   ```text
   4000 100000
   usage_usec 458457799
   nr_periods 4479
   nr_throttled 4466
   throttled_usec 2457128591
   ```
   بیش از **۹۹٫۷٪** از دوره‌های زمانی (`4466 / 4479`) کانتینر توسط کرنل متوقف (Throttled) شده است و در متریک `container_cpu_cfs_throttled_periods_total` در cAdvisor/Prometheus نیز جهش شدید ثبت می‌شود.

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

زمان‌بند **CFS (Completely Fair Scheduler)** در کرنل لینوکس بودجه CPU کانتینر را از طریق پارامترهای `cpu.max` (یا `cpu-quota` و `cpu-period`) کنترل می‌کند. در این رخداد مقدار `cpu-quota=4000` روی `cpu-period=100000` تنظیم شده است؛ یعنی کل پروسس‌های کانتینر (شامل Gunicorn master و تمام workerها و healthcheck) در هر بازه ۱۰۰ میلی‌ثانیه‌ای فقط اجازه **۴ میلی‌ثانیه** اجرای روی CPU دارند.

به محض مصرف ۴ میلی‌ثانیه، کرنل اجرای کل کانتینر را برای ۹۶ میلی‌ثانیه باقی‌مانده متوقف (Throttle) می‌کند. نتیجه این اتفاق این است که:
* ابزارهایی مثل `docker stats` مصرف CPU را نزدیک به ۴٪ (به ظاهر بیکار!) نشان می‌دهند.
* زمان پردازش درخواست‌های سبک به چند ثانیه افزایش می‌یابد و حتی Healthcheck داخلی کانتینر تایم‌اوت شده و وضعیت کانتینر `unhealthy` می‌شود.
* از آنجا که محدودیت در تنظیمات `HostConfig` کانتینر ذخیره شده، `docker restart` آن را برطرف نمی‌کند.

---

## ۵. مراحل اصلاح و رفع ایراد (Remediation & Fix)

رفع زنده محدودیت بدون ریستارت کانتینر (Zero-Downtime):

1. حذف سقف `cpu-quota` روی کانتینر در حال اجرا:
   ```bash
   docker update --cpu-quota -1 sandbox-flask
   ```
2. تایید بازگشت فوری Latency به زیر ۱۰ میلی‌ثانیه:
   ```bash
   curl -o /dev/null -s -w "HTTP %{http_code} | Time: %{time_total}s
" http://localhost/api/items
   # HTTP 200 | Time: 0.005336s
   ```
3. بررسی مجدد `docker compose ps` برای تایید بازگشت وضعیت `sandbox-flask` از `unhealthy` به `healthy`.

---

## ۶. درس‌آموخته مهندسی و اسکریپت بازگشت (Lesson Learned & Revert)

### درس‌آموخته و پیشگیری دائمی
* **مانیتورینگ CFS Throttling:** هرگز فقط به نمودار درصد مصرف CPU اکتفا نکنید؛ در محیط‌های کانتینری (Docker و Kubernetes) همیشه متریک نسبت Throttling را پایش و آلرت‌گذاری کنید:
  ```promql
  rate(container_cpu_cfs_throttled_periods_total[5m])
  /
  rate(container_cpu_cfs_periods_total[5m]) > 0.25
  ```
* **تنظیم اصولی CPU Limit:** برای سرویس‌های چندپروسسی/چندتردی مثل Gunicorn، قرار دادن CPU Limit بسیار پایین باعث رقابت شدید Workerها روی یک سهمیه کوچک و جهش شدید p99 Latency می‌شود.
* **بازنگری تغییرات زیرساختی (GitOps / IaC):** اعمال تغییرات منابع به‌صورت دستی با `docker update` باعث Configuration Drift می‌شود و تمام محدودیت‌های منابع باید صرفاً از طریق کد (`docker-compose.yml` یا مانیفست‌های Kubernetes) مدیریت شوند.

### اسکریپت بازگشت به حالت اول (`s11-revert.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

echo "[*] Reverting Scenario 11..."
docker rm -f sandbox-chaos-load-11 >/dev/null 2>&1 || true

FLASK_CONT=$(docker ps --format '{{.Names}}' | grep -i 'flask' | head -n1)
if [[ -n "$FLASK_CONT" ]]; then
  docker update --cpu-quota=0 --cpu-period=0 "$FLASK_CONT" >/dev/null
  echo "[+] Restored CPU limits on $FLASK_CONT"
fi

echo "[+] محیط به حالت اولیه برگشت."
```
