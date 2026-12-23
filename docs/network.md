# Network

Operation-Uptime uses OPNsense for routing and firewall management, with a TP-Link TL-SG105E managed switch providing network segmentation.

The network is divided into three logical segments: LAN, Homelab, and Security Lab.

## Physical Topology

The ISP modem connects directly to the OPNsense firewall, which provides connectivity to the TP-Link managed switch.

The managed switch distributes connectivity across the different network segments.

### Network Equipment

| Device | Role |
| --- | --- |
| ISP Modem | Provides the internet connection |
| OPNsense | Router, firewall, and VLAN routing |
| TP-Link TL-SG105E | Managed switch providing VLAN segmentation |
| Netgear RAX10 | Wireless access point for LAN devices |
| Netgear Unmanaged Switch | Expands available ports on the Homelab VLAN |

## Network Segmentation

The network is separated into three segments, each serving a different purpose.

| Network | Address Range | Purpose |
| --- | --- | --- |
| LAN | 192.168.1.x | Primary network for everyday devices and Wi-Fi |
| Homelab | 10.10.20.x | Servers, virtualization, and self-hosted services |
| Security Lab | 10.20.20.x | Isolated environment for cybersecurity experimentation |

### LAN

The primary network for everyday devices.

The Netgear RAX10 operates in access point mode, providing wireless connectivity to devices on the LAN.

### Homelab

A dedicated network for servers, virtual machines, and self-hosted applications.

An unmanaged Netgear switch extends this network, allowing additional homelab devices to connect without requiring additional managed switch ports.

### Security Lab

A separate network intended for cybersecurity experimentation and testing.

This segment provides a dedicated environment for security-related projects without placing those systems directly on the primary LAN.

## Switch Port Configuration

The TP-Link TL-SG105E has five ports configured as follows:

| Port | Network | Connected Device |
| --- | --- | --- |
| 1 | LAN | OPNsense firewall |
| 2 | Homelab | Netgear unmanaged switch |
| 3 | LAN | Netgear RAX10 access point |
| 4 | Security Lab | Security lab devices |
| 5 | LAN | Additional LAN devices |

## Firewall and Routing

OPNsense manages routing and firewall policies between the network segments.

Specific firewall rules and permitted communication between networks will be documented as the configuration evolves.

## Future Documentation

- VLAN IDs and interface assignments
- IP addressing and DHCP configuration
- Firewall rules and inter-VLAN access
- Network topology diagram
