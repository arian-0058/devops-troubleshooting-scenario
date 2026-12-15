# سناریو `INC-3104`: توقف بی‌صدای ثبت لاگ‌های جدید در Loki (Promtail Service Discovery)

* **شناسه تیکت:** `INC-3104`
* **سطح اولویت:** `P2 - High`
* **ابزار و لایه درگیر:** `Promtail` (`Centralized Logging / Observability`)
* **وضعیت:** حل‌شده (Resolved & Verified)

---

## ۱. شرح حادثه و علائم (Incident Symptoms)

پس از اعمال یک تغییر پیکربندی در پایپلاین جمع‌آوری لاگ‌ها، هیچ لاگ جدیدی از سرویس‌های وب‌استک (Nginx و Flask) در Grafana Explore ثبت نمی‌شود:
* سرویس‌های اپلیکیشن و وب‌سرور سالم هستند و درخواست‌ها با وضعیت `200 OK` پردازش می‌شوند.
* خروجی `docker compose ps` نشان می‌دهد تمام کانتینرها (از جمله `sandbox-promtail` و `sandbox-loki`) در وضعیت `Up` هستند و هیچ کرش یا ری‌استارتی رخ نداده است.
* لاگ‌های قدیمی‌تر همچنان در Loki قابل جست‌وجو هستند و اندپوینت سلامت Loki وضعیت `ready` برمی‌گرداند.
* با اجرای `docker logs` روی کانتینرهای Nginx و Flask، لاگ‌های جدید به صورت زنده چاپ می‌شوند؛ اما به سیستم متمرکز نمی‌رسند.

---

## ۲. بازتولید خطا (Failure Injection)

برای شبیه‌سازی این رخداد در محیط آزمایشگاهی `unified-prod-sandbox`، اسکریپت زیر را از داخل پوشه `scenarios/` اجرا کنید:

```bash
#!/usr/bin/env bash
set -euo pipefail

PROJECT_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
CFG=$(find "$PROJECT_ROOT" -maxdepth 4 -name "promtail-config.yml" 2>/dev/null | head -n 1)

if [ -z "$CFG" ]; then
  echo "Error: Target config file not found under $PROJECT_ROOT"
  exit 1
fi

BAK="$(dirname "$CFG")/.promtail-config.yml.s1.bak"
if [ ! -f "$BAK" ]; then
  cp "$CFG" "$BAK"
fi

awk '
/relabel_configs:/ && !done {
  match($0, /^[ ]*/)
  ind = substr($0, RSTART, RLENGTH)
  print $0
  print ind "  - source_labels: [\x27__meta_docker_container_label_logging_tier\x27]"
  print ind "    regex: \x27prod-critical\x27"
  print ind "    action: keep"
  done=1
  next
}
{ print }
' "$BAK" > "$CFG"

CID=$(docker ps --format "{{.Names}}" | grep -i "promtail" | head -n 1)
if [ -n "$CID" ]; then
  docker restart "$CID" >/dev/null
fi

echo "[+] INC-3104 injected. Start troubleshooting!"
```

---

## ۳. گزارش عیب‌یابی (Troubleshooting Steps)

### گام ۱: بررسی لاگ‌های ایجنت Promtail و وضعیت اتصال به Loki
با بررسی لاگ‌های کانتینر `sandbox-promtail` مشخص شد که سرویس بدون هیچ‌گونه خطای دسترسی به سوکت داکر (`/var/run/docker.sock`) یا خطای ارتباطی با Loki بالا آمده است، اما هیچ رویداد `added Docker target` در لاگ‌های آن ثبت نشده است.

### گام ۲: بازرسی پیکربندی Service Discovery و قوانین Relabeling
بررسی فایل پیکربندی `monitoring/promtail/promtail-config.yml` نشان داد که در بخش `scrape_configs` یک قانون فیلتر سخت‌گیرانه در ابتدای `relabel_configs` تزریق شده است:

