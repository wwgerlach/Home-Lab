# Home-Lab# Home NAS Documentation

Documentation for my Synology NAS: hardware, network layout,
accounts and permissions, services, backups, and troubleshooting.
Sensitive details (passwords, keys, exact IPs) are intentionally omitted.

## Overview
- **Purpose:** File storage, backups, media server, DNS and VPN
- **Last updated:** 12/10/26
- ![Network diagram](images/network-diagram.png)

## Hardware & Software
- **Model:** Synology DS423+
- **DSM version:** DSM 7.4.1-90080 Update 2
- **Drives / RAID:** x1 Seagate IronWolf 10 TB Hard Drive
- **Volumes:** A single volume used for mass storage

## Network
- **LAN:** Static IP - 10.0.0.x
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
- **Runs in:** Container Manager, compose project `jellyfin`
- **Compose file:** `volume1/docker/jellyfin/compose.yaml` (copy included in repo)
- **Image:** `jellyfin/jellyfin:latest`
- **Networking:** host mode (no port mapping); web UI at http://10.0.0.131:8096
- **Restart policy:** `unless-stopped`
- **Runs as:** UID 1030, GID 100 (`[service account name]`, in the `users` group)
- **Timezone:** America/New_York
- **Hardware transcoding:** `/dev/dri` passed through to the container
- **Paths:**

| NAS path | Container path | Purpose |
|---|---|---|
| `/volume1/docker/jellyfin/config` | `/config` | Settings and database |
| `/volume1/docker/jellyfin/cache` | `/cache` | Cache and transcode temp files |
| `/volume1/jellyfin` | `/media` (read-only) | Media library |

- **Update steps:** back up the config folder, stop the project,
  pull the new image, start it, verify the library loads
- **Known issues:** [anything you've hit, and the fix]
- ![YAML config](files/jellyfin-config.yaml)

### Pi-hole
- Purpose: network-wide DNS ad blocking
- Install method: [Container Manager / other]
- Config location: [path]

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
- **Windows error 1219 when mapping a second share:**
  [cause, fix]

## Lessons Learned
TBD
