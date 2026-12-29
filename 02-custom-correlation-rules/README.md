# 02 - Custom Wazuh Correlation Rules (Alert Consolidation & Escalation)

## Incident Overview
- **Date / Time:** December 29, 2026 | 18:03:44 – 18:03:52 WIB
- **Attacker (Source):** Kali Linux using NetExec (`nxc smb`)
- **Victim (Target):** Windows 11 Host `xmarch` (`192.168.56.1`) — Account: `acer`
- **Severity:** High–Critical (Escalated from Level 10 to Level 12)
- **MITRE ATT&CK:** `T1110.001` (Brute Force: Password Guessing) & `T1078` (Valid Accounts)

## Objective
Building upon Scenario 01, this lab introduces custom XML correlation rules in `/var/ossec/etc/rules/local_rules.xml` to reduce Tier 1 SOC alert fatigue. Instead of generating separate alerts for every failed logon event (`4625`), Wazuh consolidates repeated failures and escalates severity when a successful remote logon immediately follows.

## Custom Rules Summary

| Rule ID | Level | Description | Correlation Logic |
| :--- | :---: | :--- | :--- |
| **`100101`** | 10 | Custom SOC: Automated Windows Brute Force detected (10+ failed logons in 30s) | Matches built-in rule `60122` (`4625`) with `frequency="10"` within `timeframe="30"`. |
| **`100102`** | 12 | CRITICAL SOC: Successful Remote Logon after Brute Force | Triggers when a successful logon occurs within `timeframe="120"` after rule `100101`. |

## Summary of Events
A controlled attack simulation was executed from Kali Linux against the Windows 11 host using a 13-line wordlist (12 invalid passwords followed by 1 valid password).

Wazuh SIEM generated **2 consolidated alerts** instead of individual noisy events:
1. **1x `rule.id: 100101` (Level 10)** — Triggered at `18:03:44`, flagging the burst of failed SMB logons within 30 seconds.
2. **1x `rule.id: 100102` (Level 12)** — Triggered at `18:03:52` (8 seconds later), confirming a successful remote logon immediately following the brute force attempt.

## Proof of Concept (PoC)

### 1. Attack Simulation (Kali Linux — `nxc smb`)
<img width="1292" height="660" alt="kalilinux lab 2" src="https://github.com/user-attachments/assets/7920e9fe-111d-442b-b6cc-40c7502ba068" />


### 2. Wazuh Dashboard — Custom Correlation Alerts
<img width="1911" height="786" alt="Screenshot 2026-12-29 182747" src="https://github.com/user-attachments/assets/ad7fcb55-a21b-4601-acde-a45fa0728d17" />


## Key Takeaways
- **Reduced Alert Fatigue:** Consolidating repetitive `4625` logs into a single Level 10 alert keeps the SIEM dashboard actionable.
- **Stateful Correlation:** Chaining a successful logon (`100102`) after a brute force alert (`100101`) speeds up SOC triage for potentially compromised accounts.