```yaml
    relabel_configs:
      - source_labels: ['__meta_docker_container_label_logging_tier']
        regex: 'prod-critical'
        action: keep
```

### گام ۳: اصلاح قانون Relabeling با برچسب استاندارد پروژه
به‌جای حذف کامل فیلتر (که باعث جمع‌آوری لاگ کانتینرهای خارج از این استک می‌شود)، قانون `relabel_configs` بر اساس برچسب استاندارد Docker Compose پروژه (`com.docker.compose.project`) بازنویسی شد تا فقط کانتینرهای متعلق به `unified-prod-sandbox` اسکریپ شوند:

```yaml
    relabel_configs:
      - source_labels: ['__meta_docker_container_label_com_docker_compose_project']
        regex: 'unified-prod-sandbox'
        action: keep
      - target_label: 'job'
        replacement: 'docker-containers'
      - source_labels: ["__meta_docker_container_name"]
        regex: "/(.*)"
        target_label: "container"
      - source_labels: ["__meta_docker_container_log_stream"]
        target_label: "stream"
```

### گام ۴: اعمال تغییرات و تایید بازیابی پایپلاین
پس از بازآفرینی کانتینر `promtail` و ارسال درخواست تست، اضافه شدن تارگت‌های داکر در لاگ تایید شد:

```bash
docker compose -f ../docker-compose.yml up -d --force-recreate promtail
curl -s http://localhost/health > /dev/null && docker logs --tail 10 sandbox-promtail
```

خروجی تایید:
```text
level=info ts=2026-12-15T08:02:56.291792524Z caller=target_group.go:130 msg="added Docker target" containerID=aebcc23a0582a27172d7f0ad0ae7284bfb72e5f4b4e68ddf52b6c7c0cbe743f9
...
```

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

* **علت ریشه‌ای (Root Cause):** استفاده از `action: keep` روی متادیتای `__meta_docker_container_label_logging_tier` با مقدار `prod-critical` در بخش `relabel_configs` باعث شد تمام کانتینرهای کشف‌شده توسط `docker_sd_configs` (که فاقد این لیبل سفارشی بودند) پیش از مرحله خواندن فایل لاگ Drop شوند.
* **چرا خطایی در لاگ ثبت نشد؟** از دید موتور Promtail، فیلتر شدن تمام تارگت‌ها یک رفتار معتبر پیکربندی است و خطای زمان اجرا محسوب نمی‌شود؛ به همین دلیل سرویس در وضعیت `Healthy/Up` باقی می‌ماند.
* **درس آموخته شده (Lesson Learned):**
  1. هنگام تعریف قوانین `action: keep` در Service Discovery، حتماً از برچسب‌های تضمینی زیرساخت (مانند `com.docker.compose.project`) استفاده شود.
  2. مانیتورینگ متریک داخلی `promtail_targets_active_total` برای تشخیص سریع صفر شدن تارگت‌های فعال ضروری است.

---

## ۵. بازگشت به حالت اولیه (Cleanup / Revert)

در صورتی که اصلاح دستی انجام نشده باشد، اسکریپت زیر تنظیمات اولیه را بازگردانی می‌کند:

```bash
#!/usr/bin/env bash
set -euo pipefail

PROJECT_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
BAK=$(find "$PROJECT_ROOT" -maxdepth 4 -name ".promtail-config.yml.s1.bak" 2>/dev/null | head -n 1)

if [ -z "$BAK" ]; then
  echo "Nothing to clean up for INC-3104."
  exit 0
fi

CFG="$(dirname "$BAK")/promtail-config.yml"
mv "$BAK" "$CFG"

CID=$(docker ps --format "{{.Names}}" | grep -i "promtail" | head -n 1)
if [ -n "$CID" ]; then
  docker restart "$CID" >/dev/null
fi

echo "[+] INC-3104 cleaned up and restored."
```