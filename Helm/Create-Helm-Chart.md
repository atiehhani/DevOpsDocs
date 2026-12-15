You can create these three files by exporting each object with kubectl and removing the runtime fields with yq (mikefarah v4). This is what export-clean.sh does, one object at a time.

1. Export each object by hand

```bash
NS=beta-rial-digital
mkdir -p k8s-clean-export-$NS && cd k8s-clean-export-$NS

CLEAN='del(
  .status,
  .metadata.uid,
  .metadata.resourceVersion,
  .metadata.generation,
  .metadata.creationTimestamp,
  .metadata.managedFields,
  .metadata.namespace,
  .metadata.ownerReferences,
  .metadata.finalizers,
  .metadata.annotations."kubectl.kubernetes.io/last-applied-configuration",
  .metadata.annotations."deployment.kubernetes.io/revision",
  .metadata.annotations."field.cattle.io/publicEndpoints",
  .metadata.annotations."pv.kubernetes.io/bind-completed",
  .metadata.annotations."pv.kubernetes.io/bound-by-controller",
  .metadata.annotations."volume.kubernetes.io/storage-provisioner",
  .metadata.annotations."volume.beta.kubernetes.io/storage-provisioner",
  .spec.clusterIP,
  .spec.clusterIPs,
  .spec.volumeName
)'

kubectl -n $NS get deployment beta-rial-digital       -o yaml | yq "$CLEAN" > deployments-beta-rial-digital.yaml
kubectl -n $NS get pvc beta-longhorn-pvc              -o yaml | yq "$CLEAN" > persistentvolumeclaims-beta-longhorn-pvc.yaml
kubectl -n $NS get service backend-rialdigital        -o yaml | yq "$CLEAN" > services-backend-rialdigital.yaml
```
I added .metadata.namespace to the cleanup so the files are reusable in any namespace (you pass -n at apply time). Also remove empty annotations: {} blocks if yq leaves them:

```bash
yq -i 'del(.metadata.annotations | select(length == 0))' *.yaml
```
2. Check the result

```bash
cat deployments-beta-rial-digital.yaml
```
Also set spec.replicas to the value you actually want. The live Deployment is at 0.

3. Use the files

Apply them directly:

```bash
kubectl -n beta-rial-digital apply -f .
```
Or use them as Helm templates, which is how your chart is structured:

beta-rial-digital-chart/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployments/beta-rial-digital.yaml
    ├── persistentvolumeclaims/beta-longhorn-pvc.yaml
    └── services/backend-rialdigital.yaml

Copy each file into templates/, then run helm package . and upload it to Nexus as before.

Alternative: write them from scratch with kubectl

You can generate starter YAML without exporting anything:

```bash
kubectl create deployment beta-rial-digital \
  --image=192.168.227.138:8082/aadocker/192.168.240.77/backend/rialdigital/development:beta-169 \
  --replicas=1 --port=4444 --dry-run=client -o yaml > deployments-beta-rial-digital.yaml

kubectl create service nodeport backend-rialdigital \
  --tcp=4444:4444 --node-port=30091 --dry-run=client -o yaml > services-backend-rialdigital.yaml
```
This does not support the PVC, the volume mount, or the liveness probe, so you would have to add those by hand. For your case, exporting and cleaning is faster and more accurate.

Notes

I removed .spec.volumeName from the PVC. That makes it a new claim in a new cluster. If you want the file to re-bind to the existing Longhorn volume in the same cluster, keep the correct volumeName (check it with kubectl get pvc beta-longhorn-pvc -o jsonpath='{.spec.volumeName}').
Your export-clean.sh already does all of this automatically, so you only need these manual commands if you want to export a single object.

i want create helm chart

Here is a complete chart built from your three exported files, with the changing values moved into values.yaml.

1. Create the structure

```bash
helm create beta-rial-digital-chart
cd beta-rial-digital-chart
rm -rf templates/* values.yaml    # remove the sample files
mkdir -p templates
```
(Or create the folder by hand. A chart only needs Chart.yaml, values.yaml and templates/.)

