# Installation and Setup Guide

## Requirements

- VMware Workstation
- Kali Linux virtual machine
- Metasploitable 2 virtual machine
- Sufficient RAM and disk space to run both virtual machines

## 1. Kali Linux Setup

1. Install or import Kali Linux into VMware Workstation.
2. Start the virtual machine.
3. Configure its network adapter to use VMnet1 (Host-only).
4. Verify that the machine receives an IP address from the lab subnet.

## 2. Metasploitable 2 Setup

1. Download Metasploitable 2 from its official distribution source.
2. Extract the downloaded archive.
3. Open the virtual machine in VMware Workstation.
4. Configure its network adapter to use VMnet1 (Host-only).
5. Start the virtual machine.

## 3. Network Verification

Check the IP addresses of both machines.

Expected lab configuration:

| Machine | IP address |
|---|---|
| Kali Linux | `192.168.59.128` |
| Metasploitable 2 | `192.168.59.129` |

From Kali Linux, test connectivity:

```bash
ping -c 4 192.168.59.129
```

Successful replies confirm connectivity between the two machines.

## 4. Important Security Precaution

Metasploitable 2 contains intentionally vulnerable services. Keep it on the isolated VMnet1 network. Do not bridge it to a public or untrusted network.

## Current Setup Status

Both virtual machines have been configured and their network connectivity has been verified.
