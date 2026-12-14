# سناریو ۰۴: قطع دسترسی SSH و Ansible به سرور لینوکسی به دلیل مسدودسازی در Fail2ban

* **شناسه تیکت:** `INC-2026-044`
* **سطح اولویت (Severity):** `SEV-2 (High)`
* **حوزه تخصصی:** امنیت لینوکس، فایروال و اتوماسیون (Fail2ban / iptables / Ansible)
* **محیط اجرا:** `unified-prod-sandbox` (`sandbox-target-node` روی پورت `22022`)

---

## ۱. صورت مسئله و تیکت پروداکشن

تیم زیرساخت گزارش داده که اجرای `ansible all -m ping` و اتصال SSH از سیستم میزبان به سرور لینوکسی `target-node` روی پورت `22022` به‌طور ناگهانی قطع شده است.
بررسی اولیه از داخل کانتینر نشان می‌دهد سرویس `sshd` فعال است، پرمیشن کلیدهای SSH (`authorized_keys`) صحیح است و در خروجی `ufw status` نیز پورت `22/tcp` همچنان باز است.

* **معیار پذیرش (Acceptance Criteria):** علت مسدود شدن ارتباط شناسایی و بدون غیرفعال کردن کامل سرویس‌های امنیتی سرور برطرف شود، به‌طوری که `ansible all -m ping` دوباره پاسخ `pong` بدهد.

---

## ۲. اسکریپت شبیه‌سازی خرابی (Failure Injection)

برای بازتولید دقیق خطا روی کانتینر `sandbox-target-node` (مسیر پیشنهادی: `scenarios/s04_inject.sh`):

```bash
#!/usr/bin/env bash
set -euo pipefail
export MSYS_NO_PATHCONV=1

PROJECT_DIR="${1:-/mnt/i/probs/project/sib/unified-prod-sandbox}"
cd "$PROJECT_DIR" 2>/dev/null || true

CID=$(docker ps --filter "publish=22022" -q | head -n 1)
if [ -z "$CID" ]; then
  CID=$(docker ps --format '{{.ID}} {{.Names}}' | grep -iE 'target|ubuntu|linux|ansible' | awk '{print $1}' | head -n 1)
fi

if [ -z "$CID" ]; then
  echo "[!] کانتینر target-node پیدا نشد."
  exit 1
fi

GW_IP=$(docker exec "$CID" bash -c "ip route | awk '/default/ {print \$3}' | head -n 1" | tr -d '\r')
ORIG_BANTIME=$(docker exec "$CID" fail2ban-client get sshd bantime | tr -d '\r')

cat <<EOF > /tmp/.sandbox_s4_backup
GW_IP=${GW_IP}
ORIG_BANTIME=${ORIG_BANTIME}
EOF

docker exec "$CID" fail2ban-client set sshd bantime 3600 >/dev/null
docker exec "$CID" fail2ban-client set sshd banip "$GW_IP" >/dev/null

echo "[✓] سناریو ۴ تزریق شد. تیکت INC-2026-044 باز شد!"
```

---

## ۳. علائم بالینی و لاگ‌ها (Symptoms)

۱. خروجی تست اتصال از نود کنترل Ansible:

```text
target-node | UNREACHABLE! => {
    "changed": false,
    "msg": "Failed to connect to the host via ssh: kex_exchange_identification: read: Connection reset by peer\r\nConnection reset by 127.0.0.1 port 22022",
    "unreachable": true
}
```

۲. بررسی وضعیت Jail مربوط به SSH در Fail2ban (`fail2ban-client status sshd`):

```text
Status for the jail: sshd
`- Actions
   |- Currently banned: 1
   |- Total banned:     1
   `- Banned IP list:   172.20.0.1
```

۳. بررسی قوانین زنده کرنل با `iptables -L -n -v`:

```text
Chain INPUT (policy DROP 0 packets, 0 bytes)
 pkts bytes target     prot opt in     out     source               destination
    1    60 f2b-sshd   tcp  --  *      *       0.0.0.0/0            0.0.0.0/0            multiport dports 22

Chain f2b-sshd (1 references)
 pkts bytes target     prot opt in     out     source               destination
    1    60 REJECT     all  --  *      *       172.20.0.1           0.0.0.0/0            reject-with icmp-port-unreachable
```

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

