# 🖥️ Hardware Inventory & Systems Status — Single Source of Truth

> **Context**: Master inventory of all physical computing nodes, storage drives, network interfaces, and running software services across the home lab ecosystem.  
> **Last Verified**: 2026-08-28 10:05 PDT  
> **Status**: 🟢 **All Production Systems Healthy & Synchronized (100% High-Availability Architecture)**  

---

## 🏗️ 1. Physical Hardware Inventory

| Specification | Node 1: UGREEN DXP2800 NAS | Node 2: Raspberry Pi 5 (16GB) | Node 3: GEEKOM IT13 Max | Node 4: OrigiMagic Aurora A3 |
| :--- | :--- | :--- | :--- | :--- |
| **Processor (CPU)** | Intel N100 (4C/4T, ≤3.4GHz) | Broadcom BCM2712 (4C @ 2.4GHz) | Intel Core Ultra 9 185H (16C/22T) | AMD Ryzen 7 8745HS (8C/16T, ≤4.9GHz Zen 4) |
| **GPU / Transcoding** | Intel UHD 24EU QuickSync | VideoCore VII (Display only) | Intel Arc 8 Xe-Cores iGPU + NPU | AMD Radeon 780M (RDNA 3, 12 CUs) |
| **System Memory (RAM)** | 8 GB DDR5 | 16 GB LPDDR4X | **32 GB DDR5 (Dual-Channel 4800 MT/s)** | **16 GB DDR5 (SODIMM 4800 MT/s, 15.1GB usable)** |
| **Primary Storage** | 10TB Seagate IronWolf (CMR) | 128GB MicroSD (101GB Free / 10%) | 1TB Gen4 NVMe PCIe SSD (861GB Free, 0% Wear, 40°C) | 1TB Gen4 NVMe PCIe SSD (816GB Free) |
| **High-Speed Solid-State Tier** | 4TB WD_BLACK SN850X (NVMe) | N/A | 1TB Gen4 NVMe PCIe SSD | 1TB Gen4 NVMe PCIe SSD |
| **Attached Secondary Storage** | N/A (Decoupled to Pi 5) | 8TB Seagate Expansion (SMR) | N/A | N/A |
| **Physical M.2 / RAM Layout** | M.2 Slots: Inside HDD Trays | Bottom Hatch: SODIMM RAM Slot | Dual M.2 PCIe / Dual SODIMM Slots | Dual M.2 PCIe / Dual SODIMM Slots |
| **SMR Drive Status** | N/A (Decoupled to Pi 5) | 🟢 MOUNTED (`/mnt/media-storage`) | N/A | N/A |
| **Network Interface** | 2.5 Gigabit Ethernet (2.5GbE) | 1GbE (`eth0` default) + Wi-Fi 5 | Wi-Fi 6E/7 + 2.5GbE LAN | Wi-Fi 6E/7 + 2.5GbE LAN |
| **Local IP Address** | `192.168.1.80` | `192.168.1.116` (`eth0`) / `.92` | `192.168.1.155` (`it13_max.lan`) | `192.168.1.111` (`aurora.lan`) |
| **Tailscale Node Name** | Subnet Routed (`.80`) | `pi5-media-nas` (`100.68.196.14`)| `it13-max-compute` (Dedicated Inference) | `aurora-app-host` (Services Host) |
| **Operating System** | UGOS Pro (Debian 12 Kernel) | Raspberry Pi OS (Debian 13) | Ubuntu Server 26.04.1 LTS (Kernel 7.0) | Ubuntu Server 26.04.1 LTS (Kernel 7.0) |
| **SSH Session Pipeline** | ControlMaster (<25ms pipe) | ControlMaster (<25ms pipe) | ControlMaster (<25ms pipe) | ControlMaster (<25ms pipe) |

---

## 💾 2. Storage Drive Architecture

