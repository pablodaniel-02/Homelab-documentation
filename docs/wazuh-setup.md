# Wazuh Setup

Wazuh collects logs from the lab and shows alerts when something looks suspicious.

## Machines

| Machine | Zone | Specs | Job |
|---|---|---|---|
| wazuh | MONITOR (VLAN 30) | 4 cores, 8 GB RAM, 60 GB disk | Runs Wazuh 5.0 all-in-one |
| ubuntu-target | TARGET (VLAN 20) | 1 core, 2 GB RAM, 20 GB disk | Runs the Wazuh agent |

Both run Ubuntu Server 26.04. Wazuh has a fixed address, so the agent always knows where to send its logs.

## Firewall

<img width="1744" height="255" alt="Screenshot From 2026-12-28 21-59-29" src="https://github.com/user-attachments/assets/bedef262-ccef-4afc-acca-fd7118c456dd" />


The target is meant to be attacked, so I assume it can be taken over. It can only reach port 1517 on the Wazuh server, which the agent uses. If someone takes over the target, they are stuck there they cannot log in to Wazuh or reach my home network.

## Installing the agent without internet

The target has no internet access. I downloaded the agent package on Kali, copied it to the target with `scp`, and enrolled it with a token created on the Wazuh server.

## Testing

From the target, only the agent port on Wazuh responds. SSH to Wazuh, the internet, Kali and the home network are all blocked.

<img width="928" height="568" alt="image" src="https://github.com/user-attachments/assets/95b4f784-38ef-40df-92bb-d06998a1a6fe" />


The agent on ubuntu-target is connected and shows as active.

<img width="1568" height="118" alt="image" src="https://github.com/user-attachments/assets/ecb2ff94-dd0f-4d65-bb42-800b8a6fd218" />
