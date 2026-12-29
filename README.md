# SOC-Home-Lab-Wazuh
Local SOC Home Lab using Wazuh SIEM, Windows 11 with Sysmon, and Kali Linux
# SOC Home Lab with Wazuh SIEM

## Project Overview
This project documents my local **SOC (Security Operations Center) Home Lab** built using **VMware Workstation**. The goal of this lab is to practice real-world threat detection, log analysis, and defensive monitoring by simulating common attacks and detecting them in a SIEM platform (**Wazuh**).

---

## Lab Architecture
The lab runs on an isolated local virtual network (`192.168.187.0/24`) with three main components:

| Machine / Component | Role | IP Address | Tools / Agents Installed |
| :--- | :--- | :--- | :--- |
| **Ubuntu Server** | Wazuh Manager (SIEM) | `192.168.187.130` | Wazuh Manager, Dashboard, Indexer |
| **Windows 11 (`Windows-11PC`)** | Monitored Endpoint | `192.168.187.1` | Wazuh Agent v4.9.2, Sysmon (SwiftOnSecurity config) |
| **Kali Linux** | Attacker Machine | `192.168.187.128` | Nmap, OpenSSH Client |

---

## Setup Summary
1. Installed and configured **Wazuh Server** on Ubuntu Server.
2. Deployed **Wazuh Agent v4.9.2** on **Windows 11** and verified active connection.
3. Installed **Sysmon** on Windows 11 using the **SwiftOnSecurity** configuration and connected its event logs (`Microsoft-Windows-Sysmon/Operational`) to `ossec.conf`.
4. Confirmed that live logs from Windows 11 appear inside the **Wazuh Threat Hunting** dashboard.

![Wazuh Agent Active](screenshots/01-wazuh-agent-active.png)

---

## Attack Simulations & Detection

### Scenario 1: Windows Brute Force Simulation (Local)
- **Action:** Executed multiple failed login attempts on Windows 11 using the `runas` command with wrong passwords:
  ```powershell
  runas /user:Administrator cmd
## Automated Incident Response (Active Response)

Configured Wazuh Active Response (`firewall-drop`) in `ossec.conf` to automatically block attacker IP addresses for 10 minutes (`600` seconds) upon triggering **Rule 2502** (repeated SSH authentication failures).

### Configuration (`ossec.conf`)
```xml
<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>2502</rules_id>
  <timeout>600</timeout>
</active-response>
```

### Verification & Evidence
* **Wazuh Server (`active-responses.log`):** Confirmed automated execution of `firewall-drop` against Kali Linux (`192.168.187.128`).
![Wazuh Active Response Log](screenshots/05-active-response-log.png)

* **Attacker View (Kali Linux):** After multiple failed SSH login attempts, ICMP and SSH traffic to the server were completely dropped (`100% packet loss`).
![Kali Linux Blocked Ping](screenshots/06-kali-blocked-ping.png)
