# Oracle Cloud Always Free — VM Provisioning for OrchestNode

> ⚠ This document is **local-only**. The `infra/` folder is git-ignored — keep it that way. It contains operator procedures and credentials-free runbooks for the Oracle VM that powers n8n.

**Goal:** Stand up an Oracle Cloud Always Free ARM VM (4 cores / 24 GB RAM) with Docker + the OrchestNode `docker-compose.yml` running on it.

---

## 1. Prerequisites

- An Oracle Cloud account with a card on file (never charged on the Always Free tier).
- Tailscale or a similar tunnel if you want to avoid opening ports to the public internet (recommended).
- A DuckDNS, afraid.org, or other free dynamic-DNS hostname pointed at the VM's public IP.
- SSH key pair for the VM.

## 2. Create the VM

1. **Console → Compute → Instances → Create Instance**
2. **Image:** Ubuntu 22.04 (aarch64).
3. **Shape:** `VM.Standard.A1.Flex` — 4 OCPU, 24 GB RAM, the Always Free ARM shape.
   - If the shape is unavailable ("Out of host capacity"), retry every few minutes — Oracle's capacity is rotated; you'll get one.
4. **Networking:** Create a new VCN + subnet. Add an ingress rule:
   - `80/tcp`, `443/tcp` from `0.0.0.0/0` (Caddy will need both).
   - `22/tcp` from your IP only.
5. **SSH:** Paste your public key.
6. **Boot volume:** 100 GB default is fine.
7. **Create.** Once it's RUNNING, note the **public IP**.

## 3. First-boot hardening

```bash
ssh ubuntu@<public-ip>

sudo apt update && sudo apt upgrade -y
sudo apt install -y ufw fail2ban unattended-upgrades

# Lock down to only the ports we need
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable

# Disable Oracle's default iptables that punch 22 wide open
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 22 -j DROP
sudo netfilter-persistent save
```

## 4. Install Docker

```bash
# Convenience script from docker.com — pinned version recommended in prod
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker ubuntu
newgrp docker

# Verify ARM support
docker version | grep -E 'Architecture|Server.Version'
docker run --rm hello-world
```

## 5. Deploy the stack

```bash
# Pull the OrchestNode repo (this repo) onto the VM
git clone https://github.com/<your-handle>/orchestnode.git
cd orchestnode

# Copy env template, fill in real values
cp .env.example .env
$EDITOR .env   # set N8N_DOMAIN, Supabase keys, Telegram bot, Stripe test, etc.

# Bring up queue-mode n8n + Redis + Caddy
docker compose pull
docker compose up -d
docker compose ps
docker compose logs -f n8n-main
```

Expected: `n8n-main` says `Editor is now accessible via: http://localhost:5678/`. Caddy will acquire a Let's Encrypt cert on first boot for `N8N_DOMAIN`.

## 6. Verify queue mode

```bash
docker compose exec n8n-main n8n --version
docker compose logs n8n-worker-1 | grep -i 'queue'
docker compose exec redis redis-cli PING   # → PONG
```

Inside the n8n UI:

1. Settings → Queue mode should show **Workers: 2**.
2. `http://<N8N_DOMAIN>/metrics` (Prometheus format) should respond with `n8n_*` counters.

## 7. Backups

Two patterns, both free:

| What | How | Where |
|---|---|---|
| n8n workflow JSON | `docker compose exec n8n-main n8n export:workflow --all --output=/backup/workflows-$(date +%F).zip` | Object Storage bucket (free 10 GB) |
| `.env` + Caddy config | `tar czf backups/config-$(date +%F).tgz .env infra/caddy` | Same bucket |
| Postgres | Supabase → Project Settings → Database → Backups (daily, free) | Supabase |

## 8. Tear-down / scale-up

| Action | Command |
|---|---|
| Stop stack | `docker compose stop` |
| Destroy stack | `docker compose down -v` |
| Add a worker | Edit `docker-compose.yml` → clone the `n8n-worker-1` service, change its hostname, `docker compose up -d --scale n8n-worker-1=4` |
| Update n8n image | `docker compose pull && docker compose up -d` |

## 9. Open questions / known free-tier limits

- **Capacity rotations**: Always Free ARM shape can be hard to grab. Keep retrying at off-peak hours (US East evenings).
- **Outbound bandwidth**: 10 TB / month. Easily enough for n8n webhooks.
- **Always Free VM lifetime**: Oracle reserves the right to reclaim idle Always Free instances. A nightly `docker compose ps | mail -s "alive" you@example.com` heartbeat is cheap insurance.
- **Swap**: 24 GB RAM is plenty for queue mode with 2 workers; 4+ workers benefit from a 4 GB swapfile (`sudo fallocate -l 4G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile`).
