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
## 2. Connect Helm to Cluster
```bash
# k3s
export KUBECONFIG=/etc/rancher/k3s/k3s.yaml
# RKE2
export KUBECONFIG=/etc/rancher/rke2/rke2.yaml
```
Add to ~/.bashrc to be permanent.

## 3. Installing an App
The easiest way to start is to scaffold a chart:
```bash
helm create myapp
helm lint myapp
helm template myrel ./myapp        # only shows the YAML, installs nothing
helm install myrel ./myapp -n demo --create-namespace
helm list -n demo
kubectl get all -n demo
```
By default this chart installs nginx.

To install from a ready-made repo:
```bash
helm repo add <name> <url>
helm repo update
helm search repo <name>
helm install myrel <name>/<chart> -n demo -f values.yaml
```
## 4. Making Changes

Put changes in values.yaml or a separate values file instead of editing the resources directly:
```bash
# quick change
helm upgrade myrel ./myapp -n demo --set replicaCount=3

# change with a file (better)
helm upgrade myrel ./myapp -n demo -f my-values.yaml

# safer: automatically roll back if the upgrade fails
helm upgrade myrel ./myapp -n demo -f my-values.yaml --atomic --timeout 5m
```
Example my-values.yaml:
```bash
replicaCount: 3
image:
  tag: "1.27"
service:
  type: NodePort
```
## 5. Checking and Rolling Back
```bash
helm history myrel -n demo        # list revisions
helm get values myrel -n demo     # current values
helm rollback myrel 1 -n demo     # go back to revision 1
helm uninstall myrel -n demo      # remove the release
```
**Tips**
- Before every upgrade, use --dry-run --debug or helm template to preview the result.
- Use helm upgrade --install, since it handles both the first install and later updates.
- In an offline environment, download charts with helm pull and set image.repository in your values to a registry your cluster can reach.
