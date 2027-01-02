# 🧠 Learning — Single Source of Truth (SoT) Knowledge Base

Welcome to the centralized, version-controlled Single Source of Truth (SoT) knowledge base for autonomous AI agents, developers, and project ecosystems.

This repository eliminates Single Points of Failure (SPOF) by providing a stateless, durable, and structured directory of proven architectures, runbooks, system bugs, and resolutions.

---

> [!IMPORTANT]
> **Universal Agent Operating Protocol**: All agents, CLIs (Codex, Claude Code, Google Cloud Code, Cursor, Antigravity), and automation scripts must adhere to the [**`AGENTS.md`**](AGENTS.md) Anti-Confirmation Bias, Ground-Truth, and OpenSSH Multiplexing Protocols.

---

## 🗺️ Domain Directory Map

| Domain | Sub-Domain | Description | Documentation Link |
| :--- | :--- | :--- | :--- |
| **System Overview** | Hardware & Status | Complete inventory of physical nodes, drives, and live services | [HARDWARE_AND_SYSTEMS_INVENTORY.md](HARDWARE_AND_SYSTEMS_INVENTORY.md) |
| **Agent Protocols** | Global Directives | Anti-confirmation bias, empirical ground truth, safety, SSH multiplexing | [AGENTS.md](AGENTS.md) |
| **Networking & Protocols** | Storage & Gateways | SMB, NFS, AFP, mDNS/Bonjour, LAN/Tailscale Routing | [networking/NETWORK_FILE_SHARING_EXPLAINER.md](networking/NETWORK_FILE_SHARING_EXPLAINER.md) |
| **Networking & Protocols** | SSH Session Pipeline | High-performance OpenSSH ControlMaster/ControlPersist multiplexing | [networking/SSH_MULTIPLEXING_AND_SESSION_MANAGEMENT.md](networking/SSH_MULTIPLEXING_AND_SESSION_MANAGEMENT.md) |
| **Networking & Protocols** | DNS Handoff & Contract | Dual Split-Scope DHCP, Sub-500ms DNS Waterfall, Break-Glass Protocol | [networking/DNS_NETWORK_HANDOFF.md](networking/DNS_NETWORK_HANDOFF.md) |
| **Networking & Protocols** | Hybrid DNS & Gateway Architecture | Decoupled Zero Blast-Radius Hybrid DNS Architecture & BGW620 Gateway Baseline | [networking/ATT_BGW620_GATEWAY_ARCHITECTURE_AND_HYBRID_DNS_KNOWLEDGE.md](networking/ATT_BGW620_GATEWAY_ARCHITECTURE_AND_HYBRID_DNS_KNOWLEDGE.md) |
| **Networking & Protocols** | Wi-Fi 7 & IoT Coexistence | Tri-band spectrum tiering, MLO mitigation, pure WPA2 pinning, gateway baseline | [networking/WIFI7_GATEWAY_AND_IOT_COEXISTENCE_ARCHITECTURE.md](networking/WIFI7_GATEWAY_AND_IOT_COEXISTENCE_ARCHITECTURE.md) |
| **Networking & Protocols** | Incident Post-Mortem | SEV-0 RCA: BGW620 Wi-Fi Bridge 0.0.0.0 Discard, 11-Incident Audit & DHCP Killswitch | [networking/2026_10_23_ATT_BGW620_BRIDGE_DHCP_KILLSWITCH_INVESTIGATION.md](networking/2026_10_23_ATT_BGW620_BRIDGE_DHCP_KILLSWITCH_INVESTIGATION.md) |
| **Networking & Protocols** | Incident Post-Mortem | SEV-0 RCA: Wi-Fi 7 Gateway Cold-Boot Reboot, IoT Deauth Storm & Broadcast Drop | [networking/2026_10_20_WIFI7_IOT_GATEWAY_COMPATIBILITY_INVESTIGATION.md](networking/2026_10_20_WIFI7_IOT_GATEWAY_COMPATIBILITY_INVESTIGATION.md) |
| **Networking & Protocols** | Incident Post-Mortem | SEV-1 RCA: Wi-Fi Disconnection & DHCP Starvation Post-Mortem | [networking/INCIDENT_2026_08_31_DHCP_OUTAGE_RCA.md](networking/INCIDENT_2026_08_31_DHCP_OUTAGE_RCA.md) |
| **Raspberry Pi 5** | System & Hardware | Host access, OS tuning, VMs, hardware devices | [raspberrypi/README.md](raspberrypi/README.md) |
| **Raspberry Pi 5** | Secondary DNS & Standby DHCP | Secondary DNS + Unbound :5335 + Standby Split-Scope DHCP + Keep-Alive | [raspberrypi/pihole/README.md](raspberrypi/pihole/README.md) |
| **Raspberry Pi 5** | Unbound (Recursive) | 192MB In-Memory Root DNSSEC Resolver, 2-Thread Execution, Zero Rate Limit | [raspberrypi/unbound/README.md](raspberrypi/unbound/README.md) |
| **UGREEN DXP2800** | 2.5GbE DHCP & SRE Watchdog | Authoritative Primary DHCP (`nas_dhcp_server`) + Native SLO Watchdog | [ugreen_nas/dhcp_server/README.md](ugreen_nas/dhcp_server/README.md) |
| **UGREEN DXP2800** | Storage Tiering | NVMe Docker Engine (`/volume2`) + CMR Mass Media (`/volume1`) TBW Protection | [ugreen_nas/STORAGE_TIERING_AND_NVME_ARCHITECTURE.md](ugreen_nas/STORAGE_TIERING_AND_NVME_ARCHITECTURE.md) |
| **UGREEN DXP2800** | Primary DNS Resolver | High-Availability Primary DNS on 2.5GbE, 1:1 Parity (298k domains) | [ugreen_nas/pihole/README.md](ugreen_nas/pihole/README.md) |
| **UGREEN DXP2800** | Plex & *Arr | 8-service media stack, QuickSync HW transcoding, atomic hardlinks | [ugreen_nas/arr_stack/README.md](ugreen_nas/arr_stack/README.md) |
| **UGREEN DXP2800** | AI Telegram Media Bot | Natural language Telegram bot for Plex, Sonarr, Radarr, Prowlarr | [ugreen_nas/telegram_bot/README.md](ugreen_nas/telegram_bot/README.md) |
| **UGREEN DXP2800** | OpenClaw AI Gateway | Multi-channel autonomous AI agent framework & Telegram/Discord gateway | [ugreen_nas/openclaw/README.md](ugreen_nas/openclaw/README.md) |
| **UGREEN DXP2800** | Vaultwarden | Encrypted password manager for Deep & Pranali + shared vault | [ugreen_nas/vaultwarden/README.md](ugreen_nas/vaultwarden/README.md) |
| **UGREEN DXP2800** | Homepage Dashboard | Unified single-pane-of-glass homelab monitoring & launcher | [ugreen_nas/homepage/README.md](ugreen_nas/homepage/README.md) |
| **UGREEN DXP2800** | UGOS Pro Native Suite | Native Apps (Photos, Office, Vault, Sync) vs. Docker Hybrid Model | [ugreen_nas/UGOS_PRO_NATIVE_APPS_AND_HYBRID_ARCHITECTURE.md](ugreen_nas/UGOS_PRO_NATIVE_APPS_AND_HYBRID_ARCHITECTURE.md) |
| **UGREEN DXP2800** | SMB Network Sharing | macOS Finder drag-and-drop, photo ingestion, Google Photos | [ugreen_nas/smb/README.md](ugreen_nas/smb/README.md) |
| **UGREEN DXP2800** | Thermal & Resource Tuning | Fan curves, CPU thermals, Plex commercial scan disablement, maintenance window | [ugreen_nas/NAS_FAN_AND_RESOURCE_OPTIMIZATION.md](ugreen_nas/NAS_FAN_AND_RESOURCE_OPTIMIZATION.md) |
| **UGREEN DXP2800** | Container Upgrade Waves & Post-Mortem | 4-wave sequential upgrade protocol, HDD seek isolation & host service starvation RCA | [ugreen_nas/nas_container_upgrades_investigation.md](ugreen_nas/nas_container_upgrades_investigation.md) · [ugreen_nas/nas_container_upgrades_knowledge.md](ugreen_nas/nas_container_upgrades_knowledge.md) |
| **CI/CD & Agentic Swarms** | 100-Project Swarm Orchestration | Autonomous 100-session multi-agent swarm execution, sliding-window orchestration & Project 100 Master Dashboard | [ci_cd_and_agentic_pipelines/100_PROJECT_HOMELAB_SWARM_ORCHESTRATION.md](ci_cd_and_agentic_pipelines/100_PROJECT_HOMELAB_SWARM_ORCHESTRATION.md) |
| **CI/CD & Agentic Swarms** | Jev Decision Layer & Model Router | Non-autoregressive System 1 decision engine (\$0.042/M input, \$0 output), HA circuit breaker, pluggable Antigravity routing | [ci_cd_and_agentic_pipelines/jev_decision_layer_knowledge.md](ci_cd_and_agentic_pipelines/jev_decision_layer_knowledge.md) |
| **CI/CD & Agentic Swarms** | CruxDAG + SimuVerse Pathfinder | Independent reading-first concept DAG, provenance reader, and optional simulation handoff | [ci_cd_and_agentic_pipelines/cruxdag_simuverse/cruxdag_simuverse_knowledge.md](ci_cd_and_agentic_pipelines/cruxdag_simuverse/cruxdag_simuverse_knowledge.md) |
| **CI/CD & Agentic Swarms** | Offline Site Archiver | Plug-and-play HTML/Markdown/image archiver CLI, GFG OS 74/74 parity (`d719904`), authenticated crawl rules | [ci_cd_and_agentic_pipelines/offline_site_archiver_knowledge.md](ci_cd_and_agentic_pipelines/offline_site_archiver_knowledge.md) |
| **Hardware & Diagnostics** | Google Pixel 1 (`sailfish`) | Hardware battery voltage sag telemetry, WPA3-SAE association failure & fix | [hardware_and_diagnostics/pixel1/README.md](hardware_and_diagnostics/pixel1/README.md) |
| **Hardware & Diagnostics** | Flipper Zero (`Epriesol`) | Multi-tool runbook, SPI MicroSD filesystem, serial CLI, RF/IR/BadUSB databases | [hardware_and_diagnostics/flipper_zero/README.md](hardware_and_diagnostics/flipper_zero/README.md) |
| **Hardware & Diagnostics** | GEEKOM IT13 Max | Deployed local knowledge/execution stack, investigation, and decision rationale | [hardware_and_diagnostics/it13max_compute_node/README.md](hardware_and_diagnostics/it13max_compute_node/README.md) |
| **Storage & Archival** | SMR Sequential Streaming | High-speed zero-local-footprint tar/zstd streaming to SMR drives | [storage/SMR_SEQUENTIAL_STREAMING_RUNBOOK.md](storage/SMR_SEQUENTIAL_STREAMING_RUNBOOK.md) |
| **Performance & Benchmarking** | Algorithmic Optimization Ledger | Verified complexity reductions ($O(N^2) \to O(N)$), I/O savings, and normalized metrics | [SYSTEMS_BENCHMARKING_AND_OPTIMIZATIONS.md](SYSTEMS_BENCHMARKING_AND_OPTIMIZATIONS.md) |
| **Master Roadmap** | 100-Project Execution Queue | Single Source of Truth tracking active and completed ecosystem projects | [PROJECTS_ROADMAP.md](PROJECTS_ROADMAP.md) |
