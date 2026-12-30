# 🗺️ Master Project Roadmap & Execution Queue

A persistent, cross-session Single Source of Truth (SoT) tracking active, completed, and verified projects across the home lab, autonomous agent swarm, Raspberry Pi 5, UGREEN NAS, and local AI pipelines.

---

## 🌟 Master Status Overview

| # | Project Name | Domain / Target | Status | Primary Interface / Ports | Test Suite & Docs |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | **Offline Socratic Tutor** | RAG / Education | 🟢 Production | Local RAG Pipeline (Ollama + NetworkX) | 4/4 Tests Passing ([Docs](raspberrypi/offline_tutor/README.md)) |
| **02** | **Git-Backed Second Brain** | PKM / Documentation | 🟢 Production | Gitea + Obsidian Webhook + ChromaDB | 3/3 Tests Passing ([Docs](raspberrypi/second_brain/README.md)) |
| **03** | **WhisperX Meeting Indexer** | Audio / Search | 🟢 Production | faster-whisper + Time-Window Vector Search | 5/5 Tests Passing ([Docs](raspberrypi/whisper_indexer/README.md)) |
| **04** | **UGREEN Photos AI Backup** | Photos / Cloud | 🟢 Production | Native UGOS AI (Deep & Pranali) + Immich Staging | 2/2 Tests Passing ([Docs](raspberrypi/immich/README.md)) |
| **05** | **Jellyfin Media Server** | Media Streaming | 🟢 Operational | Port `8096` (VideoCore VII DRM Fallback) | 4/4 Tests Passing ([Docs](raspberrypi/jellyfin/README.md)) |
| **06** | **Voice Clone TTS Sandbox** | Audio / ML | 🟢 Production | Coqui XTTS v2 / Local TTS Engine | 2/2 Tests Passing ([Docs](raspberrypi/voice_clone/README.md)) |
| **07** | **Backup Engine & Pixel Sync**| Storage / DR | 🟢 Production | Backblaze B2 Encrypted + Pixel 1 Sync Guard | 2/2 Tests Passing ([Docs](raspberrypi/backup_engine/README.md)) |
| **08** | **TripDrop Staging Portal** | Storage / Transfers | 🟢 Production | Port `8088` (FastAPI Chunked Upload + mDNS) | 2/2 Tests Passing ([Docs](raspberrypi/trip_drop/README.md)) |
| **09** | **Stirling-PDF Utility** | Tools / Productivity | 🟢 Production | Port `8083` (Docker Offline OCR Suite) | 1/1 Test Passing ([Docs](raspberrypi/stirling_pdf/README.md)) |
| **10** | **Intrusion Monitor** | Security / Defense | 🟢 Production | Scapy Frame Sniffer + UFW Tailing Daemon | 5/5 Tests Passing ([Docs](raspberrypi/intrusion_monitor/README.md)) |
| **11** | **Dead Man's Switch** | Security / Crypto | 🟢 Production | Shamir's Secret Sharing ($M_{521}$) Vault | 2/2 Tests Passing ([Docs](raspberrypi/deadmans_switch/README.md)) |
| **12** | **Pi-hole v6 Primary DNS (Hybrid Architecture)** | Network / Privacy | 🟢 Production | Port `53`, `80` (Pi 5 Gigabit `eth0` + Unbound) · DHCP on BGW620 | 2/2 Tests Passing ([Docs](raspberrypi/pihole/README.md) · [MDS](networking/ATT_BGW620_GATEWAY_ARCHITECTURE_AND_HYBRID_DNS_KNOWLEDGE.md)) |
| **13** | **n8n Workflow Automation** | Automation / Pipelines | 🟢 Production | Port `5678` (Docker Workflow Engine) | 1/1 Test Passing ([Docs](raspberrypi/n8n/README.md)) |
| **14** | **Market Sentiment Tracker** | Finance / News RAG | 🟢 Production | RSS + VADER Analyzer + Ollama LLM | 5/5 Tests Passing ([Docs](raspberrypi/market_sentiment/README.md)) |
| **15** | **Financial Pipeline Dashboard** | Finance / Analytics | 🟢 Production | Statement Parser + SQLite + Portfolio NAV | 2/2 Tests Passing ([Docs](raspberrypi/financial_pipeline/README.md)) |
| **16** | **Morning Briefing Generator** | Productivity / Podcasts | 🟢 Production | Daily News & Sentiment Synthesizer | 2/2 Tests Passing ([Docs](raspberrypi/morning_briefing/README.md)) |
| **17** | **Plex + *Arr Automation Stack**| Media Automation | 🟢 Production | Ports `32400`, `9696`, `7878`, `8989`, `8080` (NAS) | 10/10 Tests Passing ([Docs](ugreen_nas/arr_stack/README.md)) |
| **18** | **Headless Agent Review Worker**| Agent Swarm / CI/CD | 🟢 Production | Background Review Daemon (`worker.py`) | 5/5 Tests Passing ([Docs](raspberrypi/agent_worker/README.md)) |
| **19** | **Unbound Root Recursive DNS**| Network / Privacy | 🟢 Production | Port `127.0.0.1#5335` (DNSSEC Root Anchors) | Verified Operational ([Docs](raspberrypi/unbound/README.md)) |
| **20** | **Secondary Standby Pi-hole DNS** | Network / Redundancy | 🟢 Production | Port `53`, `8089` (UGREEN NAS 2.5GbE) · Standby DHCP Off | Verified Operational ([Docs](ugreen_nas/dhcp_server/README.md) · [MDS](networking/ATT_BGW620_GATEWAY_ARCHITECTURE_AND_HYBRID_DNS_KNOWLEDGE.md)) |
| **21** | **Vaultwarden Password Manager** | Security / Identity | 🟢 Production | Port `8085`, `3012` (UGREEN NAS) | Verified Operational ([Docs](ugreen_nas/vaultwarden/README.md)) |
| **22** | **Homepage Unified Dashboard** | Homelab Management | 🟢 Production | Port `3000` (UGREEN NAS) | Verified Operational ([Docs](ugreen_nas/homepage/README.md)) |
| **23** | **macOS SMB File Sharing** | Storage / Transfers | 🟢 Production | Port `445` (`smb://192.168.1.80`) | Verified Operational ([Docs](ugreen_nas/smb/README.md)) |
| **24** | **AI Telegram Media Bot** | Media Automation / AI | 🟢 Operational | Telegram Bot Interface + Arr Stack Bridge | Unit Tests Passing ([Docs](ugreen_nas/telegram_bot/README.md)) |
| **25** | **Virtual Pixel 1 Digital Twin & Cloud Pipeline** | Photos / Cloud Storage | 🟢 Production | Port `5555` (`redroid-pixel1` on NVMe `/volume2`) | 100% Synced (2,797 Photos + 33 Videos) · 64-Bit Inode Patched · Multi-Account Mutex ([Docs](ugreen_nas/redroid/README.md) · [Anti-Spoof MDS](ugreen_nas/redroid/redroid_anti_spoof_hardening_knowledge.md) · [Pipeline MDS](ugreen_nas/redroid/redroid_large_file_and_multi_account_pipeline_knowledge.md)) |
| **26** | **Asymmetric Tiered Storage & Power Lifecycle** | Storage / Infrastructure | 🟢 Production | Hot NVMe Tier (`/volume2`) + Cold CMR HDD (`/volume1`) | Operational & Benchmarked ([Docs](ugreen_nas/storage/PHOTO_TIERED_STORAGE_DESIGN.md)) |
| **27** | **Zero-Copy Photo Direct Mount Pipeline** | Storage / Optimization Queue | 📝 Staged / Queue | Read-Only Bind Mount (`/volume1` $ightarrow$ Redroid) + Inotify Scan | Architecture Documented ([Docs](ugreen_nas/storage/PHOTO_TIERED_STORAGE_DESIGN.md)) |
| **28** | **Ecosystem CI/CD & Anti-Flakiness Automation** | CI/CD / Testing | 🟢 Production | Multi-Repo Matrix (Pi 5, PWA, Market, Workflows) | 44/44 Pi 5 + 10/10 Market Tests Passing ([Docs](ci_cd_and_agentic_pipelines/README.md)) |
| **29** | **Antigravity Multi-Agent Pipeline Blueprint v3.0.0** | Agent Swarm / CI/CD | 🟢 Production | Gemini AI Studio API + Local Antigravity Pipeline | Blueprint Tagged `v3.0.0` ([Docs](ci_cd_and_agentic_pipelines/GEMINI_MULTI_AGENT_PIPELINE.md)) |
| **30** | **Offline Knowledge Center PWA & Scraping Pipeline** | Web App / Knowledge Base | 🟢 Production | 19,086 Precached Offline Articles (GitHub Pages) | Automated CI Deploy ([Docs](ci_cd_and_agentic_pipelines/OFFLINE_KNOWLEDGE_PWA_PIPELINE.md)) |
| **31-100** | **Homelab Extended Ecosystem (70 Projects)** | Full Infrastructure Swarm | 🟢 Production / Merged | Orchestrated via Autonomous Multi-Agent Swarm | 100/100 Projects Merged into `main` ([Complete Swarm Dossier](ci_cd_and_agentic_pipelines/100_PROJECT_HOMELAB_SWARM_ORCHESTRATION.md)) |
| **101** | **GEEKOM IT13 Max Dedicated Coding LLM Engine** | Dedicated AI Inference & Autonomous Coding | 🟢 Production (64k Context Active) | Intel Core Ultra 9 185H (16C/22T), 32GB DDR5, Qwen 3.6-35B-A3B-IQ3_M (`b13358`, `q8_0` KV), unattended-agent-rs | [Hardware and MDS docs](hardware_and_diagnostics/it13max_compute_node/README.md) |

