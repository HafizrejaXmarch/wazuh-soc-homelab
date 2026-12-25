# 01 — SMB Brute Force & Successful Remote Logon Detection

## Incident Overview
- **Date / Time:** December 19, 2026 | 13:38:33 – 13:39:01 WIB
- **Attacker (Source):** Kali Linux (`192.168.56.101`) using NetExec (`nxc smb`)
- **Victim (Target):** Windows 11 Host `xmarch` (`192.168.56.1`) — Account: `acer`
- **Severity:** Medium–High (**True Positive**)
- **MITRE ATT&CK:** `T1110.001` (Brute Force: Password Guessing) & `T1078` (Valid Accounts)

## Summary of Events
A controlled lab simulation was executed from Kali Linux against the Windows 11 host (`Ethernet 2` Host-Only adapter) using a 13-line wordlist (12 invalid passwords followed by 1 valid password).

Wazuh SIEM detected:
1. **12x `rule.id: 60122` (Level 5)** — `Logon Failure - Unknown user or bad password` (Event ID 4625) between `13:38:33` and `13:38:59`.
2. **2x `rule.id: 67028` (Level 3)** — `Special privileges assigned to new logon`.
3. **1x `rule.id: 92652` (Level 6)** — `Successful Remote Logon Detected - User:\Acer - NTLM authentication, possible pass-the-hash attack.` at `13:39:01`.
4. **1x `rule.id: 60137` (Level 3)** — `Windows User Logoff` at `13:39:01`.

## Proof of Concept (PoC)
### 1. Attack Simulation (Kali Linux — `nxc smb`)
<img width="1255" height="572" alt="Kali Linux — `nxc smb`" src="https://github.com/user-attachments/assets/bd9571a4-5139-485f-a494-49eeb47ca782" />

### 2. SIEM Detection (Wazuh Dashboard)
<img width="1901" height="580" alt="SIEM Detection (Wazuh Dashboard)" src="https://github.com/user-attachments/assets/1c5c4a9a-cb85-4f1b-b394-62743c553e1f" />

## Containment & Remediation Recommendations
1. Enable **Windows Account Lockout Policy** (e.g., lock account after 5 failed attempts).
2. Restrict inbound **SMB (Port 445)** via Windows Firewall to trusted internal IPs only.
3. Enforce strong, unique passwords and monitor NTLM authentication attempts.
