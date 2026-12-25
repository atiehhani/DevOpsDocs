
## Installing Helm in an air-gapped environment  

#### **Install with binary file in Nexus (raw repo)**
Put the Helm binary on Nexus (raw hosted repo):  

1- On a machine with internet, download it (pick your version):  
```bash
curl -LO https://get.helm.sh/helm-v3.XX.X-linux-amd64.tar.gz
```
2- In Nexus, create a raw (hosted) repo, e.g. tools, 
3- Upload it on Nexus:
```bash
curl -u admin:PASS --upload-file helm-v3.XX.X-linux-amd64.tar.gz \
  http://NEXUS:8081/repository/tools/helm/helm-v3.XX.X-linux-amd64.tar.gz
```
#### On the offline VM install helm:
1- download it:  
```bash
curl -u admin:PASS -O http://NEXUS:8081/repository/tools/helm/helm-v3.XX.X-linux-amd64.tar.gz
```
2-Untar it:
```bash
tar -zxvf helm-v3.XX.X-linux-amd64.tar.gz
```
3- 
```bash
sudo mv linux-amd64/helm /usr/local/bin/helm
helm version
```
If you can't reach Nexus, copy the file with **scp** instead. The rest is the same.  
#### **Install helm with Nexus with net on vm without net**
1- Add a helm (raw proxy) repo in nexus  
2- In Remote Url https://get.helm.sh  
1- Add helm (proxy) repo in Nexus  
Example:
```bash
curl -O http://192.168.227.138:8081/repository/helm-raw/helm-v3.16.2-linux-amd64.tar.gz
tar -zxvf helm-v3.16.2-linux-amd64.tar.gz
install -m 755 linux-amd64/helm /usr/local/bin/helm
helm version
```
#### For Container images in charts 
Charts also need their container images, so provide those through a docker (proxy/hosted) repo in Nexus and change the registry in values.yaml.  

#### For charts (after install helm)
Add helm (hosted) repo for push charts  
