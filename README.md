# wazuh-soc-homelab

Hands-on SOC L1 home lab featuring Wazuh SIEM detection, controlled attack simulations, and incident triage reports.

## Lab Topology (VirtualBox Host-Only Network)
| Machine | Role | IP Address |
| :--- | :--- | :--- |
| Windows 11 (`xmarch`) | Target / Wazuh Agent | `192.168.56.1` (`Ethernet 2`) |
| Kali Linux | Attacker VM | `192.168.56.101` |
| Wazuh v4.14.8 OVA | SIEM Server / Dashboard | `192.168.56.200` |

## Scenarios
- [01 — SMB Brute Force & Successful Remote Logon Detection](./01-smb-bruteforce-detection/)
