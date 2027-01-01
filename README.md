# Cybersecurity Labs

Hands-on cybersecurity, ethical hacking, and defensive security projects focused on practical learning, vulnerability assessment, and security testing.

## About This Repository

This repository documents my journey in cybersecurity through practical lab exercises, security assessments, vulnerability investigation, and hands-on experimentation.

The goal is to develop practical skills in identifying security weaknesses, understanding their impact, validating vulnerabilities in controlled environments, and documenting findings professionally.

## Projects

### 01. Metasploitable 2 – Penetration Testing Lab

A hands-on security assessment of a deliberately vulnerable Linux machine running in an isolated VMware Host-Only network.

**Activities completed:**
- Network discovery and port scanning using Nmap.
- Service and version enumeration.
- FTP security assessment and backdoor investigation.
- MySQL authentication and privilege assessment.
- SSH and Telnet security assessment.
- SMTP and DNS enumeration.
- HTTP and WebDAV security testing.
- phpMyAdmin enumeration and setup-interface investigation.

**Confirmed security findings include:**
- Unauthenticated FTP backdoor allowing root-level command execution.
- Remote MySQL root access without a password.
- Unauthenticated WebDAV file upload, retrieval, and deletion.

**Documentation:** [`01-hacking-lab/reports/`](01-hacking-lab/reports/)

**Status:** In Progress

## Tools & Technologies

- Kali Linux
- Nmap
- Gobuster
- Metasploit Framework
- cURL
- FTP and MySQL clients
- VMware Workstation
- Git and GitHub

## Lab Environment

- **Attacker:** Kali Linux
- **Target:** Metasploitable 2
- **Virtualization:** VMware
- **Network:** Isolated Host-Only network

All testing is performed in controlled lab environments.

## Repository Structure

```text
cybersecurity-labs/
├── README.md
└── 01-hacking-lab/
    └── reports/
```

The repository structure will expand as practical exercises, scripts, scan evidence, and additional projects are completed.

## Learning Goals

- Develop practical penetration-testing skills.
- Understand common vulnerabilities and attack techniques.
- Improve network and web application security assessment skills.
- Learn vulnerability validation and remediation.
- Build security tools and automation scripts.
- Maintain professional technical documentation.

## Disclaimer

All security testing is conducted on intentionally vulnerable systems or environments where I have explicit authorization. This repository is intended for educational purposes.