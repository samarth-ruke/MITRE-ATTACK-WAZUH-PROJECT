# MITRE ATT&CK-Based Attack Execution & Detection Using Wazuh

A practical cybersecurity project demonstrating controlled attack execution, security event investigation, network traffic analysis, and detection evaluation using the MITRE ATT&CK framework and Wazuh.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Project Objectives](#2-project-objectives)
3. [Lab Environment](#3-lab-environment)
4. [Lab Architecture](#4-lab-architecture)
5. [Tools and Technologies](#5-tools-and-technologies)
6. [Project Methodology](#6-project-methodology)
7. [Attack Scenarios](#7-attack-scenarios)
8. [Investigation Approach](#8-investigation-approach)
9. [Detection Assessment](#9-detection-assessment)
10. [Key Findings](#10-key-findings)
11. [Limitations](#11-limitations)
12. [Repository Structure](#12-repository-structure)
13. [Project Outcome](#13-project-outcome)

---

## 1. Project Overview

This project explores the relationship between offensive security techniques and defensive security monitoring through five controlled attack scenarios mapped to the **MITRE ATT&CK framework**.

The attacks were executed from Kali Linux against a Windows host. Wazuh was deployed using Docker Desktop to monitor and analyse security events generated during the exercises.

The investigation combines Windows Event Logs, Sysmon telemetry, Wazuh alerts, and Wireshark packet captures to examine attack activity from both endpoint and network perspectives.

Rather than focusing only on whether an alert was generated, the project also examines what evidence was available, what activity could be investigated, and where detection visibility was limited.

**The primary focus is evidence-based attack investigation and detection evaluation.**

## 2. Project Objectives

### Offensive Security

- Execute controlled attack scenarios using Kali Linux.
- Understand attacker techniques and their behaviour.
- Perform network discovery and remote access exercises.
- Simulate password-guessing activity and remote file transfer.
- Perform account discovery on a Windows target.
- Analyse network traffic generated during the attacks.

### Defensive Security

- Configure endpoint monitoring using Wazuh and Sysmon.
- Collect and investigate Windows security events.
- Analyse Wazuh alerts and their associated event details.
- Correlate endpoint telemetry with network evidence.
- Evaluate detection visibility and identify monitoring gaps.

## 3. Lab Environment

The complete lab was configured on a **single physical laptop running Windows**.

| Component | Configuration |
|---|---|
| Host Operating System | Windows |
| Virtualisation Platform | VMware Workstation |
| Attacking Machine | Kali Linux VM |
| Target System | Windows Host |
| Monitoring Platform | Wazuh |
| Wazuh Deployment | Docker Desktop |
| Endpoint Monitoring | Wazuh Agent |
| Additional Telemetry | Sysmon |
| Network Analysis | Wireshark |
| VM Network Configuration | Bridged Networking |

## 4. Lab Architecture

The cybersecurity lab was configured on a single physical laptop running Windows. Kali Linux was deployed as a virtual machine using VMware Workstation, while Docker Desktop hosted the Wazuh monitoring stack.

VMware Bridged Networking enabled communication between the Kali Linux VM and the Windows host.

The Windows Wazuh Agent collected configured endpoint events and forwarded them to the Wazuh Manager running in Docker. Sysmon provided additional endpoint telemetry for investigation.

### Architecture Diagram

```text
                 PHYSICAL LAPTOP — WINDOWS HOST
┌──────────────────────────────────────────────────────────────────┐
│                                                                  │
│  ┌──────────────────────┐          ┌──────────────────────────┐  │
│  │    KALI LINUX VM     │          │      WINDOWS HOST        │  │
│  │  VMware Workstation  │          │      (Target System)     │  │
│  │                      │          │                          │  │
│  │  • Nmap              │          │  • OpenSSH Server        │  │
│  │  • SSH / SCP         │          │  • Wazuh Agent           │  │
│  │  • Wireshark         │          │  • Sysmon                │  │
│  │                      │          │  • Windows Event Logs    │  │
│  │  Attack Execution    │          │  Endpoint Monitoring     │  │
│  │  & Traffic Analysis  │          │                          │  │
│  └──────────┬───────────┘          └────────────┬─────────────┘  │
│             │                                   │                │
│             │                                   │                │
│             └───────────────┬───────────────────┘                │
│                             │                                    │
│                  VMware Bridged Networking                       │
│                    Kali ↔ Windows Host                           │
│                                                                  │
│                                               │                  │
│                                               │ Event Forwarding │
│                                               ▼                  │
│                              ┌───────────────────────────────┐   │
│                              │        DOCKER DESKTOP         │   │
│                              │                               │   │
│                              │        WAZUH STACK            │   │
│                              │                               │   │
│                              │  • Wazuh Manager              │   │
│                              │  • Wazuh Indexer              │   │
│                              │  • Wazuh Dashboard            │   │
│                              │                               │   │
│                              └───────────────────────────────┘   │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

### Architecture Components

| Component | Function |
|---|---|
| Kali Linux VM | Attack execution and network traffic analysis |
| VMware Workstation | Runs the Kali Linux virtual machine |
| Bridged Networking | Enables communication between Kali and Windows |
| Windows Host | Target system and monitored endpoint |
| OpenSSH Server | Provides SSH-based remote access |
| Wazuh Agent | Collects and forwards configured Windows events |
| Sysmon | Provides additional endpoint telemetry |
| Windows Event Logs | Records Windows security and system events |
| Docker Desktop | Hosts the Wazuh monitoring stack |
| Wazuh Manager | Processes security events and generates alerts |
| Wazuh Indexer | Stores and indexes security data |
| Wazuh Dashboard | Provides the interface for monitoring and investigation |
| Wireshark | Captures and analyses network traffic inside Kali Linux |

### Event and Traffic Flow

1. Attack scenarios are initiated from Kali Linux.
2. Kali communicates with the Windows host through VMware Bridged Networking.
3. Wireshark captures and analyses relevant network traffic inside Kali.
4. Windows generates security and endpoint events during the exercises.
5. Sysmon provides additional endpoint telemetry.
6. The Windows Wazuh Agent collects configured event data and forwards it to the Wazuh Manager running in Docker.
7. Wazuh processes the collected events for security monitoring and investigation.

## 5. Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Attack execution environment |
| Nmap | Network and service discovery |
| SSH | Remote access to Windows |
| SCP | Secure remote file transfer |
| Wireshark | Network packet capture and analysis |
| Wazuh | Security monitoring and alert investigation |
| Docker Desktop | Wazuh monitoring stack deployment |
| Wazuh Agent | Windows event collection and forwarding |
| Sysmon | Additional Windows endpoint telemetry |
| Windows Event Logs | Endpoint security investigation |
| MITRE ATT&CK | Classification of adversary techniques |
| VMware Workstation | Virtual machine deployment |

## 6. Project Methodology

The project follows a structured attack-and-investigation workflow.

**Phase 1 — Lab Preparation**

- Configure Kali Linux in VMware Workstation.
- Configure bridged network connectivity.
- Deploy the Wazuh monitoring stack using Docker Desktop.

**Phase 2 — Endpoint Monitoring**

- Install and register the Wazuh Agent on Windows.
- Configure Sysmon.
- Configure Windows event collection.
- Verify event ingestion and monitoring status.

**Phase 3 — Attack Execution**

- Execute five controlled attack scenarios from Kali Linux.
- Record commands, target responses, and execution results.
- Capture relevant network traffic.

**Phase 4 — Investigation**

- Examine Windows Event Logs and Sysmon telemetry.
- Review relevant Wazuh alerts and event details.
- Analyse packet captures using Wireshark.
- Correlate available evidence with the simulated activity.

**Phase 5 — Detection Evaluation**

- Map observed behaviour to MITRE ATT&CK.
- Assess the available detection evidence.
- Identify detection gaps and monitoring limitations.
- Document investigation results.

## 7. Attack Scenarios

Five attack scenarios were executed and investigated using the MITRE ATT&CK framework.

| No. | Attack Scenario | MITRE ATT&CK Technique |
|---|---|---|
| 01 | Network Discovery & Service Discovery | T1018, T1046 |
| 02 | SSH Remote Services | T1021.004 |
| 03 | Brute Force / Password Guessing | T1110.001 |
| 04 | Remote File Transfer | T1105 |
| 05 | Account Discovery | T1087.001, T1033 |

### Attack Documentation

Each attack has a dedicated folder containing its execution steps, supporting evidence, investigation, and findings.

| Attack | Documentation |
|---|---|
| Attack 01 — Network Discovery | [View Attack 01](Attack-01-Network-Discovery/) |
| Attack 02 — SSH Remote Services | [View Attack 02](Attack-02-SSH-Remote-Services/) |
| Attack 03 — Brute Force | [View Attack 03](Attack-03-Brute-Force/) |
| Attack 04 — Remote File Transfer | [View Attack 04](Attack-04-Remote-File-Transfer/) |
| Attack 05 — Account Discovery | [View Attack 05](Attack-05-Account-Discovery/) |

## 8. Investigation Approach

Each scenario was examined from both offensive and defensive perspectives.

### Offensive Investigation

- Commands and techniques used during execution.
- Target system responses and observed behaviour.
- Network communication generated by the activity.
- Packet-level analysis using Wireshark.

### Defensive Investigation

- Relevant Windows security events.
- Additional Sysmon telemetry where available.
- Wazuh alerts, rule information, and event details.
- Correlation of endpoint and network evidence.
- Assessment of what activity was visible to the monitoring environment.

This approach helps distinguish between an attack being executed, evidence being recorded, and an activity being directly detected by a security monitoring tool.

## 9. Detection Assessment

An important part of this project was evaluating the actual detection capability of the monitoring environment.

The investigation showed that not every simulated activity generated a direct Wazuh alert.

Some activities were visible through Windows Event Logs or Wireshark packet captures, while corresponding Wazuh detection evidence was limited or unavailable.

For this reason, the results distinguish between:

- **Attack Execution:** Whether the simulated technique was successfully performed.
- **Evidence Collection:** Whether relevant activity was recorded in available logs or packet captures.
- **Wazuh Detection:** Whether Wazuh generated a relevant alert or event that directly supported the investigation.

Detection claims are based on the evidence collected during each exercise.

## 10. Key Findings

The project provided practical observations across five different attack scenarios:

- Investigated Nmap-generated network discovery and service discovery traffic.
- Examined successful SSH authentication and remote access activity.
- Analysed failed SSH password attempts recorded in Windows OpenSSH logs.
- Captured and investigated SCP file transfer traffic using Wireshark.
- Examined account discovery commands executed through a remote SSH session.
- Identified differences between endpoint log visibility and Wazuh alert visibility.
- Observed the importance of event configuration and telemetry collection in security monitoring.

Detailed findings and supporting evidence are available inside the individual attack folders.

## 11. Limitations

- The lab was configured in a controlled, single-laptop environment rather than an enterprise network.
- Detection results depend on the configured event sources and monitoring rules.
- Some activities were visible in Windows logs or packet captures without producing a direct Wazuh alert.
- The project focuses on five selected attack scenarios and does not represent complete MITRE ATT&CK coverage.
- Findings are limited to the telemetry and evidence collected during the exercises.

## 12. Repository Structure

The repository is organised to separate project documentation, attack execution, supporting evidence, and overall findings.

```text
MITRE-ATTACK-WAZUH-PROJECT/
│
├── README.md
│
├── Documentation/
│   ├── Project-Overview.md
│   ├── Lab-Architecture.png
│   └── Environment-Setup.md
│
├── Attack-01-Network-Discovery/
│   ├── README.md
│   ├── Screenshots/
│   ├── Nmap/
│   ├── Wireshark/
│   └── Wazuh-JSON/
│
├── Attack-02-SSH-Remote-Services/
│   ├── README.md
│   ├── Screenshots/
│   ├── Wireshark/
│   └── Wazuh-JSON/
│
├── Attack-03-Brute-Force/
│   ├── README.md
│   ├── Screenshots/
│   ├── Windows-Logs/
│   └── Wazuh-JSON/
│
├── Attack-04-Remote-File-Transfer/
│   ├── README.md
│   ├── Screenshots/
│   ├── Network-Capture/
│   ├── Windows-Logs/
│   └── Wazuh-JSON/
│
├── Attack-05-Account-Discovery/
│   ├── README.md
│   ├── Screenshots/
│   ├── Windows-Logs/
│   └── Wazuh-JSON/
│
└── Results/
    └── Overall-Findings.md
```

## 13. Project Outcome

Through this project, practical experience was gained in:

- Executing controlled MITRE ATT&CK-based techniques.
- Using Kali Linux tools for attack simulation.
- Configuring endpoint monitoring with Wazuh Agent and Sysmon.
- Deploying Wazuh using Docker Desktop.
- Investigating Windows security events and Wazuh alerts.
- Capturing and analysing network traffic using Wireshark.
- Correlating security evidence and evaluating detection coverage.
- Identifying monitoring gaps and documenting investigation findings.

**This project demonstrates a practical understanding of how attack activity can be executed, observed, investigated, and evaluated from a defensive security perspective.**

---

*Project focus: Offensive Security | Defensive Security | SIEM Monitoring | Threat Investigation | MITRE ATT&CK*
