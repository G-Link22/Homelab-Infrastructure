# Proxmox Updates

## Procedure

1. Check what's available:
   ```bash
   apt update && apt list --upgradable
   ```

2. Snapshot any running VMs before touching the host:
   ```bash
   qm snapshot 102 pre-update
   ```

3. Apply:
   ```bash
   apt full-upgrade -y
   ```

4. Reboot if a kernel update came through.

5. Verify the Web UI is up and the VMs boot back.

6. Delete the snapshots once everything looks good
