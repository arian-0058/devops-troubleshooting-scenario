# سناریو `INC-3142`: ناپدید شدن بی‌صدای هشدارها در درخت مسیریابی (Alertmanager)

* **شناسه تیکت:** `INC-3142`
* **سطح اولویت:** `P1 - Critical`
* **ابزار و لایه درگیر:** `Alertmanager` (`Alerting & Notification Pipeline`)
* **وضعیت:** حل‌شده (Resolved & Verified)

---

## ۱. شرح حادثه و علائم (Incident Symptoms)

در تست‌های آمادگی شیفت و بررسی حوادث مشخص شد که با وجود وارد شدن قوانین هشدار Prometheus به وضعیت `Firing`، هیچ نوتیفیکیشنی به کانال تلگرام تیم عملیات ارسال نمی‌شود:
* تمام کانتینرها از جمله `sandbox-alertmanager` و `sandbox-prometheus` در وضعیت `Up` قرار دارند.
* در رابط وب Prometheus، آلرت‌ها به درستی ارزیابی و به Alertmanager ارسال می‌شوند و هیچ خطای شبکه‌ای در لاگ‌های Prometheus وجود ندارد.
* فایل `.env` و مقادیر `TELEGRAM_BOT_TOKEN` و `TELEGRAM_CHAT_ID` بدون تغییر و معتبر هستند.

---

## ۲. بازتولید خطا (Failure Injection)

برای شبیه‌سازی این رخداد در محیط آزمایشگاهی `unified-prod-sandbox`، اسکریپت زیر را از داخل پوشه `scenarios/` اجرا کنید:

```bash
#!/usr/bin/env bash
set -euo pipefail

PROJECT_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
CFG=$(find "$PROJECT_ROOT" -maxdepth 4 -name "alertmanager.yml" 2>/dev/null | head -n 1)

if [ -z "$CFG" ]; then
  echo "Error: Target config file not found under $PROJECT_ROOT"
  exit 1
fi

BAK="$(dirname "$CFG")/.alertmanager.yml.s2.bak"
if [ ! -f "$BAK" ]; then
  cp "$CFG" "$BAK"
fi

HAS_ROUTES=$(awk '/^route:/{in_r=1; next} /^[^ ]/{in_r=0} in_r && /^[ ]+routes:/{print "yes"; exit}' "$BAK")

awk -v has_routes="$HAS_ROUTES" '
/^route:/ { in_route=1; print; next }
/^receivers:/ {
  in_route=0
  print
  print "  - name: \x27dev-blackhole\x27"
  next
}
/^[^ ]/ { in_route=0 }

in_route && has_routes == "yes" && /^[ ]+routes:/ {
  match($0, /^[ ]*/)
  ind = substr($0, RSTART, RLENGTH)
  print
  print ind "  - matchers:"
  print ind "      - severity =~ \"warning|critical\""
  print ind "    receiver: \x27dev-blackhole\x27"
  next
}

in_route && has_routes != "yes" && /^[ ]+receiver:/ && !injected {
  match($0, /^[ ]*/)
  ind = substr($0, RSTART, RLENGTH)
  print
  print ind "routes:"
  print ind "  - matchers:"
  print ind "      - severity =~ \"warning|critical\""
  print ind "    receiver: \x27dev-blackhole\x27"
  injected=1
  next
}

{ print }
' "$BAK" > "$CFG"

CID=$(docker ps --format "{{.Names}}" | grep -i "alertmanager" | head -n 1)
if [ -n "$CID" ]; then
  docker restart "$CID" >/dev/null
  sleep 2
  if ! docker ps --format "{{.Names}}" | grep -q "^${CID}$"; then
    cp "$BAK" "$CFG"
    docker restart "$CID" >/dev/null || true
    echo "Error: Injection failed validation, reverted."
    exit 1
  fi
fi

echo "[+] INC-3142 injected. Start troubleshooting!"
```

---

## ۳. گزارش عیب‌یابی (Troubleshooting Steps)

### گام ۱: بررسی لاگ‌ها و نحوه بارگذاری پیکربندی در کانتینر
با اجرای `docker logs` و `docker inspect` روی کانتینر `sandbox-alertmanager` مشخص شد که سرویس بدون خطای سینتکس بالا آمده و `Entrypoint` کانتینر هنگام شروع، فایل `/etc/alertmanager/alertmanager.tmpl.yml` را با جایگذاری متغیرهای محیطی به `/tmp/alertmanager.yml` تبدیل می‌کند.

