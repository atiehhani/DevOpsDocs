
# What Helm is
Helm is the package manager for Kubernetes, like dnf for Rocky or npm for Node. Instead of writing and applying many separate YAML files (Deployment, Service, Ingress, ConfigMap, PVC...), you bundle them into one chart and install it with one command.
**Core concepts**
 - Chart: a package, i.e. a folder of templates plus default values.
 - Release: one installed instance of a chart in a cluster. You can install the same chart several times under different release names.
 - Repository: a place where charts are stored and shared (an HTTP repo or an OCI registry).
 - Values: the settings you pass in to customize a chart (values.yaml, -f custom.yaml, --set key=val).
 - Revision: every install or upgrade creates a numbered revision, which is what makes rollback possible.
**Chart structure**

mychart/  
├── Chart.yaml        # name, version, appVersion, dependencies  
├── values.yaml       # default configuration  
├── templates/        # Kubernetes manifests with Go templating  
│   ├── deployment.yaml  
│   ├── service.yaml  
│   ├── _helpers.tpl  # reusable template snippets  
│   └── NOTES.txt     # message shown after install  
├── charts/           # dependency (sub)charts  
└── .helmignore  
**How templating works**  
Templates are normal YAML with placeholders. Helm fills them from the values at render time:  
```bash
replicas: {{ .Values.replicaCount }}
image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
{{- if .Values.persistence.enabled }}
# PVC block here
{{- end }}
```
Useful built-ins: .Release.Name, .Release.Namespace, .Chart.Name, and functions like default, quote, toYaml, include, required.

**Essential commands**  
```bash
helm create mychart                      # scaffold a new chart
helm lint mychart                        # check for errors
helm template myrel ./mychart            # render the YAML locally, nothing is installed
helm install myrel ./mychart -n app --create-namespace -f prod.yaml
helm upgrade --install myrel ./mychart -n app -f prod.yaml   # install or update, CI/CD favorite
helm list -A                             # list releases
helm status myrel -n app
helm history myrel -n app
helm rollback myrel 2 -n app             # back to revision 2
helm uninstall myrel -n app
helm get values myrel -n app             # which values were used
helm repo add / update / search repo
helm package mychart                     # build a .tgz
helm dependency update                   # pull subcharts
```
Use --dry-run --debug or helm template before real deployments, and --atomic --wait --timeout 5m so a failed upgrade rolls back automatically.
### What helm lint does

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

**Best practices**  
 - Put everything configurable in values.yaml (image, resources, replicas, storage size, ingress, env vars) and document it.  
 - Always set resource requests/limits, liveness/readiness probes, and labels.  
 - Use _helpers.tpl for consistent names and labels.  
 - Never keep secrets in plain values files. Use Sealed Secrets, External Secrets, SOPS, or Vault.  
 - Pin image tags and chart versions. Avoid latest.  
 - Keep one values file per environment (values-dev.yaml, values-prod.yaml).  
 - Version the chart (version) separately from the app (appVersion).  
 - For stateful apps like a Java app with a PVC, be careful with helm uninstall, because PVC behavior depends on the chart's retention settings.  
**Offline or restricted networks**  
 - Download charts with helm pull on a connected machine, then copy the .tgz files over.  
 - Make sure all container images are available from a registry the cluster can reach, and override image.repository in your values file.  

## OCI in Helm

OCI in Helm means storing and distributing Helm charts in an OCI registry, the same kind of registry that holds container images (Harbor, Docker Hub, GHCR, ECR, Nexus). Instead of a classic repo with an index.yaml, a chart is pushed and pulled just like a container image.

Main difference from a traditional repo

**Traditional repo:** a web server with an index.yaml file plus .tgz files, used with helm repo add
**OCI:** no index.yaml and no helm repo add; you reference the chart directly with the oci:// prefix

Internal structure (artifact)

Each chart is stored as an OCI artifact with three parts:

Manifest: a JSON file that describes the layers
Config: the contents of Chart.yaml, with the custom mediaType application/vnd.cncf.helm.config.v1+json
Layer: the chart's .tgz file itself, with the mediaType application/vnd.cncf.helm.chart.content.v1.tar+gzip

The chart version becomes the tag in the registry.

Common commands
```bash
bash
helm registry login registry.example.com
helm package mychart/
helm push mychart-1.0.0.tgz oci://registry.example.com/charts
helm pull oci://registry.example.com/charts/mychart --version 1.0.0
helm install myrel oci://registry.example.com/charts/mychart --version 1.0.0
```
**Note:** with helm push, you only give the path up to the project or repo; the chart name is taken from the file itself.

**Advantages and limitations**

You can use the same registry you already use for images (such as your own Nexus or Harbor) for charts too, which is very convenient for air-gapped environments.
Signing, provenance, and access control are supported and integrated with the registry.
helm search repo doesn't work with OCI; you need to know the address and version yourself.
If a semver version contains +, it is converted to _ in the tag.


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
helm create myapp   # scaffold a new chart
helm lint myapp      # check for errors
helm template myrel ./myapp        # only shows the YAML, installs nothing   # render the YAML locally, nothing is installed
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
