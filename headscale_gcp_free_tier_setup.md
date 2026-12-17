# All-Free Headscale Setup on Google Compute Engine (GCE)

A complete guide to running a **\$0/month** [Headscale](https://github.com/juanfont/headscale) (self-hosted Tailscale control server) on Google Cloud’s **Always Free** tier using free DNS and free Let's Encrypt TLS certificates.

---

## Architecture & Why It Stays \$0/Month

| Component | Free Solution | Free-Tier Limit |
| --- | --- | --- |
| **Compute** | GCE `e2-micro` (2 shared vCPUs, 1 GB RAM) | 1 non-preemptible instance/month in `us-west1`, `us-central1`, or `us-east1` |
| **Storage** | Standard persistent disk (`pd-standard`) | Up to 30 GB-months |
| **Database** | SQLite (built into Headscale) | Local file on boot disk |
| **Network** | Ephemeral external IPv4 + Premium Tier egress | 1 GB/month outbound from North America (excl. China & Australia) |
| **DNS** | DuckDNS (or `sslip.io`) | Free forever |
| **TLS** | Let's Encrypt (built-in ACME or Caddy) | Free forever |
| **NAT Relay** | Tailscale's public DERP servers (default) | Zero GCE bandwidth used for relayed traffic |

> [!IMPORTANT]
> Headscale only handles **control-plane traffic** (key exchange, peer discovery, ACLs), which uses just a few MB per month. Actual VPN traffic flows peer-to-peer over WireGuard (or through Tailscale's public DERP servers when behind strict NAT), keeping GCE egress well under the 1 GB/month free limit.

---

## Prerequisites

- A Google Cloud account with billing enabled (required even for the Always Free tier; no charges occur if you stay within limits).
- A free [DuckDNS](https://www.duckdns.org/) account (or another free DNS provider).

---

## Step 1: Create the GCE VM Instance

### Option A: Google Cloud Console

Go to **Compute Engine → VM instances → Create Instance** and configure:

- **Name:** `headscale`
- **Region:** `us-west1` (Oregon), `us-central1` (Iowa), or `us-east1` (South Carolina)
- **Machine configuration:** Series `E2`, Machine type `e2-micro`
- **Provisioning model:** `Standard` (do **not** use Spot/Preemptible)
- **Boot disk:** Click **Change** →
  - **OS:** Debian 13 (or Ubuntu 24.04 LTS Minimal)
  - **Boot disk type:** **Standard persistent disk** *(critical: the Console defaults to Balanced persistent disk, which is billed)*
  - **Size:** `10` GB (anything ≤ 30 GB is free)
- **Firewall:** Check **Allow HTTP traffic** (port 80) and **Allow HTTPS traffic** (port 443)
- **Networking → Network interfaces:** Keep external IPv4 as **Ephemeral** and Network Service Tier as **Premium**
- **Observability:** Leave Ops Agent disabled

### Option B: `gcloud` CLI

```bash
gcloud compute instances create headscale \
  --zone=us-west1-b \
  --machine-type=e2-micro \
  --image-family=debian-13 \
  --image-project=debian-cloud \
  --boot-disk-type=pd-standard \
  --boot-disk-size=10GB \
  --tags=http-server,https-server \
  --network-tier=PREMIUM
```

Ensure firewall rules exist for ports 80 and 443:

```bash
gcloud compute firewall-rules create allow-http \
  --allow=tcp:80 --target-tags=http-server

gcloud compute firewall-rules create allow-https \
  --allow=tcp:443 --target-tags=https-server
```

Note the VM's external IP address from the output (or Console).

---

## Step 2: Configure Free DNS

Tailscale clients require HTTPS with a valid certificate, so you need a domain name.

### Option A: DuckDNS (Recommended)

1. Sign in at [duckdns.org](https://www.duckdns.org/), create a subdomain (e.g., `myheadscale.duckdns.org`), and set its IP to your GCE VM's external IP.
2. Copy your DuckDNS **token**.
3. SSH into your VM and add a cron job so DuckDNS automatically updates if your ephemeral IP ever changes after a VM restart:

```bash
mkdir -p ~/duckdns
cat <<'EOF' > ~/duckdns/update.sh
#!/usr/bin/env bash
curl -fsS "https://www.duckdns.org/update?domains=myheadscale&token=YOUR_DUCKDNS_TOKEN&ip=" -o ~/duckdns/duck.log
EOF
chmod 700 ~/duckdns/update.sh
~/duckdns/update.sh && cat ~/duckdns/duck.log # Should print "OK"
```

Add it to crontab (runs at boot and every 15 minutes):

```bash
(crontab -l 2>/dev/null; echo "@reboot $HOME/duckdns/update.sh"; echo "*/15 * * * * $HOME/duckdns/update.sh") | crontab -
```

### Option B: `sslip.io` (Zero Signup)

Skip DuckDNS and use `<VM-IP-WITH-DASHES>.sslip.io` (for example, `34-123-45-67.sslip.io`). Keep in mind that if the VM stops and gets a new ephemeral IP, the hostname will change and clients will need to reconnect.

---

## Step 3: Install Headscale

SSH into your GCE VM and install the latest `.deb` package from [Headscale Releases](https://github.com/juanfont/headscale/releases):

```bash
sudo apt-get update && sudo apt-get install -y curl jq

HEADSCALE_VERSION=$(curl -fsSL https://api.github.com/repos/juanfont/headscale/releases/latest | jq -r '.tag_name | ltrimstr("v")')
echo "Installing Headscale v${HEADSCALE_VERSION}..."

curl -fsSLO "https://github.com/juanfont/headscale/releases/download/v${HEADSCALE_VERSION}/headscale_${HEADSCALE_VERSION}_linux_amd64.deb"
sudo dpkg -i "headscale_${HEADSCALE_VERSION}_linux_amd64.deb"
rm "headscale_${HEADSCALE_VERSION}_linux_amd64.deb"
```

---

## Step 4: Configure Headscale & Free TLS

Choose **either** Headscale's built-in Let's Encrypt support (simplest, no extra software) **or** Caddy as a reverse proxy (recommended if you later want to add a web UI such as Headplane).

### Option A: Built-in Let's Encrypt (Simplest)

Allow the `headscale` binary to bind to privileged ports 80 and 443:

```bash
sudo setcap 'cap_net_bind_service=+ep' /usr/bin/headscale
```

Back up the default config and edit `/etc/headscale/config.yaml`:

```bash
sudo cp /etc/headscale/config.yaml /etc/headscale/config.yaml.bak
sudo nano /etc/headscale/config.yaml
```

Update the following sections (replace `myheadscale.duckdns.org` with your domain):

```yaml
server_url: https://myheadscale.duckdns.org
listen_addr: 0.0.0.0:443
metrics_listen_addr: 127.0.0.1:9090

# Free automatic TLS via Let's Encrypt
tls_letsencrypt_hostname: "myheadscale.duckdns.org"
tls_letsencrypt_cache_dir: /var/lib/headscale/cache
tls_letsencrypt_challenge_type: HTTP-01
tls_letsencrypt_listen: ":http"

# Lightweight local SQLite database
database:
  type: sqlite
  sqlite:
    path: /var/lib/headscale/db.sqlite

# Keep embedded DERP disabled to stay within 1 GB/month free egress
derp:
  server:
    enabled: false
  urls:
    - https://controlplane.tailscale.com/derpmap/default
  auto_update_enabled: true
  update_frequency: 24h

dns:
  magic_dns: true
  base_domain: tailnet.internal
  nameservers:
    global:
      - 1.1.1.1
      - 9.9.9.9
```

> [!NOTE]
> Make sure `dns.base_domain` does **not** match your `server_url` domain (`myheadscale.duckdns.org`), otherwise MagicDNS can interfere with resolving the Headscale server itself.

### Option B: Caddy Reverse Proxy (Optional Alternative)

If you prefer Caddy to terminate TLS:

1. In `/etc/headscale/config.yaml`, set:
   ```yaml
   server_url: https://myheadscale.duckdns.org
   listen_addr: 127.0.0.1:8080
   tls_letsencrypt_hostname: ""
   ```
2. Install Caddy and configure `/etc/caddy/Caddyfile`:
   ```caddyfile
   myheadscale.duckdns.org {
       reverse_proxy 127.0.0.1:8080
   }
   ```
3. Restart Caddy: `sudo systemctl enable --now caddy`.

---

## Step 5: Start and Verify Headscale

Enable and start the service:

```bash
sudo systemctl enable --now headscale
sudo systemctl status headscale
```

Check logs if anything fails:

```bash
sudo journalctl -u headscale -n 50 --no-pager
```

Verify TLS and reachability from another machine:

```bash
curl -I https://myheadscale.duckdns.org/health
```

---

## Step 6: Create Users and Connect Tailscale Clients

### Create a User on the GCE VM

```bash
sudo headscale users create myuser
sudo headscale users list
```

### Connect a Client (Interactive Login)

On any Linux, macOS, or Windows client with Tailscale installed:

```bash
tailscale up --login-server https://myheadscale.duckdns.org
```

Open the printed URL, copy the `headscale nodes register ...` command, and run it on your GCE VM:

```bash
sudo headscale nodes register --user myuser --key mkey:...
```

### Connect a Headless Server (Pre-Auth Key)

Generate a reusable or one-off pre-auth key on the GCE VM:

```bash
sudo headscale preauthkeys create --user myuser --reusable --expiration 24h
```

Then authenticate the client non-interactively:

```bash
tailscale up --login-server https://myheadscale.duckdns.org --authkey YOUR_PREAUTH_KEY
```

### Verify Connected Nodes

```bash
sudo headscale nodes list
```

---

## Step 7: Free Backups & Maintenance

### Backups

Avoid GCE disk snapshots (they are billed per GB-month). Instead, periodically back up these two files off the VM (e.g., via `scp` or `rsync` to your local machine):

- `/etc/headscale/config.yaml`
- `/var/lib/headscale/db.sqlite` (and `/var/lib/headscale/noise_private.key` if present)

For a clean SQLite backup while Headscale is running:

```bash
sudo sqlite3 /var/lib/headscale/db.sqlite ".backup '/tmp/headscale-db-backup.sqlite'"
```

### Upgrading Headscale

Because Headscale is installed from the official GitHub `.deb` rather than an APT repository, create a small helper script that checks whether a newer release is available, shows the release notes link, backs up your database/config, and upgrades only when needed:

```bash
cat <<'EOF' > ~/update-headscale.sh
#!/usr/bin/env bash
set -euo pipefail

CURRENT=$(dpkg-query -W -f='${Version}' headscale 2>/dev/null | sed 's/^v//' || true)
if [ -z "$CURRENT" ]; then
  echo "Headscale package is not installed." >&2
  exit 1
fi

RELEASE_JSON=$(curl -fsSL https://api.github.com/repos/juanfont/headscale/releases/latest)
LATEST=$(jq -r '.tag_name | ltrimstr("v")' <<<"$RELEASE_JSON")
RELEASE_URL=$(jq -r '.html_url' <<<"$RELEASE_JSON")

if [ -z "$LATEST" ] || [ "$LATEST" = "null" ]; then
  echo "Failed to determine latest Headscale release." >&2
  exit 1
fi

if dpkg --compare-versions "$CURRENT" ge "$LATEST"; then
  echo "Headscale is already up to date (v${CURRENT})."
  exit 0
fi

echo "Update available: v${CURRENT} -> v${LATEST}"
echo "Release notes: ${RELEASE_URL}"

if [ "${1:-}" = "--check" ]; then
  exit 0
fi

read -r -p "Back up and upgrade to v${LATEST}? [y/N] " REPLY
if [[ ! "$REPLY" =~ ^[Yy]$ ]]; then
  echo "Upgrade cancelled."
  exit 0
fi

ARCH=$(dpkg --print-architecture)
DEB="headscale_${LATEST}_linux_${ARCH}.deb"
TMPDIR=$(mktemp -d)
trap 'rm -rf "$TMPDIR"' EXIT

curl -fsSL -o "${TMPDIR}/${DEB}" \
  "https://github.com/juanfont/headscale/releases/download/v${LATEST}/${DEB}"

# Stop Headscale so the SQLite backup is clean
sudo systemctl stop headscale
STAMP=$(date +%F-%H%M%S)
sudo cp -a /var/lib/headscale/db.sqlite "/var/lib/headscale/db.sqlite.bak-${STAMP}"
sudo cp -a /etc/headscale/config.yaml "/etc/headscale/config.yaml.bak-${STAMP}"

# Install update (if dpkg prompts about /etc/headscale/config.yaml, press N to keep yours)
sudo dpkg -i "${TMPDIR}/${DEB}"

sudo systemctl daemon-reload
sudo systemctl start headscale
sudo systemctl status headscale --no-pager
headscale version
sudo headscale nodes list
EOF
chmod +x ~/update-headscale.sh
```

Usage:

```bash
# Check only (prints whether an update is available and exits)
~/update-headscale.sh --check

# Check, prompt for confirmation, back up, and upgrade if newer
~/update-headscale.sh
```

*(The official `.deb` systemd unit sets `AmbientCapabilities=CAP_NET_BIND_SERVICE`, so ports 80/443 continue working after upgrade. Always skim the release notes when jumping minor versions—e.g., `0.29.x` → `0.30.x`—in case `config.yaml` keys changed; if the service fails to start, inspect `sudo journalctl -u headscale -n 50 --no-pager`.)*

---

## Step 8: Cost-Safety Checklist

To ensure your monthly bill stays **\$0.00**:

- [ ] **Region** is one of `us-west1`, `us-central1`, or `us-east1`.
- [ ] **Machine type** is `e2-micro` (and only one `e2-micro` VM runs across your billing account).
- [ ] **Boot disk** is `pd-standard` (Standard persistent disk) and ≤ 30 GB.
- [ ] **No unattached static IPs** exist under *VPC network → IP addresses*.
- [ ] **Embedded DERP is disabled** (`derp.server.enabled: false`) and the VM is **not** configured as a Tailscale exit node (prevents exceeding the 1 GB/month free egress limit).
- [ ] **No GCE snapshots** or paid Cloud Logging/Monitoring add-ons are enabled.
- [ ] **Billing Budget Alert** is configured in *GCP Console → Billing → Budgets & alerts* (set a \$1/month threshold with email notifications).
