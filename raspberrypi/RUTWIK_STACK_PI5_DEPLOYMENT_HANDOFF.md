# 🚀 Raspberry Pi 5 Host Implementation & Handoff Agreement
## Hosting Rutwik's Next.js Stack (`portfolio`, `music`, `talktodata`)

> **Document Purpose**: Authoritative host agreement, finalized implementation architecture, and input specification between the Pi 5 Operator and Rutwik's Claude session.  
> **Host Node**: Raspberry Pi 5 Model B (Broadcom BCM2712 4C @ 2.4GHz, 16 GB LPDDR4X RAM)  
> **Host Status**: 🟢 Approved for Production (14.0 GiB available memory headroom, load avg 0.00)  
> **Date**: November 14, 2026  

---

## 🏛️ 1. Host Architecture & Network Isolation Model

The proposed design has been **fully approved** by the Pi 5 host operator. The architecture enforces zero published host ports, protects existing host services (Pi-hole v6 FTL and Unbound), and creates an air-gapped network perimeter around `talktodata` to eliminate LAN SSRF vulnerability.

```mermaid
flowchart TD
    subgraph WAN["Public Internet & Visitors"]
        visitor["Visitors & iOS Music App"]
    end

    subgraph CF["Cloudflare Edge Network"]
        cf_edge["Cloudflare DNS, TLS & WAF<br/>(WAF Managed Challenge on /artist/*)"]
    end

    subgraph PI5["Raspberry Pi 5 Host (192.168.1.92)"]
        subgraph HOST_SERVICES["Protected Host Services (Native Systemd)"]
            pihole["Pi-hole v6 FTL<br/>Ports: 53 (DNS), 80/443 (Web Admin)"]
            unbound["Unbound Recursive DNS<br/>127.0.0.1:5335"]
        end

        subgraph DOCKER_STACK["Docker Compose: /home/rutwik-deploy/"]
            tunnel["cloudflared<br/>(Outbound Tunnel only)"]

            subgraph APP_NET["Network: rutwik_app_net (172.28.0.0/24)"]
                portfolio["portfolio<br/>Next.js 14 (:3000)"]
                music["music<br/>Next.js 14 (:3000)"]
                srh["srh (REST Proxy)<br/>hiett/serverless-redis-http (:8079)"]
                redis[("redis:7-alpine<br/>256MB maxmemory<br/>appendonly everysec")]
            end

            subgraph SANDBOX_NET["Network: rutwik_sandbox_net (172.28.1.0/24)"]
                talktodata["talktodata<br/>Next.js 16 (:3000)"]
            end
        end

        subgraph FIREWALL["Linux Kernel DOCKER-USER Chain"]
            drop_rule["iptables DROP:<br/>172.28.1.0/24 ➔ RFC1918 / LAN / Tailscale"]
        end
    end

    subgraph EXTERNAL["External Cloud Services"]
        r2[("Cloudflare R2<br/>Nightly Backup")]
        external_dbs["Remote Databases<br/>(Neon / AWS / Supabase)"]
    end

    visitor -->|HTTPS| cf_edge
    cf_edge <-->|Encrypted Outbound Tunnel| tunnel
    tunnel -->|rutwik.dev| portfolio
    tunnel -->|music.rutwik.dev| music
    tunnel -->|talktodata.rutwik.dev| talktodata

    portfolio -->|Upstash REST| srh
    music -->|Upstash REST| srh
    srh -->|RESP :6379| redis
    redis -.->|Nightly cron snapshot| r2

    talktodata -->|Outbound DB queries| drop_rule
    drop_rule -->|Internet Only| external_dbs
    drop_rule -.->|DROPPED / BLOCKED| HOST_SERVICES
```

---

## 📋 2. Approved Host Parameters & Operator Decisions