### Drive 1: 10TB Seagate IronWolf CMR (`ST10000VN000`)
* **Location**: UGREEN NAS Bay 1 (`/volume1`)
* **Filesystem**: Btrfs (~9.1 TiB usable, ~8.1 TiB Free)
* **Role**: Bulk cold media tier (Plex Movies, TV Shows, raw photo archives, Time Machine backups). Configured for deep sleep / 0 RPM hibernation without USB polling interference.

### Drive 2: 4TB WD_BLACK SN850X NVMe PCIe 4.0 SSD (`WDS400T2X0E`)
* **Location**: Internal M.2 Slot 1 (`/volume2` - 3.7 TiB Free)
* **Endurance Rating**: **2,400 TBW** (33.2 GB written = 0.0013% used; ~6,575-year lifespan)
* **Role**: High-speed 24/7 Hot Application Tier (`/volume2/@docker` + `/volume2/docker`). Hosts Docker engine, SQLite databases (Pi-hole, *Arr, Vaultwarden, Plex metadata), NVMe media inbox drop-point for ReDroid (`/volume2/docker/redroid/inbox`), and snapshot archives (ReDroid container stack migrated to Aurora A3).

### Drive 3: 8TB Seagate Expansion SMR (`STKR8000400` / `ST8000DM004`)
* **Location**: Connected to Raspberry Pi 5 USB 3.0 port (`/dev/sda2`)
* **Filesystem**: exFAT (7.3 TiB usable, 6.3 TiB Free, 14% used)
* **Mount Point (Pi 5)**: `/mnt/media-storage`
* **Mount Configuration (Pi 5)**: `UUID=6217-BF12 /mnt/media-storage exfat rw,nofail,noatime,uid=1000,gid=1000,errors=remount-ro 0 0` in `/etc/fstab`
* **Spindown Policy**: 🟢 **15-Minute Standby Spindown** enforced by `/etc/udev/rules.d/69-smr-spindown.rules` (`hdparm -S 180`). Drive rests at 0 RPM (<0.5W, ~26°C–28°C) during idle periods to prevent bearing thermal breakdown.
* **Network Export (Pi 5)**: Containerized Samba (SMB3) service (`crazymax/samba`, Zero Host Mutation) binding to `192.168.1.116:445` and `192.168.1.92:445`. Restricted to LAN subnet and NAS IP.
* **NAS Client Mount**: 🟢 **ACTIVE / MOUNTED** at `/mnt/smr-archive` via `/sbin/mount.cifs` and symlinked at `/volume1/data/smr-archive`.
* **NAS Persistent Automation**: Managed via systemd service `pi5-smr-mount.service` with root credentials file `/etc/samba/pi5-smr.cred`.
* **Archival Synchronization**: Automated via `/volume2/docker/backups/sync_to_smr_archive.sh` with `--bwlimit=60000` (60MB/s) sequential I/O throttling to protect SMR write performance.
* **Decoupling Benefit**: Offloads all SMR drive latency, write cliffs, and USB polling from the UGREEN NAS, allowing the NAS to operate purely with NVMe + CMR SATA while the 16GB RAM Pi 5 handles cold media ingestion, secondary backups, and offline RAG pipelines.

### Drive 4: 1TB PCIe 4.0 NVMe SSD (Internal)
* **Location**: GEEKOM IT13 Max internal M.2 NVMe slot (`/dev/nvme0n1`)
* **Filesystem**: `ext4` on LVM (`/dev/mapper/ubuntu--vg-ubuntu--lv`, Ubuntu Server 26.04.1)
* **Role**: High-speed dedicated AI model weight storage (`/home/deepshah08/models`), local Git projects (`workspace/projects`), and Docker runtime.
* **SMART Health & Endurance**: Model `WPBSN4M8-1TGP`, 40°C, 100% available spare, 0% wear, 1.22 TB lifetime written / 600 TBW warranty rating (99.8% lifespan remaining, 0 active swap thrashing).

---

## 🚀 3. Live Services Status by Host

### A. Systems Hosted on UGREEN DXP2800 (`192.168.1.80`)