> 🏆 **Swarm Milestone Achieved (2026-09-06)**: All 100 projects across the homelab monorepo (`deepshah08/raspberry-pi-5-ecosystem`) are 100% implemented, containerized, verified with unit tests, and squash-merged into `main`. The unified control plane is exposed via **Project 100: Homelab Master Unified Orchestration Dashboard & Swarm CLI** (`projects/100-master-dashboard/swarm_cli.py`).

---

## Current Integration Focus: CruxDAG + SimuVerse

The learner-facing architecture is split into an independent CruxDAG Pathfinder
(tutorial path, provenance reader, concept DAG) and SimuVerse (interactive
simulation player). The systems link at the learner handoff but release and
scale independently. See the [investigation](ci_cd_and_agentic_pipelines/cruxdag_simuverse/cruxdag_simuverse_investigation.md)
and [durable knowledge](ci_cd_and_agentic_pipelines/cruxdag_simuverse/cruxdag_simuverse_knowledge.md).

## Current Integration Focus: Antigravity Guardrail Evolution (`2.32.2` → `2.36.0`, 2026-11-29)

Binary diff of `language_server` (426 → 452 Go packages), `app.asar` (721 → 790 files), `agy` CLI `1.5.19`, and IDE `2.6.0` proving undocumented three-layer local guardrails (`PolicyGuardian` → `TKG` taint lattice → `Proctor` LLM judge), `shellparse`, `ccpahttp`/`v1main` transport migration, and remote `policy-guardian-config` Mendel sync. Documents 5-type false-positive taxonomy (including Risk Signal B self-inspection and `PG-PROCTOR CONFLICT` denials). See the [investigation](ci_cd_and_agentic_pipelines/antigravity_guardrail_evolution_investigation.md) and [durable knowledge](ci_cd_and_agentic_pipelines/antigravity_guardrail_evolution_knowledge.md).

