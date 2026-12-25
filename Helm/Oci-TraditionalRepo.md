  

#### Nexus: raw, helm proxy, and OCI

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
tting up an OCI repo on Nexus

**Important note:** in Nexus, OCI charts use the Docker (hosted) type, not the Helm (hosted) type, which is meant for the classic repo with index.yaml.

Enable the Realm: under Security > Realms, enable Docker Bearer Token Realm.
Create the repo: under Repositories > Create repository, choose docker (hosted):
Set an HTTP or HTTPS connector port for the repo (for example 8082)
If you want to pull without logging in, check Allow anonymous docker pull
Set the Deployment policy to Allow redeploy (if you want to push the same version again)
Create a user and permissions: create a role with the privileges nx-repository-view-docker-<repo>-* and assign it to the user.
Login and push:
```bash
helm registry login nexus.example.com:8082 -u myuser
helm package mychart/
helm push mychart-1.0.0.tgz oci://nexus.example.com:8082/charts
```
Install from it:
```bash
helm install myrel oci://nexus.example.com:8082/charts/mychart --version 1.0.0
```
If you don't have TLS: with Helm 3.13 or newer, use --plain-http in the push, pull, and install commands. If you use an internal certificate (your own CA), use --ca-file.

Setting up on Harbor  
Create a Project (for example charts).  
Create a Robot Account or a user with push and pull access for that project.  
Login and push:  
```bash
helm registry login harbor.example.com -u myuser
helm push mychart-1.0.0.tgz oci://harbor.example.com/charts
The chart appears in the Artifacts section of that project. In newer Harbor versions (2.8 and later), ChartMuseum has been removed and only OCI is supported.
```
**Common notes**  

Since helm search repo doesn't work, view the list of charts and tags from the registry's own UI.
In an air-gapped environment, you can helm pull the chart on a connected machine and then helm push it to the internal registry.
The images inside the chart must be available separately on the same registry, and their addresses changed in values.yaml.

If you'd like, I can walk you through the exact steps for your own Nexus (with port and TLS) step by step.