| Parameter | Host Specification | Technical Justification |
| :--- | :--- | :--- |
| **Port Exposure** | **`0` published host ports** | No `-p 80:80` or `-p 443:443`. Pi-hole v6 FTL owns host ports 80/443. All traffic arrives via outbound `cloudflared`. |
| **Redis Instance** | **Dedicated `redis:7-alpine`** | The Pi does not run Redis on bare metal. Rutwik gets a private container tuned to `maxmemory 256mb`, `volatile-ttl`, `appendonly yes`, `appendfsync everysec`. |
| **CPU Scheduling** | **Preemptible Docker Priority** | Host Pi-hole runs at `Nice=-10` / `OOMScoreAdjust=-1000`. Docker containers will receive default `cpu_shares` with hard ceilings. |
| **Storage Placement** | **MicroSD App Tier Only** | Rooted at `/home/rutwik-deploy/`. **Strictly NO bind-mounts** to `/mnt/media-storage` (cold 8TB SMR archive must remain in 0 RPM sleep). |
| **Log Rotation** | **Strict `json-file` Caps** | `max-size: 10m`, `max-file: 3` per container to prevent SD card wear. |
| **Build Architecture** | **Pre-built `linux/arm64` on GHCR** | No `docker build` on the Pi. GitHub Actions builds and pushes multi-arch images. The Pi only executes `pull` and `up -d`. |
| **LAN Security** | **Active Kernel Firewall Drop** | `rutwik_sandbox_net` (`172.28.1.0/24`) is blocked from `192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`, and `100.64.0.0/10`. |

### Hard Resource Quotas (`cgroups`)

```yaml
portfolio:    cpus: '1.0' | memory: 512M | cpu_shares: 512
music:        cpus: '1.0' | memory: 512M | cpu_shares: 512
talktodata:   cpus: '1.0' | memory: 512M | cpu_shares: 512
redis:        cpus: '0.5' | memory: 384M | cpu_shares: 256
srh:          cpus: '0.5' | memory: 128M | cpu_shares: 128
cloudflared:  cpus: '0.5' | memory: 128M | cpu_shares: 128
Total Stack:  3.5 Cores max burst | 2.17 GiB RAM hard ceiling (Out of 14 GiB available)
```

---

## 🔒 3. TalkToData LAN SSRF Mitigation Layer

Because TalkToData allows arbitrary user-supplied database hostnames, we apply a hard egress barrier directly in the Linux kernel before traffic leaves Docker:

```bash
# Executed on host to isolate talktodata subnet (172.28.1.0/24)
sudo iptables -I DOCKER-USER -s 172.28.1.0/24 -d 192.168.0.0/16 -j DROP
sudo iptables -I DOCKER-USER -s 172.28.1.0/24 -d 10.0.0.0/8 -j DROP
sudo iptables -I DOCKER-USER -s 172.28.1.0/24 -d 172.16.0.0/12 -j DROP
sudo iptables -I DOCKER-USER -s 172.28.1.0/24 -d 100.64.0.0/10 -j DROP
sudo iptables -I DOCKER-USER -s 172.28.1.0/24 -d 169.254.0.0/16 -j DROP
sudo iptables -I DOCKER-USER -s 172.28.1.0/24 -d 127.0.0.0/8 -j DROP
```
*TalkToData can freely resolve and query public cloud databases (AWS RDS, Neon, Supabase, GCP), but any connection attempt to the home router, Pi-hole, NAS, or other LAN nodes will be immediately dropped by the host kernel.*

---

## 📦 4. Final Host Docker Compose Manifest

This file will be deployed on the Pi at `/home/rutwik-deploy/docker-compose.yml`:

