# T1110.001 – SSH Brute Force against ubuntu-target

**Date:** 30.12.2026

**MITRE ATT&CK:** [T1110.001 Password Guessing](https://attack.mitre.org/techniques/T1110/001/) · Tactic: TA0006 Credential Access

**Result:** Access gained · Detected by Wazuh, but only as low-severity alerts

## Goal

First step in a Linux attack chain: get initial access to the target over SSH by guessing a weak password, and check what Wazuh sees from the defender's side.

## Lab setup

| Role | Host | VLAN | IP |
|---|---|---|---|
| Attacker | Kali Linux (VM 104) | 10 ATTACKER | 10.10.11.100 |
| Target | ubuntu-target (Ubuntu 26.04.1 LTS, OpenSSH 10.2p1) | 20 TARGET | 10.10.12.101 |
| SIEM | Wazuh 5.0 | 30 MONITOR | 10.10.13.10 |

Traffic between the VLANs goes through pfSense. The target runs a Wazuh agent, and a test user `user1` was created on it with a password from `rockyou.txt` and no sudo rights.

*Creating the test user user1*

<img width="675" height="243" alt="Screenshot From 2026-12-30 12-57-04" src="https://github.com/user-attachments/assets/be32b04f-3b5e-46fb-9ffc-d4ccf6e756a1" />


## Recon

```bash
nmap -sV -p 22 10.10.12.101
# 22/tcp open ssh OpenSSH 10.2p1 Ubuntu 2ubuntu3.5 (Ubuntu Linux; protocol 2.0)
```

The banner gave away two things:

- **OpenSSH 10.2p1** is newer than 9.8, so `PerSourcePenalties` is on by default. sshd penalises source IPs with many failed logins.
- **Ubuntu** means sshd runs with PAM. I checked [CVE-2026-123158](https://www.cybersecurity-help.cz/vdb/vulns/159693/) (OpenSSH authentication bypass), but it only affects sshd built without PAM, so this target is not vulnerable even though its version is older than the fix (10.6p2). No Metasploit module existed for it either. A vulnerable version number does not mean the system is vulnerable; the configuration decides.

## Attack

### Attempt 1: fast (failed)

```bash
hydra -l user1 -P /usr/share/wordlists/rockyou.txt 10.10.12.101 ssh -t 4
```

Result: `Connection reset by peer` and `all children were disabled due too many connection errors`. Manual SSH login still worked, so the network was fine. The cause was sshd itself: `PerSourcePenalties` and `MaxStartups` cut off the source IP after too many failures in a short time.

### Attempt 2: slow (succeeded)

```bash
hydra -l user1 -P /usr/share/wordlists/rockyou.txt 10.10.12.101 ssh -t 1
```

At one thread (~17 attempts/min) the attack stayed under the penalty threshold. Hydra found the password in about **6 minutes** (15:52 → 15:58). I then logged in with `ssh user1@10.10.12.101`.

*Hydra finds the password*
<img width="1884" height="447" alt="Screenshot From 2026-12-30 16-00-48" src="https://github.com/user-attachments/assets/7960dcfa-ff11-4073-b769-f2516e0bc3d5" />

*SSH login as user1*
<img width="1426" height="712" alt="Screenshot From 2026-12-30 16-03-47" src="https://github.com/user-attachments/assets/18dc8696-6723-4085-ba91-bdad74404ab8" />

## Detection in Wazuh

*Dashboard: two attack phases*
<img width="2281" height="628" alt="Screenshot From 2026-12-30 16-21-37" src="https://github.com/user-attachments/assets/385f071b-1e3b-4de8-8ff0-c37ca9864468" />


The timeline shows two short bursts and nothing in between. The first, around 14:47–14:50, peaked at about 80 events per minute (fast attack, blocked by sshd). The second, from 15:52 to 15:58, held at 30–40 events per minute (slow attack, succeeded).

| What | Count |
|---|---|
| Failed authentication attempt – user1 | 273 |
| Successful user authentication – user1 | 1 (after the attack, 16:03) |
| Critical / High / Medium alerts | **0** |

*Successful login after the attack*

<img width="933" height="856" alt="Screenshot From 2026-12-30 18-12-28" src="https://github.com/user-attachments/assets/2f668c82-c233-4dbc-bb78-5e74ebfdc1ad" />


*Alert levels*
<img width="2256" height="261" alt="Screenshot From 2026-12-30 16-45-38" src="https://github.com/user-attachments/assets/dfc19eef-b887-47a4-aa0c-6240f4e9cbc0" />

Example of one event:

```
event.original: Failed password for user1 from 10.10.11.100 port 35242 ssh2
source.ip:      10.10.11.100
user.name:      user1
rule.level:     low
rule.mitre:     TA0006 Credential Access / T1110 Brute Force
```

*Event details*

<img width="2268" height="1152" alt="Screenshot From 2026-12-30 16-48-43" src="https://github.com/user-attachments/assets/d7a39730-ff25-4722-b8b0-ae0c4e2a5668" />


*Rule level and MITRE mapping*
<img width="1396" height="543" alt="image" src="https://github.com/user-attachments/assets/438ecb78-c37a-4b9e-b41d-a2b51253bfb1" />


Wazuh mapped the activity to MITRE correctly:

| Technique | Actual cause |
|---|---|
| T1110 Brute Force | Hydra |
| T1078 Valid Accounts | Successful login with the guessed password |
| T1046 Network Service Discovery | My nmap service scan |
| Create or Modify System Process / Service Stop | `sysstat-collect` starting and stopping: normal system noise, a false positive |

*MITRE techniques*

<img width="753" height="529" alt="Screenshot From 2026-12-30 16-24-04" src="https://github.com/user-attachments/assets/2ee07ec1-545f-45f6-9abe-4f8f83d5c209" />


## Findings
1. **Every alert was low severity.** Wazuh logged all 273 failed attempts and the successful login, but never raised a high-severity brute force alert, neither for the fast nor the slow attack. Wazuh 4 ships a correlation rule for this (rule 5763), but the default ruleset in Wazuh 5 did not raise an equivalent alert in my lab. In a SOC, low alerts are often deprioritised, so this attack could easily be missed.
2. **The key pattern is failures followed by a success from the same IP.** That is the evidence of a successful brute force, and it is exactly what Wazuh did not flag on its own.
3. **Rate limiting slows the attack but does not stop it.** `PerSourcePenalties` blocked the fast attack, but a slow one still cracked a weak password in 6 minutes, because it was near the top of the wordlist.

## Problems along the way

- `hydra -L user1` failed with "File for logins not found": `-L` expects a file of usernames, `-l` takes a single username.
- `Connection reset by peer` from Hydra while manual SSH worked: caused by `PerSourcePenalties`, solved by dropping to one thread.
## Mitigations

- Disable password authentication and use SSH keys only (`PasswordAuthentication no`).
- Enforce strong passwords that do not appear in common wordlists.
- Block offending IPs permanently with fail2ban or Wazuh active response.
