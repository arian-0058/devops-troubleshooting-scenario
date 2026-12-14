# سناریو ۰۶: قفل شدن سرویس پردازشی و خطای docker exec به دلیل سقف پروسه‌های کنترل‌گروپ (Cgroup PIDs Limit Exhaustion)

---

## ۱. صورت مسئله و تیکت پروداکشن (Problem Statement & Production Ticket)

- **شناسه رخداد (Incident ID):** INC-DCK-006  
- **سطح اولویت (Incident Severity):** High (P2)  
- **محیط عملیاتی:** Ubuntu 22.04 LTS (WSL2 / Docker Engine \+ Linux Cgroups v2)  
- **شرح تیکت:** سرویس پردازش درخواست‌ها روی پورت `8082` (کانتینر `worker-node-02`) تحت ترافیک هم‌زمان دچار خطاهای سمت سرور و قطع ناگهانی ارتباط (Connection Reset) می‌شود. داشبوردهای مانیتورینگ نشان می‌دهند مصرف CPU نزدیک به صفر درصد است، حافظه RAM کاملاً آزاد است و فضای دیسک هم مشکلی ندارد؛ اما حتی تلاش مهندسان آنکال برای ورود به کانتینر با دستور `docker exec` جهت بررسی وضعیت داخلی با شکست مواجه می‌شود.

---

## ۲. اسکریپت شبیه‌سازی خرابی (Failure Injection)

برای بازتولید این اختلال در محیط آزمایشگاهی ایزوله، اسکریپت زیر را اجرا کنید:

```sh
#!/bin/bash
# failure_inject_06.sh
set -e

docker rm -f worker-node-02 >/dev/null 2>&1 || true

docker run -d \
  --name worker-node-02 \
  -p 8082:8080 \
  --pids-limit 18 \
  python:3.11-alpine \
  python3 -c "
import time, threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

def bg_task():
    while True:
        time.sleep(60)

for _ in range(12):
    threading.Thread(target=bg_task, daemon=True).start()

class H(BaseHTTPRequestHandler):
    def do_GET(self):
        time.sleep(0.5)
        self.send_response(200)
        self.end_headers()
        self.wfile.write(b'processed\n')
    def log_message(self, *args): pass

ThreadingHTTPServer(('0.0.0.0', 8080), H).serve_forever()
" >/dev/null

echo "[INFO] Service worker-node-02 injected on http://localhost:8082. Send concurrent requests to reproduce."
```

---

## ۳. علائم بالینی و لاگ‌ها (Symptoms & Logs)

هنگام ارسال چند درخواست هم‌زمان به سرویس و تلاش برای ورود به کانتینر با `docker exec`، خطاهای زیر مشاهده می‌شوند:

```sh
$ seq 1 10 | xargs -n1 -P8 -I{} curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8082
200
200
200
000
000
000

$ docker exec -it worker-node-02 sh
OCI runtime exec failed: exec failed: unable to start container process: resource temporarily unavailable: unknown
```

با بررسی `docker stats` و لاگ‌های استاندارد کانتینر، مصرف ناچیز CPU/RAM در کنار پر شدن کامل سهمیه `PIDS` و خطای کرنل در ایجاد ترد جدید قابل مشاهده است:

```sh
$ docker stats --no-stream worker-node-02
CONTAINER ID   NAME             CPU %     MEM USAGE / LIMIT    MEM %     NET I/O       PIDS
a1b2c3d4e5f6   worker-node-02   0.05%     14.2MiB / 7.77GiB    0.18%     1.2kB / 850B  18

$ docker logs --tail 15 worker-node-02
Exception occurred during processing of request from ('172.17.0.1', 51422)
Traceback (most recent call last):
  File "/usr/local/lib/python3.11/socketserver.py", line 691, in process_request
    t.start()
  File "/usr/local/lib/python3.11/threading.py", line 964, in start
    _start_new_thread(self._bootstrap, ())
RuntimeError: can't start new thread
```

---

## ۴. تحلیل علت ریشه‌ای (Root Cause Analysis \- RCA)

