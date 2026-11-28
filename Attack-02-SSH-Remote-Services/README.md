# Attack 02: SSH Remote Services

## MITRE ATT&CK Technique

| Technique ID | Technique Name |
|---|---|
| [T1021.004](https://attack.mitre.org/techniques/T1021/004/) | Remote Services: SSH |

## 1. Objective

The objective of this exercise was to simulate remote access to a Windows machine using SSH from Kali Linux.

A successful SSH connection was established using a Windows account. Basic commands were executed within the remote session to verify access.

Windows Security Events and Wazuh alerts were investigated to examine authentication activity and determine the visibility provided by the monitoring system.

## 2. Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux |
| Target | Windows |
| Kali IP | `192.168.1.106` |
| Windows IP | `192.168.1.104` |
| Remote Service | OpenSSH |
| Protocol | SSH |
| Destination Port | TCP 22 |
| Account | `Samarth` |
| SIEM | Wazuh |

## 3. Attack Execution

An SSH connection was established from Kali Linux to the Windows target using the account `Samarth`.

After successful authentication, a remote session was established. The `whoami` command and other basic commands were executed to verify and interact with the remote Windows system.

**Connection details:**

| Parameter | Value |
|---|---|
| Source | Kali Linux |
| Destination | Windows |
| Username | `Samarth` |
| Service | OpenSSH |
| Port | `22` |
| Authentication | Successful |

## 4. Main Findings

The following findings were identified during the investigation.

| Evidence | Observed Result |
|---|---|
| Simulated Technique | T1021.004 — SSH |
| Authentication | Successful |
| Windows Event ID | `4624` — Successful Logon |
| Wazuh Rule ID | `60106` |
| Wazuh Rule Description | Windows Logon Success |
| Wazuh Severity | Level 3 |
| Account | `Samarth` |
| Logon Process | `sshd` |
| SSH Process | `C:\Windows\System32\OpenSSH\sshd.exe` |
| Logon Type | `3` — Network |
| Source IP in Event | Not available |
| Logoff Event ID | `4634` |
| Logoff Wazuh Rule | `60137` — Windows User Logoff |
| Logoff Correlation | Not confirmed; Logon IDs differ |
| Wazuh MITRE Mapping | T1078 — Valid Accounts |

## 5. Wazuh Detection Analysis

### Successful Authentication — Event ID 4624

| Field | Value |
|---|---|
| Windows Event ID | `4624` |
| Wazuh Rule ID | `60106` |
| Description | Windows Logon Success |
| Severity | Level 3 |
| Account | `Samarth` |
| Logon Process | `sshd` |
| Process | `OpenSSH\sshd.exe` |
| Logon Type | `3` — Network |
| Event Time | `2026-11-26 10:03:55 UTC` |
| MITRE Mapping | T1078 — Valid Accounts |

**Analysis:**

Windows recorded a successful network logon for `Samarth` through the OpenSSH server process.

Wazuh generated Rule 60106, confirming that the successful authentication event was detected.

### User Logoff — Event ID 4634

| Field | Value |
|---|---|
| Windows Event ID | `4634` |
| Wazuh Rule ID | `60137` |
| Description | Windows User Logoff |
| Severity | Level 3 |
| Account | `Samarth` |
| Event Time | `2026-11-26 10:06:06 UTC` |

**Analysis:**

Windows recorded a user logoff event. However, its Logon ID (`0x15a3ba40`) differs from the successful login's Logon ID (`0x15a0242d`).

Therefore, the logoff event cannot be confidently associated with the SSH login investigated in this scenario.

## 6. Authentication and Detection Results

| Activity | Result |
|---|---|
| SSH Remote Access | Successful |
| Successful Authentication | Detected by Wazuh |
| Failed Authentication | Not established |
| Remote Commands Executed | Confirmed by user activity |
| Individual Command Logging | Not confirmed |
| Source IP Identification | Unavailable in Event 4624 |
| Session Logoff Correlation | Not confirmed |

**Detection Assessment:**

Wazuh successfully detected the Windows authentication event through Rule 60106.

However, the available evidence does not establish that Wazuh recorded individual commands executed during the SSH session. The source IP was also unavailable in the supplied authentication event.

This highlights the difference between detecting a successful remote login and monitoring the activities performed after authentication.

## 7. MITRE ATT&CK Mapping

| Technique ID | Technique | Relevance |
|---|---|---|
| T1021.004 | Remote Services: SSH | Simulated SSH remote access from Kali to Windows |
| T1078 | Valid Accounts | Wazuh mapping for the successful authentication event |

T1021.004 is the technique simulated during the exercise. T1078 is the separate MITRE mapping assigned by Wazuh to the authentication alert.

## 8. Evidence Organisation

```text
Attack-02-SSH-Remote-Services/
│
├── README.md
│
├── Screenshots/
│
└── JSON-Logs/
    ├── 4624-ssh-successful-logon.json
    └── 4634-user-logoff.json
```

| Evidence File | Description |
|---|---|
| `4624-ssh-successful-logon.json` | Wazuh alert containing the successful SSH-related authentication event |
| `4634-user-logoff.json` | Wazuh alert containing the Windows user logoff event |

## 9. Conclusion

This exercise demonstrated SSH-based remote access from Kali Linux to Windows using OpenSSH.

Successful authentication was confirmed through Windows Event ID 4624 and Wazuh Rule 60106. The event provided visibility into the authenticated account, SSH logon process and network logon type.

The investigation also identified limitations in the available telemetry, including the missing source IP and the absence of confirmed individual command-execution records.

Overall, the exercise provided practical experience in SSH remote access, Windows authentication monitoring, Wazuh alert investigation and identifying endpoint detection gaps.