## Current Integration Focus: Antigravity Runtime Telemetry & 14-Layer Prompt Lifecycle (2026-11-28)

Forensic audit of 238 historical conversations (July–November 2026) mapping the decoupled client-server boundary, model snapshot evolution (`gemini-3.8-flash-high`, `gemini-4-hydrogen`), and prefix caching economics. Proved 96.3% cache hit ratio across 1.04B cache-read tokens in Nov 2026, audited desktop changelogs (v2.35–v2.36), and proved server-side origin of copyright/piracy guardrails. Persistent observability suite deployed in scratch telemetry toolkit. See the [investigation](ci_cd_and_agentic_pipelines/antigravity_runtime_and_telemetry_investigation.md) and [durable knowledge](ci_cd_and_agentic_pipelines/antigravity_runtime_and_telemetry_knowledge.md).

## Current Integration Focus: Jev Decision Layer (TypeSafe AI)

Non-autoregressive "System One" classifier integrated into 3 workflows as a
cost-optimization layer (\$0.042/M input, \$0 output tokens). Adapter with
circuit breaker live; shadow evaluation complete on 55 radar cards; email
Tier 3.5 and model router verified on live API (`jev-1.13.0`, ~150ms latency).
See the [knowledge doc](ci_cd_and_agentic_pipelines/jev_decision_layer_knowledge.md)
and [investigation](ci_cd_and_agentic_pipelines/jev_decision_layer_investigation.md).