| Service | Port | Endpoint | Status | Verified Functionality |
| :--- | :--- | :--- | :--- | :--- |
| **Plex Media Server** | `32400` | [http://192.168.1.80:32400/web](http://192.168.1.80:32400/web) | 🟢 **Production** | Hardware transcoding via Intel QuickSync (`/dev/dri/renderD128`) |
| **Prowlarr** | `9696` | [http://192.168.1.80:9696](http://192.168.1.80:9696) | 🟢 **Production** | Indexer hub auto-syncing 1337x, Nyaa, TPB, YTS to Radarr/Sonarr |
| **Radarr** | `7878` | [http://192.168.1.80:7878](http://192.168.1.80:7878) | 🟢 **Production** | Movies automation with Hindi (+500) & Dual Audio (+400) scoring |
| **Sonarr** | `8989` | [http://192.168.1.80:8989](http://192.168.1.80:8989) | 🟢 **Production** | TV Shows automation with Hindi & Dual Audio scoring rules |
| **qBittorrent** | `8080` | [http://192.168.1.80:8080](http://192.168.1.80:8080) | 🟢 **Production** | Direct SATA I/O (Port `6881` P2P, default user `admin`) |
| **Bazarr** | `6767` | [http://192.168.1.80:6767](http://192.168.1.80:6767) | 🟢 **Production** | Subtitle automation and multi-language synchronization |
| **Overseerr** | `5055` | [http://192.168.1.80:5055](http://192.168.1.80:5055) | 🟢 **Production** | Media discovery & user request portal |
| **Tautulli** | `8181` | [http://192.168.1.80:8181](http://192.168.1.80:8181) | 🟢 **Production** | Stream telemetry & Intel GPU hardware transcode verification |
| **Secondary Pi-hole** | `53`, `8089`| [http://192.168.1.80:8089/admin](http://192.168.1.80:8089/admin)| 🟢 **Production** | High-availability failover DNS (309,418 blocked domains) |
| **Vaultwarden** | `8085`, `3012`| [http://192.168.1.80:8085](http://192.168.1.80:8085) | 🟢 **Production** | Encrypted Bitwarden password manager for Deep & Pranali |
| **Homepage Dashboard**| `3000` | [http://192.168.1.80:3000](http://192.168.1.80:3000) | 🟢 **Production** | Unified single-pane homelab dashboard with live widgets |
| **macOS SMB3 Sharing** | `445` | `smb://192.168.1.80` | 🟢 **Production** | High-speed Finder drag-and-drop (`personal_folder`, `data`, `DP`) |
| **OpenClaw AI Gateway** | `18799`| [http://192.168.1.80:18799](http://192.168.1.80:18799)| ⏸️ **Standby** | Multi-channel AI agent & personal automation gateway (Paused) |
| **Calibre-Web** | `8083` | [http://192.168.1.80:8083](http://192.168.1.80:8083) | 🟢 **Production** | Digital Bookshelf, in-browser reader, and OPDS wireless catalog |
| **Shelfmark** | `8084` | [http://192.168.1.80:8084](http://192.168.1.80:8084) | 🟢 **Production** | Book search, multi-source request hub (Prowlarr/Torrents, Anna's Archive, LibGen) |
| **UGREEN Photos AI** | `9999` | Native UGOS App | 🟢 **Production** | Hardware-accelerated AI face/scene recognition & mobile backup |
| **UGREEN Online Office**| `9999` | Native UGOS App | 🟢 **Production** | Collaborative OnlyOffice editor for Word, Excel, PowerPoint |

---

### B. Systems Hosted on Raspberry Pi 5 (`192.168.1.92`)

| Service | Port | Endpoint | Status | Verified Functionality |
| :--- | :--- | :--- | :--- | :--- |
| **Primary Pi-hole v6 FTL**| `53`, `80`, `443`| [http://192.168.1.92/admin](http://192.168.1.92/admin)| 🟢 **Production** | Primary whole-home DNS ad-blocker & 24h DHCP server |
| **Unbound Recursive DNS** | `5335` (Local) | `127.0.0.1#5335` | 🟢 **Production** | 192MB In-Memory recursive root DNS with DNSSEC validation |
| **Tailscale Subnet Router**| WireGuard | `100.68.196.14` | 🟢 **Production** | Subnet gateway advertising `192.168.1.0/24` to remote devices |
| **Headless Agent Review Worker**| Daemon | `projects/18-agent-worker` | 🟢 **Production** | Autonomous 24/7 background PR review & pytest worker |
| **TripDrop Staging Portal**| `8088` | [http://192.168.1.92:8088](http://192.168.1.92:8088) | 🟢 **Production** | FastAPI chunked drag-and-drop ingestion with mDNS |
| **Stirling-PDF Suite** | `8083` | [http://192.168.1.92:8083](http://192.168.1.92:8083) | 🟢 **Production** | Dockerized offline PDF transformation and OCR suite |
| **n8n Automation Engine** | `5678` | [http://192.168.1.92:5678](http://192.168.1.92:5678) | 🟢 **Production** | Self-hosted workflow automation & alert webhooks |
| **Dead Man's Switch** | Daemon | `projects/11-deadmans-switch` | 🟢 **Production** | Shamir's Secret Sharing ($M_{521}$) contingency key vault |
| **Cold SMR Media Archive** | Filesystem | `/mnt/media-storage` | 🟢 **Production** | 8TB Seagate Expansion SMR mounted read-only (`ro,nofail,noatime`) |

---

### C. Systems Hosted on GEEKOM IT13 Max (`192.168.1.155`)

> **Node Role**: Dedicated 24/7 Coding LLM Inference Engine & Autonomous Agent Runner (861 GB Gen4 NVMe free, 0% wear, compute stack migrated to Aurora A3).

| Service | Port | Endpoint | Status | Verified Functionality |
| :--- | :--- | :--- | :--- | :--- |
| **OpenSSH Management** | `22` | `ssh deepshah08@192.168.1.155` | 🟢 **Production** | Port 22 OpenSSH server daemon (ControlMaster persistent target) |
| **LLM Inference Engine** | `8000` | `http://192.168.1.155:8000` | 🟢 **Production** | `llm-engine.service` (`llama-b13358`) running `Qwen3.6-35B-A3B-IQ3_M.gguf` with **65,536 (64k) `q8_0` KV context**, Flash Attention 2 (`-fa on`), pinned CPU cores 0-17 (`-t 18`), bounded reasoning (`--reasoning-budget 250`), ~18 GiB resident RAM, 12.0 GiB available, 0 swap paging |
| **Autonomous Agent Daemon** | Daemon | `/home/deepshah08/workspace/tasks/pending` | 🟢 **Production** | `unattended-agent.service` running native Rust daemon `unattended-agent-rs` (2.0 MiB RAM), kernel `inotify` queue, ephemeral `/dev/shm` tmpfs builds, failed-artifact preservation, zero NVMe churn |
| **Agent Factory & MCP Stack** | CLI / Stdio | `/home/deepshah08/workspace/agent_factory_env` | 🟢 **Production** | Multi-file DAG orchestrator (`run_factory.py`), `18` MCP tools (`keenable`, `gemini-architect`, `code-rag`), `10` skills, `verify_gates` (`AST`, `anti-churn`, `pytest`, `ruff`), mandatory closed-loop `gemini_review` + `distill_traces.jsonl` (`11/11` tests passing) |
| **SearXNG Search Container** | `8888` (Loopback) | `http://127.0.0.1:8888` | 🟢 **Production** | `it13-searxng` Docker (`--memory=256m`), JSON multi-engine search backend for `agent_factory_env` + `trafilatura`/PDF/OCR extraction |

---

### D. Systems Hosted on OrigiMagic Aurora A3 (`192.168.1.111`)

> **Node Role**: Primary Homelab Compute & Services Host (AMD Ryzen 7 8745HS Zen 4 8C/16T, 16GB DDR5, 1TB Gen4 NVMe).

| Service | Port | Endpoint | Status | Verified Functionality |
| :--- | :--- | :--- | :--- | :--- |
| **Caddy HTTPS Gateway** | `443`, `8443`, `8444` | [https://192.168.1.111/](https://192.168.1.111/) | 🟢 **Production** | Internal TLS gateway routing to API, Paperless, and Changedetection |
| **FastAPI Knowledge API** | `8080` (Internal) | `http://127.0.0.1:8080` | 🟢 **Production** | Document indexing, HeyPocket ingress, RAG search & dispatch |
| **Paperless-ngx Web** | `8443` | [https://192.168.1.111:8443](https://192.168.1.111:8443) | 🟢 **Production** | Granian ASGI runner, document archive, OCR, web UI |
| **Paperless PostgreSQL** | `5432` (Internal) | `paperless-postgres:5432` | 🟢 **Production** | Pinned digest `postgres@sha256:a3b7...`, isolated network |
| **Paperless Redis** | `6379` (Internal) | `paperless-redis:6379` | 🟢 **Production** | Pinned digest `redis@sha256:c6eab...`, AOF persistence |
| **Changedetection.io** | `8444` | [https://192.168.1.111:8444](https://192.168.1.111:8444) | 🟢 **Production** | Web monitoring daemon behind Caddy basic authentication |
| **Squid Fetch Proxy** | `3128` (Internal) | `fetch-proxy:3128` | 🟢 **Production** | Domain-whitelisted Squid HTTP proxy with disabled IPv6 |
| **Qdrant Vector Database** | `6333` | `http://127.0.0.1:6333` | 🟢 **Production** | Vector embeddings storage (`homelab_bge_small_v1`) |
| **IT13 Single-Heavy Worker**| Systemd Daemon | `it13-worker.service` | 🟢 **Production** | Bounded systemd slice (`it13-heavy.slice`, MemoryMax=8G), CPUAffinity 8-15 |
| **Virtual Pixel 1 (Sailfish)** | `5555` (ADB) | `127.0.0.1:5555` | 🟢 **Production** | Containerized Google Photos Digital Twin (`redroid-pixel1`), 64-bit patched `libcutils.so`, AMD Radeon 780M GPU (`renderD128`), `/dev/binderfs` |
| **ReDroid Inotify Scanner** | Systemd Daemon | `redroid-photo-scanner.service` | 🟢 **Production** | Inotify watcher daemon ingesting `/opt/redroid/inbox` into Android DCIM gallery |
| **ReDroid Daily Batch Worker** | Systemd Timer | `redroid-daily-uploader.timer` | 🟢 **Production** | Daily automated cross-host pipeline (`03:30 UTC`): Disk (NAS) $\to$ RAM (NAS) $\to$ RAM (Aurora `/dev/shm`) $\to$ Multi-threaded verification $\to$ Google Photos Cloud $\to$ SQLite WAL consensus |

---

## ⚖️ 4. Decoupled Architecture & Independent Scaling

> **Authoritative Memory & Swap Audit**: See [storage/NVME_SWAP_AND_MEMORY_TIERING_AUDIT.md](storage/NVME_SWAP_AND_MEMORY_TIERING_AUDIT.md) for live telemetry and wear projections across all 4 nodes.

```text
┌──────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                    4-TIER INDEPENDENT ASYMMETRIC SCALING MODEL                                   │
├────────────────────────────┬─────────────────────────────┬─────────────────────────────┬─────────────────────────┤
│ Node 1: UGREEN NAS (.80)   │ Node 2: Raspberry Pi 5 (.92)│ Node 3: GEEKOM IT13 Max(.155│ Node 4: Aurora A3 (.111)│
├────────────────────────────┼─────────────────────────────┼─────────────────────────────┼─────────────────────────┤
│ • Pure Storage Tiering:    │ • Network & DNS Authority:  │ • Dedicated Compute & AI:   │ • Services & Media Host:│
│   - NVMe (/volume2): Docker│   - Pi-hole v6 Primary FTL  │   - Core Ultra 9 185H (16C) │   - Ryzen 7 8745HS (16T)│
│   - CMR SATA (/volume1):   │   - Unbound Root Recursive  │   - Arc 8 Xe-Cores iGPU     │   - 16GB DDR5 + 1TB NVMe│
│     Mass Media (0 RPM)     │   - Authoritative DHCP Opt 6│   - 32GB DDR5 (18.6GB mlock)│   - Radeon 780M GPU     │
│ • Zero USB polling wakeups │ • Strict SLO Protection:    │ • Zero Throttle AI:         │ • ReDroid Digital Twin  │
│ • QuickSync Transcoding    │   - Nice=15 / CPUQuota=50%  │   - Qwen3.6-35B-A3B locked  │ • Ephemeral /dev/shm    │
│ • 2.5GbE Dedicated LAN     │   - Decoupled from heavy AI │   - Unattended agent daemon │   RAM-disk staging      │
│ • High-Availability DNS #2 │ • Attached 8TB SMR Archive  │ • vm.swappiness = 10        │ • vm.swappiness = 10    │
│ • 100% zram (0 NVMe swap)  │ • 100% zram (0 SMR/SD swap) │ • 2.5GbE Dedicated LAN      │ • Wi-Fi 6E (52-75 MB/s) │
└────────────────────────────┴─────────────────────────────┴─────────────────────────────┴─────────────────────────┘
```

### Key Scaling Principles:
1. **SLO & Network Blast-Radius Shielding**: Whole-home DNS/DHCP on the Raspberry Pi 5 is completely insulated from CPU starvation. Heavy inference (LLMs, agents) is decoupled onto the IT13 Max.
2. **Actuator & Spindown Isolation**: The UGREEN NAS is completely freed from external USB disk controllers. The 10TB Seagate IronWolf CMR drive stays in 0 RPM deep hibernation undisturbed.
3. **Compute Specialization**:
   - **Pi 5 (16GB RAM)**: Network gatekeeper, recursive DNS, lightweight background orchestration, and cold SMR archiving.
   - **NAS (Intel N100 + QuickSync)**: Low-latency NVMe transactions, 4K QuickSync hardware media streaming, and native file sharing.
   - **IT13 Max (Intel Core Ultra 9 185H + Arc)**: Unthrottled local AI inference, OpenVINO acceleration, continuous container workloads, and automated builds.
   - **Aurora A3 (AMD Ryzen 7 8745HS + 780M)**: Media virtualization, multi-threaded cross-host ingest pipelines, and production web services.
4. **Zero NVMe Swap Wear & Memory Tiering**:
   - Storage appliances (NAS, Pi 5) run strictly in-RAM compressed swap (`zram`), producing **0 bytes of swap wear** on SSDs or flash media.
   - Compute nodes (IT13 Max, Aurora A3) enforce **`vm.swappiness = 10`**, strictly preserving NVMe endurance ($<0.33\%$ lifetime wear across all nodes).
   - Ingress media staging uses POSIX tmpfs RAM disks (`/dev/shm`), ensuring zero write amplification on host NVMe drives.

---

## 🛠️ 5. Portable Diagnostic & RF Tooling Inventory

| Device | Model & UID | Firmware | Primary Storage | Role & Interface | Documentation Link |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Flipper Zero** | `Epriesol` (UID: `58688D0127E18000`, HW Ver 15) | Release 1.4.3 (Radio: 1.20.0 light) | 32GB MicroSD (FAT32, ~29.7 GiB, 1-bit SPI) | Sub-GHz, NFC (Mifare), RFID (125kHz), IR universal remotes, BadUSB audits (`/dev/cu.usbmodemflip_Epriesol1`) | [flipper_zero/README.md](hardware_and_diagnostics/flipper_zero/README.md) |


