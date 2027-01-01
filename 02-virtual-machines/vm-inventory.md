# VM Inventory

| VMID | Name | OS | RAM | Disk | Status |
|---|---|---|---|---|---|
| 100 | Kali | Kali Linux | 4 GB | 50 GB | Stopped |
| 101 | Wazuh | Ubuntu Server 26.04 | 8 GB | 120 GB | Stopped |
| 102 | WireGuard | Ubuntu Server 26.04 | 1 GB | 10 GB | Running |
| 103 | FedoraWS | Fedora Workstation | 4 GB | 60 GB | Stopped |
| 104 | Windows-Server | Windows Server 2022 | 6 GB | 80 GB | Stopped |
| 105 | Windows-Client | Windows 11 Pro | 4 GB | 80 GB | Stopped |

Only VM 102 runs at all times — it's the WireGuard endpoint I use to reach the lab remotely. The others are started on demand when I'm working on them.

Total allocated across all six is ~27 GB RAM, which exceeds the 16 GB physical. I don't run them all at once.   
