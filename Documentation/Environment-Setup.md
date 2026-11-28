# Lab Environment Setup

## Overview

This document describes the lab environment configured for the **MITRE ATT&CK-Based Attack Execution & Detection Using Wazuh** project.

The lab was built on a single physical Windows laptop. Kali Linux ran as a VMware virtual machine, while Wazuh Manager was deployed using Docker inside Debian running on WSL 2.

Windows served as the target and monitored endpoint. The Wazuh Agent and Sysmon were installed directly on Windows to collect endpoint telemetry and forward configured events to Wazuh for security monitoring and investigation.

## 1. Lab Environment

| Component | Purpose |
|---|---|
| Windows 11 | Physical host and target system |
| Kali Linux | Attacking machine |
| VMware Workstation | Running Kali Linux |
| Debian (WSL 2) | Environment hosting Docker and Wazuh |
| Docker Engine | Running Wazuh containers |
| Docker Compose | Managing the Wazuh deployment |
| Wazuh Manager | Security event analysis and alert generation |
| Wazuh Indexer | Storing and indexing security events |
| Wazuh Dashboard | Viewing and investigating events |
| Wazuh Agent | Collecting and forwarding Windows telemetry |
| Sysmon | Generating additional endpoint telemetry |
| Nmap | Network and service discovery |
| Wireshark | Network traffic analysis |
| OpenSSH and SCP | Remote access and file transfer |

## 2. Network Configuration

VMware Workstation was configured to use **Bridged Networking** for Kali Linux.

This allowed Kali Linux to communicate with the Windows host over the local network.

The network configuration was used for:

- Discovering Windows hosts and services using Nmap.
- Establishing SSH connections from Kali Linux to Windows.
- Performing controlled password-guessing attempts.
- Transferring a harmless test file using SCP.
- Capturing network traffic using Wireshark.

Network information was checked using:

**Kali Linux:**

```bash
ip addr
```

**Windows PowerShell:**

```powershell
ipconfig
```

Connectivity was checked using:

```bash
ping <WINDOWS-IP>
```

## 3. Kali Linux Configuration

Kali Linux was configured as the attacking machine and used throughout the five attack scenarios.

The following tools were used:

| Tool | Project Usage |
|---|---|
| Nmap | Host discovery, port scanning and service enumeration |
| Wireshark | Packet capture and traffic analysis |
| SSH | Remote access to Windows |
| SCP | Remote file transfer |

Tool availability was checked using:

```bash
nmap --version
ssh -V
```

Wireshark was launched inside the Kali Linux virtual machine and used to capture and analyse traffic generated during the attack simulations.

## 4. Windows Target Configuration

The Windows host was configured as the target system and monitored endpoint.

The following components were installed or enabled:

- **OpenSSH Server:** Provided remote SSH connections.
- **Wazuh Agent:** Collected configured Windows security events and endpoint telemetry.
- **Sysmon:** Generated additional endpoint activity records.
- **Windows Event Logs:** Provided security, application and system activity records.

A dedicated lab account was used for the SSH-related attack scenarios.

The OpenSSH service was checked through PowerShell:

```powershell
Get-Service sshd
```

The service was configured to start automatically.

## 5. Wazuh Manager Deployment Using Debian and Docker

Wazuh was deployed inside **Debian on WSL 2** using Docker and Docker Compose.

The deployment consisted of three main components:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

### 5.1 Start Debian

Debian was opened from Windows using:

```powershell
wsl -d Debian
```

### 5.2 Navigate to the Wazuh Deployment Directory

Inside Debian, the Wazuh Docker deployment directory was accessed:

```bash
cd ~/wazuh-docker/single-node
```

### 5.3 Start Docker

The Docker service was started inside Debian:

```bash
sudo service docker start
```

### 5.4 Start Wazuh Containers

The Wazuh environment was started using Docker Compose:

```bash
sudo docker compose up -d
```

This started the Wazuh services in detached mode.

### 5.5 Verify Running Containers

The container status was checked using:

```bash
sudo docker compose ps
```

The Wazuh Manager, Indexer and Dashboard containers were checked to confirm that the deployment was running.

### 5.6 Access the Wazuh Dashboard

After the services started, the Wazuh Dashboard was accessed through a web browser using:

```text
https://localhost
```

