# Telnet Security Assessment

## 1. Overview

This assessment examined the Telnet service running on the Metasploitable 2 virtual machine.

**Target IP:** `192.168.59.129`  
**Port:** TCP 23  
**Service:** Telnet  
**Assessment environment:** Isolated VMware Host-only network (VMnet1)

## 2. Service Enumeration

Command:

```bash
nmap -p 23 -sV --script=banner 192.168.59.129
```

Result:

- Port 23/tcp: Open
- Service: Telnet
- Version: Not identified by Nmap

## 3. Authentication Test

Connected using:

```bash
telnet 192.168.59.129
```

Default credentials tested:

- Username: `msfadmin`
- Password: `msfadmin`

**Result:** Authentication successful.

## 4. Session Verification

Commands executed:

```bash
whoami
hostname
```

Output:

```text
msfadmin
metasploitable
```

The session was closed using:

```bash
exit
```

## 5. Security Findings

1. Telnet permits remote login over an unencrypted connection.
2. Default credentials were accepted.
3. Telnet does not provide encryption for authentication or session traffic.
4. An attacker with access to the network traffic may be able to capture credentials and commands.

**Evidence limitation:** Plaintext transmission was not independently verified through packet capture during this assessment.

## 6. Recommendations

- Disable Telnet when it is not required.
- Replace default credentials with strong, unique passwords.
- Use SSH instead of Telnet for encrypted remote administration.
- Restrict remote access to trusted systems and networks.

## 7. Conclusion

The assessment confirmed that Telnet is accessible on port 23 and accepts the default Metasploitable credentials. This demonstrates the risks of insecure remote administration and weak default authentication.

The assessment was conducted in an isolated, authorized lab environment.