## Current Production Baseline: Decoupled Zero Blast-Radius Hybrid DNS (2026-10-23; Updated 2026-12-22)

Following the discovery of the AT&T BGW620 Wi-Fi bridge discard bug (`Reason: IP Source Address DISCARD`), authoritative DHCP was restored to the **AT&T BGW620 Gateway** (`192.168.1.254`, pool `.64`–`.253`). DHCP on Pi 5 is deactivated. A decoupled hybrid model is deployed: gateway handles 100% of DHCP/routing for all devices (zero bridge drops, instant wake-up), while personal developer endpoints configure Pi-hole DNS (`192.168.1.92`, `192.168.1.80`) with IPv6 Link-Local. Zero household blast radius during homelab maintenance. See the [investigation](networking/2026_10_23_ATT_BGW620_BRIDGE_DHCP_KILLSWITCH_INVESTIGATION.md) and [durable knowledge](networking/ATT_BGW620_GATEWAY_ARCHITECTURE_AND_HYBRID_DNS_KNOWLEDGE.md).

**2026-12-21/22 Follow-Up Fixes** ([investigation](networking/2026_12_21_PIHOLE_ROGUE_DHCP_AND_SMR_BACKUP_INVESTIGATION.md)):
- Stopped & gated rogue `nas_dhcp_server` behind `profiles: [dhcp-standby]` (UDP `67` closed on NAS); made Pi 5 `sync-pihole-to-nas.sh` atomic (`.tmp` + `mv -f`).
- Restored paused NAS→Pi 5 SMR daily backups (paused since Sep 28) via system-level `/etc/systemd/system/docker-backup.{service,timer}`, added Pi-hole v6 `pihole.toml`/`custom.list`, moved retention pruning after SMR upload, and verified both the manual Dec 21 run and the unattended Dec 22 `03:34 MST` scheduled run (`12/12` DBs, `104M`, `113.5 MB/s`).

### Active Session TODOs (Complete Before End of Session)
- [ ] **Personal devices manual DNS on `Rimjhim`**: Set `192.168.1.92`, `192.168.1.80` (IPv6 `Link-local only` on Apple, Private DNS `Off` on Android) for devices currently bypassing Pi-hole: `Pixel-11-Pro` (`.169`), `Deep-s-Tab-S10` (`.76`), `iPad` (`.71`), `Mac` (`.108`, `.173`), `macmini` (`.162`), `aurora` (`.111`), `it13max` (`.155`), and optionally `Sony BRAVIA` (`.97`).
- [ ] **Disable Pi 5 `eth0` EEE & verify drop recovery**: Run `ssh pi5 "sudo ethtool --set-eee eth0 eee off"` (reversible with `eee on`) and confirm `nas_slo_watchdog` `2002ms` UDP timeouts drop to ~0%.

## Current Production Baseline: NAS Staggered Container Upgrade Waves & IT13 Max 32GB RAM (2026-10-27)

Following the discovery of mass container restarts causing 100% mechanical disk thrashing on `/volume1` and starvation of host management daemons (`sshd`, UGOS Web UI) on the UGREEN DXP2800 NAS, a 4-wave sequential container upgrade protocol was established ([investigation](ugreen_nas/nas_container_upgrades_investigation.md) · [durable knowledge](ugreen_nas/nas_container_upgrades_knowledge.md)). In the same maintenance window, Node 3 (GEEKOM IT13 Max) was upgraded to 32GB DDR5 dual-channel memory, updated to Ubuntu Server 26.04.1 LTS (Kernel 7.0.0-38), and front LED flickering was diagnosed as benign Meteor Lake S0ix modern standby C10 package idle ([investigation](hardware_and_diagnostics/it13max_compute_node/it13max_investigation.md) · [durable knowledge](hardware_and_diagnostics/it13max_compute_node/it13max_knowledge.md)).

## Current Production Baseline: IT13 Max 24/7 Dedicated Coding Engine & 64k `q8_0` KV Upgrade (2026-12-15)

