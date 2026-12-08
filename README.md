
# Ubuntu Server Hardening & Threat Detection Lab

![Ubuntu](https://img.shields.io/badge/Ubuntu-Server-E95420?logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-System%20Administration-FCC624?logo=linux&logoColor=black)
![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Blue%20Team-blue)
![Lynis](https://img.shields.io/badge/Lynis%20Score-81%2F100-brightgreen)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

This project demonstrates the implementation of a multi-layered security architecture on an Ubuntu Server within a controlled virtual laboratory environment.

The main objective is to reduce the attack surface, prevent unauthorized access, detect suspicious activities, monitor file integrity, and improve overall system security.

## Lab Environment

| Component | Technology |
|---|---|
| Target System | Ubuntu Server |
| Testing System | Kali Linux |
| Virtualization | Oracle VirtualBox |
| Operating System | Linux |
| Security Approach | Defense in Depth |

## Security Tools

| Tool | Purpose |
|---|---|
| OpenCanary | Honeypot deployment and suspicious activity detection |
| Fail2Ban | SSH brute-force protection |
| UFW | Firewall and network access control |
| AIDE | File integrity monitoring |
| Lynis | Security auditing and hardening assessment |
| OpenSSH | Secure remote administration |

## Implemented Security Measures

### 1. SSH Hardening

- Disabled root login
- Limited authentication attempts
- Restricted maximum SSH sessions
- Disabled TCP forwarding
- Disabled X11 forwarding
- Disabled agent forwarding
- Enabled verbose logging

### 2. Firewall Configuration

- Configured UFW firewall
- Applied default deny policy for incoming connections
- Allowed required network services
- Restricted unnecessary network access

### 3. Brute-Force Protection

- Configured Fail2Ban for SSH
- Set maximum authentication retries to 3
- Tested failed authentication attempts
- Verified IP banning and unbanning functionality

### 4. Honeypot Deployment

Deployed OpenCanary to simulate network services and detect suspicious connections.

Configured honeypot services:

- HTTP
- FTP
- SSH

Monitored security events and analyzed generated logs using JSON processing tools.

### 5. File Integrity Monitoring

- Installed and configured AIDE
- Initialized the integrity database
- Established a filesystem integrity baseline

### 6. Kernel Hardening

- Restricted unnecessary kernel modules
- Applied security-focused sysctl configurations
- Restricted USB storage module loading
- Improved network security parameters
- Updated the Linux kernel

### 7. Security Auditing

Performed security assessments using Lynis to identify weaknesses and measure the effectiveness of implemented security controls.

## Project Results

| Security Metric | Result |
|---|---|
| Initial Lynis Hardening Index | 58/100 |
| Final Lynis Hardening Index | 81/100 |
| Security Score Improvement | +23 points |
| Final Lynis Warnings | 0 |
| SSH Hardening | Completed |
| Firewall Protection | Active |
| Brute-Force Protection | Active |
| Honeypot Deployment | Completed |
| File Integrity Baseline | Established |

## Security Score Improvement

Initial Assessment: 58/100

Final Assessment: 81/100

The implemented security measures significantly improved the system's hardening index and reduced its attack surface.

## Skills Demonstrated

- Linux System Administration
- Ubuntu Server Hardening
- Network Security
- Firewall Management
- SSH Security
- Intrusion Detection
- Honeypot Deployment
- Security Log Analysis
- File Integrity Monitoring
- Kernel Hardening
- Security Auditing
- Virtualization
- Defensive Cybersecurity

## Repository Documentation

Project documentation, configuration examples, command explanations, screenshots, and security assessment results will be organized in this repository.

## Disclaimer

This project was developed exclusively for educational purposes within an authorized and isolated laboratory environment.

## Author

**Seyyub Huseynaliyev**

Cybersecurity & System Administration Enthusiast

GitHub: https://github.com/H-Seyyub
