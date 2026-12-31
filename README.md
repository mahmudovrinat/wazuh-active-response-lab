# wazuh-active-response-lab

This lab demonstrates how Wazuh SIEM detects an SSH brute-force attack and automatically blocks the source IP address for **10 minutes** using Active Response (`firewall-drop`).

The lab uses Wazuh to centralize log monitoring, analyze security events in real time, and respond automatically to threats. During a simulated attack against a Linux agent, the Wazuh server raised a level 10 alert and triggered a network-level block.

## Technologies and tools

| Role | Tools |
| --- | --- |
| SIEM and SOC monitoring | Wazuh Manager and Wazuh Dashboard |
| Target host running the Wazuh agent | Kali Linux on VirtualBox |
| Attack simulation | Kali Linux on VMware, THC-Hydra |
| Network defense and configuration | Linux iptables, Bash, XML |

## Network architecture and workflow

1. **Attack simulation.** The test machine generated repeated SSH login attempts against the target host on port 22 using Hydra.
2. **Log collection.** On the target host, `sshd-session` logged failed sign-ins to `auth.log`. The Wazuh agent read the entries in real time and forwarded them to the Wazuh server over an encrypted connection.
3. **Analysis and correlation.** The server correlated consecutive failed attempts and immediately generated a level 10 alert. The original lab notes a mismatch between the custom rule and the ruleset.
4. **Active Response.** Based on the configuration in `ossec.conf`, the server instructed the target agent to run `firewall-drop`. The script added an iptables `DROP` rule for the source IP address, blocking traffic from that address, including ping and SSH, for 10 minutes.

## Active Response configuration

<img width="550" height="128" alt="Screenshot 2026-06-06 221955" src="https://github.com/user-attachments/assets/97a5b9ca-ee8e-4ace-b34f-08cf11245484" />

## Results and evidence

### 1. Simulated SSH brute-force attack

The screenshot shows the simulated SSH login attempts from the test machine.

<img width="632" height="220" alt="Screenshot 2026-06-06 223608" src="https://github.com/user-attachments/assets/f26b526e-ac9f-4a4d-bdd3-03424186accb" />

### 2. Firewall block on the target host

The agent’s `active-responses.log` and the output of `iptables -L -n -v` show the block on the source IP address. Ping requests from that address received no replies.

<img width="1917" height="519" alt="Screenshot 2026-06-06 223744" src="https://github.com/user-attachments/assets/453f9dd4-f5e1-4124-b2e3-8bf7a126fc31" />

<img width="742" height="210" alt="Screenshot 2026-06-06 223809" src="https://github.com/user-attachments/assets/be49872d-f7df-4c70-9841-7e87baf8e84c" />

<img width="589" height="135" alt="Screenshot 2026-06-06 224253" src="https://github.com/user-attachments/assets/afe9e085-33bd-4c9b-8132-d31d9caf9037" />

### 3. SOC dashboard analysis

The Wazuh Dashboard shows the `data.command` field for the response. The SIEM recorded the incident under **Rule 5551 (level 10)** and mapped it to **MITRE ATT&CK T1110 (Brute Force)**.

<img width="1919" height="1015" alt="Screenshot 2026-06-06 231247" src="https://github.com/user-attachments/assets/cf3356a0-8495-4158-9d5e-6a9bdffd8bc2" />

---

English translation of [n4zr1n’s original lab](https://github.com/n4zr1n/wazuh-active-response-lab). Screenshots are from the original repository.
