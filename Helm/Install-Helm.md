
## Installing Helm in an air-gapped environment  

#### Install with binary file in Nexus (raw repo)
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
#### Install helm with Nexus with net on vm without net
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

2. What helm lint does

It checks your chart without installing it:

Chart structure: Chart.yaml exists, required fields (name, version, apiVersion), valid version format
YAML syntax: indentation and format errors in values.yaml and templates/
Template rendering: renders templates with your values and reports Go template errors
Output validity: the rendered manifests must be valid YAML
Best-practice hints: e.g. missing icon

Output levels:

[INFO]: suggestion only
[WARNING]: possible problem, lint still passes
[ERROR]: serious problem, non-zero exit code

Examples:

```bash
helm lint ./mychart
helm lint ./mychart -f my-values.yaml
helm lint ./mychart --set image.tag=1.2.3
helm lint ./mychart --strict   # warnings count as errors
```
Limitation: it never talks to the cluster, so it can't tell whether an apiVersion/kind is supported or whether a StorageClass exists. Use helm template to see the final manifests and helm install --dry-run to test against the cluster. CI/CD usually runs lint first, then template.  

3. Nexus: raw, helm proxy, and OCI

What is raw? A plain "folder of files" over HTTP. Nexus knows nothing about the format and just stores and serves files by path. Good for the Helm binary, not for charts.    

Helm proxy example:  

In Nexus: Repositories → Create → helm (proxy), with a remote URL such as:  
https://prometheus-community.github.io/helm-charts  

Name it helm-proxy.  

On the offline VM:
```bash
helm repo add nexus-helm http://NEXUS:8081/repository/helm-proxy/
helm repo update
helm search repo nexus-helm/
helm install rel-monitoring nexus-helm/kube-prometheus-stack -n monitoring --create-namespace
```
With authentication:  

```bash
helm repo add nexus-helm http://NEXUS:8081/repository/helm-proxy/ \
  --username USER --password PASS
```
Is that the old model or OCI? It's the old (classic HTTP repo) model, a repo with an index.yaml added via helm repo add. Nexus's helm repo type supports only this. 

OCI model is separate: charts are stored like container images in a registry. In Nexus you need a docker (hosted) repo with its own HTTP port (e.g. 5000):  

```bash
helm registry login NEXUS:5000 -u USER -p PASS --insecure
helm push mychart-0.1.0.tgz oci://NEXUS:5000/charts --plain-http
helm install myrel oci://NEXUS:5000/charts/mychart --version 0.1.0 --plain-http
```
OCI has no helm repo add or helm repo update.

Which to choose?

Public charts (prometheus, ingress-nginx, etc.): use helm proxy, it's simpler.
Your own internal charts: either works. OCI is cleaner but needs a docker repo.
