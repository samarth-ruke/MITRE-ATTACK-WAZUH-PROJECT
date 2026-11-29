# Attack 03 – Brute Force / Password Guessing

**MITRE ATT&CK:** [T1110.001 – Brute Force: Password Guessing](https://attack.mitre.org/techniques/T1110/001/)  
**Tactic:** Credential Access  
**Date:** November 27, 2026

## 1. Objective

Simulate controlled SSH password-guessing attempts against a Windows endpoint from Kali Linux and investigate the resulting authentication activity using Windows OpenSSH logs and Wazuh SIEM.

The objective was to examine how failed authentication attempts appear in endpoint logs, investigate related Windows security events, and evaluate Wazuh's visibility into the activity.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Attacker | Kali Linux VM |
| Attacker IP | 192.168.1.106 |
| Target | Windows laptop |
| Target IP | 192.168.1.104 |
| Target hostname | LAPTOP-2KHRSUVD |
| Target account | LabSSH |
| Remote access | Windows OpenSSH |
| SIEM | Wazuh 4.14.10 |
| Endpoint monitoring | Wazuh Agent |

## 3. Attack Execution

An SSH connection was initiated from Kali Linux to the Windows target using the `LabSSH` account.

The password was entered incorrectly three times. The SSH authentication attempt ended with:

`Permission denied (publickey,password,keyboard-interactive)`

A separate successful authentication was also recorded during the exercise.

The activity was performed in a controlled lab environment.

## 4. Windows OpenSSH Log Analysis

The Windows OpenSSH/Operational event log was examined using PowerShell.

The following activity was observed:

| Time (Local) | Event | Observation |
|---|---|---|
| 15:37:21 | SSH service started | Server listening on port 22 |
| 15:37:52 | Accepted password | Successful authentication for LabSSH |
| 15:38:39 | Failed password | Incorrect password attempt |
| 15:38:41 | Failed password | Two additional incorrect password attempts |
| 15:38:41 | Connection closed | Authentication connection closed during pre-authentication |

**Key observation:** Windows OpenSSH recorded all three failed password attempts from `192.168.1.106`.

This provides direct endpoint evidence of the password-guessing activity.

## 5. Wazuh SIEM Investigation

Wazuh Threat Hunting was used to investigate Windows Security Events associated with the `LabSSH` account.

### A. Successful Logon – Event ID 4624

The supplied Wazuh JSON contained the following event:

| Field | Value |
|---|---|
| Event ID | 4624 |
| Rule ID | 60106 |
| Rule Description | Windows Logon Success |
| Rule Level | 3 |
| Username | LabSSH |
| Logon Process | sshd |
| Process | OpenSSH\sshd.exe |
| Logon Type | 3 |
| Target Logon ID | 0x36e25b1 |

The event confirms that Windows recorded a successful network logon for `LabSSH` through the SSH service.

The source network address was blank in this event. Its timestamp was approximately 15:38:39 local time, overlapping with the failed-password entries in the OpenSSH log. Therefore, it cannot be confidently linked to the separate accepted-password event at 15:37:52.

### B. User Logoff – Event ID 4634

A Wazuh event was also investigated:

| Field | Value |
|---|---|
| Event ID | 4634 |
| Rule ID | 60137 |
| Rule Description | Windows User Logoff |
| Rule Level | 3 |
| Username | LabSSH |
| Logon Type | 3 |
| Target Logon ID | 0x3af53be |
| Timestamp | 15:50:43 local time |

The supplied 4634 event has a different Logon ID from the supplied 4624 event (`0x36e25b1`).

Therefore, these two JSON records cannot be treated as a confirmed matching logon/logoff session.

### C. Failed Authentication Detection

The Windows OpenSSH logs recorded three failed password attempts.

However, no confirmed Wazuh Event ID 4625 alert or SSH failed-authentication detection alert corresponding to these attempts was identified in the investigation.

Wazuh successfully collected other authentication-related Windows events, but direct detection of the three failed attempts was not demonstrated.

## 6. Detection Assessment

| Evidence | Result |
|---|---|
| Kali SSH password-guessing attempts | Executed |
| Windows OpenSSH failed-password logs | Confirmed |
| Windows successful authentication | Recorded |
| Wazuh Event ID 4624 | Collected |
| Wazuh Event ID 4634 | Collected |
| Wazuh detection of three failed attempts | Not confirmed |

**Overall Result: Partially Detected / Partially Observed**

Windows OpenSSH provided direct evidence of the password-guessing attempts. Wazuh collected related authentication events, including successful logon and logoff records, but did not demonstrate a confirmed alert for the failed password attempts.

## 7. Key Findings

- Windows OpenSSH logs provide useful visibility into SSH authentication failures.
- Repeated failed password attempts can indicate password-guessing activity.
- Windows Event ID 4624 represents successful authentication, while Event ID 4634 represents logoff.
- Logon IDs must be compared before correlating logon and logoff events.
- Wazuh collection of authentication events does not automatically mean that every failed authentication attempt generates a detection alert.
- Failed authentication monitoring and detection-rule coverage require further investigation.

## 8. MITRE ATT&CK Mapping

| Attribute | Details |
|---|---|
| Tactic | Credential Access |
| Technique | Brute Force |
| Sub-technique | Password Guessing |
| Technique ID | T1110.001 |

## 9. Evidence and Screenshots

The following screenshots document the attack and investigation in chronological order.

| Screenshot | Description |
|---|---|
| 01 – Wazuh Alerts | Overview of collected Windows security events for LabSSH |
| 02 – Kali Failed Attempts | Three incorrect SSH password attempts from Kali |
| 03 – Windows OpenSSH Logs | Failed-password entries and the separate accepted-password entry |
| 04 – Wazuh Logoff Events | Investigation of Event ID 4634 and Rule ID 60137 |
| 05 – Wazuh Logon Events | Investigation of Event ID 4624 and successful logon alerts |

Supporting evidence is organised in:

- `Screenshots/` – Attack execution and investigation screenshots.
- `Windows-Logs/` – Windows OpenSSH authentication evidence.
- `Wazuh-JSON/` – Exported Wazuh event records.

## 10. Conclusion

This exercise demonstrated a controlled SSH password-guessing scenario against a Windows endpoint and the investigation of its authentication activity.

Windows OpenSSH successfully recorded the three failed password attempts, while Wazuh collected associated Windows authentication events. However, a confirmed Wazuh detection alert for the failed attempts was not observed.

The investigation highlighted the importance of endpoint log visibility, SIEM event collection, authentication-event correlation, and detection-rule coverage.

It also provided practical experience with SSH authentication investigation, Windows Event Logs, Wazuh Threat Hunting, and MITRE ATT&CK technique mapping.
