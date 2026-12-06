# Hybrid Enterprise SIEM & File Integrity Monitoring Lab (Wazuh)

## Overview
A hands-on, hybrid Linux-and-Windows security operations (SOC) lab built to simulate enterprise endpoint telemetry, threat detection, and real-time File Integrity Monitoring (FIM). The environment runs an all-in-one **Wazuh 4.14 SIEM** stack on Ubuntu (ARM64) monitoring a **Windows 11 Pro (ARM64)** endpoint, with live validation of authentication failures, privilege escalation, and `whodata` file tampering mapped to MITRE ATT&CK and regulatory compliance frameworks.

---

## Lab Architecture

```text
+-------------------------------------------------------------------+
|                   macOS Host (Apple Silicon)                      |
|        SSH Management | Wazuh Web Dashboard (HTTPS :443)          |
+----------------------------+--------------------------------------+
                             | UTM Shared Virtual Network (192.168.64.0/24)
             +---------------+---------------+
             |                               |
+------------v-------------+    +------------v-------------+
|   Ubuntu 26.04 (ARM64)   |    |  Windows 11 Pro (ARM64)  |
|      192.168.64.2        |    |       192.168.64.3       |
|--------------------------|<---|--------------------------|
| • Wazuh Manager (1514)   |TCP | • Wazuh Agent v4.14.11   |
| • Wazuh Indexer          |1514| • Windows Security Logs  |
| • Wazuh Dashboard        |1515| • Real-Time FIM (Whodata)|
| • Filebeat & OpenSSH     |    | • Custom ICMPv4 FW Rule  |
+--------------------------+    +--------------------------+
```

### Environment Specifications
| Component | OS / Platform | IP Address | Role |
| :--- | :--- | :--- | :--- |
| **Hypervisor** | UTM (QEMU) on macOS | `192.168.64.1` | Host management, SSH terminal, browser UI |
| **SIEM Server** | Ubuntu 26.04 (ARM64) | `192.168.64.2` | Wazuh Manager, Indexer, Dashboard, Filebeat |
| **Endpoint** | Windows 11 Pro (ARM64) | `192.168.64.3` | Monitored workstation (`WIN-ON4OSSB9TUP`) |

---

## Deployment Summary

### 1. Network & Host Preparation
* Configured SSH administration on Ubuntu (`openssh-server`) for headless macOS-to-Linux management.
* Configured Windows 11 network profile to `Private` and created an explicit inbound firewall rule (`Allow-Lab-Ping`) via PowerShell to verify cross-VM connectivity (`ICMPv4`).

### 2. Wazuh All-in-One Stack Deployment (Ubuntu)
* Deployed Wazuh 4.14 (Indexer, Manager, Dashboard, and Filebeat) using the official installation assistant (`wazuh-install.sh -a -i`).
* Verified all four core services (`wazuh-indexer`, `wazuh-manager`, `wazuh-dashboard`, `filebeat`) running cleanly via `systemctl`.

![Wazuh Services Active](images/01-wazuh-services-active.png)

### 3. Windows 11 Agent Enrollment
* Installed the Wazuh Agent (`v4.14.11`) silently via `msiexec.exe` pointing to `WAZUH_MANAGER="192.168.64.2"`.
* Started `wazuhsvc` and verified active enrollment (`ID: 001`) in the Wazuh Dashboard.

![Windows Agent Enrolled](images/02-windows-agent-enrolled.png)

---

## Security Detection & Validation Scenarios

### Scenario 1: Failed Authentication Detection (Event ID 4625)
* **Simulation:** Executed loopback SMB authentication attempts with invalid credentials via PowerShell (`net use \\127.0.0.1\IPC$`).
* **Detection:** Triggered **Rule `60122`** (*Logon failure - Unknown user or bad password*), confirming real-time Windows Security Event Log ingestion.

### Scenario 2: Account Creation & Privilege Escalation (Event IDs 4720, 4732, 4726)
* **Simulation:** Created a local user (`labtest`), elevated it to the local `Administrators` group, and deleted the account to simulate unauthorized persistence and cleanup.
* **Detection:** Wazuh captured the complete attack chain in chronological order:
  * **Rule `60109` (Level 8):** User account enabled or created (`Event ID 4720`)
  * **Rule `60154` (Level 12 — High Severity):** Administrators Group Changed (`Event ID 4732`)
  * **Rule `60111` (Level 8):** User account disabled or deleted (`Event ID 4726`)

![Privilege Escalation Alerts](images/03-privilege-escalation-alerts.jpeg)

### Scenario 3: Real-Time File Integrity Monitoring (FIM) with Whodata
* **Configuration:** Enabled real-time `whodata` and content-diff tracking in `C:\Program Files (x86)\ossec-agent\ossec.conf`:
  ```xml
  <directories check_all="yes" whodata="yes" report_changes="yes">C:\WazuhFIMTest</directories>
  ```
* **Verification:** Confirmed both the real-time FIM engine (`6012`) and Windows Whodata audit engine (`6019`) initialized in `ossec.log`.
* **Simulation:** Created, modified, and deleted `C:\WazuhFIMTest\secret.txt` via PowerShell.
* **Detection:** Triggered **Rule `554`** (file added), **Rule `550` (Level 7)** (integrity checksum changed), and **Rule `553`** (file deleted), capturing:
  * Cryptographic hash changes (`MD5`, `SHA-1`, `SHA-256`) and byte-size delta (`54` → `114` bytes)
  * **MITRE ATT&CK:** `T1565.001` (*Impact — Stored Data Manipulation*)
  * **Compliance Mappings:** GDPR (`II_5.1.f`), HIPAA (`164.312.c.1`, `164.312.c.2`), GPG13 (`4.11`)

![FIM Whodata Rule 550](images/04-fim-whodata-rule-550.png)

---

## Key Troubleshooting & Lessons Learned
* **Linux/Wayland Clipboard Isolation:** Resolved VM console copy/paste limitations by shifting to a native macOS-to-Ubuntu SSH workflow, mirroring production cloud server administration.
* **Windows Firewall Default Deny:** Diagnosed ICMP timeouts between VMs by inspecting Windows Defender Firewall profiles and deploying an explicit PowerShell inbound rule (`New-NetFirewallRule`).
* **Whodata Audit Subsystem:** Verified that Windows SACL/auditing initialized cleanly (`6019`) rather than falling back to standard real-time mode (`6913`), preserving user and process attribution for forensic triage.
