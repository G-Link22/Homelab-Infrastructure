
# Security Considerations

## Current State

- Single user, single tunnel, six VMs on a home LAN.
- Only one port exposed to the internet (WireGuard on 51820).
- No services are directly reachable from outside the tunnel.
- Proxmox and VM 102 accept password-based SSH (key-only is planned).
- Router management is currently locked out (see `07-troubleshooting/troubleshooting-log.md`).

## Known Gaps

- **SSH password auth still enabled** on Proxmox and VM 102. Switching to key-only is planned.
- **WireGuard on default port** (51820). Change to a non-default port is planned but blocked on router access.
- **No per-VM firewalls** (UFW/iptables) beyond what WireGuard's PostUp adds.
- **No fail2ban or intrusion detection** on any VM.
- **No centralized logging.** If something goes wrong, I'm checking individual VMs one by one.
- **No automated backups** yet. The backup strategy in `06-storage-and-backups/` is planned but not implemented.

## What I'm Accepting

These are the risks I'm consciously not addressing right now because the scope doesn't justify the overhead:

- No monitoring/alerting stack (Prometheus, Grafana, etc.) — 16 GB RAM doesn't leave room.
- No network segmentation (VLANs) — requires a managed switch, which is a future project.
- No MFA on the WireGuard tunnel — it's one user, one device. Adding TOTP makes sense if I ever add a second peer.
- No IDS/IPS — overkill for a single-user home lab behind NAT.

## Principle

I'd rather document what I'm *not* doing and why, than pretend everything is locked down. The lab is a learning environment, not a production system. The goal is to understand the tradeoffs, not to achieve a security score.   
