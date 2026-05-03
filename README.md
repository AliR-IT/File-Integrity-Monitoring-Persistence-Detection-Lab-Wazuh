# 🛡️ File Integrity Monitoring & Persistence Detection Lab — Wazuh

## TL;DR
Built a host-based detection lab using **Wazuh** to monitor file integrity on a Windows endpoint. Simulated attacker behavior by creating and modifying files in sensitive locations (Startup folder and System32), then detected these activities through Wazuh FIM alerts and analyzed them as potential persistence and privilege abuse techniques.

---

## 🎯 Project Objectives
- Configure File Integrity Monitoring (FIM) using Wazuh
- Simulate attacker persistence techniques on a Windows endpoint
- Detect unauthorized file creation and modification
- Analyze alerts from a SOC perspective
- Map activity to real-world attack behavior

---

## 🏗️ Lab Architecture

**Components:**
- Ubuntu Server — Wazuh Manager
- Windows Machine — Wazuh Agent (monitored endpoint)

![Architecture Diagram](Screenshot/Monitoring-agents.png)
<div align="center">*Figure: Wazuh Manager monitoring Windows endpoint*</div>

---


## ⚙️ Environment Setup (High-Level)

- Installed Wazuh Manager on Ubuntu
- Installed Wazuh Agent on Windows endpoint
- Connected agent to manager
- Verified endpoint visibility in Wazuh dashboard

![Agent Connected](Screenshot/wazuh-agent.png)
<div align="center">*Figure: Windows agent successfully reporting to Wazuh*</div>

---

## 🔍 File Integrity Monitoring Configuration

Configured Wazuh to monitor high-value directories:

- Windows Startup folder → Persistence detection  
- System32 directory → Privileged file monitoring  

Example configuration:

```xml
<syscheck>
  <directories check_all="yes">C:\Users\*\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup</directories>
  <directories check_all="yes">C:\Windows\System32</directories>
</syscheck>
```
Restarted Wazuh service to apply changes.

---
## 💥 Attack Simulation (Telemetry Generation)

To simulate attacker behavior, the following actions were performed:

## 1️⃣ Startup Persistence Simulation

Created a suspicious file in the Startup directory:
```
echo malicious > malware.bat
```
This simulates persistence via automatic execution on user login.
## 2️⃣ File Modification

Modified the same file:
```
echo modified >> malware.bat
```
This simulates tampering or payload updates.

## 3️⃣ Unauthorized System File Creation

Created a file in a privileged directory:
```
echo test > C:\Windows\System32\evil.txt
```
This simulates unauthorized activity in a protected system path.

---

## 🚨 Detection & Analysis

Wazuh generated alerts for:

- File creation
- File modification
- File integrity changes

![File Creation](Screenshot/file-creation.png)
<div align="center">*Figure: File creation detected by Wazuh*</div>

## 🧠 Investigation & Findings
## 🔹 Use Case 1 — Startup Persistence

A file (```malware.bat```) was created in the Windows Startup folder.

## Why this matters:

- Files in this directory execute automatically on login
- Common persistence technique used by attackers
## 🔹 Use Case 2 — File Modification Tracking

The same file was modified after creation.

## Why this matters:

- Indicates possible payload updates or tampering
- Could represent attacker maintaining or updating access
## 🔹 Use Case 3 — System Directory Abuse

A file was created inside ```System32```.

## Why this matters:

- Highly privileged directory
- Unauthorized writes may indicate privilege misuse or malicious activity

---
## 🧬 MITRE ATT&CK Mapping (Conceptual)
- Persistence — Startup folder abuse
- Defense Evasion — File modification
- Privilege Abuse — System directory write

---
## 📸 Additional Evidence
![File Detected](Screenshot/file-detected.png)
<div align="center">*Figure: File detected in Startup directory*</div>

![System File Detected](Screenshot/system-file-creation.png)
<div align="center">*Figure: Unauthorized file creation in System32*</div>

---

## 🧠 Key Takeaways
- File Integrity Monitoring is a powerful method for detecting persistence techniques
- Monitoring high-value directories significantly improves detection capability
- Context (location + behavior) is critical when analyzing alerts
- Even simple file changes can represent meaningful security events

---
## 🛠️ Tools Used
- Wazuh (SIEM / XDR)
- Windows Endpoint
- Ubuntu Server

---
## 🚀 Final Notes

This project demonstrates how **file system monitoring can be used to detect attacker persistence and unauthorized activity.** Rather than focusing on basic alerts, the lab emphasizes **real-world detection thinking and analysis**, similar to what a SOC analyst would perform during an investigation.

---
