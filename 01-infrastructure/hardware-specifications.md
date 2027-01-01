# Hardware Specifications

| Component | Specification |
|---|---|
| System | Dell OptiPlex 3080 Micro |
| CPU | Intel Core i3-10105T |
| RAM | 16 GB DDR4 |
| Storage | 2 TB SSD |
| Power | 65 W power supply |


![Proxmox Node Summary](../screenshots/proxmox/node--summary.png)   


## Notes

- The i3-10105T is a 35 W part, so the whole box idles around 20–30 W. It's been running 24/7 since setup and the electricity cost is negligible.
- Proxmox itself takes ~2 GB, leaving roughly 14 GB to allocate across VMs. That's enough for the current workload but it does limit how many I can run at once.
- Single NIC, no ECC, no hardware RAID. None of that matters for a lab environment, but I'm aware of the tradeoffs and the backup strategy in `07-storage-and-backups/` covers the storage risk.   
