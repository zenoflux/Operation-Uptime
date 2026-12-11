# Hardware

Everything in Operation-Uptime runs on a small stack of mini PCs and basic network gear. It's all slowly being moved into a 10-inch mini network rack.

## Compute

| Device | CPU | RAM | Storage | Role |
| --- | --- | --- | --- | --- |
| SimplyNUC Ruby R5 | AMD Ryzen 5 4500U (6 cores / 6 threads, 2. 3 GHz, up to 4.0 GHz) | 8 GB | 256 GB NVMe | Router/firewall running OPNsense |
| SimplyNUC Ruby R5 | AMD Ryzen 5 4500U (6 cores / 6 threads, 2.3 GHz, up to 4.0 GHz) | 32 GB | 512 GB NVMe | Hypervisor running Proxmox, intended as an Active Directory lab. Iterations subject to change based on what I feel like learning. |
| Dell Optiplex Micro MFF 7050 | 7th-gen Intel Core (exact model TBD) | 32 GB | 256 GB NVMe + 500 GB SATA SSD | Ubuntu Server. This device is a docker host for applications I regularly use in my day to day life. Will cover in it's own chapter.|
| Dell Optiplex Micro MFF 7060 | 8th-gen Intel Core (exact model TBD) | 32 GB | 500 GB NVMe + 500 GB SATA SSD | Undecided |

## Networking

| Device | Role |
| --- | --- |
| Netgear RAX10 | Wi-Fi, running in access point mode |
| TP-Link SG105 | Managed switch, handles the VLANs |
| Netgear 8-port unmanaged switch | Uplinked to the homelab VLAN for additional homelab devices |
