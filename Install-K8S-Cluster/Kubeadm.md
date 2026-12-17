sni proxy  
https://github.com/myxuchangbin/dnsmasq_sniproxy_install  
================================================  

https://gist.github.com/ishad0w/788555191c7037e249a439542c53e170#file-sources-list  

=============   
https://github.com/containernetworking/plugins/  
=================  
## نصب containerd
```bash
wget https://github.com/containerd/containerd/releases/download/v1.6.31/containerd-1.6.31-linux-amd64.tar.gz  

tar Cxzvf /usr/local/ containerd-1.6.31-linux-amd64.tar.gz 
```
## containerd سرویش
```bash
wget https://raw.githubusercontent.com/containerd/containerd/main/containerd.service

mv containerd.service /usr/lib/systemd/system/
```

## دانلود runc
```bash
https://github.com/opencontainers/runc/releases/download/v1.1.12/runc.amd64

wget (amd64)
install -m 755 runc.amd64 /usr/local/sbin/runc
```
+  
## باعث میشه تنظیمات containerd  ساخته بشه
```bash
containerd config default | tee /etc/containerd/config.toml
```


## از طریق درایو با دنیای بیرون ارتباط میگیره
```bash
https://github.com/containernetworking/plugins/releases/download/v1.4.1/cni-plugins-linux-amd64-v1.4.1.tgz
curl -LO https://github.com/containernetworking/plugins/releases/download/v1.8.0/cni-plugins-linux-amd64-v1.8.0.tgz
```

## بعد در مسیر زیر extract میکنیم
```bash
/opt/cni/bin

tar Cxzvf /usr/cni/bin/  cni-plugins-linux-amd64-v1.4.1.tgz
```
## اینجا cgroup به عنوان سرورس به containerd میفهمونیم
 ```bash
vim /etc/containerd/config.toml
```
plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc
اینو که پیدا کردیم خط پایین رو اضافه میکنیم
SystemdCgroup = true

این قسمت توی سایت کوبر حذف شده
پایینی رو میزنیم
```bash
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# sysctl params required by setup, params persist across reboots
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
```
## Apply sysctl params without reboot
```bash
sudo sysctl --system
```
## برای فوروارد کردن نتورک بریجتون اجازه شو میده
```bash
# sysctl params required by setup, params persist across rebootscat <<EOF | sudo tee /etc/sysctl.d/k8s.conf net.ipv4.ip_forward = 1 EOF
# Apply sysctl params without reboot
sudo sysctl --system
```
## اضافه کردن repoکوبر به سرور
```bash
https://kubernetes.io/releases/
```
## برای نصب kubeadm-kubelet-kubectl 

```bash
https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
```
@ برای اینکه با ورژن خاصی install کنی
```bash
apt install kubelet=1.27.12-1.1 kubeadm=1.27.12-1.1 kubectl=1.27.12-1.1 -y
```
## بعدش باید کلاسترمو نصب کنم  
 از اینجا به بعد را مستر و ورکر جدا میشود
## برای دسترسی شما به کلاستر

اینو بزنی نود مسترتو نشون میده
```bash
kubectl get node --kubeconfig /etc/kubernetes/admin.conf
```
 
ولی هر بار نمیتونی اینو بزنی باید فایل.conf رو توی مسیر زیر ببری ه هر کوبراونو بخونه

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```


## نصب calico:

```bash
https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart
```
## دستور دوباره ساختن توکن برای جوین کردن به کلاستر

```bash
kubeadm token list
kubeadm tocken create --print-join-command --ttl 1h
```
اگه ttl نزاریم مادام العمر میمونه که خطرناکه
```bash
kubectl label node worker2 k8s.
```
## میتوینم توی کوبر به سرویس هامون label اساین کنیم
وقتی kubectl get node می زنیم roles ورکرهامون رو none نشون میده که مهمم نیس ولی میتونیم  label بزنیم
```bash
kubectl label node worker1 Kubernetes.io/role=worker-1-A
```
برای اینکه auto -complete kubectl رو فعال کنید توی بشش

```bash
source <(kubectl completion bash) --> kubectl auto complete
echo 'source <(kubectl completion bash)' >> ~/.bashrc
```
## کار کردن با containerd با ctr میشه  , با nrdctl هم میشه که عین داکر تقریبا

```bash
https://github.com/containerd/nerdctl   گیت هاب

