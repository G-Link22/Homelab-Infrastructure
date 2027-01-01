# Proxmox VE Configuration

## Installation

| Item | Value |
|---|---|
| Version | 9.1.1 |
| Base OS | Debian 13 |
| Install Method | USB (ISO flashed) |
| Hostname | pve |
| Management IP | 192.168.1.2/24 |
| Gateway | 192.168.1.1 |
| DNS | 1.1.1.1 |

## Network

Single physical NIC (`nic0`) bridged to `vmbr0`. All VMs sit on the same subnet as the home LAN. No VLANs.

```ini
# /etc/network/interfaces
auto lo
iface lo inet loopback

auto nic0
iface nic0 inet manual

auto vmbr0
iface vmbr0 inet static
    address 192.168.1.2/24
    gateway 192.168.1.1
    dns-nameservers 1.1.1.1
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0
```

## Storage

| Storage ID | Type | Content |
|---|---|---|
| local | dir | ISOs, templates, VM configs |

Just the default `local` pool. VM disks live under `/var/lib/vz/images/`.

## Access

- **Web UI:** `https://192.168.1.2:8006`
- **SSH:** password-based
- **Repository:** no-subscription (`pve-no-subscription`)   
