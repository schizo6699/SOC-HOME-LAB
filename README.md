# 🛡️ SOC Analyst Home Lab | Blue Team Project

## 📌 Project Overview

This project documents my hands-on journey of building a Security Operations Center (SOC) home lab using free and open-source cybersecurity tools.

The main objective is to understand how SOC analysts monitor endpoints, collect security logs, detect suspicious activities, investigate alerts, and respond to security incidents.


## 🎯 Project Objectives

- Build a virtual cybersecurity lab using VirtualBox.
- Deploy Wazuh SIEM.
- Connect Windows and Linux endpoints.
- Collect and monitor security events.
- Analyze authentication and system logs.
- Simulate suspicious activities in a controlled environment.
- Investigate security alerts.
- Understand incident detection and response.
- Document practical investigations and findings.

## 🏗️ Lab Environment

| Component | Configuration |
|------------------------------|
| Host OS - Windows 10 |
| Virtualization - Oracle VirtualBox |
| RAM - 16 GB |
| Processor - AMD Ryzen |
| Storage - SSD |
| SIEM - Wazuh |
| SIEM Manager - Ubuntu Linux |
| Endpoint 1 - Windows 11 |
| Endpoint 2 - Windows 10 |

## 🛠️ Tools & Technologies

| Tool | Purpose |
|-------------------------------------|
| Wazuh - SIEM and security monitoring |
| VirtualBox - Virtual machine management |
| Ubuntu Linux - SIEM server and Linux endpoint |
| Windows 10 - Endpoint monitoring |
| Windows Event Viewer - Windows log analysis |
| Linux Terminal - Linux system investigation |


## 📚 Practical Labs

### Phase 1: Lab Setup
-  Installed VirtualBox
-  Created Ubuntu virtual machine
-  Install Wazuh Manager
-  Access Wazuh Dashboard
-  Install Windows Wazuh Agent
-  Connect Windows endpoint to Wazuh

### Phase 2: Log Monitoring
-  Verify agent connection
-  Generate test security events
-  View Windows events in Wazuh
-  Understand Windows Event IDs
-  Investigate failed login attempts
-  Analyze Linux authentication logs
-  Monitor Linux security events

### Phase 3: Threat Detection
-  Simulate failed login attempts
-  Investigate suspicious authentication activity
-  Detect suspicious processes
-  Understand brute-force detection
-  Investigate file integrity alerts

### Phase 4: Incident Investigation
-  Investigate security alerts
-  Identify affected endpoints
-  Analyze event timestamps
-  Identify source IP addresses
-  Understand alert severity
-  Prepare incident reports


## 🔍 Investigation Methodology

For every security alert, I follow this process:

1. Identify the security alert.
2. Understand what triggered the alert.
3. Identify the affected endpoint.
4. Analyze timestamps and event details.
5. Investigate source IP addresses.
6. Determine whether the activity is suspicious.
7. Document findings.


## 📈 Learning Outcomes

Through this project, I aim to develop practical knowledge of:

- SIEM operations
- Security event monitoring
- Windows and Linux log analysis
- Authentication monitoring
- Threat detection
- Alert investigation
- Incident response
- Blue Team operations

## ⚠️ Disclaimer

This project is developed for educational purposes in an isolated virtual lab environment.

All attack simulations are performed on systems that I own or have explicit permission to test.

## 👨‍💻 Author

Cybersecurity learner | Aspiring SOC Analyst

This repository documents my practical learning journey in cybersecurity and Blue Team operations.
