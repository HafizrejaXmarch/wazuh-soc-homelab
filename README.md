# wazuh-soc-homelab

Hands-on SOC L1 home lab featuring Wazuh SIEM detection, controlled attack simulations, and incident triage reports.

## Lab Topology (VirtualBox Host-Only Network)
| Machine | Role | IP Address |
| :--- | :--- | :--- |
| Windows 11 (`<HOST>`) | Target / Wazuh Agent | `192.168.56.X` (`Ethernet 2`) |
| Kali Linux | Attacker VM | `192.168.56.XXX` |
| Wazuh v4.14.8 OVA | SIEM Server / Dashboard | `192.168.56.XXX` |

## Scenarios

- [01 - SMB Brute Force & Successful Remote Logon Detection](01-smb-bruteforce-detection)
- [02 - Custom Wazuh Correlation Rules (Alert Consolidation & Escalation)](02-custom-correlation-rules)

