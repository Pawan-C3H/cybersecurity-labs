# Nmap Service Enumeration Report

## 1. Objective

Identify open TCP ports and running services on the Metasploitable 2 target using Nmap service version detection.

## 2. Target Information

| Property | Value |
|---|---|
| Target | Metasploitable 2 |
| IP address | `192.168.59.129` |
| Scanner | Kali Linux |
| Tool | Nmap |
| Scan type | TCP service version detection |

## 3. Command Executed

```bash
nmap -sV 192.168.59.129
```

## 4. Results

The scan identified 23 open TCP ports.

| Port | Service | Detected version |
|---:|---|---|
| 21 | FTP | vsftpd 2.3.4 |
| 22 | SSH | OpenSSH 4.7p1 |
| 23 | Telnet | Not identified |
| 25 | SMTP | Not identified |
| 53 | DNS | ISC BIND 9.4.2 |
| 80 | HTTP | Apache 2.2.8 |
| 111 | RPCbind | Version 2 |
| 139 | NetBIOS | Samba 3.X–4.X |
| 445 | NetBIOS | Samba 3.X–4.X |
| 512 | exec | Not identified |
| 513 | login | Not identified |
| 514 | shell | Not identified |
| 1099 | Java RMI | GNU Classpath registry |
| 1524 | Bindshell | Metasploitable root shell |
| 2049 | NFS | Versions 2–4 |
| 2121 | FTP | Not identified |
| 3306 | MySQL | Not identified |
| 5432 | PostgreSQL | 8.3.0–8.3.7 |
| 5900 | VNC | Protocol 3.3 |
| 6000 | X11 | Access denied |
| 6667 | IRC | UnrealIRCd |
| 8009 | AJP13 | Apache Jserv |
| 8180 | HTTP | Apache Tomcat |

## 5. Initial Security Observations

The following services require further investigation:

1. **FTP (21):** vsftpd 2.3.4 is a historically vulnerable version.
2. **Bindshell (1524):** Nmap identifies a Metasploitable root shell.
3. **IRC (6667):** UnrealIRCd requires version and vulnerability verification.
4. **HTTP (80, 8180):** Web servers should be assessed for outdated components and exposed applications.
5. **Samba (139, 445):** File-sharing services require further security assessment.
6. **Database services (3306, 5432):** MySQL and PostgreSQL exposure should be investigated.

These are preliminary observations, not confirmed vulnerability findings.

## 6. Conclusion

The target exposes 23 TCP services, providing several opportunities for controlled security assessment.

The initial enumeration phase is complete. Further investigation will determine which services contain exploitable vulnerabilities.

## 7. Safety Scope

All scanning was performed against the intentionally vulnerable Metasploitable 2 machine inside the isolated VMware Host-only network (VMnet1).
