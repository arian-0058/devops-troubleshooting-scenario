

# خطای 502 Bad Gateway در Nginx پس از دیپلوی مجدد کانتینر (Stale DNS Cache)

## ۱. صورت مسئله و تیکت پروداکشن
* **شناسه تیکت:** `INC-2026-8412`
* **اولویت:** `P1 - Critical`
* **سرویس:** درگاه اصلی اپلیکیشن (`edge-gateway` روی پورت `18080`)

**شرح وضعیت:**  
پس از دیپلوی بدون خطای نسخه جدید سرویس `app-service` و افزوده شدن هم‌زمان سرویس پس‌زمینه `worker-node` به شبکه، تمام درخواست‌های کاربران به درگاه `http://localhost:18080` با خطای **502 Bad Gateway** مواجه می‌شوند. کانتینرهای `app-service` و `edge-gateway` هر دو در وضعیت `Up` قرار دارند و تغییری در کانفیگ درگاه داده نشده است. هدف، حل ریشه‌ای مشکل به‌گونه‌ای است که در دیپلوی‌های بعدی دوباره رخ ندهد.

---

## ۲. اسکریپت شبیه‌سازی خرابی (Failure Injection)

```bash
#!/usr/bin/env bash
set -euo pipefail

LAB_DIR="/tmp/prod-lab-07"
NET_NAME="lab_mesh_net"

echo "[*] Initializing environment..."
rm -rf "$LAB_DIR"
mkdir -p "$LAB_DIR"

cat << 'EOF' > "$LAB_DIR/app.conf"
server {
    listen 5000;
    location / {
        default_type text/plain;
        return 200 "App Service v2.4 - Status: OK\n";
    }
}
EOF

cat << 'EOF' > "$LAB_DIR/gateway.conf"
server {
    listen 80;
    location / {
        proxy_pass http://app-service:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_connect_timeout 5s;
    }
}
EOF

docker network create "$NET_NAME" >/dev/null 2>&1 || true

echo "[*] Starting initial services..."
docker run -d --name app-service \
  --network "$NET_NAME" \
  -v "$LAB_DIR/app.conf:/etc/nginx/conf.d/default.conf:ro" \
  nginx:alpine >/dev/null

docker run -d --name edge-gateway \
  --network "$NET_NAME" \
  -p 18080:80 \
  -v "$LAB_DIR/gateway.conf:/etc/nginx/conf.d/default.conf:ro" \
  nginx:alpine >/dev/null

sleep 2

echo "[*] Applying rolling deployment and scaling background worker..."
docker rm -f app-service >/dev/null

docker run -d --name worker-node \
  --network "$NET_NAME" \
  nginx:alpine sh -c "sleep infinity" >/dev/null

docker run -d --name app-service \
  --network "$NET_NAME" \
  -v "$LAB_DIR/app.conf:/etc/nginx/conf.d/default.conf:ro" \
  nginx:alpine >/dev/null

sleep 1
echo "[+] Environment is ready. Test endpoint: http://localhost:18080"

```

---

## ۳. علائم بالینی و لاگ‌ها (Symptoms)

1. **پاسخ HTTP:** ارسال درخواست به درگاه اصلی (`curl -i http://localhost:18080`) کد وضعیت `502 Bad Gateway` برمی‌گرداند.
2. **لاگ‌های درگاه (`docker logs edge-gateway`):**
```text
[error] 21#21: *1 connect() failed (111: Connection refused) while connecting to upstream, client: 172.18.0.1, server: , request: "GET / HTTP/1.1", upstream: "[http://172.18.0.2:5000/](http://172.18.0.2:5000/)", host: "localhost:18080"

```


3. **بررسی وضعیت شبکه (`docker inspect`):**
* هر سه کانتینر در شبکه `lab_mesh_net` حضور دارند.
* آی‌پی فعلی `app-service` برابر با `172.18.0.4` است.
* آی‌پی `172.18.0.2` (که Nginx در لاگ به آن متصل شده) متعلق به کانتینر `worker-node` است که سرویسی روی پورت `5000` ندارد.



---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis)