### گام ۲: بازرسی Silenceها و درخت مسیریابی کامپایل‌شده با `amtool`
با استفاده از ابزار داخلی `amtool` وضعیت Silenceها و کانفیگ فعال بررسی شد:

```bash
docker exec sandbox-alertmanager amtool --alertmanager.url=http://localhost:9093 silence query
docker exec sandbox-alertmanager amtool --alertmanager.url=http://localhost:9093 config show
```

در خروجی `config show` مشخص شد که هیچ Silence فعالی وجود ندارد، اما در بخش `route` یک زیرمسیر (`routes`) با اولویت بالا و `continue: false` تعریف شده که تمام هشدارهای `warning` و `critical` را به گیرنده بدون مقصد `dev-blackhole` هدایت می‌کند:

```yaml
route:
  receiver: telegram-notifications
  continue: false
  routes:
  - receiver: dev-blackhole
    matchers:
    - severity=~"warning|critical"
    continue: false
```

### گام ۳: اصلاح فایل قالب و حفظ امنیت Secrets
فایل `monitoring/alertmanager/alertmanager.yml` بدون قرار دادن توکن واقعی (با حفظ Placeholderهای `__TELEGRAM_BOT_TOKEN__` و `__TELEGRAM_CHAT_ID__`) پاکسازی و به گیرنده اصلی بازگردانده شد و کانتینر ری‌استارت گردید:

```bash
docker compose -f ../docker-compose.yml restart alertmanager
```

### گام ۴: اعتبارسنجی کانفیگ و تست End-to-End ارسال هشدار
ابتدا سلامت ساختار فایل کانفیگ کامپایل‌شده با `amtool check-config` بررسی شد و سپس بدون ایجاد قطعی مصنوعی در سرویس‌ها، یک هشدار تستی از طریق CLI ارسال شد تا دریافت پیام در تلگرام تایید شود:

```bash
docker exec sandbox-alertmanager amtool check-config /tmp/alertmanager.yml
docker exec sandbox-alertmanager amtool --alertmanager.url=http://localhost:9093 alert add \
  alertname="TestAlert" severity="critical" 'summary="Pipeline Restored"' 'description="INC-3142 verified"'
```

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

* **علت ریشه‌ای (Root Cause):** وجود یک قانون فرزند در درخت مسیریابی (`route.routes`) با تطابق Regex روی `severity=~"warning|critical"` که گیرنده آن `dev-blackhole` (فاقد هرگونه `telegram_configs` یا Webhook) بود. از آنجا که مقدار پیش‌فرض `continue` در Alertmanager برابر با `false` است، پس از اولین تطابق، ارزیابی درخت متوقف شده و آلرت هرگز به گیرنده اصلی (`telegram-notifications`) نمی‌رسید.
* **چرا خطایی در لاگ ثبت نشد؟** از نظر Alertmanager، تعریف یک Receiver بدون تنظیمات ارسال (Null Receiver) از نظر نحوی کاملاً مجاز است و برای بی‌صدا کردن عمدی دسته‌ای از آلرت‌ها به کار می‌رود؛ بنابراین هیچ خطایی در لاگ سرویس ثبت نمی‌شود.
* **درس آموخته شده (Lesson Learned):**
  1. استفاده از `amtool config routes test` و `amtool check-config` در پایپلاین CI/CD برای اطمینان از مسیریابی صحیح لیبل‌های بحرانی پیش از اعمال تغییرات در پروداکشن ضروری است.
  2. مانیتورینگ متریک `alertmanager_notifications_total` و `alertmanager_notifications_failed_total` برای تشخیص قطع شدن جریان خروجی هشدارها الزامی است.

---

## ۵. بازگشت به حالت اولیه (Cleanup / Revert)

در صورتی که اصلاح دستی انجام نشده باشد، اسکریپت زیر تنظیمات اولیه را بازگردانی می‌کند:

```bash
#!/usr/bin/env bash
set -euo pipefail

PROJECT_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
BAK=$(find "$PROJECT_ROOT" -maxdepth 4 -name ".alertmanager.yml.s2.bak" 2>/dev/null | head -n 1)

if [ -z "$BAK" ]; then
  echo "Nothing to clean up for INC-3142."
  exit 0
fi

CFG="$(dirname "$BAK")/alertmanager.yml"
mv "$BAK" "$CFG"

CID=$(docker ps --format "{{.Names}}" | grep -i "alertmanager" | head -n 1)
if [ -n "$CID" ]; then
  docker restart "$CID" >/dev/null
fi

echo "[+] INC-3142 cleaned up and restored."
```