```yaml
version: '3.8'

networks:
  rutwik_app_net:
    external: true
  rutwik_sandbox_net:
    external: true

services:
  # ==========================================
  # 1. INGRESS: Cloudflare Outbound Tunnel
  # ==========================================
  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: rutwik_cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run --token ${TUNNEL_TOKEN}
    networks:
      - rutwik_app_net
      - rutwik_sandbox_net
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 128M
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  # ==========================================
  # 2. DATA TIER: Dedicated Redis + REST Proxy
  # ==========================================
  redis:
    image: redis:8-alpine
    container_name: rutwik_redis
    restart: unless-stopped
    command: >
      redis-server
      --maxmemory 256mb
      --maxmemory-policy volatile-ttl
      --appendonly yes
      --appendfsync everysec
      --save 900 1
      --save 300 10
      --requirepass ${REDIS_PASSWORD}
    volumes:
      - ./data/redis:/data
    networks:
      - rutwik_app_net
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 384M
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  srh:
    image: hiett/serverless-redis-http:latest
    container_name: rutwik_srh
    restart: unless-stopped
    environment:
      - SRH_MODE=env
      - SRH_TOKEN=${SRH_TOKEN}
      - SRH_CONNECTION_STRING=redis://:${REDIS_PASSWORD}@redis:6379
    depends_on:
      - redis
    networks:
      - rutwik_app_net
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 128M
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  # ==========================================
  # 3. APPLICATIONS: Next.js Containers
  # ==========================================
  portfolio:
    image: ghcr.io/${GHCR_USER}/portfolio:${PORTFOLIO_TAG:-latest}
    container_name: rutwik_portfolio
    restart: unless-stopped
    env_file: ./env/portfolio.env
    environment:
      - PORT=3000
      - KV_REST_API_URL=http://srh:80
      - KV_REST_API_TOKEN=${SRH_TOKEN}
    depends_on:
      - srh
    networks:
      - rutwik_app_net
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  music:
    image: ghcr.io/${GHCR_USER}/music:${MUSIC_TAG:-latest}
    container_name: rutwik_music
    restart: unless-stopped
    env_file: ./env/music.env
    environment:
      - PORT=3000
      - KV_REST_API_URL=http://srh:80
      - KV_REST_API_TOKEN=${SRH_TOKEN}
    depends_on:
      - srh
    networks:
      - rutwik_app_net
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  talktodata:
    image: ghcr.io/${GHCR_USER}/talktodata:${TALKTODATA_TAG:-latest}
    container_name: rutwik_talktodata
    restart: unless-stopped
    env_file: ./env/talktodata.env
    environment:
      - PORT=3000
    networks:
      - rutwik_sandbox_net
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 512M
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

---

## 📥 5. Required Input Specification (For Rutwik's Claude Session)

To proceed with deployment, Rutwik's Claude session should prepare and return the following **5 concrete deliverables**:

### 1. Cloudflare Tunnel Configuration & Token
* Create a Tunnel in Cloudflare Zero Trust (e.g. named `rutwik-pi5-tunnel`).
* Configure the public ingress hostnames inside Cloudflare dashboard:
  * `rutwik.dev` $\to$ `http://portfolio:3000`
  * `music.rutwik.dev` $\to$ `http://music:3000`
  * `talktodata.rutwik.dev` (or chosen subdomain) $\to$ `http://talktodata:3000`
* Confirm the WAF rate limit / Managed Challenge rule is configured for:
  * URI Path matching: `music.rutwik.dev/artist/*`
* Provide the `TUNNEL_TOKEN` string.

### 2. GHCR Pre-Built Container Images (`linux/arm64`)
* Multi-architecture or native `linux/arm64` image tags built via GitHub Actions:
  * `ghcr.io/<org>/portfolio:<tag>`
  * `ghcr.io/<org>/music:<tag>`
  * `ghcr.io/<org>/talktodata:<tag>`
* If the packages are private, supply a read-only GitHub Personal Access Token (`read:packages`) so the Pi can authenticate: `echo $GHCR_TOKEN | docker login ghcr.io -u <username> --password-stdin`.

### 3. Upstash RDB Data Export
* Export the live RDB file from the Upstash console.
* File will be placed on the Pi at `/home/rutwik-deploy/data/redis/dump.rdb` prior to first launch.
* Clarify the merge preference for overlapping daily `an:d:*` counters if applicable.

### 4. Secret Environment & Zero-Transmission CI/CD Protocol (Approach 2)

> **Zero-Plaintext Policy**: Rutwik does **not** need to paste or expose his API keys, database credentials, or Google OAuth secrets in chat, email, or tickets.  
> 
> The host provisions a locked-down deploy user (`rutwik-deploy`) with restricted sudo rights limited strictly to managing his own `docker-compose.yml`.

#### 1. Host User Provisioning (Run by Host Operator)
```bash
# 1. Create scoped user
sudo adduser --disabled-password --gecos "" rutwik-deploy

# 2. Grant scoped sudo permissions ONLY for his compose file
sudo tee /etc/sudoers.d/rutwik-deploy << 'EOF'
rutwik-deploy ALL=(root) NOPASSWD: /usr/bin/docker compose -f /home/rutwik-deploy/docker-compose.yml *
rutwik-deploy ALL=(root) NOPASSWD: /usr/bin/docker compose -f /home/rutwik-deploy/docker-compose.yaml *
EOF
sudo chmod 440 /etc/sudoers.d/rutwik-deploy
```