1. **محاسبه تردها به عنوان PID در زیرسیستم Cgroup:** در کرنل لینوکس، هر Thread در فضای کاربر به عنوان یک وظیفه سبک‌وزن (Lightweight Process \- LWP) با یک شناسه مجزا در کنترل‌گروپ `pids` محاسبه می‌شود. کانتینر با محدودیت `--pids-limit 18` اجرا شده و اپلیکیشن پایتونی در زمان شروع ۱۲ ترد پس‌زمینه (`bg_task`) ایجاد کرده که همراه با پروسه اصلی حدود ۱۳ اسلات را اشغال می‌کنند.  
2. **شکست فراخوانی سیستمی `clone()` تحت هم‌زمانی:** با ورود چند درخواست هم‌زمان، سرور چندتردی برای هر درخواست یک ترد جدید می‌سازد و مجموع وظایف فعال به سقف `18` می‌رسد. در این لحظه کرنل لینوکس فراخوانی سیستمی `clone()` را با خطای **`EAGAIN (Resource temporarily unavailable)`** مسدود می‌کند. از آنجا که اجرای `docker exec` نیز نیازمند ایجاد یک پروسه جدید درون همان Cgroup کانتینر است، ورود به کانتینر نیز تا زمان آزاد شدن تردها غیرممکن می‌شود.

---

## ۵. مراحل اصلاح و رفع ایراد (Remediation & Fix)

### گام ۱: بررسی تنظیمات Cgroup کانتینر در HostConfig

```sh
docker inspect worker-node-02 --format '{{json .HostConfig.PidsLimit}}'
```

### گام ۲: اصلاح محدودیت `pids-limit` متناسب با الگوی هم‌زمانی سرویس

برای سرویس‌های چندتردی یا وب‌سرورهایی که به ازای هر درخواست ترد یا ورکر ایجاد می‌کنند، باید سقف `pids-limit` با حاشیه امن (مثلاً `256` یا `512`) تنظیم شود تا از Fork Bomb جلوگیری کرده و هم‌زمان مانع از اختلال در ترافیک عادی نشود:

```sh
docker update --pids-limit 256 worker-node-02
```

### گام ۳: اعتبارسنجی دسترسی `docker exec` و پایداری تحت بار هم‌زمان

```sh
# ۱. تست ورود به کانتینر پس از افزایش سهمیه PID
docker exec worker-node-02 sh -c "echo 'Exec access restored'"

# ۲. ارسال ۲۰ درخواست هم‌زمان و بررسی کد وضعیت HTTP
seq 1 20 | xargs -n1 -P15 -I{} curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8082 | sort | uniq -c
```

خروجی مورد انتظار (Verification):

```
Exec access restored
     20 200
```

---

## ۶. درس‌آموخته مهندسی و اسکریپت بازگشت (Lesson Learned & Revert Script)

### درس‌آموخته مهندسی

- **تنظیم هوشمندانه `pids-limit` به عنوان محافظ در برابر Fork Bomb:** محدود نکردن `pids-limit` کانتینر را در برابر حملات یا باگ‌های تولید بی‌نهایت پروسه (Fork Bomb) آسیب‌پذیر می‌کند؛ اما تعیین مقدار بیش از حد پایین بدون در نظر گرفتن تردهای پس‌زمینه و Thread Pool اپلیکیشن، منجر به خطای `EAGAIN` و قفل شدن کامل مدیریت کانتینر (`docker exec`) می‌شود.  
- **ملاک قرار دادن ستون `PIDS` در `docker stats`:** هنگامی که یک کانتینر بدون مصرف CPU و RAM دچار خطای `Resource temporarily unavailable` می‌شود، بررسی ستون `PIDS` در `docker stats` سریع‌ترین راه برای تشخیص گلوگاه Cgroups است.

### اسکریپت بازگشت (Revert Script)

```sh
#!/bin/bash
# revert_06.sh
docker rm -f worker-node-02 >/dev/null 2>&1 || true
echo "[OK] Scenario 06 container cleaned up."
```