https://github.com/containerd/nerdctl/blob/main/docs/command-reference.md  کامندهاشو نشون میده

https://github.com/containerd/nerdctl/releases/download/v1.7.6/nerdctl-full-1.7.6-linux-amd64.tar.gz
https://github.com/containerd/nerdctl/releases/download/v2.3.4/nerdctl-full-2.3.4-linux-amd64.tar.g

nerdctl -n k8s.io ps
```
namespace  کوبر مخصوص containerd
```bash
https://v1-27.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
```



..................



Pause

Mute
Remaining Time -1:59
1.75x
Playback Rate

https://gist.github.com/ishad0w/788555191c7037e249a439542c53e170#file-sources-list
=====
containerd config default | tee /etc/containerd/config.toml
=============
https://github.com/containernetworking/plugins/
=================
https://github.com/containernetworking/plugins/releases/download/v1.4.1/cni-plugins-linux-amd64-v1.4.1.tgz
=========
plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc
============
SystemdCgroup = true
================
# sysctl params required by setup, params persist across rebootscat <<EOF | sudo tee /etc/sysctl.d/k8s.confnet.ipv4.ip_forward = 1EOF# Apply sysctl params without rebootsudo sysctl --system
=============
https://kubernetes.io/releases/
===========
https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
==================
apt install kubelet=1.27.12-1.1 kubeadm=1.27.12-1.1 kubectl=1.27.12-1.1 -y
==================
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# sysctl params required by setup, params persist across reboots
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Apply sysctl params without reboot
sudo sysctl --system
=====
https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart
=======
kubectl label node worker2 kubernetes.io/role=worker-2-B
=========
kubectl get node 
kubectl get ns
kubectl get pod
kubectl get pod -o wide
kubectl get pod -n kube-system
===========
kubeadm token list
kubeadm token create --print-join-command --ttl 2h
==============
source <(kubectl completion bash) --> kubectl auto complete
echo 'source <(kubectl completion bash)' >> ~/.bashrc
===========
kubectl version
kubeadm version
kubectl cluster-info
/opt/cni/bin => network driver
=================
https://github.com/containerd/nerdctl
===========
https://github.com/containerd/nerdctl/blob/main/docs/command-reference.md
==========
https://github.com/containerd/nerdctl/releases/download/v1.7.6/nerdctl-full-1.7.6-linux-amd64.tar.gz
===========
server = "https://registry-1.docker.io"
host."https://registry.dokcer.ir".capabilities = ["pull", "resolve"]
========
plugins."io.containerd.grpc.v1.cri".registry
==================================================================================================================================================================  

## روی مستر میزنیم:

```bash
kubeadm init --pod-network-cidr=10.10.0.0/16 --apiserver-advertise-address=192.168.1.5 --kubernetes-version 1.27.12
```

اگر init  خالی بزنیم با یک سری پامترهای دیفالت جلو میره:

=================================
بعد از نصب کلاستر بزنیم kubectl get node ارور می دهد چون اصلا نمیدونه api-server  کیه و دسترسی هم نداره به کلاستر.
باید دسترسی رو بهش بدیم:
ی فایل هنگام initialize   کردن میسازه که اطلاعات دسترسی به کلاستر هستش
```bash
kubectl get node --kubeconfig /etc/Kubernetes/admin.conf
```
اینطوری بهش بدیم کار میکنه
ولی هر بار که نمیشه اینو پاس داد پس فایل رو در مسیر زیر با نام config  میزاریم
$HOME/.kube/config
===========================
kubectl get namespace 
kubectl get ns
namespas پیش فرض  default  است
========================================
kubeadm reset  ریست میکنیم و دوباره init  میکنیم
====================================
kubectl get pod -n kube-system -o wide
=============================================
kubectl version 
ورژن کوبرنتیز
======================
ls /opt/cni/bin 
باینری فایل ها 
اینجا calico  را میاره
==================
kubectl -n kube-system exec -it etcd-master1 -- etcdctl get / --cert="/etc/kubernetes/pki/etcd/server.crt" --cacert="/etc/kubernetes/pki/etcd/ca.crt" --key="/etc/kubernetes/pki/etcd/server.key" --prefix --keys-only
======

https://kubernetes.io/docs/reference/
===========
https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.27/
=====================

https://gist.github.com/ishad0w/788555191c7037e249a439542c53e170#file-sources-list
=====
containerd config default | tee /etc/containerd/config.toml
=============
https://github.com/containernetworking/plugins/
=================
https://github.com/containernetworking/plugins/releases/download/v1.4.1/cni-plugins-linux-amd64-v1.4.1.tgz
=========
plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc
============
SystemdCgroup = true
================
# sysctl params required by setup, params persist across rebootscat <<EOF | sudo tee /etc/sysctl.d/k8s.confnet.ipv4.ip_forward = 1EOF# Apply sysctl params without rebootsudo sysctl --system
=============
https://kubernetes.io/releases/
===========
https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
==================
apt install kubelet=1.27.12-1.1 kubeadm=1.27.12-1.1 kubectl=1.27.12-1.1 -y
==================
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# sysctl params required by setup, params persist across reboots
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Apply sysctl params without reboot
sudo sysctl --system
=====
https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart
=======
kubectl label node worker2 kubernetes.io/role=worker-2-B
=========
kubectl get node 
kubectl get ns
kubectl get pod
kubectl get pod -o wide
kubectl get pod -n kube-system
===========
kubeadm token list
kubeadm token create --print-join-command --ttl 2h
==============
source <(kubectl completion bash) --> kubectl auto complete
echo 'source <(kubectl completion bash)' >> ~/.bashrc
===========
kubectl version
kubeadm version
kubectl cluster-info
/opt/cni/bin => network driver
=================
https://github.com/containerd/nerdctl
===========
https://github.com/containerd/nerdctl/blob/main/docs/command-reference.md
==========
https://github.com/containerd/nerdctl/releases/download/v1.7.6/nerdctl-full-1.7.6-linux-amd64.tar.gz
===========
server = "https://registry-1.docker.io"
host."https://registry.dokcer.ir".capabilities = ["pull", "resolve"]
========
plugins."io.containerd.grpc.v1.cri".registry
========
https://v1-27.docs.kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
================



https://gist.github.com/ishad0w/788555191c7037e249a439542c53e170#file-sources-list
=====
containerd config default | tee /etc/containerd/config.toml
=============
https://github.com/containernetworking/plugins/
=================
https://github.com/containernetworking/plugins/releases/download/v1.4.1/cni-plugins-linux-amd64-v1.4.1.tgz
=========
plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc
============
SystemdCgroup = true
================
# sysctl params required by setup, params persist across rebootscat <<EOF | sudo tee /etc/sysctl.d/k8s.confnet.ipv4.ip_forward = 1EOF# Apply sysctl params without rebootsudo sysctl --system
=============
https://kubernetes.io/releases/
===========
https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
==================
apt install kubelet=1.27.12-1.1 kubeadm=1.27.12-1.1 kubectl=1.27.12-1.1 -y
==================
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# sysctl params required by setup, params persist across reboots
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# Apply sysctl params without reboot
sudo sysctl --system
=====
https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart
=======
kubectl label node worker2 kubernetes.io/role=worker-2-B
=========
kubectl get node 
kubectl get ns
kubectl get pod
kubectl get pod -o wide
kubectl get pod -n kube-system
===========
kubeadm token list
kubeadm token create --print-join-command --ttl 2h
==============
source <(kubectl completion bash) --> kubectl auto complete
echo 'source <(kubectl completion bash)' >> ~/.bashrc
===========
kubectl version
kubeadm version
kubectl cluster-info
/opt/cni/bin => network driver
=================
https://github.com/containerd/nerdctl
===========
https://github.com/containerd/nerdctl/blob/main/docs/command-reference.md
==========
https://github.com/containerd/nerdctl/releases/download/v1.7.6/nerdctl-full-1.7.6-linux-amd64.tar.gz
===========
server = "https://registry-1.docker.io"
host."https://registry.dokcer.ir".capabilities = ["pull", "resolve"]
========
توی config.toml در مسیر /etc/containerd/ دنبال این عبارت بگردیم
و فایل cert.d  رو بهش معرفی کنیم
plugins."io.containerd.grpc.v1.cri".registry
========







