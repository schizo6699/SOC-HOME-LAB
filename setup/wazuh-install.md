# Wazuh Installation and Setup on Ubuntu

## 1. Overview

This document explains how I installed and configured Wazuh on my Ubuntu virtual machine using Oracle VirtualBox.

Wazuh is an open-source security platform used for security monitoring, threat detection, log analysis, and incident response.

In this SOC Home Lab, Ubuntu is used to host the Wazuh central components.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Host Operating System | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Server Operating System | Ubuntu Linux |
| Security Platform | Wazuh |
| Installation Type | Single-node installation |
| Purpose | SOC Home Lab |

### Virtual Machine Resources

| Resource | Allocation |
|---|---|
| RAM | 6 GB |
| CPU | 4 Cores |
| Storage | VirtualBox VDI |



## 3. Understanding Wazuh Components

The Wazuh platform has three main central components:

### Wazuh Server
- Receives data from Wazuh Agents.
- Analyzes security events.
- Generates alerts when suspicious activity is detected.

### Wazuh Indexer
- Stores and indexes security alerts and event data.
- Allows data to be searched efficiently.

### Wazuh Dashboard
- Provides a web-based interface.
- Displays alerts, security events, agent status, and monitoring information.

These three components are installed together on the Ubuntu VM in this single-node lab.

## 4. Prepare Ubuntu Before Installation

Open the Ubuntu Terminal.

### Step 1: Update the System

```bash
sudo apt update
sudo apt upgrade -y
```

These commands update the package information and install available system updates.

### Step 2: Install curl

```bash
sudo apt install curl -y
```

`curl` is used to download the Wazuh installation assistant.

### Step 3: Check Ubuntu IP Address

```bash
hostname -I
```

This command displays the IP address assigned to the Ubuntu virtual machine.

I use this IP address to access the Wazuh Dashboard and configure endpoint connectivity.

## 5. Download and Install Wazuh

I used the official Wazuh installation assistant to deploy the central components.

### Step 1: Download the Installation Assistant

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```

This downloads the Wazuh installation script.

### Step 2: Run the Installation Assistant

```bash
sudo bash ./wazuh-install.sh -a
```

The `-a` option performs an all-in-one installation of the Wazuh central components.

The installation assistant automatically installs and configures:

- Wazuh Indexer
- Wazuh Server (Manager)
- Wazuh Dashboard

### Step 3: Wait for Installation

The installation process may take several minutes.

After successful installation, the terminal displays a summary containing:

- Wazuh Dashboard address
- Username
- Generated administrator password
- Installation completion message

**Important:** Saved the username and password.

## 6. Access the Wazuh Dashboard

### Step 1: Find the Ubuntu IP Address

Run:

```bash
hostname -I
```

Example output:

```text
192.168.56.101
```



### Step 2: Open the Dashboard

On the Windows host, open a web browser.

Enter:

```text
https://127.0.0.1
```



### Step 3: Log In

Use the credentials displayed by the installation assistant.

| Field | Value |
|---|---|
| Username | admin |
| Password | Generated during installation |

The browser may display a certificate warning because the default certificate is not issued by a publicly trusted certificate authority. This is expected in a local lab using the default installation certificate.

For a private lab, verify that you are connecting to your own Ubuntu VM before proceeding.

### Screenshot: Wazuh Login Page

![Wazuh Login](screenshots/wazuh-login.png)

### Screenshot: Wazuh Dashboard

![Wazuh Dashboard](screenshots/wazuh-dashboard.png)

## 7. Verify Wazuh Services

Open the Ubuntu Terminal and check the services.

### Check Wazuh Manager

```bash
sudo systemctl status wazuh-manager
```

### Check Wazuh Indexer

```bash
sudo systemctl status wazuh-indexer
```

### Check Wazuh Dashboard

```bash
sudo systemctl status wazuh-dashboard
```

The services should show `active (running)` when operating correctly.

To start a service if it is stopped:

```bash
sudo systemctl start wazuh-manager
```



### Screenshot: Wazuh Services

![Wazuh Services](screenshots/wazuh-services.png)

## 8. Installation Result

Installation completed properly

## 9. Next Step: Connect Windows Endpoint

The next stage of this SOC Home Lab is to install the Wazuh Agent on the Windows endpoint.

The Windows Agent will collect endpoint security information and send it to the Wazuh Manager for analysis.

## wazuh install a setup on windows:

- Install Wazuh Agent on Windows 11.
- Configure the Ubuntu Wazuh Manager address.
- Register and connect the Windows Agent.
- Verify that the agent status is Active.
- Monitor Windows security events in the Wazuh Dashboard.

## 10. References

- Official Wazuh Quickstart: https://documentation.wazuh.com/current/quickstart.html
- Official Wazuh Installation Guide: https://documentation.wazuh.com/current/installation-guide/index.html

---

**Project:** SOC Home Lab  
**Platform:** Wazuh  
**Server OS:** Ubuntu Linux  
**Virtualization:** Oracle VirtualBox  
**Documentation:** Wazuh Installation and Setup
