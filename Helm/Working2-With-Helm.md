#### Why helm list -A doesn't show the new repo's charts

The two commands show different things:

helm search repo: lists the charts available to install from the repos you added (like a store catalog).
helm list -A: lists only the installed releases in the cluster (things actually created with helm install).

Adding a repo only downloads its chart index. Until you run helm install, no release exists, so nothing appears in helm list.

To install:

```bash
helm install beta-rial-digital caspian/beta-rial-digital-chart \
  --version 1.0.0 \
  -n beta-rial-digital
```
Then check:

```bash
helm list -n beta-rial-digital
helm status beta-rial-digital -n beta-rial-digital
```
Important: Your app was created with kubectl apply (the earlier output showed the last-applied-configuration annotation), not with Helm. So helm install will probably fail with:

Error: INSTALLATION FAILED: Unable to continue with install: Deployment "beta-rial-digital" ... exists and cannot be imported into the current release: invalid ownership metadata

You have two options:
Option 1: Adopt the existing objects (no deletion, safest for the PVC):

```bash
for r in deployment/beta-rial-digital service/backend-rialdigital persistentvolumeclaim/beta-longhorn-pvc; do
  kubectl -n beta-rial-digital label $r app.kubernetes.io/managed-by=Helm --overwrite
  kubectl -n beta-rial-digital annotate $r \
    meta.helm.sh/release-name=beta-rial-digital \
    meta.helm.sh/release-namespace=beta-rial-digital --overwrite
done

helm install beta-rial-digital caspian/beta-rial-digital-chart --version 1.0.0 -n beta-rial-digital
```
This only works if the object names the chart creates match the names above exactly. Check first with:

```bash
helm template beta-rial-digital caspian/beta-rial-digital-chart --version 1.0.0 -n beta-rial-digital | grep -E "^kind:|^  name:"
```
Option 2: Delete the Deployment and Service, then install fresh (do NOT delete the PVC):

```bash
kubectl -n beta-rial-digital delete deploy beta-rial-digital
kubectl -n beta-rial-digital delete svc backend-rialdigital
```
Then run helm install. If the chart also defines the PVC, you'll hit the ownership error again, and you should adopt the PVC as in Option 1.

Last tip: Before doing anything, preview what the chart will create:

```bash
helm install beta-rial-digital caspian/beta-rial-digital-chart --version 1.0.0 -n beta-rial-digital --dry-run
```

#### Here are the ways to see everything inside chart:

1. Show everything at once (metadata, README, default values):

```bash
helm show all caspian/beta-rial-digital-chart --version 1.0.0
```
2. Show only specific parts:

```bash
helm show chart caspian/beta-rial-digital-chart --version 1.0.0    # Chart.yaml (name, version, description)
helm show values caspian/beta-rial-digital-chart --version 1.0.0   # default values.yaml
helm show readme caspian/beta-rial-digital-chart --version 1.0.0   # README, if the chart has one
```
3. See the actual Kubernetes objects the chart will create (rendered templates):

```bash
helm template beta-rial-digital caspian/beta-rial-digital-chart --version 1.0.0 -n beta-rial-digital
```
This is the most useful one for you. It prints the final YAML for the Deployment, Service, PVC, etc., with values filled in, without installing anything.

To list only the object kinds and names:

```bash
helm template beta-rial-digital caspian/beta-rial-digital-chart --version 1.0.0 -n beta-rial-digital | grep -E "^kind:|^  name:"
```
4. Download and unpack the chart to see all its files:

```bash
helm pull caspian/beta-rial-digital-chart --version 1.0.0 --untar
cd beta-rial-digital-chart
ls -R
```
You will see a structure like this:

beta-rial-digital-chart/
├── Chart.yaml        # chart metadata
├── values.yaml       # default settings (image, replicas, PVC size, etc.)
└── templates/        # YAML templates (deployment, service, pvc, ...)

You can then read the files directly:

```bash
cat Chart.yaml
cat values.yaml
cat templates/*.yaml
```
Tip: If you want to check that the chart matches your current running app, compare the rendered output with the live Deployment:

```bash
helm template beta-rial-digital caspian/beta-rial-digital-chart --version 1.0.0 -n beta-rial-digital > /tmp/chart.yaml
kubectl -n beta-rial-digital get deploy beta-rial-digital -o yaml
```
Look especially at the image (should be 192.168.227.138:8082/rialdigital/development:beta-207), the ports (4444 and 80), the mount path (/var/www/html/storage/files), and the PVC name (beta-longhorn-pvc). If they match, the adopt approach from before will work cleanly.