2. Chart.yaml
```bash
yaml
apiVersion: v2
name: beta-rial-digital-chart
description: Helm chart for beta-rial-digital
type: application
version: 1.0.1        # chart version, bump on every change
appVersion: "beta-169"
```
3. values.yaml
```bash
yaml
replicaCount: 1

image:
  repository: 192.168.227.138:8082/aadocker/192.168.240.77/backend/rialdigital/development
  tag: beta-169
  pullPolicy: IfNotPresent

service:
  name: backend-rialdigital
  type: NodePort
  port: 4444
  nodePort: 30091

containerPorts:
  - 4444
  - 80

persistence:
  name: beta-longhorn-pvc
  storageClass: longhorn
  size: 10Gi
  accessMode: ReadWriteMany
  mountPath: /var/www/html/storage/files
  existingVolumeName: ""   # only set to re-bind to an existing PV
```
4. templates/deployment.yaml
```bash
yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: {{ .Release.Name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            {{- range .Values.containerPorts }}
            - containerPort: {{ . }}
            {{- end }}
          livenessProbe:
            exec:
              command: ["ls", "/var/"]
            initialDelaySeconds: 5
            periodSeconds: 5
          volumeMounts:
            - name: beta-longhorn-vol
              mountPath: {{ .Values.persistence.mountPath }}
      volumes:
        - name: beta-longhorn-vol
          persistentVolumeClaim:
            claimName: {{ .Values.persistence.name }}
```
5. templates/service.yaml
```bash
yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Values.service.name }}
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ .Release.Name }}
  ports:
    - name: http
      port: {{ .Values.service.port }}
      {{- if eq .Values.service.type "NodePort" }}
      nodePort: {{ .Values.service.nodePort }}
      {{- end }}
```
6. templates/pvc.yaml
```bash
yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: {{ .Values.persistence.name }}
  annotations:
    helm.sh/resource-policy: keep   # helm uninstall will NOT delete your data
spec:
  accessModes:
    - {{ .Values.persistence.accessMode }}
  storageClassName: {{ .Values.persistence.storageClass }}
  resources:
    requests:
      storage: {{ .Values.persistence.size }}
  {{- if .Values.persistence.existingVolumeName }}
  volumeName: {{ .Values.persistence.existingVolumeName }}
  {{- end }}
```
I used Release.Name for the Deployment name, so install the release as beta-rial-digital to keep the same name as the live app.

7. Validate

```  bash
helm lint .
helm template beta-rial-digital . -n beta-rial-digital
```
8. Package and upload to Nexus

```bash
cd ..
helm package beta-rial-digital-chart
curl -u <USER>:<PASS> --upload-file beta-rial-digital-chart-1.0.1.tgz \
  http://192.168.227.138:8081/repository/helm-caspian-hosted/
helm repo update
helm search repo caspian/beta-rial-digital-chart --versions
```
9. Install (adopting the live objects)

```bash
for r in deployment/beta-rial-digital service/backend-rialdigital persistentvolumeclaim/beta-longhorn-pvc; do
  kubectl -n beta-rial-digital label $r app.kubernetes.io/managed-by=Helm --overwrite
  kubectl -n beta-rial-digital annotate $r \
    meta.helm.sh/release-name=beta-rial-digital \
    meta.helm.sh/release-namespace=beta-rial-digital --overwrite
done

helm install beta-rial-digital caspian/beta-rial-digital-chart --version 1.0.1 \
  -n beta-rial-digital --set replicaCount=0
```
Later, deploy a new image or start the app without editing YAML:

```bash
helm upgrade beta-rial-digital caspian/beta-rial-digital-chart --version 1.0.1 \
  -n beta-rial-digital --set image.tag=beta-207 --set replicaCount=1
```
Notes

The PVC has no volumeName here, which is fine when adopting the existing bound claim. For a new cluster it creates a new volume, so restore your data from a Longhorn backup.
Check the live PVC and Service match the templates before installing, as I suggested earlier (kubectl get pvc/svc -o yaml).
Confirm which tag should run, beta-169 or beta-207, and set it in values.yaml.
