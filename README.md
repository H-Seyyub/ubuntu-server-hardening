# Ubuntu Server Hardening & Threat Detection Lab

![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?logo=ubuntu&logoColor=white) ![Lynis](https://img.shields.io/badge/Lynis-81%2F100-brightgreen)

Defense-in-depth project in an authorized VirtualBox lab with Ubuntu Server and Kali Linux.

| Tool | Role |
|---|---|
| OpenCanary | HTTP/FTP honeypot on TCP 80/21 |
| OpenSSH | Real SSH on TCP 22 |
| Fail2Ban | Automated SSH failed-login protection |
| UFW | Default-deny incoming firewall |
| AIDE | File integrity baseline |
| Auditd | Audit logging |
| Lynis | Security audit |

The project included SSH hardening, password policy, package updates, kernel and sysctl hardening, and module restrictions. OpenCanary SSH was disabled to avoid a port conflict; Fail2Ban reads the real SSH journal.

## Results

Lynis increased from 58 to 81, with zero warnings in the latest recorded audit on 7 December 2026. Earlier HTTP/FTP logging, IP banning and reboot checks succeeded. Full integrity/rootkit scans and final regression checks remained pending. An audit score does not guarantee security.

- [Results](results.md)
- [Demonstration commands](commands.md)
- [Configuration examples](configs/)

Original Office documents and screenshot evidence are pending upload. Configuration files here are reconstructed examples, not raw VM exports.
