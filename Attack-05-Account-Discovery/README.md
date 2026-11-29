# Attack 05 – Account Discovery via SSH

## 1. Objective

The objective of this exercise was to simulate account discovery on a Windows target through a remote SSH session.

After successfully authenticating to the target using the `LabSSH` account, two Windows commands were executed to identify the current user and enumerate local user accounts.

The activity was investigated using Wazuh authentication telemetry.

## 2. MITRE ATT&CK Mapping

| Attribute | Details |
|---|---|
| Primary Tactic | Discovery |
| Primary Technique | Account Discovery |
| Technique ID | T1087.001 |
| Sub-technique | Local Account |
| Additional Technique | System Owner/User Discovery |
| Additional Technique ID | T1033 |
| Remote Access Technique | SSH |
| Remote Access Technique ID | T1021.004 |

## 3. Lab Environment

| Component | Details |
|---|---|
| Attacker | Kali Linux |
| Attacker IP | 192.168.1.106 |
| Target | Windows Laptop |
| Target Hostname | LAPTOP-2KHRSUVD |
| Target IP | 192.168.1.104 |
| Target Account | LabSSH |
| Remote Access | OpenSSH for Windows |
| SIEM | Wazuh 4.14.10 |
| Network Analysis | Wireshark |

## 4. Attack Execution

### Step 1 – Establish SSH Connection

A remote SSH connection was initiated from Kali Linux to the Windows target.

```bash
ssh LabSSH@192.168.1.104
```

After successful authentication, the session opened a Windows command prompt under the `LabSSH` account.

### Step 2 – Identify the Current User

The following command was executed:

```cmd
whoami
```

**Observed output:**

```text
laptop-2khrsuvd\labssh
```

This identified the account under which the remote session was operating.

**MITRE Mapping:** T1033 – System Owner/User Discovery.

### Step 3 – Enumerate Local Accounts

The following command was executed:

```cmd
net user
```

**Observed local accounts:**

- Administrator
- DefaultAccount
- Guest
- LabSSH
- Samarth
- WDAGUtilityAccount

The command revealed the local user accounts configured on the Windows target.

**MITRE Mapping:** T1087.001 – Account Discovery: Local Account.

## 5. Wazuh SIEM Investigation

The successful SSH authentication was investigated in Wazuh.

The exported alert was obtained from:

`wazuh-alerts-4.x-2026.11.27`

### Observed Wazuh Event

| Attribute | Observed Value |
|---|---|
| Windows Event ID | 4624 |
| Event Description | An account was successfully logged on |
| Wazuh Rule ID | 60200 |
| Rule Description | IIS NetworkCleartext Logon Success |
| Severity | Level 3 |
| Account | LabSSH |
| Agent | LAPTOP-2KHRSUVD |
| Logon Type | 8 – NetworkCleartext |
| Logon Process | Advapi |
| Authentication Package | Negotiate |
| Process | C:\Windows\System32\OpenSSH\sshd.exe |
| Timestamp (UTC) | 2026-11-27 10:27:09.975 |

### Event Analysis

The Windows Security Event ID 4624 indicates a successful logon.

The process information identifies:

`C:\Windows\System32\OpenSSH\sshd.exe`

This connects the observed authentication event to the Windows OpenSSH service.

The event records Logon Type 8 (NetworkCleartext), which describes the Windows logon category. It does not mean the SSH network session itself was unencrypted.

The Wazuh rule description refers to IIS NetworkCleartext Logon Success, although the process field identifies OpenSSH. Therefore, the event is interpreted using its underlying Windows event fields rather than relying only on the rule name.

### Source IP Limitation

The exported alert does not contain a populated Source Network Address or Source Port.

Therefore, the attacker's IP address cannot be established from this JSON record alone.

The Kali terminal and Wireshark evidence provide the network-side context for the connection from `192.168.1.106` to `192.168.1.104`.

## 6. Detection Assessment

The investigation established successful SSH authentication through the Wazuh Windows Security Event ID 4624.

The event included the target account, authentication details and OpenSSH process information.

However, the available alert does not demonstrate direct detection of the subsequent `whoami` and `net user` commands.

Those commands are confirmed by the Kali terminal screenshot, while the Wazuh JSON provides evidence of the successful authentication.

**Detection Status:** Partial visibility – SSH authentication detected; subsequent account discovery commands not independently confirmed by Wazuh.

## 7. Key Findings

- Successfully established a remote SSH session from Kali Linux to Windows.
- Identified the authenticated user using `whoami`.
- Enumerated local Windows accounts using `net user`.
- Observed Windows Security Event ID 4624 in Wazuh.
- Identified the OpenSSH executable in the authentication event.
- Observed a low-severity Wazuh alert (Level 3).
- Identified missing source IP information in the exported JSON.
- Identified a detection visibility gap for command execution.

## 8. Evidence and Screenshots

### Screenshots

| File | Description |
|---|---|
| `01-Kali-SSH-Account-Discovery.png` | Successful SSH login and execution of discovery commands |

### Wazuh JSON

| File | Description |
|---|---|
| `Attack-05-SSH-Logon-Event.json` | Exported Wazuh alert containing Windows Event ID 4624 |

## 9. Conclusion

This exercise demonstrated how an attacker with valid SSH credentials can remotely access a Windows system and perform account discovery.

The investigation correlated the SSH session with a successful Windows logon event collected by Wazuh.

The exercise also highlighted the importance of monitoring post-authentication activity. Authentication logs can establish that access occurred, but additional process and command-line telemetry is required to identify the discovery commands executed after login.
