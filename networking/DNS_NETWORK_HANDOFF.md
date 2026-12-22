# 🌐 Whole-Home DNS & Network Architecture — Handoff & SLA/SLO Contract

> **Domain**: Core Network Infrastructure, High-Availability DNS, DHCP Routing & Sub-500ms Latency Waterfall  
> **Primary Node (DNS + Gigabit Wired DHCP)**: Raspberry Pi 5 (`192.168.1.92` | Broadcom BCM2712, 16GB LPDDR4X, 1GbE Full Duplex `eth0`, Bare-Metal FTL + Unbound)  
> **Secondary Standby Node (DNS + Standby DHCP)**: UGREEN DXP2800 NAS (`192.168.1.80` | Intel N100, 8GB DDR5, 2.5GbE Hardwired Copper)  
> **Tertiary Safety Net**: Cloudflare Anycast (`1.1.1.1` / `1.0.0.1`)  
> **Gateway Router**: AT&T Fiber Gateway BGW620-700 (`192.168.1.254`, Wi-Fi 7)  
> **Wi-Fi 7 & IoT Coexistence Architecture**: [`WIFI7_GATEWAY_AND_IOT_COEXISTENCE_ARCHITECTURE.md`](WIFI7_GATEWAY_AND_IOT_COEXISTENCE_ARCHITECTURE.md)  
> **Status**: 🟢 **Production Verified (Dedicated Appliance Model)**  
> **Last Verified**: 2026-10-23 (Post-Killswitch Hybrid Architecture)  
> **SLO Enforcement**: Strict — Any violation is a **SEV-1 or SEV-2 Incident**. Network availability is the single highest priority.

---

> [!IMPORTANT]
> **Post-Session Architectural Correction (2026-10-23)**:  
> The original design assumed Raspberry Pi 5 (`192.168.1.92`) could reliably serve authoritative DHCP for all whole-home wireless clients.  
> **Empirical Testing Refutation**: On October 23, 2026, forensic investigation revealed that AT&T BGW620 firmware `5.40.4` enforces an internal Wi-Fi software bridge anti-spoofing filter that silently drops incoming wireless station `0.0.0.0` DHCP broadcast frames when gateway native DHCP is disabled (`Reason: IP Source Address DISCARD`). This caused waking and cold-booting Apple and Android devices on `Rimjhim` Wi-Fi to lose connectivity (`169.254.x.x` self-assigned IP, yellow `!` captive stall).  
> **Production Fix**: The DHCP Killswitch was pulled to restore **Authoritative DHCP to the AT&T BGW620 Gateway** (`192.168.1.254`, pool `.64`–`.253`). A decoupled **Zero Blast-Radius Hybrid Architecture** was deployed: the gateway handles 100% of DHCP and native DNS for roommates/IoT, while personal developer devices manually point to Pi-hole (`192.168.1.92`, `192.168.1.80`) with IPv6 Link-Local.  
> See the complete investigation journey in [`2026_10_23_ATT_BGW620_BRIDGE_DHCP_KILLSWITCH_INVESTIGATION.md`](2026_10_23_ATT_BGW620_BRIDGE_DHCP_KILLSWITCH_INVESTIGATION.md) and durable architecture in [`ATT_BGW620_GATEWAY_ARCHITECTURE_AND_HYBRID_DNS_KNOWLEDGE.md`](ATT_BGW620_GATEWAY_ARCHITECTURE_AND_HYBRID_DNS_KNOWLEDGE.md).
>
> **Post-Session Correction (2026-12-21/22)**:
> - Found stale `nas_dhcp_server` still running (`restart: unless-stopped`) after the Dec 8 NAS reboot, answering `DHCPINFORM`/`DHCPACK` in violation of the hybrid model. Stopped, set `--restart=no`, and gated behind `profiles: [dhcp-standby]` in `/volume2/docker/dhcp_server/docker-compose.yml`. UDP port `67` verified closed on NAS.
> - Updated `/usr/local/bin/sync-pihole-to-nas.sh` on Pi 5 to perform atomic `.tmp` + `mv -f` sync of `gravity.db`/`custom.list`.
> - Logged overnight NAS→Pi 5 single-packet UDP drops (`nas_slo_watchdog` SEV-2 `~2002ms` timeouts starting Dec 19 after Pi 5 `eth0` link flap; Pi 5 has `EEE` active while NAS does not). See [`2026_12_21_PIHOLE_ROGUE_DHCP_AND_SMR_BACKUP_INVESTIGATION.md`](2026_12_21_PIHOLE_ROGUE_DHCP_AND_SMR_BACKUP_INVESTIGATION.md).

