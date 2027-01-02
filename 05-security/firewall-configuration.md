# Firewall Configuration

## MikroTik hEX S (Router)

The router runs RouterOS and handles WAN uplink, DHCP, NAT, and the single port forward for WireGuard.

### NAT

| Chain | Protocol | DPort | Destination | Action |
|---|---|---|---|---|
| dstnat | UDP | 51820 | 192.168.1.113 | dst-nat |

### Filter Rules Added

The following rules were added to the `input` and `forward` chains to drop malformed packets and common port scan patterns:

| Chain | Match | Action |
|---|---|---|
| input | connection state: invalid | drop |
| forward | connection state: invalid | drop |
| input | tcp flags: fin | drop |
| input | tcp flags: none | drop |
| input | tcp flags: fin,ack,psh,urg,ece | drop |

> **Note:** The TCP flag rules were added without the `exactly` flag set, causing them to match normal traffic (including SSH and webfig). This locked out all management access to the router. The rules remain in place and will need to be reviewed when physical access is available. See `07-troubleshooting/troubleshooting-log.md`.

## Proxmox VE (Host)

Proxmox firewall is enabled and running on defaults. No custom rules defined.

## Summary

| Layer | Status |
|---|---|
| MikroTik (router) | Default firewall + 1 port forward + 5 filter rules (management locked out) |
| Proxmox (host) | Default policy, no custom rules |
| VM 102 (Ubuntu) | `iptables` rules added by WireGuard `PostUp` (NAT + FORWARD) |

Nothing is exposed beyond the single WireGuard port.   
