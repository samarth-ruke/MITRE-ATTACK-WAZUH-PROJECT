# Attack 01: Network Discovery & Service Discovery

## MITRE ATT&CK Techniques

| Technique ID | Technique Name |
|---|---|
| [T1018](https://attack.mitre.org/techniques/T1018/) | Remote System Discovery |
| [T1046](https://attack.mitre.org/techniques/T1046/) | Network Service Discovery |

## 1. Objective

The objective of this exercise was to simulate network discovery and service discovery activity from Kali Linux against a Windows target machine.

Nmap was used to identify the target host and examine its network exposure. Wireshark was used to capture and analyse the generated network traffic. Windows security events were then investigated through Wazuh to examine the available endpoint telemetry.

## 2. Lab Environment

| Component | Details |
|---|---|
| Attacker Machine | Kali Linux |
| Target Machine | Windows |
| Target IP Address | `192.168.1.104` |
| Kali Linux IP Address | `192.168.1.106` |
| Scanning Tool | Nmap 7.95 |
| Network Analysis | Wireshark |
| SIEM Platform | Wazuh |
| Log Source | Windows Security Events |

## 3. Attack Execution — Nmap

Five different Nmap scans were performed against the Windows target.

### Scan 1: Aggressive Scan

**Command:**

```bash
nmap -A -T4 -oA 11_aggressive_scan 192.168.1.104
```

**Purpose:**
- Perform aggressive scanning.
- Attempt OS and service detection.
- Gather additional network information.
- Perform traceroute.

**Observed Results:**
- Target host was up.
- All 1,000 scanned TCP ports were filtered.
- No specific operating system could be identified.
- Network distance was reported as one hop.
- MAC address information was returned.

### Scan 2: OS Detection

**Command:**

```bash
nmap -O -oA 12_os_detection 192.168.1.104
```

**Purpose:**

Attempt to identify the operating system of the target machine using TCP/IP fingerprinting.

**Observed Results:**
- Target host was up.
- All 1,000 scanned TCP ports were filtered.
- Nmap could not determine a specific operating system.
- Multiple OS fingerprints matched.

### Scan 3: Service Detection

**Command:**

```bash
nmap -sV -oA 13_service_detection 192.168.1.104
```

**Purpose:**

Attempt to identify services and their versions running on accessible TCP ports.

**Observed Results:**
- Target host was up.
- All 1,000 scanned TCP ports were filtered.
- No services or service versions were identified.

### Scan 4: Timing Scan

**Command:**

```bash
nmap -T4 -oA 14_timing_scan 192.168.1.104
```

**Purpose:**

Perform a faster scan using Nmap's T4 timing template.

**Observed Results:**
- Target host was up.
- All 1,000 scanned TCP ports were filtered.

### Scan 5: FIN Scan

**Command:**

```bash
nmap -sF -oA 15_fin_scan 192.168.1.104
```

**Purpose:**

Perform a TCP FIN scan to examine how the target responds to FIN packets.

**Observed Results:**
- Target host was up.
- All 1,000 scanned TCP ports were reported as `open|filtered`.
- The results were inconclusive and did not confirm that any ports were open.

### Nmap Scan Summary

| Scan | Result |
|---|---|
| Aggressive Scan | Host up; all 1,000 ports filtered |
| OS Detection | OS identification inconclusive |
| Service Detection | No services identified |
| Timing Scan | Host up; all 1,000 ports filtered |
| FIN Scan | All 1,000 ports open\|filtered |

**Important Observation:**

Most scan results showed filtered ports, meaning Nmap did not receive responses to its probes. This can happen when firewall rules or network filtering prevent responses.

The FIN scan returned `open|filtered`, which is ambiguous and does not confirm open ports.

## 4. Network Traffic Analysis — Wireshark

Wireshark was used inside Kali Linux to capture and analyse network traffic generated during the Nmap scanning activity.

The capture was examined to investigate communication originating from Kali Linux and directed towards the Windows target.

A source IP display filter was used to isolate traffic originating from the Kali machine.

**Kali Linux IP:** `192.168.1.106`

**Windows Target IP:** `192.168.1.104`

**Packet Capture:** `new.pcapng`

The original packet capture is stored in the `Packet-Capture/` directory.

## 5. Windows Security Event Investigation

Windows Filtering Platform events were investigated to examine blocked network connection attempts.

The following Event ID 5157 records were collected:

| Event ID | Destination TCP Port | Description |
|---|---:|---|
| 5157 | 135 | Connection blocked |
| 5157 | 139 | Connection blocked |
| 5157 | 445 | Connection blocked |

**Event ID 5157 — Windows Filtering Platform**

This event indicates that Windows Filtering Platform blocked a network connection.

These events provide evidence of blocked network activity. However, without confirming matching timestamps, source addresses and destination details, they cannot be conclusively attributed to a particular Nmap scan.

The corresponding JSON event records are stored in the `JSON-Logs/` directory.

## 6. Wazuh Investigation

Wazuh was used to review the Windows endpoint telemetry collected by the Wazuh Agent.

The investigation included:

- Reviewing available Windows security events.
- Examining Event ID 5157 records.
- Investigating blocked TCP connection activity.
- Reviewing the available endpoint evidence in the Wazuh dashboard.

**Detection Observation:**

Windows security events provided evidence of blocked network connections. Wazuh was used to review the collected telemetry.

A dedicated Wazuh alert explicitly identifying Nmap scanning was not confirmed during this exercise.

## 7. Evidence Organisation

The evidence collected during this exercise is organised as follows:

```text
Attack-01-Network-Discovery/
│
├── README.md
│
├── Screenshots/
│   ├── 01-nmap-scan.png
│   ├── 03-wazuh-evidence.png
│   └── 03-wireshark-packet-capture.png
│
├── Nmap-Scans/
│   ├── 11_aggressive_scan.nmap
│   ├── 11_aggressive_scan.gnmap
│   ├── 11_aggressive_scan.xml
│   ├── 12_os_detection.nmap
│   ├── 12_os_detection.gnmap
│   ├── 12_os_detection.xml
│   ├── 13_service_detection.nmap
│   ├── 13_service_detection.gnmap
│   ├── 13_service_detection.xml
│   ├── 14_timing_scan.nmap
│   ├── 14_timing_scan.gnmap
│   ├── 14_timing_scan.xml
│   ├── 15_fin_scan.nmap
│   ├── 15_fin_scan.gnmap
│   └── 15_fin_scan.xml
│
├── Packet-Capture/
│   └── new.pcapng
│
└── JSON-Logs/
    ├── 5157-blocked-tcp-139.json
    ├── 5157-blocked-tcp-445.json
    └── blocked-tcp-135.json
```

## 8. Detection Assessment

| Investigation Area | Outcome |
|---|---|
| Nmap Attack Execution | Completed |
| Network Traffic Capture | Completed |
| Wireshark Analysis | Completed |
| Windows Event Investigation | Completed |
| Wazuh Log Investigation | Completed |
| Dedicated Nmap Detection Alert | Not confirmed |

**Overall Assessment: Partially Detected**

The network discovery activity was successfully executed and investigated using Nmap, Wireshark, Windows security events and Wazuh.

Windows Filtering Platform events provided evidence of blocked network connections. However, a dedicated Wazuh detection alert identifying the Nmap scanning activity was not confirmed.

This exercise demonstrates the importance of correlating network traffic with endpoint security logs rather than relying only on SIEM alerts.

## 9. Conclusion

The first attack scenario successfully demonstrated network discovery and service discovery activity using Nmap.

Multiple scanning techniques were executed against the Windows target, and the resulting network traffic was examined using Wireshark.

Windows Filtering Platform events were investigated through Wazuh to understand the available endpoint telemetry and identify evidence of blocked connections.

Although the scanning activity was successfully executed and investigated, the results also highlighted a detection gap: a dedicated Wazuh alert identifying the Nmap activity was not confirmed.

This exercise provided practical experience in network reconnaissance, packet analysis, Windows security event investigation and SIEM-based detection analysis.
