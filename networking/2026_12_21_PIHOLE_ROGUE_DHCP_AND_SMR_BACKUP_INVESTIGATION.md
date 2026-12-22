# 2026-12-21 Investigation: Pi-hole Bypass, Rogue DHCP, UDP Drops & Paused SMR Backups

> **Origin**: Live forensic investigation across MacBook (`192.168.1.132`), Raspberry Pi 5 (`192.168.1.92`), UGREEN DXP2800 NAS (`192.168.1.80`), and AT&T BGW620 (`192.168.1.254`).  
> **Companion Docs**:  
> - Hybrid DNS Architecture: [./ATT_BGW620_GATEWAY_ARCHITECTURE_AND_HYBRID_DNS_KNOWLEDGE.md](./ATT_BGW620_GATEWAY_ARCHITECTURE_AND_HYBRID_DNS_KNOWLEDGE.md)  
> - DNS Operational Contract: [./DNS_NETWORK_HANDOFF.md](./DNS_NETWORK_HANDOFF.md)  
> - SMR Interconnect Runbook: [../ugreen_nas/storage/PI5_SMR_ARCHIVAL_INTERCONNECT.md](../ugreen_nas/storage/PI5_SMR_ARCHIVAL_INTERCONNECT.md)  
> **Status**: Fixes applied & verified (2026-12-22); 2 session TODOs remaining below.

---

## 1. Trigger & Reported Symptoms

1. **Pi-hole seemingly non-functional**, suspected to coincide with switching the Linksys extender (`Uptop`, `192.168.1.122`) to the same SSID/password as `Rimjhim`.
2. **NAS compressed backups to the Pi 5 8TB SMR drive** appeared paused/stale.

---

## 2. Issue 1: Pi-hole & Linksys `Uptop` → `Rimjhim`

### Evidence Collected
- **Both Pi-holes healthy and in sync**: `pihole-FTL` + `unbound` (`127.0.0.1:5335`) active on Pi 5; Docker `pihole` healthy on NAS. Both loaded **313,854** gravity domains with identical domain lists (25 allow, 8 exact deny including `mask.icloud.com`, `mask-api.icloud.com`, `dns.google`, `cloudflare-dns.com`, `use-application-dns.net`, and 1 regex allow).
- **Direct resolution & blocking verified** from Mac (`192.168.1.132`): `google.com` resolves in ~5 ms; `googleads.g.doubleclick.net`, `pagead2.googlesyndication.com`, `c.amazon-adsystem.com`, and `analytics.google.com` all return `0.0.0.0`.
- **Historical blocking gap (already recovered)**: Both Pi-holes logged `blocked = 0` on Nov 28–29; blocking resumed Nov 30 and remained active (Dec 21: Pi 5 `23,451` queries / `3,566` blocked; NAS `3,927` / `282`).
- **Why most devices bypass Pi-hole**: Under the Oct 23 Hybrid DNS model, the AT&T BGW620 assigns `DNS = 192.168.1.254` via DHCP. Switching `Uptop` to `Rimjhim` moved clients onto the `Rimjhim` Wi-Fi profile, which uses gateway DNS unless manually overridden. Only `.132` (Mac), `.70` (iPhone), `.122` (`Linksys16253`), `.80` (NAS), and `127.0.0.1` (Pi 5) were querying Pi-hole. Devices with **0 queries** reaching Pi-hole: `Pixel-11-Pro` (`.169`), `Deep-s-Tab-S10` (`.76`), `iPad` (`.71`), `Mac` (`.108`, `.173`), `macmini` (`.162`), `aurora` (`.111`), `it13max` (`.155`), `Sony BRAVIA` (`.97`).
- **Rogue `nas_dhcp_server` still running on NAS**: Because `restart: unless-stopped` was still set, the Dec 8 NAS reboot brought `nas_dhcp_server` back up (`network_mode: host`, `pool 192.168.1.190–.250`, Option 6 `192.168.1.92,192.168.1.80`), actively answering `DHCPINFORM`/`DHCPACK` for `192.168.1.108` and `Linksys16253`.
- **Linksys `192.168.1.122` traffic**: Resumed querying Pi 5 heavily on **Dec 19 15:32 PST** (`7,383` queries on Dec 21, including `2,020` `mask.icloud.com` and `337` `mask-api.icloud.com`). Note: `.122` drops ICMP and management ports (`22, 53, 80, 443, 8080, 8443, 52000`).
- **Intermittent NAS→Pi 5 UDP packet drops**:
  - **Dec 9–18**: `14,398 / 14,400` (99.99%) single-packet `google.com` probes from `.80` reached Pi 5.
  - **Dec 19 13:22–13:24 PST**: Pi 5 `eth0` flapped down/up (`1Gbps/Full`).
  - **Dec 19 15:00 onward**: Single-packet UDP probes began dropping before reaching `pihole-FTL` (Dec 19: `1,407/1,440`; Dec 20: `1,369/1,440`; Dec 21: `1,109/~1,190`, ~6.8% loss, `14` SEV-2 double-drop logs in `nas_slo_watchdog`).
  - **Overnight check (Dec 22)**: `2` additional SEV-2 timeouts occurred (`2026-12-22T13:05:34Z`, `14:18:46Z`) **after** stopping `nas_dhcp_server`, ruling out the rogue DHCP container as the cause of the drops.
  - **Strongest suspect**: `ethtool --show-eee eth0` on Pi 5 reports **`EEE status: enabled - active`, `Tx LPI: 250000 us`**, while NAS has EEE disabled. (20 rapid back-to-back probes succeeded `20/20` at `1.14 ms` avg.)
