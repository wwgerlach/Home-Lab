# Home NAS Documentation

Documentation for my Synology NAS: hardware, network layout,
accounts and permissions, services, backups, and troubleshooting.
Sensitive details (passwords, keys, exact IPs) are intentionally omitted.

## Overview

- **Purpose:** File storage, backups, media server, DNS and VPN
- **Last updated:** 12/13/26
- ![Network diagram](images/network-diagram.png)

## Hardware & Software

- **Model:** Synology DS423+
- **DSM version:** DSM 7.4.1-90080 Update 2
- **Drives / RAID:** x1 Seagate IronWolf 10 TB Hard Drive
- **Volumes:** A single volume used for mass storage

## Network

- **LAN:** Static IP - 10.0.0.131
- **Remote access:** Tailscale (Tailnet only, no port forwarding)
- **DNS:** Pi-hole for LAN DNS, Tailscale MagicDNS for Tailnet names
- **SSH:** Disabled

## Accounts & Permissions

| Account | Purpose | Access |
|---|---|---|
| Billy | Administrator account | Full R/W |
| File-storage | Windows mapped drives | storage-pool R/W, jellyfin R/W |
| Media | Jellyfin service sign-in | jellyfin read-only, docker R/W |
| Drive | Synology Drive service | homes R/W |
| Backup | Backup services sign-in | None |

## Shared Folders

| Share | Purpose | Who has access | Mapped as |
|---|---|---|---|
| storage-pool | General files | Billy R/W, File-storage R/W | NAS Storage (Z:) |
| jellyfin | Media library | Billy R/W, File-storage R/W, Media read-only | Jellyfin (Y:) |
| homes | Synology Drive cloud | Billy R/W, Drive R/W | N/A |
| backups | System backups | Billy R/W | N/A |
| docker | Docker files | Billy R/W, Media R/W | N/A |

## Services & Containers

### Jellyfin

- **What it does:** Media server
- **Compose file:** `volume1/docker/jellyfin/compose.yaml`; ![YAML config](files/jellyfin-config.yaml)
- **Image:** `jellyfin/jellyfin:12.4`
- **Version (checked Dec 2026):** Server 12.4, Web 12.4, Build 12.4
- **Runs in:** Container Manager, compose project `jellyfin`
- **Runs as:** UID 1030, GID 100 (`jellyfin`, in the `users` group)
- **Paths:**

| NAS path | Container path | Purpose |
|---|---|---|
| `/volume1/docker/jellyfin/config` | `/config` | Settings and database |
| `/volume1/docker/jellyfin/cache` | `/cache` | Cache and transcode temp files |
| `/volume1/jellyfin` | `/media` (read-only) | Media library |

- **Update steps:** back up the config folder, stop the project,
  pull the new image, start it, verify the library loads
- **Known issues:** none so far

### Pi-hole

- **What it does:** Network-wide DNS filtering / ad blocking
- **Compose file:** `volume1/docker/pihole/compose.yaml`; ![YAML config](files/pihole-config.yaml)
- **Runs in:** Container Manager, compose project `pihole`
- **Image:** `pihole/pihole:2026.11.0`
- **Versions (checked Dec 2026):** Core v6.6, FTL v6.9, Web v6.6.1
- **Networking:** host mode; DNS on port 53 at 10.0.0.131
- **Web admin:** http://10.0.0.131:8081 (moved from the default port via `FTLCONF_webserver_port`)
- **DNS listening mode:** `all` (accepts queries on all interfaces); safe here because DNS is not exposed to the internet
- **Admin password:** set via `FTLCONF_webserver_api_password` (kept out of the repo)
- **Paths:**

| NAS path | Container path | Purpose |
|---|---|---|
| `/volume1/docker/pihole/etc-pihole` | `/etc/pihole` | Settings, blocklists, query database |

- **Clients using it:** Tailscale DNS / 2 PCs / Several IoT devices
- **Update steps:** back up the config folder, stop the project, pull the new image, start it, confirm DNS resolves and the admin page loads
- **Known issues:** none so far

## Backups

- **What is backed up:** [shares, configs]
- **Where it goes:** [destination]
- **Schedule:** [frequency]
- **Restore steps:** [steps]
- **DSM configuration backup:** [last export date, location]

## Maintenance

- DSM and package updates: [how often / how]
- Drive health checks: [schedule]
- Tailscale updates: [how]

## Troubleshooting Log

- **Windows error 1219 when mapping a second share:** Fixed by mapping both shares to the NAS using the same LAN address, \\10.0.0.131\jellyfin and \\10.0.0.131\storage-pool. Windows blocks multiple connections to one server under different credentials or names, and using one address for both avoids this.
- **"Not accessible / no permission" when mapping the Jellyfin share as the Media account:** Resolved by using the File-storage account for the Windows drive mappings, and keeping Media as the container-only account. Exact cause unknown.
  
## Lessons Learned

TBD
