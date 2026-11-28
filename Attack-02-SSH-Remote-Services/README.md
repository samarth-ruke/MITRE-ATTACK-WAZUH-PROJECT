# Attack 02: SSH Remote Services

**MITRE ATT&CK Technique:** [T1021.004 – Remote Services: SSH](https://attack.mitre.org/techniques/T1021/004/)

## 1. Objective

Simulate SSH-based remote access from Kali Linux to a Windows machine and investigate the authentication activity using Windows Security Events and Wazuh.

The investigation focuses on successful authentication, Windows event generation, Wazuh alerts and visibility into remote session activity.

## 2. Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux |
| Target | Windows |
| Kali IP | `192.168.1.106` |
| Windows IP | `192.168.1.104` |
| Service | OpenSSH |
| Protocol | SSH |
| Destination Port | TCP 22 |
| Account | `Samarth` |
| SIEM | Wazuh |

## 3. Attack Execution

1. Established an SSH connection from Kali Linux to the Windows target.
2. Authenticated using the Windows account `Samarth`.
3. Executed `whoami` and other basic commands within the remote session.
4. Captured SSH network traffic using Wireshark.
5. Investigated Windows Security Events and corresponding Wazuh alerts.

## 4. Wazuh Event Investigation

The Wazuh interface was used to search for SSH-related authentication activity and investigate the corresponding Windows events.

### Search Queries Used

The following searches and filters were used during the investigation:

| Search / Filter | Purpose |
|---|---|
| `sshd` | Search for SSH-related event information |
| `rule.groups:authentication` | Filter authentication-related Wazuh alerts |
| `data.win.system.eventID:4624` | Find successful Windows logon events |
| `data.win.system.eventID:4634` | Find Windows user logoff events |

**Time filter:** Last 15 minutes was used during the initial investigation.

### Successful Authentication — Event ID 4624

| Field | Observed Value |
|---|---|
| Windows Event ID | `4624` |
| Wazuh Rule ID | `60106` |
| Description | Windows Logon Success |
| Severity | Level 3 |
| Account | `Samarth` |
| Logon Process | `sshd` |
| Process | `C:\Windows\System32\OpenSSH\sshd.exe` |
| Logon Type | `3` — Network |
| Event Time | `2026-11-26 10:03:55 UTC` |
| Source IP | Not available in the event |
| MITRE Mapping | T1078 — Valid Accounts |

**Analysis:**

Windows recorded a successful network logon through the OpenSSH server process. Wazuh generated Rule 60106, confirming detection of the successful authentication event.

### User Logoff — Event ID 4634

| Field | Observed Value |
|---|---|
| Windows Event ID | `4634` |
| Wazuh Rule ID | `60137` |
| Description | Windows User Logoff |
| Severity | Level 3 |
| Account | `Samarth` |
| Event Time | `2026-11-26 10:06:06 UTC` |

**Analysis:**

Windows recorded a user logoff event. However, its Logon ID (`0x15a3ba40`) differs from the successful login's Logon ID (`0x15a0242d`).

Therefore, this logoff event cannot be confidently associated with the SSH login investigated in this scenario.

## 5. Event and Alert Summary

The following counts are based on the JSON alert records collected for this investigation.

| Metric | Count / Result |
|---|---:|
| Successful logon records (4624) supplied | 1 |
| User logoff records (4634) supplied | 1 |
| Total JSON alert records supplied | 2 |
| Rule 60106 records supplied | 1 |
| Rule 60137 records supplied | 1 |
| Confirmed failed-login records supplied | 0 |
| Confirmed successful SSH connection | 1 |

**Important:** These counts represent the supplied evidence, not the total number of Windows events generated during the entire attack.

The Wazuh `firedtimes` values in the supplied records were:

- Rule 60106: `firedtimes = 2`
- Rule 60137: `firedtimes = 4`

These values are rule firing counters and should not be treated as the number of events generated specifically by this attack.

## 6. Wireshark Analysis

Wireshark was used to capture and inspect network traffic associated with the SSH connection between Kali Linux and Windows.

| Parameter | Value |
|---|---|
| Source IP | `192.168.1.106` |
| Destination IP | `192.168.1.104` |
| Protocol | TCP |
| Destination Port | `22` |
| Application Protocol | SSH |

The packet capture provides network-level evidence of SSH communication between the two machines.

## 7. Detection Results

| Activity | Result |
|---|---|
| SSH Remote Access | Successful |
| Successful Authentication | Detected by Wazuh |
| Failed Authentication | Not established |
| Remote Commands | Executed during the session |
| Individual Command Logging | Not confirmed |
| Source IP in Event 4624 | Unavailable |
| Logoff Session Correlation | Not confirmed |

**Detection Assessment:**

Wazuh successfully detected the Windows authentication event through Rule 60106.

However, the available evidence does not confirm that Wazuh recorded the individual commands executed during the SSH session. The source IP was also unavailable in the supplied authentication event.

The investigation therefore confirms successful authentication detection, but not complete monitoring of the remote session.

## 8. MITRE ATT&CK Mapping

| Technique ID | Technique | Relevance |
|---|---|---|
| T1021.004 | Remote Services: SSH | SSH remote access simulated from Kali to Windows |
| T1078 | Valid Accounts | MITRE mapping assigned by Wazuh to the successful authentication alert |

T1021.004 is the technique simulated during the exercise. T1078 is the separate MITRE mapping assigned by Wazuh to the authentication alert.

## 9. Evidence Organisation

```text
Attack-02-SSH-Remote-Services/
│
├── README.md
│
├── Screenshots/
│
├── JSON-Logs/
│   ├── 4624-ssh-successful-logon.json
│   └── 4634-user-logoff.json
│
└── Packet-Capture/
    └── Attack-02-SSH.pcapng
```

## 10. Conclusion

This exercise demonstrated SSH-based remote access from Kali Linux to Windows using OpenSSH.

Successful authentication was confirmed through Windows Event ID 4624 and Wazuh Rule 60106. Wireshark provided supporting network-level evidence of SSH communication.

The investigation also identified limitations in the available telemetry, including the missing source IP, lack of confirmed command-execution records and unverified logoff correlation.

Overall, the exercise provided practical experience in remote access techniques, Windows authentication monitoring, Wazuh event investigation, Wireshark analysis and identifying detection gaps.
