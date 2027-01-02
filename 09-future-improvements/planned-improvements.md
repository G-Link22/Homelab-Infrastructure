# Planned Improvments

## WireGuard Port Change

Default port `51820` is well-known and gets hit by automated scans. Plan is to change it to a non-default port on both the router (NAT rule) and the server/client configs.

> Blocked: requires router access. See `07-troubleshooting/troubleshooting-log.md`.

## Disable SSH Password Auth

Currently, Proxmox and VM 102 accept password-based SSH login. The plan is to switch to key-only:

1. Generate a key pair on the laptop:
   ```bash
   ssh-keygen -t ed25519
   ```

2. Copy the public key to the target:
   ```bash
   ssh-copy-id -i ~/.ssh/id_ed25519.pub root@192.168.1.2
   ```

3. On the target, edit `/etc/ssh/sshd_config`:
   ```
   PasswordAuthentication no
   ```

4. Restart:
   ```bash
   systemctl restart sshd
   ```

5. **Test key login in a new session before closing the current one.**

Apply to Proxmox (`192.168.1.2`) and VM 102 (`192.168.1.113`). The Windows VMs use RDP, not SSH, so they're unaffected.

## What I'm Not Doing (Yet)

- No UFW/iptables on individual VMs beyond what WireGuard already adds.
- No fail2ban.
- No centralized logging or alerting.

These make sense once the lab grows. Right now it's one user, one tunnel, six VMs. Over-hardening adds maintenance overhead I don't need.   