Following the complete migration of the capture and administration stack to Aurora A3, Node 3 (GEEKOM IT13 Max) was repurposed as a dedicated 24/7 coding host. Rigorous 4-Gate empirical benchmarking across 2024–2026 model candidates (including late-2026 challengers `Qwen4-35B-A3B`, `GLM-4.7-Flash`, and `Inkling-2-Mini`) re-confirmed `Qwen 3.6-35B-A3B-IQ3_M` as the production champion (4/4 Gates passed, `11.92 t/s` sustained, `13.26 t/s` `llama-bench` `tg128`). Upgrading `llama-server` to `b13358` and enabling `q8_0` KV cache quantization (`-ctk q8_0 -ctv q8_0`) doubled the context window to **65,536 (64k) tokens** within ~18 GiB RAM while preserving a safe 12.0 GiB OS floor and 0 bytes swap paging. A native Rust daemon (`unattended-agent-rs`, 2.0 MiB RAM) orchestrates single-module builds in `/dev/shm`, paired with the **multi-file Agent Factory** (`agent_factory_env`: `it13-searxng`, `trafilatura`/PDF-to-MD/OCR, `18` MCP tools across `keenable`/`gemini-architect`/`code-rag`, `verify_gates` with `ruff`, mandatory closed-loop `gemini_review`, and `distill_traces.jsonl` capture). See the [investigation](hardware_and_diagnostics/it13max_compute_node/it13max_investigation.md) and [durable knowledge](hardware_and_diagnostics/it13max_compute_node/it13max_knowledge.md).

## 🛠️ Global Execution Protocol for Agents
When initiating a session:
1. Reference this `PROJECTS_ROADMAP.md` to identify dependencies, interfaces, and target ports.
2. **Reference the domain-specific Handoff & SLA/SLO Contract** before making changes:
   - Media & *Arr Stack: [`ugreen_nas/MEDIA_STACK_HANDOFF.md`](ugreen_nas/MEDIA_STACK_HANDOFF.md)
   - DNS & Network: [`networking/DNS_NETWORK_HANDOFF.md`](networking/DNS_NETWORK_HANDOFF.md)
3. **Any SLO violation is an Incident.** Treat client-side degradation caused by homelab services as immediate-priority work. Refer to the Incident Classification Matrix in the relevant handoff document.
4. Verify system states before altering container bindings or disk mounts.
5. **Continuous Performance & Complexity Alignment**: Reference [SYSTEMS_BENCHMARKING_AND_OPTIMIZATIONS.md](SYSTEMS_BENCHMARKING_AND_OPTIMIZATIONS.md) before implementing algorithmic or data-pipeline changes to preserve verified complexity gains ($O(N^2) \to O(N)$) and storage-tier write boundaries.
6. Synchronize changes to `deepshah08/Learning` repository.

---

## 📱 Project #25: ReDroid Pixel 1 Cloud Backup & Multi-Account Pipeline

### Overview
A headless, containerized Google Pixel 1 (`sailfish`) digital twin running on the UGREEN NAS NVMe tier (`/volume2/docker/redroid`), providing lifetime unlimited **Original Quality Google Photos backups at 0 bytes cloud quota impact**. The pipeline is hardened against Play Integrity and GMS Phenotype anti-spoof checks, features a surgical 64-bit micro-patch for large video files ($\gg 2\text{ GiB}$), eliminates inotify ingestion races via two-phase atomic staging, and supports serialized multi-account household ingestion.

### Current Status & Verified Achievements (November 2026)
- **100% Cloud Migration of Fenil & Dhuri Wedding**: Successfully ingested, scanned, and uploaded all **2,797 Nikon DSLR photos** and **33 ceremony videos** with `state = 1` (`SYNCED`) in `gphotos0.db` at Original Quality with zero quota consumption.
- **Surgical 64-Bit Inode Micro-Patch (`libcutils.so`)**: Bypassed the Android 10 signed 32-bit ashmem ceiling ($2.0\text{ GiB}$) by modifying 2 bytes in `/system/lib64/libcutils.so` (`je` $\to$ `jmp; nop`). Uncut uploads verified for 2.17 GiB wedding movie and 4.34 GiB continuous recording test at 0 quota.
- **Multi-Agent Hardening Audit (14 Fixes Applied)**: Multi-agent audit (`pipeline_reviewer` + `pipeline_tester`) eliminated race conditions via atomic two-phase staging (`inbox_staging/` $\to$ `inbox/`), zero-copy `mv` on Btrfs NVMe, exponential retry backoff in `verify_backup.py`, directory UID `1023:1023` permissions, and Pi 5 `/dev/shm` RAM disk extraction to prevent SMR disk wear.
- **Cloud Reconciliation**: Audited and reconciled 28 deleted web items from `backup_item_status`, ensuring exact alignment across Mac local storage, Pi 5 SMR archive, and Google Cloud database.
- **Multi-Account Mutex Architecture (Pranali)**: Designed serialized household multi-account ingestion on Pixel 1 User 0 profile using POSIX mutex locking (`account.lock`) and independent rate limit tracking (`rate_limit_pranali.json`).