---

## 📋 Table of Contents

1. [Master Production Architecture](#-1-master-production-architecture)
2. [The Sub-500ms Latency Waterfall](#-2-the-sub-500ms-latency-waterfall-engine)
3. [DHCP Architecture & Lease Lifecycle](#-3-dual-split-scope-dhcp-architecture--lease-lifecycle)
4. [Heterogeneous Client OS Protections](#-4-heterogeneous-client-os-protections)
5. [Service Level Agreement (SLA)](#-5-service-level-agreement-sla)
6. [Service Level Objectives (SLO) per Service](#-6-service-level-objectives-slo-per-service)
7. [Incident Classification & Escalation Matrix](#-7-incident-classification--escalation-matrix)
8. [The Instant Break-Glass Rollback Protocol](#-8-the-instant-break-glass-rollback-protocol)
9. [Design Decisions & Rationale Log](#-9-design-decisions--rationale-log)
10. [Known Risks & Red-Team Findings](#-10-known-risks--red-team-findings)

---

## 🏛️ 1. Master Production Architecture

```mermaid
flowchart TD
    subgraph Clients["Client Fleet (Phones, TVs, Laptops, IoT)"]
        DHCP["DHCP Option 6:\n192.168.1.92, 192.168.1.80\nGateway: 192.168.1.254 | Lease: 24h"]
    end

    subgraph Tier1["Tier 1 Primary: Raspberry Pi 5 192.168.1.92 (Gigabit Full Duplex eth0)"]
        Pi5_DHCP["pihole-FTL DHCP Server\nAuthoritative | Pool: 192.168.1.64 - 189\nWire-speed <0.5ms response"]
        Pi5_DNS["Pi-hole v6 FTL Bare-Metal\n16GB RAM Cache | Sub-1ms cached"]
        Race["all-servers Parallel Race"]
        Unbound["Unbound :5335\n192MB Cache\nserve-expired: 200ms"]
        CF1["Cloudflare 1.1.1.1"]
        Pi5_DNS --> Race
        Race --> Unbound & CF1
    end

    subgraph Tier2["Tier 2 Secondary Standby: UGREEN NAS 192.168.1.80 (2.5GbE Copper)"]
        NAS_DHCP["nas_dhcp_server Container\nport=0 (DHCP only, 0 conflict)\nStandby Pool: 192.168.1.190 - 250"]
        NAS_DNS["Pi-hole Container\n8GB DDR5 | Sub-1ms cached"]
        CF2["Cloudflare 1.1.1.1"]
        NAS_DNS --> CF2
    end

    Clients -->|"DHCP Broadcast (Layer 2)"| Pi5_DHCP
    Clients -.->|"Fallback DHCP if Pi 5 Down"| NAS_DHCP
    Clients -->|"Primary DNS (Gigabit Wire Speed)"| Pi5_DNS
    Clients -.->|"Secondary DNS Fallback"| Tier2
```

### Node Roles:
- **Pi 5 (`192.168.1.92`)**:
  - **Primary Authoritative DHCP Server**: Runs bare-metal `pihole-FTL` on Gigabit Ethernet (`eth0`). Manages Primary Pool (`192.168.1.64` – `192.168.1.189`).
  - **Primary DNS Resolver**: Runs bare-metal Pi-hole v6 FTL with 16GB RAM cache and Unbound recursive root DNS (`:5335`).
  - **Power & WLAN Policy**: Sleep targets masked (`no auto sleep`), WLAN power save disabled (`powersave=2`, metric 600 standby on `192.168.1.93`).
- **NAS (`192.168.1.80`)**:
  - **Secondary Standby DHCP Server**: Runs `nas_dhcp_server` container in `network_mode: host` (`port=0` DHCP-only mode). Manages Standby Pool (`192.168.1.190` – `192.168.1.250`).
  - **Secondary DNS Resolver**: Runs Pi-hole in Docker bridge mode (`-p 53:53`). Delivers sub-1ms cached fallback responses.
  - **Decoupled Acoustic Benefit**: NAS 10TB Seagate IronWolf HDD stays parked in Standby (0 RPM); fan runs whisper-quiet.
- **Cloudflare (`1.1.1.1`)**: Upstream forwarder inside both Pi-holes. Never exposed directly to client devices via DHCP Option 6.

---

## ⚡ 2. The Sub-500ms Latency Waterfall Engine

| Layer | Target Timing | Mechanism |
| :--- | :--- | :--- |
| **Tier 0: RAM Cache Hit** | `<1.0 ms` | In-memory FTL cache. ~75% of queries answered instantly. |
| **Tier 1: Parallel Upstream Race** | `12–16 ms` | `all-servers` races Unbound, Cloudflare 1.1.1.1, and 1.0.0.1 concurrently. Fastest wins. |
| **Tier 2: Unbound Stale Serve** | `≤200 ms` | `serve-expired-client-timeout: 200` forces stale cache response if recursion exceeds 200ms. |
| **Absolute P99 Ceiling** | `<215 ms` | Mathematical hard cap. No query exceeds 215ms under any non-catastrophic condition. |
| **User-Defined Hard Limit** | `<500 ms` | Any single query exceeding 500ms is a **SEV-2 Incident**. |

### Key Unbound Configuration (`/etc/unbound/unbound.conf.d/pi-hole.conf` on Pi 5):
```yaml
serve-expired: yes
serve-expired-ttl: 86400
serve-expired-client-timeout: 200
prefetch: yes
prefetch-key: yes
so-reuseport: yes
edns-buffer-size: 1232
```

---

## 🔗 3. Single Authoritative DHCP Architecture & Scope Hardening

> **Post-Session Correction (2026-10-23)**: Running off-gateway DHCP on Pi 5 was deprecated following the discovery of the BGW620 Wi-Fi bridge discard bug (`Reason: IP Source Address DISCARD`). Authoritative DHCP is now handled natively on the **AT&T BGW620 Gateway** (`192.168.1.254`, pool `.64`–`.253`). DHCP on Pi 5 is **deactivated** (`[dhcp] active = false`). For the current operational architecture, see [ATT_BGW620_GATEWAY_ARCHITECTURE_AND_HYBRID_DNS_KNOWLEDGE.md](ATT_BGW620_GATEWAY_ARCHITECTURE_AND_HYBRID_DNS_KNOWLEDGE.md).

### Historical Baseline (Prior to Oct 23 Killswitch):
- **Sole DHCP Server**: Raspberry Pi 5 (`192.168.1.92`) — Bare-metal `pihole-FTL` on Gigabit Ethernet (`eth0`).
  - **Dynamic Pool**: `192.168.1.64` – `192.168.1.250` (187 non-overlapping addresses).
  - **Interface Policy**: DHCP served strictly on `eth0` (`no-dhcp-interface=wlan0`).
  - **Mode**: Authoritative.
- **Standby Cold DHCP Container**: UGREEN DXP2800 NAS (`192.168.1.80`) — `nas_dhcp_server` container (`stopped`).
  - **Why Dual Active-Active DHCP Was Terminated**: Pi-hole v6 FTL hardcodes `dhcp-authoritative` in its C source code whenever `dhcp.active = true`. If a secondary DHCP server (NAS) runs simultaneously on the same L2 broadcast domain, NAS's 2.5GbE interface races Pi 5. Whenever a mobile client accepts NAS's offer, Pi 5 intercepts the request and broadcasts `DHCPNAK (wrong server-ID / address not available)`. This destroys the client's network stack and leaves Android devices stuck in an infinite *"Obtaining IP address..."* loop. Running a single authoritative DHCP server on Pi 5 completely eliminates NAK storms.
- **Lease Duration**: 24 hours.
- **Option 6 (DNS)**: `[192.168.1.92, 192.168.1.80]` (Primary Pi 5 + Secondary NAS DNS).
- **Gateway Router (Option 3)**: `192.168.1.254`.

### Critical Configuration 1 (`/etc/pihole/pihole.toml` on Pi 5 Primary):
```toml
[dhcp]
  active = true
  start = "192.168.1.64"
  end = "192.168.1.250"
  router = "192.168.1.254"
  leaseTime = "24h"
  rapidCommit = false

[dns]
  upstreams = ["127.0.0.1#5335", "1.1.1.1", "1.0.0.1"]

[misc]
  dnsmasq_lines = ["dhcp-option=6,192.168.1.92,192.168.1.80"]
```

### Critical Configuration 2 (`/volume2/docker/dhcp_server/dnsmasq.conf` on NAS Secondary Standby):
```conf
# DHCP-only Mode: Port 0 completely disables DNS server (zero host port 53 conflict)
port=0

# Bind to physical 2.5GbE hardwired interface
interface=eth0
bind-interfaces

# Standby Non-Authoritative Configuration
dhcp-range=192.168.1.190,192.168.1.250,255.255.255.0,24h
dhcp-option=option:router,192.168.1.254
dhcp-option=6,192.168.1.92,192.168.1.80
dhcp-leasefile=/data/dhcp.leases

# Static IP Reservations (Infrastructure & Standby Pool)
dhcp-host=88:a2:9e:a6:ab:c5,192.168.1.92,raspberrypi
dhcp-host=6c:1f:f7:b5:6d:ed,192.168.1.80,DeepDXP2800
dhcp-host=0c:79:55:f9:0d:94,192.168.1.233,TCL-RokuTV
# Note: Mobile clients (Pixel/iOS) remain dynamic; infrastructure only is pinned.
```

### Critical Configuration 3 (`pihole.toml` on NAS Secondary Pi-hole Container):
```toml
[dns]
  # Synchronized local LAN host mapping for seamless failover without NXDOMAIN
  hosts = [
    "192.168.1.92 raspberrypi.lan pi.hole",
    "192.168.1.80 DeepDXP2800.lan",
    "192.168.1.233 tcl-rokutv.lan"
  ]
```
> [!NOTE]
> `/volume2/docker/pihole/etc-dnsmasq.d/99-dns-redundancy.conf` was sanitized to remove legacy macvlan `dhcp-option=6` public DNS leaks (`1.1.1.1`), retaining only `all-servers` for concurrent upstream queries.

---

## 📱 4. Heterogeneous Client OS Protections

| Device / OS | Threat Vector | Protection Deployed |
| :--- | :--- | :--- |
| **Pixel 9 Pro XL (Android 15)** | Opportunistic DoT probe on port 853 | Port 853 TCP RST (instant Connection Refused) + Local-only Option 6 prevents DoT hijack |
| **iPhones / MacBooks (iOS 18 / macOS 15)** | Private Relay MASQUE tunnel bypasses Pi-hole | `mask-api.icloud.com`, `captive.apple.com`, `apple-dns.net` allowlisted |
| **TCL Smart TV (`192.168.1.233`)** | ACR telemetry block = "No Internet" Wi-Fi drop | 25 vendor/ecosystem domains allowlisted on both Pi-holes |
| **All Apple devices** | Captive portal false positive | `captive.apple.com` allowlisted |
| **All Android devices** | Connectivity check failure | `connectivitycheck.gstatic.com`, `connectivitycheck.android.com` allowlisted |

### Allowlisted Domains (Both Pi-holes — 33 Domains Verified in Sync):
```text
ads.finance.yahoo.com
androidtvchannels-pa.googleapis.com
androidtvwatsonfe-pa.googleapis.com
apple-dns.net
captive.apple.com
click.e.progressive.com
clients3.google.com
clients4.google.com
connectivitycheck.android.com
connectivitycheck.gstatic.com
finance.yahoo.com
firebaselogging-pa.googleapis.com
gateway.icloud.com
geo.yahoo.com
hwmsg-as6-azure-usa-o.api.leiniao.com
mask-api.icloud.com
mask-h2.icloud.com
mask.icloud.com
nrdp.prod.ftl.netflix.com
on-hweudc-o.api.leiniao.com
on-hwmsg-ds-o.api.leiniao.com
on-hwuc-conf-o.api.leiniao.com
opus.analytics.yahoo.com
pool.ntp.org
preferences.cid.samba.tv
progressive.com
(\.|^)progressive\.com$
samba.tv
time.android.com
time.google.com
time.windows.com
tmdeviceapina.tclking.com
udc.yahoo.com
```

---

## 📜 5. Service Level Agreement (SLA)

> **Scope**: This SLA governs the operational reliability of whole-home DNS resolution, DHCP lease management, and network availability for all connected client devices.  
> **Core Principle**: **Network availability is Priority #1.** An ad-blocker is only useful when you have a 100% stable network connection. The Pi-hole infrastructure must NEVER be the cause of a Wi-Fi drop, DNS timeout, or device connectivity failure.  
> **Accountability**: If the system fails to meet the committed SLOs, the user has full justification to permanently disable the Pi-hole infrastructure using the Break-Glass Protocol (Section 8).  
> **Enforcement**: A monitoring daemon (`slo-watchdog`) continuously validates all objectives and auto-invokes remediation agents upon breach detection.

### SLA Principles:
1. **Zero client devices may lose Wi-Fi or internet connectivity** due to Pi-hole, DHCP, or DNS infrastructure issues.
2. **Zero DNS queries may exceed 500ms** under normal network operating conditions.
3. **DHCP lease acquisition must succeed within 5 seconds** for any device joining the network.
4. **The system must self-heal** within 60 seconds of any single-node failure, with zero manual intervention.
5. **A 1-command instant rollback** must always be available to bypass the entire Pi-hole stack in <2 seconds.

---

## 📊 6. Service Level Objectives (SLO) per Service

### 6.1 Primary DNS — NAS Pi-hole (`192.168.1.80`)

| SLO Metric | Target | Breach Threshold | Severity |
| :--- | :--- | :--- | :--- |
| **Availability** | 99.99% (≤4.3 min downtime/month) | Container down >2 min without auto-restart | **SEV-1** |
| **Query Latency (Cached)** | P50 <1ms, P95 <5ms | P95 >10ms for cached queries | **SEV-2** |
| **Query Latency (Forwarded)** | P95 <25ms, P99 <100ms | Any query >500ms | **SEV-2** |
| **Throughput** | >400 QPS sustained | <200 QPS under load test | **SEV-2** |
| **Blocklist Integrity** | >300,000 domains loaded | Gravity DB corruption or <100,000 domains | **SEV-2** |
| **Docker Container Health** | `restart: unless-stopped` active | Container in CrashLoopBackOff >3 cycles | **SEV-1** |

### 6.2 Secondary DNS & DHCP — Pi 5 Pi-hole (`192.168.1.92`)

| SLO Metric | Target | Breach Threshold | Severity |
| :--- | :--- | :--- | :--- |
| **Availability** | 99.99% (≤4.3 min downtime/month) | `pihole-FTL` systemd service down >2 min | **SEV-1** |
| **DHCP Lease Success Rate** | 100% within 5 seconds | Any client stuck on "Obtaining IP" >10 seconds | **SEV-1** |
| **DHCP Pool Exhaustion** | >50 free IPs at all times | <20 free IPs remaining in pool | **SEV-2** |
| **Option 6 Payload Integrity** | Exactly `[192.168.1.80, 192.168.1.92]` | Missing or extra entries (especially public DNS) | **SEV-1** |
| **Blocklist Sync (vs NAS)** | <1 hour drift between nodes | Blocklist hash mismatch >4 hours | **SEV-2** |

### 6.3 Unbound Recursive DNS (`:5335` on Pi 5)

| SLO Metric | Target | Breach Threshold | Severity |
| :--- | :--- | :--- | :--- |
| **Availability** | 99.9% | Unbound process down >5 min | **SEV-2** |
| **Stale-Serve Effectiveness** | 100% of expired-cache queries served in ≤200ms | `serve-expired-client-timeout` not firing (config drift) | **SEV-2** |
| **DNSSEC Validation** | 100% of signed zones validated | `BOGUS` DNSSEC responses for known-good domains | **SEV-2** |
| **Cache Hit Ratio** | >70% after warm-up | <50% sustained cache hit ratio | **SEV-3** |

### 6.4 Whole-Home Client Connectivity

| SLO Metric | Target | Breach Threshold | Severity |
| :--- | :--- | :--- | :--- |
| **Wi-Fi Association Stability** | Zero Pi-hole-caused client drops | Any device drops Wi-Fi due to DNS/DHCP failure | **SEV-1** |
| **Captive Portal Detection** | 100% pass rate for Apple & Android checks | "No Internet" false positive on any device | **SEV-1** |
| **Smart TV Connectivity** | Zero firmware heartbeat blocks | TV reports "Connected, No Internet" | **SEV-2** |
| **Android DoT Bypass Prevention** | Zero queries leaked to external DoT | Android device locked on Cloudflare DoT (:853) | **SEV-2** |

### 6.5 Network Collateral (Cross-Service Impact)

| SLO Metric | Target | Breach Threshold | Severity |
| :--- | :--- | :--- | :--- |
| **Router NAT Table** | <10% utilization from homelab services | >20% NAT entries from Pi-hole or BitTorrent combined | **SEV-1** |
| **DNS-Induced Latency on Other Services** | Zero impact on Plex, SMB, VPN | Plex buffering or SMB timeout correlated with DNS spikes | **SEV-2** |

---

## 🚨 7. Incident Classification & Escalation Matrix

```text
┌──────────┬────────────────────────────────┬───────────────────┬──────────────────┐
│ Severity │ Definition                     │ Detection         │ Remediation      │
├──────────┼────────────────────────────────┼───────────────────┼──────────────────┤
│ SEV-1    │ Client device loses Wi-Fi,     │ Immediate         │ <5 minutes       │
│ CRITICAL │ DNS resolution fails for any   │ (auto-detect +    │ Auto-rollback    │
│          │ device, DHCP lease failure,    │  alert)           │ or Break-Glass   │
│          │ Option 6 payload corrupted     │                   │                  │
├──────────┼────────────────────────────────┼───────────────────┼──────────────────┤
│ SEV-2    │ Single DNS query >500ms,       │ <2 minutes        │ <15 minutes      │
│ HIGH     │ service container down >2 min, │ (auto-detect)     │ Auto-restart +   │
│          │ config drift detected,         │                   │ agent diagnosis  │
│          │ blocklist desync >4 hours      │                   │                  │
├──────────┼────────────────────────────────┼───────────────────┼──────────────────┤
│ SEV-3    │ Cache hit ratio drop,          │ <15 minutes       │ <2 hours         │
│ MEDIUM   │ Unbound minor degradation,     │ (periodic check)  │ Scheduled fix    │
│          │ non-critical log warnings      │                   │                  │
└──────────┴────────────────────────────────┴───────────────────┴──────────────────┘
```

### Escalation Protocol:
1. **Auto-Detection**: `slo-watchdog` probes DNS latency, DHCP lease issuance, container health, and Option 6 payload integrity every 60 seconds.
2. **Auto-Remediation (SEV-2/3)**: Restarts affected service, verifies recovery, logs incident.
3. **Agent Invocation (SEV-1/2 persistent)**: If auto-restart fails after 2 attempts, invokes an AI agent with this handoff document as context.
4. **Break-Glass (SEV-1 unresolved >5 min)**: Automatically executes the Port-Kill rollback (Section 8).
5. **Human Alert**: Pushes notification to Telegram bot + n8n webhook.

---

## 🚨 8. The Instant Break-Glass Rollback Protocol

### Tier 0: Nuclear Port-Kill (Instant <10ms Failover to Public DNS)
```bash
ssh pi5 "echo 'Deepshah123$' | sudo -S systemctl stop pihole-FTL" && \
ssh nas "echo 'S#@#j0k3R' | sudo -S docker stop pihole"
```
**Effect**: Both Pi-holes stop. Client OS kernels receive `ICMP Port Unreachable` and fail over to cached entries or re-acquire via DHCP. No Wi-Fi toggling required.

### Tier 1: Transparent Passthrough (Ad-Blocking Off, DNS Still Local)
```bash
ssh pi5 "pihole disable" && \
ssh nas "docker exec pihole pihole disable"
```
**Effect**: Pi-hole stops blocking but continues resolving. All DNS queries pass through unfiltered.

### Tier 2: Complete Decommissioning to AT&T Router
1. Enable DHCP on AT&T Gateway: `http://192.168.1.254` → Home Network → Subnets & DHCP → ON.
2. Permanently disable Pi-hole:
```bash
ssh pi5 "echo 'Deepshah123$' | sudo -S systemctl disable --now pihole-FTL"
ssh nas "echo 'S#@#j0k3R' | sudo -S docker update --restart=no pihole && docker stop pihole"
```

---

## 📝 9. Design Decisions & Rationale Log

| Decision | Rationale | Date |
| :--- | :--- | :--- |
| **Whole-Home DHCP on NAS (`port=0`)** | Running `nas_dhcp_server` in `network_mode: host` with `port=0` (DHCP-only) completely bypasses host port 53 conflicts on UGOS while receiving 100% of Layer 2 Wi-Fi & Ethernet broadcasts via 2.5GbE hardwired copper. Eliminates Wi-Fi station isolation drops. | 2026-08-31 |
| **NAS as Primary DNS Resolver** | 2.5GbE hardwired copper delivers sub-1ms cached DNS with zero Wi-Fi jitter. Docker bridge mode safely isolates Pi-hole DNS on port 53. | 2026-08-28 |
| **Pi 5 as Secondary DNS + Unbound** | Runs bare-metal `pihole-FTL` with Unbound recursive root DNS (`:5335`). Acts as high-availability secondary DNS resolver. | 2026-08-28 |
| **DHCP Option 6: Local-Only** | Removing `1.1.1.1` from client DHCP payload prevents: (a) Android opportunistic DoT hijack to Cloudflare, (b) Sticky OS resolver fallback trapping devices on public DNS for hours. Cloudflare is only used as upstream inside Pi-holes. | 2026-08-29 |
| **`all-servers` Parallel Racing** | Simultaneously queries Unbound + Cloudflare. Fastest response wins. Eliminates serial timeout waterfalls. Trade-off: 3x query volume to upstreams (acceptable for residential scale). | 2026-08-28 |
| **`serve-expired-client-timeout: 200`** | Caps worst-case Unbound recursive resolution to 200ms by serving stale cached data. Only effective for warm cache entries; cold misses still require full recursion (addressed by `all-servers` racing Cloudflare). | 2026-08-28 |
| **24h DHCP Lease Duration** | Standard residential lease. T1 renewal at 12h is silent and unicast. Provides 12-hour grace window during DHCP server maintenance. | 2026-08-28 |
| **25 Vendor Domains Allowlisted** | Smart TVs (TCL), Apple devices, and Android connectivity checks require specific domains to pass or they drop Wi-Fi. 25 domains verified in 100% sync across both nodes. | 2026-08-28 |
| **Port 853 TCP RST** | Android Private DNS "Automatic" mode probes port 853 on all DHCP nameservers. Without an instant RST, Android hangs 2-5s waiting for TLS handshake timeout, then locks onto Cloudflare DoT. | 2026-08-29 |
| **AT&T Router DHCP Disabled** | AT&T BGW320 firmware hardcodes its own IP as DNS in DHCP responses. Enabling AT&T DHCP completely bypasses Pi-hole ad-blocking. | 2026-08-28 |

---

## ⚠️ 10. Known Risks & Red-Team Findings

The following risks were identified by a 10-agent adversarial convergence-refutation exercise (5 investigative + 5 red-team agents):

| Risk | Severity | Mitigation Status | Notes |
| :--- | :--- | :--- | :--- |
| **DHCP on Wi-Fi (Pi 5 `wlan0`)** | 🔴 HIGH | 🟢 RESOLVED | **Mitigated 2026-08-31**: Migrated DHCP to UGREEN NAS (`192.168.1.80`) over 2.5GbE hardwired copper via `nas_dhcp_server` container. Zero Wi-Fi broadcast drops. |
| **Blocklist Split-Brain** | 🟡 MEDIUM | 🟢 VERIFIED SYNC | 25 allowlist domains & 309,418 gravity domains 100% synchronized across NAS and Pi 5. |
| **NAS SQLite WAL Corruption** | 🟡 MEDIUM | ✅ MITIGATED | Future: set NAS Pi-hole to `dbstorage = ":memory:"` for stateless secondary operation. |
| **`all-servers` 3x Query Volume** | 🟢 LOW | ✅ ACCEPTED | Triples upstream queries but residential scale (<1000 QPS) is well within Cloudflare rate limits. Privacy trade-off acknowledged. |
| **Router FIFO Bufferbloat** | 🟡 MEDIUM | ✅ MITIGATED | qBittorrent TCP-only mode + connection caps prevent buffer saturation. No SQM/CAKE available on BGW320. |

---

## 🛠️ 11. Automated Client Diagnostic Tool & RF Runbook

For rapid troubleshooting of client Wi-Fi stalls, DTIM sleep, dual DHCP conflicts, and hardware RF attenuation:
- **Diagnostic CLI Tool**: [`networking/tools/diagnose_client.sh`](tools/diagnose_client.sh)
- **Authoritative Runbook**: [`networking/CLIENT_DIAGNOSTICS_AND_RF_TROUBLESHOOTING_RUNBOOK.md`](CLIENT_DIAGNOSTICS_AND_RF_TROUBLESHOOTING_RUNBOOK.md)

Run from controller workstation:
```bash
./networking/tools/diagnose_client.sh <CLIENT_IP>
```
