# Network Overview

## Diagram

```
                    ┌──────────┐
                    │ Internet │
                    └────┬─────┘
                         │
                    ┌────┴─────┐
                    │  Router  │  192.168.1.1
                    └────┬─────┘
                         │
              ┌──────────┴──────────┐
              │                     │
              ▼                     ▼
     ┌────────────────┐    ┌────────────────────────────┐
     │ Other devices  │    │   Proxmox VE 9.1.1         │  192.168.1.2
     │ (laptops, etc) │    │                            │
     └────────────────┘    │  ┌──────────────────────┐  │
                           │  │ VM 100 — Kali        │  │  192.168.1.117 (DHCP)
                           │  │ VM 101 — Wazuh       │  │  192.168.1.121
                           │  │ VM 102 — WireGuard   ◄──── 192.168.1.113
                           │  │ VM 103 — FedoraWS    │  │  192.168.1.118
                           │  │ VM 104 — Win Server  │  │  192.168.1.122
                           │  │ VM 105 — Win Client  │  │  192.168.1.123 (DHCP)
                           │  └──────────────────────┘  │
                           └────────────────────────────┘

                    ┌──────────────────┐
                    │ Remote device    │
                    │ (laptop, etc)    │
                    └────────┬─────────┘
                             │
                             │ WireGuard tunnel
                             │ (10.10.10.0/24)
                             │
                             └──► VM 102 (10.10.10.1)
                                      │
                                      │ NAT (MASQUERADE)
                                      │
                                      └──► 192.168.1.0/24 (full LAN)
```

## Topology

All VMs sit on the same flat subnet as the home LAN (`192.168.1.0/24`) through the `vmbr0` bridge. No VLANs, no segmentation.

The remote device is the only node outside the LAN. It connects through the WireGuard tunnel on VM 102, which NATs traffic so the remote device can reach any host on the network directly.   
