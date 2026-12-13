# Home-Lab# Home NAS Documentation

Documentation for my Synology NAS: hardware, network layout,
accounts and permissions, services, backups, and troubleshooting.
Sensitive details (passwords, keys, exact IPs) are intentionally omitted.

## Overview
- **Purpose:** [file storage, backups, media server, DNS, etc.]
- **Last updated:** [date]
- ![Network diagram](images/network-diagram.png)

## Hardware & Software
- **Model:** Synology DS423+
- **DSM version:** [version]
- **Drives / RAID:** [drive count, sizes, RAID type or SHR]
- **Volumes:** [volume names, purpose]

## Network
- **LAN:** [IP scheme]
- **Remote access:** Tailscale (tailnet only, no port forwarding)
- **DNS:** [Pi-hole for LAN DNS, Tailscale MagicDNS for tailnet names]
- **SSH:** [enabled / disabled, method used]

## Accounts & Permissions
|---|---|---|
| admin | Administration only | Full |
| [file account] | Windows mapped drives | [shares, read/write] |
| [service account] | [container / backup use] | [limited to what it needs] |

## Shared Folders
|---|---|---|---|
| [storage-pool] | [general files] | [accounts] | [drive letter] |
| [jellyfin] | [media library] | [accounts] | [drive letter] |

## Services & Containers
- [purpose, install method, config location, update tutorial]

### Jellyfin
- Runs in Container Manager (compose project)
- Runs as: [service account]
- Config / media paths: [paths]
- Update steps: [steps]

### Pi-hole
- [purpose, install method, config location]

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
- [Next issue]

## Lessons Learned
- [What you'd do differently, or decisions worth explaining]
