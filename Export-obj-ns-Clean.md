```bash

#!/usr/bin/env bash
set -euo pipefail

NS="${1:?Usage: $0 <namespace>}"
OUT="./k8s-clean-export-${NS}"
mkdir -p "$OUT"

# Resource types worth keeping
TYPES=(
  deployments.apps
  statefulsets.apps
  daemonsets.apps
  cronjobs.batch
  services
  ingresses.networking.k8s.io
  persistentvolumeclaims
  configmaps
  secrets
  horizontalpodautoscalers.autoscaling
  serviceaccounts
)

CLEAN='del(
  .status,
  .metadata.uid,
  .metadata.resourceVersion,
  .metadata.generation,
  .metadata.creationTimestamp,
  .metadata.managedFields,
  .metadata.selfLink,
  .metadata.ownerReferences,
  .metadata.annotations."kubectl.kubernetes.io/last-applied-configuration",
  .metadata.annotations."deployment.kubernetes.io/revision",
  .metadata.annotations."pv.kubernetes.io/bind-completed",
  .metadata.annotations."pv.kubernetes.io/bound-by-controller",
  .metadata.annotations."volume.kubernetes.io/storage-provisioner",
  .metadata.annotations."volume.beta.kubernetes.io/storage-provisioner",
  .metadata.finalizers,
  .spec.clusterIP,
  .spec.clusterIPs,
  .spec.volumeName
)'

count=0
for t in "${TYPES[@]}"; do
  args=(-n "$NS" "$t" -o name)
  [[ "$t" == "secrets" ]] && args+=(--field-selector "type!=kubernetes.io/service-account-token,type!=helm.sh/release.v1")

  for obj in $(kubectl get "${args[@]}" 2>/dev/null); do
    name="${obj#*/}"
    # Skip auto-generated defaults
    [[ "$t" == "configmaps" && "$name" == "kube-root-ca.crt" ]] && continue
    [[ "$t" == "serviceaccounts" && "$name" == "default" ]] && continue

    kind="${t%%.*}"
    echo "  -> $kind/$name"
    kubectl -n "$NS" get "$obj" -o yaml | yq "$CLEAN" > "$OUT/${kind}-${name}.yaml"
    count=$((count+1))
  done
done

echo "Done. Exported $count object(s) under: $OUT"
echo "WARNING: Secrets (if any) are only base64-encoded, not encrypted. Protect this directory."

```
