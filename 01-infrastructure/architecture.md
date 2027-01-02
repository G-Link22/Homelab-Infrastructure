# Architecture

## Overview

Single-node Proxmox VE host on the home LAN. One Ubuntu Server VM handles WireGuard for remote access. The rest of the workload is planned and will grow over time.

## Diagram

```
                    ┌──────────┐
                    │ Internet │
                    └────┬─────┘
                         │
                    ┌────┴─────┐
                    │  Router   │  192.168.1.1
                    └────┬─────┘
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
     ┌────────────────┐    ┌────────────────┐
     │  Other devices │    │   Proxmox VE   │  192.168.1.2
     │  (laptops, etc)│    │   9.1.1        │
     └────────────────┘    │                │
                           │  ┌──────────┐  │
                           │  │ VM 102   │  │
                           │  │ Ubuntu   │◄────────── WireGuard tunnel
                           │  │ Server   │  │            (10.10.10.0/24)
                           │  │          │  │
                           │  └──────────┘  │
                           │                │
                           │  ┌ ─ ─ ─ ─ ┐   │
                           │  │ Other   │   │
                           │  │ VMs     │   │
                           │  └ ─ ─ ─ ─ ┘   │
                           └────────────────┘

                    ┌──────────────┐
                    │ Remote device│
                    │ (laptop, etc)│
                    └──────────────┘   
```

## Design Decisions

- **Proxmox over VMware/Hyper-V:** open-source, Linux-based, supports both KVM and LXC, no licensing cost.
- **Single node:** cost and space constraints. A second node for clustering is a future project.
- **Flat network, no VLANs:** one NIC, unmanaged switch. VLANs require a managed switch, which is on the future list.
- **WireGuard over per-service port forwarding:** only one port is exposed (the tunnel). Once connected, the remote device reaches all VMs directly without exposing additional ports, reducing the attack surface.

## Future Direction

See `09-future-improvements/` for planned additions.   
