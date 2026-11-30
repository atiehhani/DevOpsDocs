## Install Helm in Air-gapped enviroment by Nexus artifactory

**1- nexus setting:**

add repo in Nexus = raw (proxy)
**2- in local server**
```bash
NEXUS=http://<nexus2-host>:8081/repository/<repo-name>
VER=v3.x.y        # set the Helm version you want

curl -fLO $NEXUS/helm-$VER-linux-amd64.tar.gz
curl -fLO $NEXUS/helm-$VER-linux-amd64.tar.gz.sha256sum
sha256sum -c helm-$VER-linux-amd64.tar.gz.sha256sum

tar -zxvf helm-$VER-linux-amd64.tar.gz
sudo install -m 755 linux-amd64/helm /usr/local/bin/helm
helm version
```
```bash
VER=v3.17.3
NEXUS=http://192.168.227.138:8081/repository/tools-31.171
echo $VER $NEXUS
```
```bash
NEXUS=http://192.168.227.138:8081/repository/tools-31.171
curl -fLO $NEXUS/helm-$VER-linux-amd64.tar.gz
curl -fLO $NEXUS/helm-$VER-linux-amd64.tar.gz.sha256sum
sha256sum -c helm-$VER-linux-amd64.tar.gz.sha256sum
tar -zxvf helm-$VER-linux-amd64.tar.gz
sudo install -m 755 linux-amd64/helm /usr/local/bin/helm
helm version
```
