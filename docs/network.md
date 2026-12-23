# Network

Operation-Uptime uses OPNsense for routing and firewall management, with a TP-Link TL-SG105E managed switch providing network segmentation.

The network is divided into three segments: LAN, Homelab, and Security Lab.

## Network Infrastructure

| Device | Role |
| --- | --- |
| ISP Modem | Internet connectivity |
| OPNsense | Routing, firewall, and VLAN management |
| TP-Link TL-SG105E | Managed switch providing VLAN segmentation |
| Netgear RAX10 | Wireless access point for LAN devices |
| Netgear 8-Port Unmanaged Switch | Additional connectivity for Homelab devices |

## Network Segmentation

Each network serves a different purpose, allowing devices and services to be organized based on their intended use.

| Network | VLAN ID | Subnet | Purpose |
| --- | --- | --- | --- |
| LAN | Untagged | 192.168.1.0/24 | Primary network and wireless devices |
| Homelab | 20 | 10.10.20.0/24 | Servers, virtualization, and self-hosted applications |
| Security Lab | 30 | 10.20.20.0/24 | Cybersecurity experimentation and testing |

### LAN

The primary network used by everyday devices.

The Netgear RAX10 operates in access point mode, providing wireless connectivity to the LAN.

### Homelab

A dedicated network for servers, virtual machines, and self-hosted applications.

An unmanaged Netgear switch provides additional Ethernet ports for devices connected to this network.

### Security Lab

A separate network dedicated to cybersecurity experimentation and testing.

This environment is intended for security-focused projects and hands-on learning.

## Switch Configuration

The TP-Link TL-SG105E is configured to distribute traffic between the three network segments.

| Port | Network | Configuration | Connected Device |
| --- | --- | --- | --- |
| 1 | LAN / VLAN 20 / VLAN 30 | Uplink / Trunk | OPNsense |
| 2 | Homelab | VLAN 20 | Netgear Unmanaged Switch |
| 3 | LAN | Untagged LAN | Netgear RAX10 |
| 4 | Security Lab | VLAN 30 | Security Lab Devices |
| 5 | LAN | Untagged LAN | Additional LAN Devices |

Port 1 serves as the uplink to OPNsense, carrying traffic for all three network segments.

Ports 2 and 4 provide connectivity to their respective VLANs, while ports 3 and 5 remain on the primary LAN.

## Routing and Firewall

OPNsense serves as the gateway between the network segments and manages traffic through firewall policies.

Firewall rules determine which networks can communicate with one another and which services are accessible.

Detailed firewall policies will be documented separately as the environment evolves.

## Future Plans

- Document firewall rules and inter-VLAN access.
- Document DHCP scopes and gateway addresses.
- Add a network topology diagram.
- Expand network segmentation as new projects require it.