* **کش شدن دائمی IP توسط Nginx:** زمانی که در دستور `proxy_pass` نام دامنه یا نام سرویس مستقیماً نوشته می‌شود (`http://app-service:5000`)، Nginx فقط یک‌بار در زمان استارت یا ریلود، نام `app-service` را از طریق DNS داخلی داکر (`127.0.0.11`) Resolve کرده و آدرس IP به‌دست‌آمده (`172.18.0.2`) را به‌صورت دائمی در حافظه خود کش می‌کند.
* **جابه‌جایی IP در شبکه Bridge داکر:** در فرآیند دیپلوی مجدد، ابتدا کانتینر قدیمی `app-service` حذف و IP آن (`172.18.0.2`) آزاد شد. سپس کانتینر `worker-node` بالا آمد و همان IP آزادشده (`172.18.0.2`) را تصاحب کرد؛ در نتیجه کانتینر جدید `app-service` آدرس بعدی (`172.18.0.4`) را گرفت.
* از آنجا که `edge-gateway` ری‌استارت نشد، همچنان ترافیک را به IP کش‌شده قبلی (`172.18.0.2:5000`) ارسال می‌کرد و با خطای `Connection refused` از سمت `worker-node` مواجه می‌شد.

---

## ۵. مراحل اصلاح و رفع ایراد (Remediation & Fix)

برای مجبور کردن Nginx به بروزرسانی پویا و دوره‌ای آدرس‌های DNS، باید **DNS Resolver داخلی داکر (`127.0.0.11`)** را در بلوک سرور تعریف کرده و آدرس مقصد در `proxy_pass` را از طریق یک **متغیر** فراخوانی کنیم:

1. **بروزرسانی فایل پیکربندی گیت‌وی (`/tmp/prod-lab-07/gateway.conf`):**
```bash
cat << 'EOF' > /tmp/prod-lab-07/gateway.conf
server {
    listen 80;
    resolver 127.0.0.11 valid=5s ipv6=off;

    location / {
        set $backend "http://app-service:5000";
        proxy_pass $backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_connect_timeout 5s;
    }
}
EOF

```


2. **اعتبارسنجی کانفیگ و اعمال بدون قطعی (Zero-Downtime Reload):**
```bash
docker exec edge-gateway nginx -t && docker exec edge-gateway nginx -s reload

```


3. **تایید سلامت سرویس:**
```bash
curl -i http://localhost:18080
# خروجی مورد انتظار: HTTP/1.1 200 OK -> App Service v2.4 - Status: OK

```



---

## ۶. درس‌آموخته مهندسی و اسکریپت بازگشت (Lesson Learned & Revert)

### درس‌آموخته (Lesson Learned)

* **عدم اتکا به IPهای کانتینری:** در محیط‌های پویای کانتینری (Docker و Kubernetes)، آدرس‌های IP موقتی (Ephemeral) هستند و با هر بار بازسازی کانتینر تغییر می‌کنند.
* **استفاده اجباری از متغیر در `proxy_pass`:** در نسخه متن‌باز Nginx، صرفاً اضافه کردن دستور `resolver` کافی نیست؛ Nginx تنها زمانی به TTL تعیین‌شده (`valid=5s`) احترام می‌گذارد و DNS را مجدداً استعلام می‌گیرد که آدرس مقصد داخل یک متغیر (`set $backend ...`) قرار گرفته باشد.
* **حل ریشه‌ای به جای ری‌استارت موقت:** ری‌استارت کردن `edge-gateway` مشکل را به‌صورت موقت حل می‌کرد، اما با اولین Rolling Update بعدی مجدداً باعث قطعی سرویس می‌شد.

### اسکریپت پاک‌سازی محیط (Revert Script)

```bash
#!/usr/bin/env bash
set -euo pipefail

LAB_DIR="/tmp/prod-lab-07"
NET_NAME="lab_mesh_net"

echo "[*] Cleaning up lab resources..."
docker rm -f edge-gateway app-service worker-node >/dev/null 2>&1 || true
docker network rm "$NET_NAME" >/dev/null 2>&1 || true
rm -rf "$LAB_DIR"

echo "[+] Cleanup complete."

```
