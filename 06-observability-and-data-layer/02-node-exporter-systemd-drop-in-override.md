# سناریو ۰۲: قطعی متریک‌های سرور لینوکسی در Prometheus به دلیل Systemd Drop-In Override

* **شناسه تیکت:** `INC-2026-042`
* **سطح اولویت (Severity):** `SEV-2 (High)`
* **حوزه تخصصی:** مانیتورینگ و مدیریت سرویس‌های لینوکس (Prometheus / Systemd)
* **محیط اجرا:** `unified-prod-sandbox` (`sandbox-target-node` روی پورت SSH `22022`)

---

## ۱. صورت مسئله و تیکت پروداکشن

متریک‌های سرور لینوکسی `target-node` در داشبوردهای Grafana به‌طور کامل قطع شده و وضعیت این تارگت در صفحه Targets پرومتئوس (`http://localhost:9090/targets`) به `DOWN` تغییر کرده است.
تیم عملیات گزارش داده که سرویس `node_exporter` روی سرور در حال اجرا (`active (running)`) است، فایروال پورت `9100` را باز گذاشته و حتی درخواست `curl` از داخل خود سرور پاسخ می‌دهد؛ اما Prometheus قادر به دریافت متریک‌ها نیست.

---

## ۲. اسکریپت شبیه‌سازی خرابی (Failure Injection)

برای بازتولید دقیق خطا روی کانتینر `sandbox-target-node` (مسیر پیشنهادی: `scenarios/s02_inject.sh`):

```bash
#!/usr/bin/env bash
set -euo pipefail
export MSYS_NO_PATHCONV=1

PROJECT_DIR="${1:-/i/probs/project/sib/unified-prod-sandbox}"
cd "$PROJECT_DIR" 2>/dev/null || true

CID=$(docker ps --filter "publish=22022" -q | head -n 1)
if [ -z "$CID" ]; then
  CID=$(docker ps --format '{{.ID}} {{.Names}}' | grep -iE 'target|ubuntu|linux|ansible' | awk '{print $1}' | head -n 1)
fi

if [ -z "$CID" ]; then
  echo "[!] کانتینر target-node پیدا نشد."
  exit 1
fi

UNIT=$(docker exec "$CID" bash -c "systemctl list-units --type=service --all --no-legend | awk '{print \$1}' | grep -iE 'node.?exporter' | head -n 1" | tr -d '\r')
BIN_PATH=$(docker exec "$CID" bash -c "systemctl show -p ExecStart --value '$UNIT' | grep -oE 'path=[^ ;]+' | cut -d= -f2" | tr -d '\r')
if [ -z "$BIN_PATH" ]; then
  BIN_PATH="/usr/local/bin/node_exporter"
fi

echo "UNIT=${UNIT}" > /tmp/.sandbox_s2_backup

docker exec "$CID" bash -c "
mkdir -p /etc/systemd/system/${UNIT}.d
cat <<'EOF' > /etc/systemd/system/${UNIT}.d/override.conf
[Service]
ExecStart=
ExecStart=${BIN_PATH} --web.listen-address=127.0.0.1:9100
EOF
systemctl daemon-reload
systemctl restart ${UNIT}
"

echo "[✓] سناریو ۲ تزریق شد. تیکت INC-2026-042 باز شد!"
```

---

## ۳. علائم بالینی و لاگ‌ها (Symptoms)

۱. بررسی وضعیت سرویس با `systemctl status node_exporter`:
```text
● node_exporter.service - Prometheus Node Exporter
     Loaded: loaded (/etc/systemd/system/node_exporter.service; enabled)
    Drop-In: /etc/systemd/system/node_exporter.service.d
             └─override.conf
     Active: active (running)
   Main PID: 297 (node_exporter)
     CGroup: ...
             └─297 /usr/local/bin/node_exporter --web.listen-address=127.0.0.1:9100
```

۲. بررسی سوکت‌های در حال شنود با `ss -tulpn | grep 9100`:
```text
tcp   LISTEN 0      4096       127.0.0.1:9100       0.0.0.0:*    users:(("node_exporter",pid=297,fd=3))
```

۳. بررسی پیکربندی کامل سرویس با `systemctl cat node_exporter`:
```ini
# /etc/systemd/system/node_exporter.service
[Service]
ExecStart=/usr/local/bin/node_exporter --web.listen-address=:9100

# /etc/systemd/system/node_exporter.service.d/override.conf
[Service]
ExecStart=
ExecStart=/usr/local/bin/node_exporter --web.listen-address=127.0.0.1:9100
```

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

