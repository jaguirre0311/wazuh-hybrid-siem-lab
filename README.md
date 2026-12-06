# Hybrid Enterprise SIEM & File Integrity Monitoring Lab (Wazuh)

## Overview
A hands-on, hybrid Linux-and-Windows security operations (SOC) lab built to simulate enterprise endpoint telemetry, threat detection, and real-time File Integrity Monitoring (FIM). The environment runs an all-in-one **Wazuh 4.14 SIEM** stack on Ubuntu Server/Desktop (ARM64) monitoring a **Windows 11 Pro (ARM64)** endpoint, with live validation of authentication failures, privilege escalation, and `whodata` file tampering mapped to MITRE ATT&CK and regulatory compliance frameworks.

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
