```bash

#!/usr/bin/env bash
#
# export-namespace.sh
#
# Exports every object (of every resource type) in a given Kubernetes
# namespace to individual YAML files, organized by resource type.
#
# Usage:
#   ./export-namespace.sh <namespace> [output-dir]
#
# Example:
#   ./export-namespace.sh my-app
#   ./export-namespace.sh my-app ./backups/my-app-2026-06-16
#
# Requires: kubectl, configured and pointed at the right cluster/context.

set -euo pipefail

NAMESPACE="${1:?Usage: $0 <namespace> [output-dir]}"
OUTDIR="${2:-./k8s-export-${NAMESPACE}}"

mkdir -p "$OUTDIR"

echo "Exporting all objects in namespace '${NAMESPACE}' to '${OUTDIR}'..."
echo

# Get every namespaced resource type the API server exposes that supports 'list'.
# This covers built-ins (pods, deployments, services, configmaps, secrets, etc.)
# AND any CRDs installed in the cluster.
RESOURCE_TYPES=$(kubectl api-resources --namespaced=true --verbs=list -o name 2>/dev/null)

TOTAL=0

for resource in $RESOURCE_TYPES; do
  # List object names of this type in the namespace. Skip resource types
  # that error out (e.g. due to RBAC restrictions) instead of aborting.
  names=$(kubectl get "$resource" -n "$NAMESPACE" \
    -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}' 2>/dev/null) || continue

  [ -z "$names" ] && continue

  mkdir -p "$OUTDIR/$resource"

  while IFS= read -r name; do
    [ -z "$name" ] && continue
    echo "  -> ${resource}/${name}"
    kubectl get "$resource" "$name" -n "$NAMESPACE" -o yaml \
      > "$OUTDIR/$resource/${name}.yaml" 2>/dev/null
    TOTAL=$((TOTAL + 1))
  done <<< "$names"
done

echo
echo "Done. Exported ${TOTAL} object(s) under: ${OUTDIR}"
echo
echo "Note: this includes Secrets in plaintext-decoded-base64 form (as kubectl"
echo "stores them) — handle the output directory accordingly if it contains any."
```
     

خروجی:


1. configmaps/kube-root-ca.crt: A default ConfigMap that Kubernetes creates automatically in every namespace.
2. serviceaccounts/default: The default ServiceAccount, also created automatically.
3. persistentvolumeclaims/beta-longhorn-pvc: Your application's PVC on Longhorn.
4. deployments.apps/beta-rial-digital: The app's main Deployment.
5. services/backend-rialdigital: The Service that provides access to the backend pods.
6. endpoints and endpointslices: Kubernetes generates these itself for the Service above. You don't need to keep them for a restore or for Git.
7. 10 ReplicaSets: Each one is an old or current version of the Deployment. A new ReplicaSet is created with every image or config change. They are kept because of revisionHistoryLimit (default 10) and are used for rollbacks.

Notes:

About Secrets: The warning at the end of the script is generic. There are no Secrets in your list, so you have no problem for now. But if a Secret is ever added, its content is only base64-encoded, not encrypted.
Not suitable for direct restore: The files include runtime fields such as status, uid, resourceVersion, creationTimestamp and managedFields. You need to strip them before kubectl apply, for example with yq or kubectl neat.
PVC data is not exported: Only the PVC definition was captured, not the data. To back up the data, use Longhorn's own snapshots or backups.
Pods are not exported: This is correct, because the Deployment creates the pods.
If your goal is to migrate to another cluster or store things in Git, I can improve the script so it only grabs the necessary objects (Deployment, Service, PVC, ConfigMap, Secret, Ingress) and strips the extra fields.

which objects are necessary for my app and it use it
yes tell script

Which objects does the app need?

Necessary (keep):

Deployment beta-rial-digital: the app's main definition.
Service backend-rialdigital: network access to the app.
PVC beta-longhorn-pvc: the app's storage. The destination cluster must also have the Longhorn StorageClass.

Not necessary (Kubernetes creates them itself):

endpoints and endpointslices: generated from the Service.
replicasets: generated from the Deployment and only serve as rollback history.
configmap/kube-root-ca.crt and serviceaccount/default: created automatically in every namespace.

Note: In this namespace I saw no Secret, no Ingress and no custom ConfigMap. To make sure the app doesn't consume anything else, run this command:

```bash
kubectl -n beta-rial-digital get deploy beta-rial-digital -o yaml | grep -E "secretKeyRef|configMapKeyRef|envFrom|secretName|serviceAccountName|claimName"
```
Improved script: It fetches only the necessary objects and strips runtime fields. It requires kubectl and yq (mikefarah v4).

The pasted text ends before the script itself, so there's no script to translate. If you paste it, I'll translate that too, or I can write the improved script for you.
