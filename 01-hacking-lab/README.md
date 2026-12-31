# Project 01 — Build Your Own Hacking Lab

## Overview

This project builds an isolated cybersecurity lab for practicing ethical hacking, network scanning, vulnerability assessment, and security testing.

The environment uses VMware Workstation with Kali Linux as the attacker machine and Metasploitable 2 as the intentionally vulnerable target.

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
     Kali Linux    Metasploitable 2
     192.168.59.128  192.168.59.129
      Attacker           Target
```

## Completed Tasks

- [x] Installed and configured Kali Linux.
- [x] Downloaded and configured Metasploitable 2.
- [x] Configured both virtual machines on VMnet1.
- [x] Verified network connectivity between the machines.


## Upcoming Tasks

- [ ] Perform Nmap host discovery and service enumeration.
- [ ] Identify exposed services and open ports.
- [ ] Analyze potential vulnerabilities.
- [ ] Document findings and testing evidence.

## Safety

This lab is intended strictly for authorized cybersecurity education and testing.

Metasploitable 2 is intentionally vulnerable. Keep it isolated on the host-only network and do not expose it to public or untrusted networks.

## Project Status

**Status:** Lab environment configured. Security testing pending.
