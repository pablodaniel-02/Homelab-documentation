# pfSense Setup

pfSense splits my lab into separate zones, so that vulnerable machines cannot reach my home network.

## Virtual machine

pfSense CE 2.9.2 runs as a VM in Proxmox with 1 core, 2 GB RAM and a 16 GB disk. It has two network cards:
- net0 → vmbr0 (WAN, connected to my home network)
- net1 → vmbr1 (LAN, internal lab network with no physical port)

## VLANs

All three VLANs run on the LAN card (vtnet1). Each has its own subnet and DHCP range.

<img width="1333" height="498" alt="Screenshot From 2026-12-25 17-40-31" src="https://github.com/user-attachments/assets/69f403d6-d7cf-455d-a93f-fb7951940ceb" />


## Zones

### ATTACKER (VLAN 10)

Kali Linux runs here. It can reach the target and the internet, but not my home network. This way, a wrong IP address in a scan cannot hit real devices.

<img width="1426" height="280" alt="image" src="https://github.com/user-attachments/assets/e9530d02-652d-41e3-93f2-83840d9c6bf4" />


The block rules are placed above the pass rule, because pfSense uses the first rule that matches.

### TARGET (VLAN 20)

The machines I attack are placed here. They can only send logs to the SIEM. Everything else they try to start is blocked.

### MONITOR (VLAN 30)

The SIEM runs here, separated from the machines being attacked. It can reach the internet for updates, but not my home network.

## Testing

From Kali, the internet and the target respond, but the home network does not.

<img width="650" height="595" alt="image" src="https://github.com/user-attachments/assets/5cf70701-47e8-465d-965f-4a7024810924" />