در فایل اصلی `/etc/systemd/system/node_exporter.service` سرویس به‌درستی روی تمام اینترفیس‌ها (`:9100`) تنظیم شده بود. اما یک فایل **Systemd Drop-In** در مسیر `/etc/systemd/system/node_exporter.service.d/override.conf` وجود داشت که پارامتر `ExecStart` را بازنویسی (Override) کرده و سرویس را فقط به آدرس Loopback (`127.0.0.1:9100`) محدود کرده بود.
به همین دلیل تست محلی روی خود سرور جواب می‌داد، اما درخواست‌های شبکه‌ای Prometheus از کانتینر دیگر با خطای `connection refused` مواجه می‌شدند.

---

## ۵. مراحل اصلاح و رفع ایراد (Remediation & Fix)

```bash
# ۱. حذف فایل override اضافه و پوشه خالی .d
docker exec -it sandbox-target-node rm -f /etc/systemd/system/node_exporter.service.d/override.conf
docker exec -it sandbox-target-node rmdir /etc/systemd/system/node_exporter.service.d 2>/dev/null || true

# ۲. بازخوانی فایل‌های unit در systemd و ریستارت سرویس
docker exec -it sandbox-target-node systemctl daemon-reload
docker exec -it sandbox-target-node systemctl restart node_exporter

# ۳. تایید باز شدن پورت روی تمام اینترفیس‌ها (*:9100)
docker exec -it sandbox-target-node ss -tulpn | grep 9100
# خروجی مورد انتظار:
# tcp   LISTEN 0      4096               *:9100             *:*    users:(("node_exporter",pid=410,fd=3))
```

در نهایت با بررسی صفحه `http://localhost:9090/targets`، بازگشت وضعیت تارگت `target-node` به `UP` تایید شد.

---

## ۶. درس‌آموخته مهندسی و اسکریپت بازگشت (Lesson Learned & Revert)

### درس‌آموخته‌ها (Lessons Learned)
* **بررسی آدرس Bind نه فقط باز بودن پورت:** در عیب‌یابی شبکه، همیشه با `ss -tulpn` چک کنید سرویس روی `0.0.0.0` / `*` گوش می‌دهد یا به `127.0.0.1` محدود شده است.
* **اهمیت `systemctl cat` در Systemd:** فایل اصلی `.service` همیشه حقیقت نهایی نیست؛ دستور `systemctl cat` تمام فایل‌های Drop-In (`.d/*.conf`) را که اولویت بالاتری دارند نیز نمایش می‌دهد.
* **تفاوت `daemon-reload` و `restart`:** دستور `systemctl daemon-reload` فقط پیکربندی را در حافظه systemd به‌روز می‌کند و تا زمانی که `systemctl restart` اجرا نشود، پروسس در حال اجرا با آرگومان‌های قبلی باقی می‌ماند.

### اسکریپت بازگشت به حالت اولیه (`scenarios/s02_revert.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail
export MSYS_NO_PATHCONV=1

PROJECT_DIR="${1:-/i/probs/project/sib/unified-prod-sandbox}"
cd "$PROJECT_DIR" 2>/dev/null || true

CID=$(docker ps --filter "publish=22022" -q | head -n 1)
if [ -z "$CID" ]; then
  CID=$(docker ps --format '{{.ID}} {{.Names}}' | grep -iE 'target|ubuntu|linux|ansible' | awk '{print $1}' | head -n 1)
fi

UNIT=""
if [ -f /tmp/.sandbox_s2_backup ]; then
  source /tmp/.sandbox_s2_backup
fi
if [ -z "$UNIT" ]; then
  UNIT=$(docker exec "$CID" bash -c "systemctl list-units --type=service --all --no-legend | awk '{print \$1}' | grep -iE 'node.?exporter' | head -n 1" | tr -d '\r')
fi

docker exec "$CID" bash -c "
rm -f /etc/systemd/system/${UNIT}.d/override.conf
rmdir /etc/systemd/system/${UNIT}.d 2>/dev/null || true
systemctl daemon-reload
systemctl restart ${UNIT}
"
rm -f /tmp/.sandbox_s2_backup

echo "[✓] محیط سناریو ۲ به حالت اولیه برگشت."
```