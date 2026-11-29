# Attack 04 – Remote File Transfer Using SCP

## 1. Objective

The objective of this exercise was to simulate file transfer from a Kali Linux attacker machine to a Windows target using Secure Copy Protocol (SCP).

This activity demonstrates MITRE ATT&CK **T1105 – Ingress Tool Transfer**, where an attacker transfers a file onto a compromised system.

The transferred file was a harmless 40-byte test file created specifically for this lab.

## 2. MITRE ATT&CK Mapping

| Attribute    | Details                          |
| ------------ | -------------------------------- |
| Tactic       | Command and Control              |
| Technique    | Ingress Tool Transfer            |
| Technique ID | T1105                            |
| Activity     | File transfer using SCP over SSH |

## 3. Lab Environment

| Component         | Details                 |
| ----------------- | ----------------------- |
| Attacker          | Kali Linux              |
| Attacker IP       | 192.168.1.106           |
| Target            | Windows Laptop          |
| Target Hostname   | LAPTOP-2KHRSUVD         |
| Target IP         | 192.168.1.104           |
| Target Account    | LabSSH                  |
| SSH Server        | OpenSSH for Windows 9.5 |
| Transfer Protocol | SCP over SSH            |
| Network Analysis  | Wireshark               |
| SIEM              | Wazuh 4.14.10           |

## 4. Attack Execution

### Step 1 – Create the Test File

A directory was created on Kali Linux and a harmless test file was generated.

```bash
mkdir -p ~/Attack-04

echo "MITRE ATTACK T1105 - Test File Transfer" > ~/Attack-04/lab-test.txt
```

### Step 2 – Transfer the File Using SCP

The file was transferred from Kali Linux to the Windows target using SCP.

```bash
scp ~/Attack-04/lab-test.txt LabSSH@192.168.1.104:lab-test.txt
```

The transfer completed successfully.

**Observed result:**

- File: `lab-test.txt`
- Transfer status: 100%
- Transferred size: 40 bytes
- Destination account: `LabSSH`

This demonstrated successful file transfer over an SSH connection.

## 5. Target-Side Verification

After the transfer, the Windows target was inspected using Administrator PowerShell.

Command:

```powershell
Get-Item C:\Users\labssh\lab-test.txt | Format-List Name,Length,CreationTime,FullName
```

**Observed file details:**

| Attribute     | Value                        |
| ------------- | ---------------------------- |
| Name          | lab-test.txt                 |
| Length        | 40 bytes                     |
| Creation Time | 27-11-2026 15:50:45          |
| Full Path     | C:\Users\labssh\lab-test.txt |

The file was present on the Windows target, and its 40-byte size matched the transfer result displayed by SCP on Kali.

This provides endpoint-side confirmation that the file arrived successfully.

## 6. Wireshark Network Analysis

The packet capture was saved as:

`Attack-04-Wireshark.pcapng`

### Display Filter

```wireshark
ip.addr == 192.168.1.104 && tcp.port == 22
```

### Capture Observations

The capture contained 87 packets over approximately 27 seconds.

**SSH session details:**

| Attribute              | Observed Value          |
| ---------------------- | ----------------------- |
| Source IP              | 192.168.1.106           |
| Destination IP         | 192.168.1.104           |
| Source Port            | 37356                   |
| Destination Port       | 22                      |
| Protocol               | TCP / SSH               |
| SSH Client             | OpenSSH_9.9p1 Debian-3  |
| SSH Server             | OpenSSH_for_Windows_9.5 |
| Packets in SSH session | 66                      |

### SSH Communication Analysis

The capture showed:

1. TCP three-way handshake establishing the connection.
2. SSH client and server identification exchange.
3. Diffie-Hellman key exchange.
4. New Keys messages exchanged between the endpoints.
5. Encrypted SSH packets during the data transfer.
6. Connection termination through TCP FIN/RST traffic.

The remaining 20 UDP packets were SSDP discovery traffic between the router and multicast address `239.255.255.250`. They were unrelated background network traffic.

### Important Observation

After SSH encryption was established, the packet contents were encrypted.

Therefore, Wireshark could confirm the communication endpoints, SSH protocol, connection activity and timing, but could not directly reveal the transferred file contents or password.

## 7. Wazuh Investigation

Wazuh authentication telemetry associated with the `LabSSH` account and Windows OpenSSH process was observed during the lab.

The available authentication event was:

| Attribute        | Observed Value                       |
| ---------------- | ------------------------------------ |
| Windows Event ID | 4624                                 |
| Wazuh Rule ID    | 60200                                |
| Rule Description | IIS NetworkCleartext Logon Success   |
| Severity         | Level 3                              |
| Account          | LabSSH                               |
| Process          | C:\Windows\System32\OpenSSH\sshd.exe |
| Logon Type       | 8                                    |
| Logon Process    | Advapi                               |

The event provides authentication-related telemetry associated with the account and OpenSSH process.

However, this event does not independently prove that SCP file transfer occurred. The rule description also refers to IIS, which does not match the OpenSSH process shown in the event.

The file transfer was independently verified through the Kali terminal, Windows file metadata and Wireshark packet capture.

## 8. Detection Assessment

The exercise demonstrated successful file transfer from Kali Linux to Windows using SCP over an encrypted SSH connection.

Three evidence sources supported the activity:

- **Attacker-side evidence:** Kali terminal showed the SCP command and successful 40-byte transfer.
- **Endpoint-side evidence:** Windows confirmed the presence of the transferred file.
- **Network-side evidence:** Wireshark captured the SSH session between the two systems.

Wazuh provided related authentication telemetry, but the available event did not directly identify the SCP operation or confirm the file transfer.

**Detection Status:** Partial visibility – authentication activity observed; file transfer independently confirmed through endpoint and network evidence.

## 9. Key Findings

- Successfully transferred a test file from Kali Linux to Windows using SCP.
- Confirmed the transferred file on the Windows target.
- Verified that the file size matched the original 40-byte file.
- Identified SSH communication over TCP port 22.
- Observed SSH key exchange and encrypted packet communication in Wireshark.
- Confirmed that encrypted network traffic does not expose the transferred file contents.
- Identified the limitation of relying only on authentication events to investigate file transfer activity.

## 10. Evidence and Screenshots

### Screenshots

| File                              | Description                                                     |
| --------------------------------- | --------------------------------------------------------------- |
| `01-logged_evidence_terminal.png` | Windows PowerShell verification of the transferred file         |
| `02-kali_terminal.png`            | Kali terminal showing file creation and successful SCP transfer |

### Network Capture

`Attack-04-Wireshark.pcapng`

Contains the captured SSH communication between the Kali attacker and Windows target.

## 11. Conclusion

This exercise demonstrated how an attacker can transfer a file onto a Windows system using SCP over an SSH connection.

The investigation combined command-line evidence, endpoint file verification and packet-level network analysis to establish that the transfer occurred.

It also highlighted an important detection challenge: encrypted SSH traffic limits payload visibility, making endpoint monitoring and file activity investigation important sources of evidence.

The available Wazuh telemetry provided authentication context but did not directly confirm the file transfer.