### Roadmap & Next Execution Slices
1. **Automated Multi-Account Switcher (`account_switcher.py`)**: Script automated ADB/SQLite switching between Deep and Pranali accounts with mutex locking (`account.lock`).
2. **Direct Read-Only Bind Mount Pipeline (Project 27)**: Implement zero-copy direct read-only bind mounts from NAS `/volume1` bulk storage into ReDroid with static catalog queues.
3. **Automated SLO & Incident Alerts**: Wire `verify_backup.py` and `rate_limiter.py` into n8n webhooks for real-time Telegram notifications upon daily burst completion or permanent failure detection.

---

## 🔒 Project #31: SLO Watchdog Daemon Specification

### Overview
A lightweight monitoring daemon that continuously validates SLO compliance across the Media Stack and DNS/Network Stack, automatically detects violations, triggers self-healing remediation, and invokes AI agents for persistent failures.

### Architecture

```mermaid
flowchart TD
    subgraph Probes["Health Probes (Every 60s)"]
        DNS_Probe["DNS Latency Probe
dig @192.168.1.80 / @192.168.1.92
Threshold: <500ms per query"]
        DHCP_Probe["DHCP Lease Probe
Verify Option 6 payload integrity
Check pool exhaustion"]
        Container_Probe["Container Health Probe
curl service ports
Docker inspect restart count"]
        SMART_Probe["Disk SMART Probe
smartctl -H /dev/sda /dev/nvme0
Btrfs scrub status"]
        NAT_Probe["NAT Table Probe
conntrack -C / conntrack -L count
Threshold: <10% utilization"]
        Config_Probe["Config Drift Probe
Hash qBittorrent.conf baseline
Hash pihole.toml baseline
Hash dnsmasq conf baseline"]
    end

    subgraph Engine["SLO Enforcement Engine"]
        Evaluator["Threshold Evaluator
Compare probe results vs SLO targets"]
        Classifier["Incident Classifier
SEV-1 / SEV-2 / SEV-3"]
    end

    subgraph Response["Automated Response"]
        AutoHeal["Auto-Heal (SEV-2/3)
docker restart / systemctl restart
Verify recovery within 60s"]
        AgentInvoke["Agent Invocation (SEV-1/2 persistent)
Spawn Antigravity agent session
with handoff doc context"]
        BreakGlass["Break-Glass (SEV-1 unresolved >5min)
Execute Port-Kill rollback
Alert human via Telegram"]
        Alert["Human Alert
Telegram Bot + n8n Webhook
Incident report with timestamps"]
    end

    Probes --> Engine
    Evaluator --> Classifier
    Classifier -->|"SEV-2/3"| AutoHeal
    Classifier -->|"SEV-1/2 persistent"| AgentInvoke
    Classifier -->|"SEV-1 >5min"| BreakGlass
    AutoHeal & AgentInvoke & BreakGlass --> Alert
```

### Probe Specifications

| Probe | Target | Frequency | SLO Reference |
| :--- | :--- | :--- | :--- |
| **DNS Latency** | `dig +time=1 @192.168.1.80` and `@192.168.1.92` | Every 60s | DNS Handoff §6.1, §6.2 |
| **DHCP Lease Check** | Parse `/etc/pihole/dhcp.leases`, verify Option 6 via `nmap --script broadcast-dhcp-discover` | Every 5 min | DNS Handoff §6.2 |
| **Container Health** | `curl -s -o /dev/null -w '%{http_code}' http://localhost:<port>` for all services | Every 60s | Media Handoff §6.1-6.5, DNS Handoff §6.1 |
| **Disk SMART** | `smartctl -H`, `btrfs scrub status`, NVMe wear level | Every 1 hour | Media Handoff §6.6 |
| **NAT Table** | `conntrack -C` (count) on router or NAS | Every 60s | Media Handoff §6.3, DNS Handoff §6.5 |
| **Config Drift** | SHA-256 hash of `qBittorrent.conf`, `pihole.toml`, `99-dns-redundancy.conf` vs stored baseline | Every 15 min | Media Handoff §6.3, DNS Handoff §6.2 |
| **Blocklist Sync** | Compare `gravity.db` domain count hash between NAS and Pi 5 | Every 1 hour | DNS Handoff §6.2 |

