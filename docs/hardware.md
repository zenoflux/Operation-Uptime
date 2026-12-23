# Hardware

Everything in Operation-Uptime runs on a small stack of mini PCs and basic network gear. It's all slowly being moved into a 10-inch minilab rack.

## Compute

| Device | CPU | RAM | Storage | Role |
| --- | --- | --- | --- | --- |
| [SimplyNUC Ruby R5](https://m.cdw.com/product/simply-nuc-ruby-r5-mini-pc-ryzen-5-4500u-2.3-ghz-16-gb-ssd-256-gb/6741218) | AMD Ryzen 5 4500U (6 cores / 6 threads, 2.3 GHz, up to 4.0 GHz) | 8 GB | 256 GB NVMe | Router/firewall running OPNsense |
| [SimplyNUC Ruby R5](https://m.cdw.com/product/simply-nuc-ruby-r5-mini-pc-ryzen-5-4500u-2.3-ghz-16-gb-ssd-256-gb/6741218) | AMD Ryzen 5 4500U (6 cores / 6 threads, 2.3 GHz, up to 4.0 GHz) | 32 GB | 512 GB NVMe | Hypervisor running Proxmox, intended as an Active Directory lab |
| [Dell Optiplex Micro MFF 7050](https://www.bhphotovideo.com/c/product/1332378-REG/dell_f9wxm_optiplex_7050_mff_i7_7700t.html) | 7th-gen Intel Core (exact model TBD) | 32 GB | 256 GB NVMe + 500 GB SATA SSD | Ubuntu Server |
| [Dell Optiplex Micro MFF 7060](https://www.servethehome.com/dell-optiplex-7060-micro-tinyminimicro-at-65w-tdp-cpu-overview/) | 8th-gen Intel Core (exact model TBD) | 32 GB | 500 GB NVMe + 500 GB SATA SSD | Undecided |

## Networking

| Device | Role |
| --- | --- |
| [Netgear RAX10](https://www.netgear.com/images/datasheet/networking/wifirouter/rax10.pdf) | Wi-Fi, running in access point mode |
| [TP-Link TL-SG105E](https://www.tp-link.com/us/products/details/tl-sg105e.html) | Managed switch, handles the VLANs |
| Netgear 8-port unmanaged switch | Uplinked to the homelab VLAN for additional homelab devices |# Hardware

Everything in Operation-Uptime runs on a small stack of mini PCs and basic network gear. It's all slowly being moved into a white label 10 inch mini network rack.

## Compute

| Device | CPU | RAM | Storage | Role |
| --- | --- | --- | --- | --- |
| SimplyNUC Ruby R5 | AMD Ryzen 5 4500U (6 cores / 6 threads, 2.3 GHz, up to 4.0 GHz) | 8 GB | 256 GB NVMe | Router/firewall running OPNsense |
| SimplyNUC Ruby R5 | AMD Ryzen 5 4500U (6 cores / 6 threads, 2.3 GHz, up to 4.0 GHz) | 32 GB | 512 GB NVMe | Hypervisor running Proxmox, intended as an Active Directory lab. Iterations subject to change based on what I feel like learning. |
| Dell Optiplex Micro MFF 7050 | 7th-gen Intel Core (exact model TBD) | 32 GB | 256 GB NVMe + 500 GB SATA SSD | Ubuntu Server. This device is a docker host for applications I regularly use in my day to day life. Will cover in it's own chapter.|
| Dell Optiplex Micro MFF 7060 | 8th-gen Intel Core (exact model TBD) | 32 GB | 500 GB NVMe + 500 GB SATA SSD | Gonna turn this thing into a NAS lol

## Networking

| Device | Role |
| --- | --- |
| Netgear RAX10 | Wi-Fi, running in access point mode |
| TP-Link SG105 | Managed switch, handles the VLANs |
| Netgear 8-port unmanaged switch | Uplinked to the homelab VLAN for additional homelab devices |