- **Non-atomic gravity sync**: `/usr/local/bin/sync-pihole-to-nas.sh` on Pi 5 piped directly over the live NAS `gravity.db` without temp-file + `mv`.

### Applied Fixes
1. Stopped & disabled `nas_dhcp_server` (`docker update --restart=no && docker stop`), backed up `/volume2/docker/dhcp_server/docker-compose.yml` to `.bak-20261221`, and gated `dhcp-server` behind `profiles: [dhcp-standby]`. Verified UDP port `67` is closed on NAS while `pihole` and `nas_slo_watchdog` remain up.
2. Updated `/usr/local/bin/sync-pihole-to-nas.sh` on Pi 5 (backup at `.bak-20261221`) to stream to `.tmp` files and atomically `mv -f` before running `pihole reloadlists`. Verified with `bash -n`.

---

## 3. Issue 2: NAS Compressed Backup → Pi 5 8TB SMR Drive

### Evidence Collected
- Last successful run before remediation: **`Mon Sep 28, 2026 03:30:43 MST`** (`docker_state_backup_20260928_033033.tar.gz`, `72,369,089` bytes)—~12 hours before the NAS rebooted (`Sep 28 15:09 MST`, and again `Dec 8`).
- Root cause: The daily `03:30 AM` timer lived under `/home/Deep Shah/.config/systemd/user/docker-backup.timer` on a separate UGOS overlay mount with `0777` permissions (emitting systemd warnings). After reboot it remained `inactive (dead)` (`NextElapseUSecRealtime=` empty, `WantedBy=` empty, `0 timers listed`). In contrast, system-level units under `/etc/systemd/system/` (`pi5-smr-mount.service`, `redroid-daily-uploader.timer`) persist cleanly across UGOS reboots.
- Secondary bugs found:
  - `create_daily_docker_snapshot.sh` backed up legacy Pi-hole v5 `pihole-FTL.conf` (missing) and skipped Pi-hole v6 **`pihole.toml`** and **`custom.list`**.
  - 7-day local NVMe retention pruning ran *before* SMR sync rather than *after* upload succeeded.
  - `pi5-smr-mount.service` failed on Dec 8 boot (`status=32`), but `sync_to_smr_archive.sh` already uses a direct user-space `smbclient` fallback with zero idle CIFS polling—leaving `/mnt/smr-archive` unmounted preserves 0 RPM SMR spindown. (Zero references to `/mnt/smr-archive` found in `homepage` or `arr_stack`.)

### Applied Fixes & Verification
1. Updated `/volume2/docker/backups/create_daily_docker_snapshot.sh` (backup at `.bak-20261221`) to include `pihole.toml` and `custom.list`, and moved SMR upload *before* local 7-day NVMe retention pruning. Passed `bash -n`.
2. Disabled the flaky user-level timer (`systemctl --user disable --now docker-backup.timer`) and fixed unit permissions to `0644`.
3. Installed & enabled system-level `/etc/systemd/system/docker-backup.{service,timer}` (`0644 root:root`, `User=Deep Shah`, `Group=admin`, `OnCalendar=*-*-* 03:30:00`, `Persistent=true`, `RandomizedDelaySec=300`).
4. **Manual live run (Dec 21 20:54 MST)**: `status=0/SUCCESS`, `12/12` atomic SQLite DB snapshots, `pihole.toml` + `custom.list` included, `tar -tzf` passed, bit-for-bit identical SHA-256 (`ff8ae8c17917ac5a425d1216f58ac945a586660e3eb036f73f0fe5b22ce99c68`, `108,494,491` bytes) on both NAS NVMe and Pi 5 SMR (`9` total archives preserved).
5. **First unattended scheduled run (Dec 22 03:34:11 MST)**: Fired automatically via `docker-backup.timer`, completed in ~14 s (`12/12` DBs, `104M`, uploaded at `113,525.6 kb/s`), skipped existing Dec 21 archive, next trigger **`Wed 2026-12-23 03:30:02 MST`**.

---

## 4. Remaining Session TODOs (Complete Before End of Session)

- [ ] **TODO 1 — Configure manual Pi-hole DNS on `Rimjhim` for personal devices** (`192.168.1.92`, `192.168.1.80`; IPv6 `Link-local only` on Apple, Private DNS `Off` on Android) for devices currently bypassing Pi-hole: `Pixel-11-Pro` (`.169`), `Deep-s-Tab-S10` (`.76`), `iPad` (`.71`), `Mac` (`.108`, `.173`), `macmini` (`.162`), `aurora` (`.111`), `it13max` (`.155`), and optionally `Sony BRAVIA` (`.97`).
- [ ] **TODO 2 — Disable Pi 5 `eth0` Energy-Efficient Ethernet (EEE) & verify drops stop**: Run `ssh pi5 "sudo ethtool --set-eee eth0 eee off"` (resets link ~1–2 s; reversible with `eee on`) and monitor `nas_slo_watchdog` logs to confirm NAS→Pi 5 UDP `2002ms` timeouts return to ~0%.
