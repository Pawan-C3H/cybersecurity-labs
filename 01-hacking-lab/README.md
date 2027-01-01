# Project 01 — Build Your Own Hacking Lab

## Overview

This project establishes an isolated cybersecurity lab for practicing ethical hacking, network reconnaissance, service enumeration, vulnerability assessment, and controlled exploitation.

The environment uses VMware Workstation with Kali Linux as the attacker machine and Metasploitable 2 as the intentionally vulnerable target.

The objective is to develop practical penetration-testing skills through hands-on exercises and evidence-based security assessments.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| Attacker machine | Kali Linux |
| Target machine | Metasploitable 2 |
| Network mode | Host-only (VMnet1) |
| Network subnet | `192.168.59.0/24` |
| Kali IP | `192.168.59.128` |
| Target IP | `192.168.59.129` |

## Network Architecture

```text
             Host Computer
                   |
             VMware VMnet1
               Host-only
                   |
          192.168.59.0/24
                   |
           +-------+-------+
           |               |
       Kali Linux     Metasploitable 2
    192.168.59.128     192.168.59.129
       Attacker            Target
```

## Completed Tasks

### 1. Lab Setup

- [x] Installed and configured Kali Linux.
- [x] Downloaded and configured Metasploitable 2.
- [x] Configured both virtual machines on VMnet1.
- [x] Verified network connectivity.

### 2. Reconnaissance and Enumeration

- [x] Performed Nmap host discovery and port scanning.
- [x] Identified open ports and running services.
- [x] Enumerated FTP, SSH, Telnet, SMTP, DNS, MySQL and HTTP.
- [x] Discovered web directories using Gobuster.
- [x] Identified phpMyAdmin and WebDAV services.

### 3. Vulnerability Assessment and Validation

- [x] Confirmed the vsftpd 2.3.4 backdoor vulnerability with root-level command execution.
- [x] Confirmed remote MySQL root access without a password.
- [x] Confirmed unauthenticated WebDAV file upload, retrieval and deletion.
- [x] Investigated phpMyAdmin 3.1.1 setup and configuration exposure.
- [x] Assessed security configurations and information disclosure across multiple services.

## Security Assessment Reports

Detailed findings, testing evidence, risk assessments and remediation recommendations are documented below.

| Service | Report |
|---|---|
| FTP | [FTP Security Assessment](reports/ftp-security-assessment.md) |
| vsftpd Backdoor | [Backdoor Investigation](reports/vsftpd-backdoor-investigation.md) |
| MySQL | [MySQL Security Assessment](reports/mysql-security-assessment.md) |
| SSH | [SSH Security Assessment](reports/ssh-security-assessment.md) |
| Telnet | [Telnet Security Assessment](reports/telnet-security-assessment.md) |
| SMTP | [SMTP Security Assessment](reports/smtp-security-assessment.md) |
| DNS | [DNS Security Assessment](reports/dns-security-assessment.md) |
| HTTP | [HTTP Security Assessment](reports/http-security-assessment.md) |
| phpMyAdmin | [phpMyAdmin Security Assessment](reports/phpmyadmin-security-assessment.md) |
| Nmap | [Service Enumeration](reports/nmap-service-enumeration.md) |

## Upcoming Tasks

- [ ] Investigate remaining exposed services.
- [ ] Perform additional controlled exploitation exercises.
- [ ] Explore post-exploitation and privilege assessment.
- [ ] Save relevant scan outputs and testing evidence.
- [ ] Develop small Python and Bash security scripts.
- [ ] Document additional findings and remediation techniques.

## Tools & Technologies

- Kali Linux
- Nmap
- Gobuster
- Metasploit Framework
- cURL
- FTP and MySQL clients
- VMware Workstation
- Git and GitHub

## Safety

All testing is conducted within an isolated, authorized lab environment.

Metasploitable 2 is intentionally vulnerable. It must remain isolated on the host-only network and must not be exposed to public or untrusted networks.

## Project Status

**Status:** In Progress

Lab setup, service enumeration and multiple vulnerability assessments have been completed. Further exploitation exercises, practical evidence collection and security testing remain ongoing.