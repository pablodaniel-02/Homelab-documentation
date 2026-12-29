# Homelab Documentation

A self-hosted security lab running on a single Proxmox VE host.

**Status:** Segmentation and Wazuh SIEM running. Next step: first attack and detection.

## Overview

I study cybersecurity at Kristiania University College in Oslo. I built this lab to get hands-on practice with networking, attacks and defence outside of class.

The lab runs on one small server at home. Some of the machines are vulnerable on purpose, so I use pfSense to keep them away from my home network.

## Hardware

| Component | Details |
|---|---|
| Host | HP ProDesk 400 G4 Mini running Proxmox VE |
| CPU | Intel Core i5-8500 (6 cores @ 3.00 GHz) |
| Memory | 16 GB DDR4 |
| Storage | 238 GB NVMe SSD |
| External storage | 2 TB Seagate drive (used by Nextcloud) |

## Services

| Service | Type | Purpose |
|---|---|---|
| pfSense CE | VM | Firewall and router between the lab zones |
| Kali Linux | VM | Attack machine |
| Metasploitable 2 | VM | Deliberately vulnerable target |
| WireGuard | LXC | VPN for remote access |
| Nextcloud | LXC | File storage and sync |
| Wazuh | VM | SIEM that collects logs and shows alerts |
| Ubuntu target | VM | Monitored machine with the Wazuh agent |

## Network Segmentation

pfSense splits the lab into three zones. Each zone has its own VLAN and subnet.

<img width="975" height="780" alt="image" src="https://github.com/user-attachments/assets/990e550a-4e78-441b-936e-16a67f667dee" />


| Zone | VLAN | Subnet | Access |
|---|---|---|---|
| Management | untagged | 10.10.10.0/24 | pfSense administration |
| ATTACKER | 10 | 10.10.11.0/24 | Target and internet, not the home network |
| TARGET | 20 | 10.10.12.0/24 | Only the agent port on Wazuh |
| MONITOR | 30 | 10.10.13.0/24 | Internet, not the home network |

Setup, firewall rules and test results: [docs/pfsense-setup.md](docs/pfsense-setup.md)

SIEM setup: [docs/wazuh-setup.md](docs/wazuh-setup.md)
