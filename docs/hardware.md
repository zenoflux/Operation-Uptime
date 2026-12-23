# Hardware

Operation-Uptime runs on a small collection of mini PCs and networking equipment. Everything is gradually being migrated into a 10-inch mini network rack.

Nothing particularly fancy, but it gets the job done.

## Compute

| Device | CPU | RAM | Storage | Role |
| --- | --- | --- | --- | --- |
| SimplyNUC Ruby R5 | AMD Ryzen 5 4500U (6C/6T) | 8 GB | 256 GB NVMe | Dedicated OPNsense router/firewall |
| SimplyNUC Ruby R5 | AMD Ryzen 5 4500U (6C/6T) | 32 GB | 512 GB NVMe | Proxmox VE hypervisor |
| Dell OptiPlex 7050 Micro | 7th-gen Intel Core (TBD) | 32 GB | 256 GB NVMe + 500 GB SATA SSD | Ubuntu Server / Docker host |
| Dell OptiPlex 7060 Micro | 8th-gen Intel Core (TBD) | 32 GB | 500 GB NVMe + 500 GB SATA SSD | Planned NAS |

### What They're Doing

**OPNsense Firewall**
- Dedicated hardware for routing and firewall services.
- Handles network segmentation and traffic between VLANs.

**Proxmox Hypervisor**
- Used for virtualization and experimenting with different operating systems.
- Currently intended for an Active Directory lab.
- Future workloads will depend on whatever I feel like learning next.

**Ubuntu Server**
- Runs Docker containers hosting applications I use regularly.
- Individual applications and configurations will be documented in the Software chapter.

**Future NAS**
- The Dell OptiPlex 7060 is planned to become network-attached storage.
- Configuration and software are still to be determined.

## Networking

| Device | Role |
| --- | --- |
| Netgear Nighthawk RAX10 | Wireless access point |
| TP-Link TL-SG105E | Managed switch handling VLAN segmentation |
| Netgear 8-Port Unmanaged Switch | Provides additional ports for devices on the homelab VLAN |

### Network Overview

- **OPNsense:** Handles routing, firewall rules, and inter-VLAN communication.
- **TP-Link:** Provides VLAN-aware switching.
- **Netgear RAX10:** Provides wireless connectivity in access point mode.
- **Unmanaged Switch:** Expands connectivity within the homelab VLAN.

Network topology, VLAN configurations, and firewall rules are documented separately in the Network chapter.

## Future Plans

- Finish migrating equipment into the 10-inch rack.
- Configure the Dell OptiPlex 7060 as a NAS.
- Continue expanding the Proxmox environment as new projects come along.
