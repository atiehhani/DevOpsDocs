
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
 - Make sure all container images are available from a registry the cluster can reach, and override image.repository in your values file.**OCI** in Helm means storing and distributing Helm charts in an OCI registry, the same kind of registry that holds container images (Harbor, Docker Hub, GHCR, ECR, Nexus). Instead of a classic repo with an index.yaml, a chart is pushed and pulled just like a container image.

Main difference from a traditional repo  

Traditional repo: a web server with an index.yaml file plus .tgz files, used with helm repo add
OCI: no index.yaml and no helm repo add; you reference the chart directly with the oci:// prefix

Internal structure (artifact)  

Each chart is stored as an OCI artifact with three parts:  

**Manifest**: a JSON file that describes the layers  
**Config**: the contents of Chart.yaml, with the custom mediaType application/vnd.cncf.helm.config.v1+json  
**Layer**: the chart's .tgz file itself, with the mediaType application/vnd.cncf.helm.chart.content.v1.tar+gzip  

The chart version becomes the tag in the registry.

Common commands

```bash
helm registry login registry.example.com
helm package mychart/
helm push mychart-1.0.0.tgz oci://registry.example.com/charts
helm pull oci://registry.example.com/charts/mychart --version 1.0.0
helm install myrel oci://registry.example.com/charts/mychart --version 1.0.0
```
**Note:** with helm push, you only give the path up to the project or repo; the chart name is taken from the file itself.

#### Advantages and limitations

You can use the same registry you already use for images (such as your own Nexus or Harbor) for charts too, which is very convenient for air-gapped environments.  
Signing, provenance, and access control are supported and integrated with the registry.
helm search repo doesn't work with OCI; you need to know the address and version yourself.  
If a semver version contains +, it is converted to _ in the tag.  

