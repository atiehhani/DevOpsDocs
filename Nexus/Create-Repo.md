Crete Repo:  
NEXUS_PASS='new pass' ./create-repos.sh  

create-repos.sh:  
```bash
#!/usr/bin/env bash
# Run AFTER first login (EULA accepted):  NEXUS_PASS='...' ./create-repos.sh
set -euo pipefail
: "${NEXUS_PASS:?set NEXUS_PASS}"
API="${NEXUS_URL:-http://127.0.0.1:8081}/service/rest/v1"
AUTH="admin:$NEXUS_PASS"
EXISTING=$(curl -fsS -u "$AUTH" "$API/repositories" | jq -r '.[].name')

create() { # format/type  name  extra-json
  if grep -qx "$2" <<<"$EXISTING"; then echo "skip  $2"; return; fi
  local body code
  body=$(jq -n --arg n "$2" --argjson x "$3" \
    '{name:$n, online:true, storage:{blobStoreName:"default", strictContentTypeValidation:true}} * $x')
  code=$(curl -s -o /tmp/repo.err -w '%{http_code}' -u "$AUTH" -H 'Content-Type: application/json' \
    -d "$body" "$API/repositories/$1")
  echo "$code   $2"; [ "$code" = 201 ] || { cat /tmp/repo.err; echo; }
}
proxy() { # remote-url
  echo "{\"proxy\":{\"remoteUrl\":\"$1\",\"contentMaxAge\":1440,\"metadataMaxAge\":1440},
  \"negativeCache\":{\"enabled\":true,\"timeToLive\":60},\"httpClient\":{\"blocked\":false,\"autoBlock\":true}}"
}
merge() { jq -cn --argjson a "$1" --argjson b "$2" '$a * $b'; }
HOSTED='{"storage":{"writePolicy":"allow"}}'
REG='{"v1Enabled":false,"forceBasicAuth":false,"pathEnabled":true}'

# --- RPM (Rocky, EPEL, Docker CE, Ceph, Kubernetes)
create yum/proxy rocky-proxy     "$(proxy https://dl.rockylinux.org/)"
create yum/proxy epel-proxy      "$(proxy https://dl.fedoraproject.org/pub/epel/)"
create yum/proxy docker-ce-proxy "$(proxy https://download.docker.com/linux/)"
create yum/proxy ceph-proxy      "$(proxy https://download.ceph.com/)"
create yum/proxy k8s-proxy       "$(proxy https://pkgs.k8s.io/core:/stable:/)"

# --- APT
apt() { create apt/proxy "$1" "$(merge "$(proxy "$2")" "{\"apt\":{\"distribution\":\"$3\",\"flat\":false}}")"; }
apt ubuntu-noble  http://archive.ubuntu.com/ubuntu/ noble
apt ubuntu-jammy  http://archive.ubuntu.com/ubuntu/ jammy
apt debian-trixie http://deb.debian.org/debian/ trixie

# --- Docker registry
dproxy() { create docker/proxy "$1" "$(merge "$(proxy "$2")" "{\"docker\":$REG,\"dockerProxy\":{\"indexType\":\"$3\"}}")"; }
dproxy dockerhub-proxy https://registry-1.docker.io HUB
dproxy quay-proxy      https://quay.io              REGISTRY
dproxy k8s-reg-proxy   https://registry.k8s.io      REGISTRY
dproxy ghcr-proxy      https://ghcr.io              REGISTRY
create docker/hosted docker-hosted "$(merge "$HOSTED" "{\"docker\":$REG}")"
create docker/group  docker-group  "{\"docker\":$REG,\"group\":{\"memberNames\":[\"docker-hosted\",\"dockerhub-proxy\",\"quay-proxy\",\"k8s-reg-proxy\",\"ghcr-proxy\"]}}"

# --- OCI (Helm OCI charts and other artifacts, Nexus >= 3.94)
create oci/hosted oci-hosted "$(merge "$HOSTED" "{\"oci\":$REG}")"
create oci/proxy  oci-ghcr   "$(merge "$(proxy https://ghcr.io)" "{\"oci\":$REG}")"

# --- Classic Helm
create helm/hosted helm-hosted     "$HOSTED"
create helm/proxy  helm-prometheus "$(proxy https://prometheus-community.github.io/helm-charts)"
create helm/proxy  helm-cilium     "$(proxy https://helm.cilium.io/)"
create helm/proxy  helm-ceph-csi   "$(proxy https://ceph.github.io/csi-charts)"

# --- Language packages and raw files
create pypi/proxy pypi-proxy   "$(proxy https://pypi.org/)"
create npm/proxy  npm-proxy    "$(proxy https://registry.npmjs.org)"
create raw/proxy  github-proxy "$(proxy https://github.com/)"

# --- Enable token realms for docker/oci login and anonymous pull
AVAIL=$(curl -fsS -u "$AUTH" "$API/security/realms/available")
ACTIVE=$(curl -fsS -u "$AUTH" "$API/security/realms/active")
jq -n --argjson a "$ACTIVE" --argjson v "$AVAIL" \
  '$a + [$v[].id | select(test("docker|oci";"i")) | select(. as $i | $a | index($i) | not)]' |
  curl -fsS -u "$AUTH" -X PUT -H 'Content-Type: application/json' -d @- "$API/security/realms/active"
echo "realms updated"
```
این ریپوها ساخته می‌شوند:

پکیج سیستم: Rocky، EPEL، Docker CE، Ceph، Kubernetes، Ubuntu و Debian  
ایمیج: Docker Hub، Quay، registry.k8s.io، GHCR، یک hosted و یک group  
OCI و Helm: OCI از نوع hosted و proxy، و Helm برای Prometheus، Cilium و Ceph-CSI  
سایر: PyPI، npm و GitHub  














