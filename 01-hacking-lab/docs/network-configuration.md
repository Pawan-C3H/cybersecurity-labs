# Network Configuration

## Network Type

The lab uses VMware's Host-only networking mode (VMnet1).

Host-only networking allows virtual machines connected to the same virtual network to communicate with each other and the host, without providing direct external network access through that network.

## Network Details

| Setting | Value |
|---|---|
| Network adapter | VMnet1 |
| Network type | Host-only |
| Subnet | `192.168.59.0/24` |
| Kali Linux IP | `192.168.59.128` |
| Metasploitable 2 IP | `192.168.59.129` |

## Machine Roles

**Kali Linux — Attacker**

Used for network discovery, service enumeration, and authorized security testing.

**Metasploitable 2 — Target**

An intentionally vulnerable Linux machine used as the authorized testing target.

## Connectivity Verification

Connectivity between the two virtual machines was verified using ICMP ping.

Command executed from Kali Linux:

```bash
ping -c 4 192.168.59.129
```

**Result:** Successful replies were received from Metasploitable 2.

## Security Considerations

- Both virtual machines are connected to VMnet1.
- Metasploitable 2 must remain isolated from public and untrusted networks.
- Security testing is restricted to this controlled lab environment.
