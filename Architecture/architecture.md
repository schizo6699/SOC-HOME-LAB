# ARCHITECTURE OF HOME LAB 


This document explains how i setup this lab and How components are arranged and
how security events travels from windows endpoint to Wazuh manager dashboard.



# ARCHITECTURE VISUALIZATION



                   PHYSICAL COMPUTER
                  Windows 11 (Host OS)
                  16 GB RAM | AMD Ryzen7 7445HS
                           |
                    Oracle VirtualBox
                           |
                   Ubuntu Linux VM
                 Wazuh Manager + Dashboard
                           ^
                           |
                 Security events / logs
                           |
                 Windows endpoint computer
                    Wazuh Agent installed 
                    


                 
   How to read this diagram: The Wazuh Agent collects configured event data on the Windows endpoint and sends it to the Wazuh Manager. The manager analyses the data and the analyst reviews events and alerts in the Wazuh Dashboard.

         
# PHYSICAL HOST COMPUTER


| Item | Current details |
|---|---|
| Operating system | Windows 11 |
| RAM | 16 GB |
| Processor | AMD Ryzen 7 7445HS |
| Storage | 500GB SSD |  
| Virtualization software | Oracle VirtualBox |



# MAIN LAB COMPONENTS



Ubuntu Linux Virtual Machine--Wazuh Server (Role:Centeral Security Monitoring Server)

the Ubuntu VM runs the Wazuh Server . Wazuh Server collects endpoint data, analyise the events with wazuh rules and making alerts and event information available through the dashboard.
 
Windows endpoint — Wazuh Agent
(Role: Monitored computer)



The Wazuh Agent is installed on the Windows endpoint. It collects the Windows event data configured for monitoring and forwards it to the Wazuh Manager.



Note: this Agent is installed on physical host computer.



# TOOLS AND TECHNOLOGIES




| Tool / technology | Purpose in this lab | Status |
|---|---|---|
| Oracle VirtualBox | Runs the Ubuntu virtual machine | In use |
| Ubuntu Linux | Operating system for the Wazuh server VM | In use |
| Wazuh Manager | Receives and analyses endpoint security data | In use |
| Wazuh Dashboard | Displays events, alerts, and agent status | In use |
| Wazuh Agent for Windows | Sends configured Windows event data to the manager | Connected and events received |
| Windows Event Logs | Source of Windows system and security events | Monitored through the agent |
| Linux endpoint monitoring | Planned Linux log collection and investigation | Planned |


# NETWORK DESIGN


The Wazuh Agent and Wazuh Manager need network connectivity so the agent can send data to the manager.

Record the actual network details for this lab here:

| Network detail | My lab value |
|---|---|
| VirtualBox network mode | **[Fill in: NAT /   Host-only / ]** |
| Ubuntu Wazuh Manager IP address | **[Fill in the current manager IP]** |
| Windows endpoint IP address | **[Fill in the endpoint IP]** |
| Wazuh Agent connection status | Active (as last verified) |


# WAZUH PORTS & CONNECTIVITY


These are the  ports used in this standard Wazuh deployment. 

| Port | Protocol | Typical purpose |
|---|---|---|
| 1514 | TCP (default) | Wazuh Agent communication with the manager |
| 1515 | TCP | Agent enrollment / registration |
| 55000 | TCP | Wazuh API |
| 443 | TCP | Wazuh Dashboard web access in the standard installation |


# LOG COLLECTION WORKFLOW


- A user or process performs an activity on the Windows endpoint.
- Windows records relevant activity in its event logs.
- The Wazuh Agent collects the configured event data.
- The agent sends the data across the network to the Wazuh Manager.
- Wazuh analyses the received data using its decoders and rules.
- When an event matches a detection rule, Wazuh can create an alert.
- I open the Wazuh Dashboard to review the event or alert and investigate it.
- I document the evidence, findings, and conclusion in the relevant lab or investigation file.
















# Planned improvements


- Monitor Linux authentication and system logs.
- Practise failed-login and other safe test-event investigations.
- Add Sysmon to improve Windows process and activity visibility.
- Learn to map relevant alerts to MITRE ATT&CK techniques.
- Practise incident investigation and write incident reports.
- Explore network traffic analysis with Wireshark.

 

# Evidence and related documentation


I will store screenshots in the repository's Screenshots/ folder and link them here when they are added.

Related documents:














# SAFETY NOTES
This lab is for education and defensive security practice. I run simulations only on systems I own or have permission to test. I do not expose the Wazuh server or test services to untrusted networks unnecessarily.


