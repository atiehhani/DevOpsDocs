در لاگ دیدیم 
containerd
با 
https://
درخواست می‌زند، احتمالاً بعد از اصلاح نام، همان خطای
connection refused 
یا خطای 
HTTPS 
می‌گیرید. برای اینکه
containerd
از 
HTTP 
استفاده کند، روی همان
VM (ms1-lotus-s2) 
این تنظیم را انجام دهید:

```bash
mkdir -p /etc/containerd/certs.d/192.168.227.138:8089
cat > /etc/containerd/certs.d/192.168.227.138:8089/hosts.toml <<'EOF'
server = "http://192.168.227.138:8089"

[host."http://192.168.227.138:8089"]
  capabilities = ["pull", "resolve"]
  skip_verify = true
EOF
```
مطمئن شوید در 
/etc/containerd/config.toml 
مقدار
config_path = "/etc/containerd/certs.d"
در بخش
registry 
تنظیم شده باشد، سپس:

```bash
systemctl restart containerd
crictl pull 192.168.227.138:8089/eclipse-temurin:11.0.13_8-jdk-alpine
```
اگر ریپوی 
Nexus 
شما احراز هویت می‌خواهد 
(anonymous غیرفعال است)،
می‌توانید با کردنشنال 
pull
کنید:

```bash
crictl pull --creds admin:PASSWORD 192.168.227.138:8089/eclipse-temurin:11.0.13_8-jdk-alpine
```
اگر کلاستر شما
RKE2 
است، به‌جای
hosts.toml 
باید از 
/etc/rancher/rke2/registries.yaml
استفاده کنید. اگر باز خطا گرفتید، متن خطا را بفرستید.

خوب است که 
pull 
کار کرد. برای 
RKE2 
تنظیم رجیستری در فایل
/etc/rancher/rke2/registries.yaml
انجام می‌شود و 
RKE2 
خودش از روی آن فایل، تنظیمات 
containerd 
را می‌سازد. لازم نیست
hosts.toml
یا 
config.toml
را دستی ویرایش کنید.

فایل
/etc/rancher/rke2/registries.yaml:

```bash
mirrors:
  "192.168.227.138:8089":
    endpoint:
      - "http://192.168.227.138:8089"

configs:
  "192.168.227.138:8089":
    auth:
      username: admin
      password: YOUR_PASSWORD
    tls:
      insecure_skip_verify: true
```
بخش mirrors می‌گوید برای این رجیستری از آدرس HTTP استفاده شود.
بخش configs کردنشنال و تنظیم TLS را مشخص می‌کند. اگر Nexus شما HTTP ساده است، tls اهمیتی ندارد. اگر HTTPS با گواهی self-signed است، به‌جای skip می‌توانید ca_file بدهید.
اگر anonymous pull در Nexus فعال است، بخش auth لازم نیست.

اعمال تنظیمات: فایل را روی همه نودها بگذارید (هم server و هم agent)، سپس سرویس را ری‌استارت کنید:

```bash
# روی نودهای master (server)
systemctl restart rke2-server

# روی نودهای worker (agent)
systemctl restart rke2-agent
```
ری‌استارت را نود به نود انجام دهید، مخصوصاً روی
master
ها، تا کلاستر قطع نشود.

بررسی: 
RKE2
فایل تولیدشده را اینجا می‌نویسد:

```bash
cat /var/lib/rancher/rke2/agent/etc/containerd/config.toml
```
باید بخش 
registry 
شما در آن دیده شود. سپس تست:

```bash
/var/lib/rancher/rke2/bin/crictl --config /var/lib/rancher/rke2/agent/etc/crictl.yaml pull 192.168.227.138:8089/eclipse-temurin:11.0.13_8-jdk-alpine
```
(در 
RKE2،
crictl
به‌صورت پیش‌فرض در
PATH
نیست و باید با این مسیر و فایل 
config
اجرا شود.)

