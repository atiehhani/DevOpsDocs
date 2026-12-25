Install Nexus on ubuntu with nexus image:  
install.sh:  
```bash
#!/usr/bin/env bash
# Run on the Ubuntu Nexus server:  sudo DOMAIN=nexus.lan IP=192.168.1.10 ./install.sh
set -euo pipefail
: "${DOMAIN:?set DOMAIN}" "${IP:?set IP}"
SRC="$(cd "$(dirname "$0")" && pwd)"
apt-get update
apt-get install -y docker.io docker-compose-v2 nginx openssl curl jq

# Internal CA + server certificate (skipped if already present)
SSL=/etc/nginx/ssl; mkdir -p "$SSL"; cd "$SSL"
if [ ! -f server.crt ]; then
  openssl req -x509 -newkey rsa:4096 -nodes -days 3650 -subj "/CN=Internal CA" \
    -keyout ca.key -out ca.crt
  openssl req -newkey rsa:2048 -nodes -subj "/CN=$DOMAIN" -keyout server.key -out server.csr
  printf 'subjectAltName=DNS:%s,IP:%s\nextendedKeyUsage=serverAuth\nbasicConstraints=CA:FALSE\n' "$DOMAIN" "$IP" > ext.cnf
  openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
    -days 825 -extfile ext.cnf -out server.crt
  chmod 600 ./*.key
fi

mkdir -p /opt/nexus/nexus-data && chown -R 200:200 /opt/nexus/nexus-data
cp "$SRC/docker-compose.yml" /opt/nexus/
sed "s/__DOMAIN__/$DOMAIN/g" "$SRC/nexus.conf" > /etc/nginx/conf.d/nexus.conf
nginx -t && systemctl reload nginx
cd /opt/nexus && docker compose up -d
echo "Admin password (after 2-3 min): cat /opt/nexus/nexus-data/admin.password"
```
```bash
unzip nexus-setup.zip && cd nexus
sudo DOMAIN=nexus.hani.ir IP=<IP-server> ./install.sh
sudo cat /opt/nexus/nexus-data/admin.password
```
Add nexus.hani.ir in DNS or /etc/hosts clients.  
Then Open nexus.hani.ir , Change the password, Accept EULA and Active Anonymous access.
Then create and add repos.