#### 2. Direct Private Secrets Ingestion
Rutwik provides his SSH public key (`id_ed25519.pub`). The host adds it to `/home/rutwik-deploy/.ssh/authorized_keys`.
Rutwik SSHes directly (or via GitHub Actions) to create his `.env` files with `chmod 600`:

```bash
# Rutwik logs in directly via SSH:
ssh rutwik-deploy@192.168.1.92  # (or over Tailscale / Cloudflare Access SSH)

# Creates his isolated env directory:
mkdir -p /home/rutwik-deploy/env
nano /home/rutwik-deploy/env/portfolio.env
nano /home/rutwik-deploy/env/music.env
nano /home/rutwik-deploy/env/talktodata.env
nano /home/rutwik-deploy/.env
chmod 600 /home/rutwik-deploy/env/* /home/rutwik-deploy/.env
```

#### 3. GitHub Actions Continuous Deployment Workflow
Rutwik can add this workflow to his GitHub repository (`.github/workflows/deploy.yml`) to achieve automated push-to-deploy without exposing secrets:

```yaml
name: Deploy Stack to Pi 5
on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.PI5_HOST }}
          username: rutwik-deploy
          key: ${{ secrets.PI5_SSH_PRIVATE_KEY }}
          script: |
            cd /home/rutwik-deploy
            sudo /usr/bin/docker compose pull
            sudo /usr/bin/docker compose up -d --remove-orphans
```

#### Secret Environment File Values
The 4 files Rutwik populates directly in `/home/rutwik-deploy/`:

#### `portfolio.env`
```env
ANTHROPIC_API_KEY=
GROQ_API_KEY=
GITHUB_TOKEN=
RESEND_API_KEY=
CONTACT_EMAIL=
VISITOR_HASH_SALT=
```

#### `music.env`
```env
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
NEXTAUTH_SECRET=
NEXTAUTH_URL=https://music.rutwik.dev
OWNER_EMAILS=
YOUTUBE_API_KEY=
YOUTUBE_API_REFERER=
```

#### `talktodata.env`
```env
GROQ_API_KEY=
SESSION_SECRET=
DEMO_DB_HOST=
DEMO_DB_PORT=
DEMO_DB_NAME=
DEMO_DB_USER=
DEMO_DB_PASSWORD=
```

#### Stack Secrets (`.env` root)
```env
TUNNEL_TOKEN=
REDIS_PASSWORD=
SRH_TOKEN=
GHCR_USER=
```

### 5. TalkToData Destination Confirmation
* Confirm that `DEMO_DB_HOST` points to a public FQDN or external cloud IP (e.g. AWS RDS, Neon, Supabase) and **does not rely on any local RFC1918 LAN IP**, verifying compatibility with our `DOCKER-USER` firewall drop rule.

---

## 🚦 6. Staged Rollout & Verification Checklist

```
[ ] Phase 1: Host Directory & Firewall Staging
    └── mkdir -p /home/rutwik-deploy/{data/redis,env} (chmod 700)
    └── Apply DOCKER-USER iptables drop rules for 172.28.1.0/24

[ ] Phase 2: Seed Redis & Launch Data Layer
    └── Place dump.rdb into data/redis/
    └── docker compose up -d redis srh
    └── Verify: redis-cli -a $REDIS_PASSWORD ping -> PONG
    └── Verify: curl -H "Authorization: Bearer $SRH_TOKEN" http://localhost:8079/get/some_key

[ ] Phase 3: Launch Cloudflare Tunnel
    └── docker compose up -d cloudflared
    └── Verify in Cloudflare Zero Trust: Tunnel status shows "HEALTHY"

[ ] Phase 4: Staged Application Launch
    └── docker compose up -d portfolio -> verify rutwik.dev
    └── docker compose up -d music -> verify music.rutwik.dev & iOS client playback
    └── docker compose up -d talktodata -> verify talktodata subdomain

[ ] Phase 5: Verification & Safety Sign-off
    └── Test talktodata LAN probe: attempt connecting to 192.168.1.92 -> must TIMEOUT/DROP
    └── Verify Pi-hole DNS query latency: must remain <15ms
    └── Verify Pi 5 CPU & temperature: must remain <55°C
```