The dashboard was used to inspect security events, generated alerts and endpoint activity.

## 6. Windows Wazuh Agent Integration

The Wazuh Agent was installed directly on the Windows host.

It was configured to communicate with the Wazuh Manager running inside Debian WSL 2 through Docker.

The agent configuration file was located at:

```text
C:\Program Files (x86)\ossec-agent\ossec.conf
```

The configuration was opened using Notepad with administrative privileges:

```powershell
notepad "C:\Program Files (x86)\ossec-agent\ossec.conf"
```

The agent was configured to collect selected Windows Event Channels and forward the collected events and endpoint telemetry to the Wazuh Manager.

The Windows agent service was started using:

```powershell
Start-Service WazuhSvc
```

Its status was checked using:

```powershell
Get-Service WazuhSvc
```

## 7. Windows Event Log Configuration

The Wazuh Agent configuration was updated to collect Windows Event Channel data.

The configured event sources included:

- Application
- Security
- System

The Event Channel collection used the `eventchannel` log format.

The Security Event Channel configuration also included an Event ID exclusion query.

These settings allowed Windows security and system activity, including authentication-related events, to be collected by the Wazuh Agent and forwarded to the Wazuh Manager.

## 8. Sysmon Integration

Sysmon was installed on the Windows host to generate detailed endpoint telemetry.

It provided additional visibility into system activity, including process creation and other endpoint-related events.

The Sysmon Operational Event Channel was added to the Wazuh Agent configuration:

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

This allowed the Wazuh Agent to collect Sysmon telemetry alongside the configured Windows Event Channels.

After updating the agent configuration, the service was restarted:

```powershell
Restart-Service WazuhSvc
```

The agent service was checked again:

```powershell
Get-Service WazuhSvc
```

Sysmon event generation was verified locally using:

```powershell
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5
```

Sysmon Event ID 1 (Process Creation) was among the events checked during verification.

## 9. Monitoring Verification

After starting the Wazuh environment and configuring the Windows Agent, the connection and event collection were verified.

### 9.1 Check Agent Status

From the Debian WSL terminal, inside the Wazuh deployment directory, the Windows agent status was checked using:

```bash
sudo docker compose exec wazuh.manager /var/ossec/bin/agent_control -l
```

The Windows endpoint appeared in the agent list with an **Active** status.

### 9.2 Check Windows Agent Logs

The Windows Wazuh Agent log was inspected using:

```powershell
Get-Content "C:\Program Files (x86)\ossec-agent\ossec.log" -Tail 30
```

This helped verify agent activity and identify configuration or connection issues.

### 9.3 Verify Event Collection

Incoming Windows events were inspected through the Wazuh Dashboard and manager archives.

Windows Security events observed during the project included:

| Event ID | Description |
|---|---|
| 4624 | Successful account logon |
| 4672 | Special privileges assigned to a new logon |

Sysmon telemetry was also checked locally and included in the configured collection sources.

The active agent status confirmed connectivity, while the available event records provided evidence that Windows telemetry was reaching Wazuh.

---

## Setup Completion

The lab environment was prepared for five controlled MITRE ATT&CK-based attack scenarios.

## Evidence

The following screenshots provide visual evidence of the lab environment setup and endpoint monitoring configuration.

### 1. Wazuh Dashboard

![Wazuh Dashboard](Evidence/01-Wazuh_Dashboard.png)

### 2. Docker Containers

![Docker Containers](Evidence/02-Docker_container.png)

### 3. Windows Wazuh Agent

![Windows Wazuh Agent](Evidence/03-windows-agent-active.png)

### 4. Sysmon Service

![Sysmon Service](Evidence/04-sysmon-service-running.png)

### 5. Sysmon Configuration

![Sysmon Configuration](Evidence/05-sysmon-active-configuration.png)

### 6. Sysmon Process Events

![Sysmon Process Events](Evidence/06-sysmon-process-events.png)


Kali Linux was used to execute the attacks, Windows served as the target and monitored endpoint, Debian WSL 2 and Docker hosted the Wazuh environment, and Wireshark supported network traffic analysis.

The environment enabled the collection and investigation of endpoint telemetry, Windows security events, network traffic and Wazuh alerts to evaluate attack detection capabilities and identify monitoring gaps.
