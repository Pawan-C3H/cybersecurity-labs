# SSH Security Assessment

## 1. Objective

Assess the SSH service on Metasploitable 2 by identifying its version, host keys, and supported cryptographic algorithms.

## 2. Target Information

| Property | Value |
|---|---|
| Target IP | `192.168.59.129` |
| Port | `22/tcp` |
| Service | SSH |
| Version | OpenSSH 4.7p1 |
| Protocol | SSH 2.0 |

## 3. Service Enumeration

Command:

```bash
nmap -p 22 -sV -sC 192.168.59.129
```

Findings:
- SSH service is open.
- OpenSSH 4.7p1 identified.
- DSA host key: 1024-bit.
- RSA host key: 2048-bit.

## 4. Cryptographic Algorithm Enumeration

Command:

```bash
nmap -p 22 --script ssh2-enum-algos 192.168.59.129
```

### Key Exchange Algorithms

- diffie-hellman-group-exchange-sha256
- diffie-hellman-group-exchange-sha1
- diffie-hellman-group14-sha1
- diffie-hellman-group1-sha1

### Host Key Algorithms

- ssh-rsa
- ssh-dss

### Encryption Algorithms

- aes128-cbc
- 3des-cbc
- blowfish-cbc
- cast128-cbc
- arcfour128
- arcfour256
- arcfour
- aes192-cbc
- aes256-cbc
- rijndael-cbc@lysator.liu.se
- aes128-ctr
- aes192-ctr
- aes256-ctr

### MAC Algorithms

- hmac-md5
- hmac-sha1
- umac-64@openssh.com
- hmac-ripemd160
- hmac-ripemd160@openssh.com
- hmac-sha1-96
- hmac-md5-96

## 5. Security Findings

### Finding 1: Outdated SSH Software

OpenSSH 4.7p1 is an old software release and should be reviewed for known security vulnerabilities.

### Finding 2: Legacy Key Exchange Algorithms

The server supports SHA-1-based key exchange algorithms, including diffie-hellman-group1-sha1.

### Finding 3: Legacy Host Key Algorithms

The server supports ssh-dss and ssh-rsa, which use older signature schemes.

### Finding 4: Weak Encryption Options

The server offers legacy encryption algorithms, including RC4 and several CBC-mode ciphers.

### Finding 5: Legacy MAC Algorithms

The server supports MD5-based and truncated SHA-1 MAC algorithms.

## 6. Recommendations

- Upgrade OpenSSH to a supported release.
- Disable obsolete key exchange algorithms.
- Replace DSA host keys with modern alternatives.
- Disable RC4 and outdated CBC cipher options.
- Remove weak MAC algorithms.
- Prefer modern cryptographic configurations.

## 7. Limitations

This assessment identifies algorithms offered by the SSH server. It does not establish which algorithms are negotiated during an actual connection.

Password authentication, root login permissions, and authentication security have not yet been assessed.

## 8. Conclusion

The SSH service exposes an outdated software version and multiple legacy cryptographic algorithms.

These findings indicate that the SSH configuration requires security improvement.

All testing was conducted against the authorized Metasploitable 2 target inside the isolated VMware Host-only network.
