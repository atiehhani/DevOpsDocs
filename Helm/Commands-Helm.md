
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
Use **--dry-run**  **--debug** or helm template before real deployments, and --atomic --wait --timeout 5m so a failed upgrade rolls back automatically.
##### What helm lint does

It checks your chart without installing it:  

**Chart structure:** Chart.yaml exists, required fields (name, version, apiVersion), valid version format
**YAML syntax:** indentation and format errors in values.yaml and templates/
**Template rendering:** renders templates with your values and reports Go template errors
**Output validity:** the rendered manifests must be valid YAML
**Best-practice hints:** e.g. missing icon

**Output levels:**

[INFO]: suggestion only
[WARNING]: possible problem, lint still passes
[ERROR]: serious problem, non-zero exit code

**Examples:**

```bash
helm lint ./mychart
helm lint ./mychart -f my-values.yaml
helm lint ./mychart --set image.tag=1.2.3
helm lint ./mychart --strict   # warnings count as errors
```
**Limitation:** it never talks to the cluster, so it can't tell whether an apiVersion/kind is supported or whether a StorageClass exists. Use helm template to see the final manifests and helm install --dry-run to test against the cluster. CI/CD usually runs lint first, then template.  
