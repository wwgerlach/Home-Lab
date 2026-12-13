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
| admin | Administration only | Full |
| [file account] | Windows mapped drives | [shares, read/write] |
| [service account] | [container / backup use] | [limited to what it needs] |

## Shared Folders
| Share | Purpose | Who has access | Mapped as |
|---|---|---|---|
| [storage-pool] | [general files] | [accounts] | [drive letter] |
| [jellyfin] | [media library] | [accounts] | [drive letter] |

## Services & Containers
### Jellyfin
- Runs in Container Manager (compose project)
- Runs as: [service account]
- Config / media paths: [paths]
- Update steps: [steps]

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
