# 🎬 Plex & *Arr Stack (UGREEN DXP2800) — Single Source of Truth

> **Target Device**: UGREEN DXP2800 (Intel N100, 8GB DDR5 RAM, 10TB IronWolf CMR Volume 1)  
> **Status**: 🟢 **Operational & Production Verified** (All 8 Services Healthy)  
> **Transcoding Engine**: Intel QuickSync Video (Hardware Transcoding via `/dev/dri` render group `105`)  
> **Storage Architecture**: Unified `/volume1/data` mount enabling true zero-copy atomic hardlinks  

---

## 1. Service Catalog & Endpoints

| Service | Port | LAN URL | Purpose |
| :--- | :--- | :--- | :--- |
| **Plex** | `32400` | [http://192.168.1.80:32400/web](http://192.168.1.80:32400/web) | Hardware-accelerated media streaming (Intel QuickSync `/dev/dri`) |
| **Prowlarr** | `9696` | [http://192.168.1.80:9696](http://192.168.1.80:9696) | Centralized Indexer Manager (1337x, Nyaa, TPB, YTS, LimeTorrents auto-synced) |
| **Radarr** | `7878` | [http://192.168.1.80:7878](http://192.168.1.80:7878) | Movies automation & quality scoring |
| **Sonarr** | `8989` | [http://192.168.1.80:8989](http://192.168.1.80:8989) | TV Shows automation & season tracking |
| **qBittorrent**| `8080` | [http://192.168.1.80:8080](http://192.168.1.80:8080) | Torrent client with direct SATA I/O (Default user: `admin`, port `6881`) |
| **Bazarr** | `6767` | [http://192.168.1.80:6767](http://192.168.1.80:6767) | Subtitle auto-sync and management |
| **Seerr** | `5055` | [http://192.168.1.80:5055](http://192.168.1.80:5055) | Media discovery & request portal (Overseerr successor v3.4.1) |
| **Tautulli** | `8181` | [http://192.168.1.80:8181](http://192.168.1.80:8181) | Plex stream analytics, monitoring, & QuickSync HW transcode verification |

---

## 2. Key Architecture & Migrated Tokens

### 1. Migrated Application Tokens & Integrations
* **Prowlarr API Key**: `eb674050f3e24beaa54b515dbb7a01ac`
* **Radarr API Key**: `30ad1ab196a04184b11289e39a695f20`
* **Sonarr API Key**: `7385f68a846a416d9964d08d1eccda12`
* **Tautulli MovieDB API Key**: `e9a6655bae34bf694a0f3e33338dc28e`
* **Seerr API Key**: `MTc4NzI5MzM4ODAwMTZmODg3ZWJlLTU5NWItNDA5My1hOTczLThmZDAwYjExMmRlMQ==`

### 2. Intel QuickSync Hardware Acceleration
* **Host Nodes**: `/dev/dri/card0` (video group `44`), `/dev/dri/renderD128` (render group `105`).
* **Container Group Mapping**: Plex container configured with `group_add: ["105", "44"]` and `devices: - /dev/dri:/dev/dri` so the internal process has full hardware access to Intel QuickSync for 4K HDR tone mapping.

### 3. Zero-Copy Atomic Hardlinks
* **Unified Data Path**: Both downloaders and \*Arr apps share `/volume1/data:/data`.
* **Inodes Validation**: Verified that completed torrents in `/data/torrents/movies/` link directly to `/data/media/movies/` with **0 MB duplicate disk space** and instant migration.

### 4. Language Scoring Custom Formats & Subtitle Pipeline
Applied across all Quality Profiles in both Radarr and Sonarr:
* **Hindi Audio**: `+500` (regex: `(?i)\b(hindi)\b`)
* **Hindi Dual Audio**: `+400` (regex: `(?i)(?=.*\b(hindi)\b)(?=.*\b(dual.audio|dualaudio|dual)\b)`) — *Strictly requires "Hindi" alongside "Dual Audio" to prevent foreign dubs from matching.*
* **Hindi Dubbed**: `+300` (regex: `(?i)(Hindi.Dubbed|HindiDubbed)`)
* **Foreign Dubs / Unwanted**: `-10,000` (regex: `(?i)\b(dublado|legenda|legendado|castellano|latino|french|vff|vfq|german|deutsch|italian|ita|russian|rus|audio.latino)\b`) — *Heavy penalty to automatically reject non-English/non-Hindi dubs.*

### 5. Bazarr Subtitle Automation
* **Language Profile**: English (`en`) enabled as primary language profile across all series and movies.
* **SignalR Integration**: Real-time event hooks connected to Sonarr (`http://sonarr:8989`) and Radarr (`http://radarr:7878`).
* **Providers Configured**: Zero-auth providers active (`subf2m`, `tvsubtitles`, `yifysubtitles`, `supersubtitles`).


---

## 3. Directory Layout on 10TB IronWolf (Volume 1)

```text
/volume1/
├── docker/
│   └── arr_stack/
│       ├── docker-compose.yml
│       ├── plex/
│       ├── qbittorrent/
│       ├── radarr/
│       ├── sonarr/
│       ├── prowlarr/
│       ├── bazarr/
│       ├── overseerr/
│       └── tautulli/
└── data/
    ├── torrents/
    │   ├── incomplete/
    │   ├── movies/
    │   └── tv/
    └── media/
        ├── movies/
        ├── tv/
        └── music/
```

---

## 4. Decommissioning & Legacy Status on Pi 5
* **Raspberry Pi 5 Cleanup**: All 8 media containers and 5.07GB of unused Docker images deleted from `192.168.1.92`.
* **Reclaimed Pi 5 Storage**: 101GB free space (10% utilization).
* **Dedicated Role**: Raspberry Pi 5 is 100% dedicated to **Pi-hole v6** whole-home DNS filtering and high availability.

---

## 5. Known Bugs, Network Incidents & qBittorrent Hardening

### SEV-1 Incident: AT&T BGW620 NAT Exhaustion from Port-Forwarded BitTorrent & DHT (2026-12-03)
* **Issue**: All LAN/Wi-Fi clients (`Mac`, `Pixel 9 Pro XL`, work Mac) experienced severe network degradation (`2,500–3,100 ms` latency, `33–60%` packet loss to `1.1.1.1` and `192.168.1.80`) while ISP-to-gateway speedtests in AT&T Smart Home Manager still reported full speed.
* **Root Cause**:
  1. Port-forwarding `TCP 6881 → 192.168.1.80` on the AT&T BGW620 (`apphosting.ha`) combined with `max_connec: 300` and `dht: True` (`347+` UDP nodes) flooded the BGW620's NAT/session table.
  2. Even after removing `TCP 6881` and capping `max_connec: 100`, restarting `qbittorrent` with `dht: True` immediately spiked `1.1.1.1` latency to `996 ms` (`max 1,580 ms`) due to startup DHT UDP bursts across restored torrents.
  3. Additionally, torrents started with `force_start: true` (`forcedUP`) bypass `max_ratio: 1` and continue seeding past `1:1` (observed at `13.11` and `10.82` ratio) until `force_start` is explicitly cleared.
* **Fix Applied (Verified No-VPN Safe Baseline)**:
  * Removed `qBittorrent` (`TCP 6881`) port forward from AT&T BGW620 (`http://192.168.1.254/cgi-bin/apphosting.ha`) and set `upnp: false`.
  * Disabled `dht: false` and `lsd: false` in qBittorrent.
  * Enforced `bittorrent_protocol: 1` (TCP-only), `encryption: 1` (Require), `max_connec: 100`, `max_connec_per_torrent: 25`, `max_uploads: 8`, `max_active_uploads: 2`, `max_active_torrents: 5`, `up_limit: 2097152` (2 MB/s).
  * Enforced `max_ratio_enabled: true`, `max_ratio: 1`, `max_ratio_act: 0` (stop on 1:1) and cleared `force_start` on completed torrents.
  * **Verified Recovery**: `1.1.1.1` dropped from `2,758 ms` (`33%` loss) to `34–197 ms` (`0%` loss); `192.168.1.80` dropped from `3,125 ms` (`60%` loss) to `37–125 ms` (`0%` loss).
* **Operational Takeaways**:
  * **Sequential Viewing**: Grabbing individual 1080p episodes (`S05E01`–`S05E08`) with `seq_dl` + `firstLastPiecePrio` allows Sonarr to import Episode 1 into Plex immediately rather than blocking on a multi-GB season pack.
  * **High-Throughput Without NAT Exhaustion**: Never open `TCP 6881` directly on the AT&T BGW620. If unfirewalled `50+ MB/s` torrenting + ISP privacy is required, route `qbittorrent` through a **Gluetun (WireGuard) VPN container** (`network_mode: "service:gluetun"`) with a port-forwarding VPN provider—the gateway only sees **1 single WireGuard UDP session** instead of hundreds of peer NAT entries.