ترافیک SSH ورودی از سیستم میزبان از طریق NAT شبکه داکر (`monitoring-net`) با آدرس مبدا گیت‌وی (`172.20.0.1`) به کانتینر `target-node` می‌رسید.
سرویس **Fail2ban** آدرس `172.20.0.1` را در Jail مربوط به `sshd` مسدود (Ban) کرده و یک قانون در زنجیره `f2b-sshd` ایجاد کرده بود. از آنجا که زنجیره `f2b-sshd` در جدول `INPUT` **بالاتر از زنجیره‌های UFW** قرار می‌گیرد، بسته‌های ورودی پیش از رسیدن به قانون `ACCEPT` پورت ۲۲ در UFW، با اکشن `REJECT` مسدود می‌شدند.

---

## ۵. مراحل اصلاح و رفع ایراد (Remediation & Fix)

```bash
# ۱. خارج کردن IP مسدودشده از لیست سیاه Fail2ban بدون استاپ کردن سرویس امنیتی
docker exec -it sandbox-target-node fail2ban-client set sshd unbanip 172.20.0.1

# ۲. تایید بازگشت ارتباط End-to-End با Ansible
cd ansible
export ANSIBLE_CONFIG="$PWD/ansible.cfg"
ansible all -m ping --private-key /tmp/sandbox_ed25519
# خروجی مورد انتظار:
# target-node | SUCCESS => { "changed": false, "ping": "pong" }
```

---

## ۶. درس‌آموخته مهندسی و اسکریپت بازگشت (Lesson Learned & Revert)

### درس‌آموخته‌ها (Lessons Learned)
* **تقدم قوانین در `iptables` نسبت به `ufw`:** خروجی `ufw status` همیشه تصویر کامل فیلترینگ شبکه نیست؛ سرویس‌هایی مثل Fail2ban و Docker زنجیره‌های خود را مستقیماً در `iptables` و بالاتر از UFW تزریق می‌کنند. بررسی `iptables -L -n -v` حقیقت نهایی کرنل را نشان می‌دهد.
* **پیشگیری از Lockout پشت NAT / Bastion:** در محیط‌های پروداکشن، آدرس IP نود کنترل Ansible و Bastion Host حتماً باید در پارامتر `ignoreip` سرویس Fail2ban قرار گیرد تا در اثر چند تلاش ناموفق، دسترسی کل تیم عملیات قطع نشود.
* **رعایت اصل IaC (ممنوعیت تغییر دستی روی سرور):** فایل `/etc/fail2ban/jail.local` توسط نقش `base_security` در Ansible مدیریت می‌شود؛ بنابراین افزودن `ignoreip` باید در قالب `templates/jail.local.j2` و متغیرهای نقش در گیت انجام شده و سپس با `ansible-playbook` اعمال شود تا دچار Config Drift نشود.

### اسکریپت بازگشت به حالت اولیه (`scenarios/s04_revert.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail
export MSYS_NO_PATHCONV=1

PROJECT_DIR="${1:-/mnt/i/probs/project/sib/unified-prod-sandbox}"
cd "$PROJECT_DIR" 2>/dev/null || true

CID=$(docker ps --filter "publish=22022" -q | head -n 1)
if [ -z "$CID" ]; then
  CID=$(docker ps --format '{{.ID}} {{.Names}}' | grep -iE 'target|ubuntu|linux|ansible' | awk '{print $1}' | head -n 1)
fi

GW_IP=""
ORIG_BANTIME="600"
if [ -f /tmp/.sandbox_s4_backup ]; then
  source /tmp/.sandbox_s4_backup
fi

if [ -z "$GW_IP" ]; then
  GW_IP=$(docker exec "$CID" bash -c "ip route | awk '/default/ {print \$3}' | head -n 1" | tr -d '\r')
fi

docker exec "$CID" fail2ban-client set sshd unbanip "$GW_IP" >/dev/null 2>&1 || true
docker exec "$CID" fail2ban-client set sshd bantime "$ORIG_BANTIME" >/dev/null 2>&1 || true
rm -f /tmp/.sandbox_s4_backup

echo "[✓] محیط سناریو ۴ به حالت اولیه برگشت."
```