*This handoff document is finalized, host-approved, and ready to be delivered to Rutwik.*

---

## 🛡️ 7. WarmReach Stack & Sandbox Network (`warmreach_net`)

On November 21, 2026, Rutwik requested the addition of `warmreach` (Next.js web application + scheduled email sender), `warmreach-db` (PostgreSQL 17), and `warmreach-backup` (nightly Postgres dump).

### Network Architecture & Perimeter Isolation
1. **Dedicated Network**: `warmreach_net` (`172.28.2.0/24`) is an external bridge network created on the host.
2. **Ingress**: `rutwik_cloudflared` is attached to `warmreach_net` to route inbound traffic from `https://warmreach.rutwik.dev` directly to `http://warmreach:3000`.
3. **Cross-App Isolation**:
   - `talktodata` is attached strictly to `rutwik_sandbox_net` (`172.28.1.0/24`).
   - `portfolio`, `music`, `srh`, and `redis` are attached strictly to `rutwik_app_net` (`172.28.0.0/24`).
   - `warmreach`, `warmreach-db`, and `warmreach-backup` are attached strictly to `warmreach_net` (`172.28.2.0/24`).
   - No application can communicate across these subnets.
4. **Firewall Defense (`rutwik-sandbox-firewall.service`)**:
   - `DOCKER-USER`: Permits intra-subnet communication on `172.28.2.0/24` (app <-> db <-> backup) while dropping all forwarded egress packets to private RFC1918 / LAN networks (`192.168.0.0/16`, `10.0.0.0/8`, `172.16.0.0/12`, `100.64.0.0/10`, `169.254.0.0/16`, `127.0.0.0/8`).
   - `INPUT`: Hard kernel drops on incoming packets from `172.28.2.0/24` destined for the Pi 5 host itself, protecting SSH (:22), Pi-hole DNS (:53), and web admin (:80/:443).

### Resources & Quotas
- `warmreach`: `cpus: '1.5'`, `memory: 1G` (with in-app `NODE_OPTIONS=--max-old-space-size=768`)
- `warmreach-db`: `cpus: '1.0'`, `memory: 512M` (`shared_buffers=128MB`, `max_connections=30`)
- `warmreach-backup`: `cpus: '0.5'`, `memory: 256M`

### Volumes & File Permissions
- Named Volumes: `warmreach-db`, `warmreach-data`, `warmreach-credentials`, `warmreach-cache`.
- Host Backup Directory: `/home/rutwik-deploy/backups/warmreach` is configured with `chmod 2770` and `chown rutwik-deploy:rutwik-deploy`. Since `warmreach-backup` runs as `user: 1000:1002`, the setgid bit ensures new backup dumps inherit group `1002` (`rutwik-deploy`) with group-write access, enabling Rutwik to inspect and pull dumps over SSH.
- Backup Script Placeholder: `/home/rutwik-deploy/backup.sh` is initialized as a regular executable file (`chmod 755`, owned by `rutwik-deploy`) so Docker does not mount it as an empty directory upon initial startup.

---

## 🔒 8. Sudo Access Hardening & Host Privileges Lockdown

To eliminate the risk of privilege escalation or accidental host mutation:
1. **Direct Docker Sudo Revocation**: The wildcard `/usr/bin/docker compose *` sudo rule was completely removed from `/etc/sudoers.d/rutwik-deploy`.
2. **Validated Wrapper (`/usr/local/bin/rutwik-compose`)**:
   - Subcommand whitelist: `pull`, `up`, `ps`, `images`, `logs`, `restart`, `stop`, `down`, `exec`, `config`.
   - Prohibited flags: `-v`, `--volume`, `--privileged`, `--user` (strictly blocked to prevent injecting host filesystems or escalating container privileges).
   - Prohibited subcommands: `run`, `cp`, `build`, etc.
3. **Compose File Immutability**:
   - `/home/rutwik-deploy/docker-compose.yml` ownership is locked to `root:rutwik-deploy` with permissions `644`.
   - Rutwik controls image versions, tags, and environment variables exclusively through `/home/rutwik-deploy/.env` and `/home/rutwik-deploy/env/*.env`.