### Deployment Plan
- **Runtime**: Python 3.11 script running as a systemd timer on Pi 5 (bare-metal).
- **Dependencies**: `dig`, `curl`, `smartctl`, `conntrack`, `sqlite3`, `ssh` (multiplexed).
- **Alerting**: n8n webhook at `http://192.168.1.92:5678/webhook/slo-violation` + Telegram Bot API.
- **Incident Log**: Append-only JSONL at `/home/deep/slo-watchdog/incidents.jsonl`.
- **Agent Invocation**: Spawns `agy` CLI session with the appropriate handoff document path as context.

---

## 🔮 Projects 34-39: Next-Horizon Geeky Powerhouse Modules

### Project #34: SearXNG Private Meta-Search Gateway
- **Node**: Raspberry Pi 5 (`192.168.1.92`) | Port `8080` (Docker)
- **Role**: Privacy-first meta-search engine aggregating Google, Bing, DuckDuckGo, Reddit, GitHub, and arXiv.
- **Integration**: Local JSON API endpoint for Offline Socratic Tutor, Market Sentiment, and Second Brain agents without rate limits or API fees.

### Project #35: Document-to-Voice Audiobook Narration Pipeline
- **Node**: UGREEN NAS (`192.168.1.80`) | Port `13378` (Audiobookshelf)
- **Role**: Ingests whitepapers/PDFs from Second Brain $ightarrow$ synthesizes narration via Project 06 (Voice Clone XTTS v2) $ightarrow$ streams to mobile devices.

### Project #36: Uptime Kuma Homelab Watchdog & Unified Sentry
- **Node**: Raspberry Pi 5 / UGREEN NAS | Port `3001` (Docker)
- **Role**: Continuous latency and HTTP status monitoring for all 30+ services across NAS and Pi with automated Telegram and n8n alert webhooks.

### Project #37: Zero-Touch SD Card Camera Ingest Box
- **Node**: Raspberry Pi 5 (`192.168.1.92`) | `udev` + `rsync`
- **Role**: Autonomous camera SD card detector that auto-syncs RAW photos into NAS `/volume1/personal_folder/photos_staging` with status LED / audio cues.

### Project #38: Nomad Web IDE / Code-Server over Tailscale
- **Node**: Raspberry Pi 5 (`192.168.1.92`) | Port `8443` (Docker)
- **Role**: Self-hosted VS Code in the browser for Galaxy Tab S10+ / iPad over Tailscale with full Python, Docker, and terminal toolchains.

### Project #39: Stirling-PDF Automated OCR Receipt Watcher
- **Node**: Raspberry Pi 5 (`192.168.1.92`) | Inotify Watchdog
- **Role**: Monitors SMB folder for scanned receipts $\rightarrow$ runs Tesseract OCR $\rightarrow$ extracts merchant/amount into Project 15 Financial SQLite database.

### Project #40: Quotamaxx Multi-Quota Mesh & GCP `\$230` Kill Switch
- **Node**: Controller Mac + GCP `agy-quotamaxx-2026` (`us-central1`) | `scripts/quotamaxx_router.py` + `scripts/secret_scrubber.py`
- **Role**: Orchestrates 10 independent pools (Antigravity, AI Studio dual free-tier `helium → 4-hydrogen → gemma-4-26b` w/ 24h `402` cooldown, `14K` TPM guard, SQLite ledger; Playground `PRO TRIAL`; Gemini App slim manual `AI-Bus/` w/ `flock` + `pending_upload`; NotebookLM `nlm v0.21.5`; Stitch Loop/Canvas; GitHub Copilot PR review; Kaggle; Colab `colab-mcp`; `\$300` GCP credits w/ armed `\$230` kill switch `00004-keg` on `\$290` budget, `projectManager`-only IAM, DLQ=5, Mar 28 dead-man switch). Audited across 3 Neon Medium rounds (`37/37` tests, live `RELAUNCH_MCP_OK`).
- **Docs**: [Runbook](ci_cd_and_agentic_pipelines/QUOTAMAXX_OPERATING_RUNBOOK.md) · [Knowledge](ci_cd_and_agentic_pipelines/quotamaxx_orchestration_knowledge.md) · [Investigation](ci_cd_and_agentic_pipelines/quotamaxx_orchestration_investigation.md)
