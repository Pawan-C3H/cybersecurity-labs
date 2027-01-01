# SMTP Security Assessment

## 1. Overview

This assessment examined the SMTP service running on the Metasploitable 2 virtual machine.

- **Target IP:** `192.168.59.129`
- **Port:** TCP 25
- **SMTP server:** Postfix (Ubuntu)
- **Environment:** Isolated VMware Host-only network (VMnet1)

## 2. Service Enumeration

Command:

```bash
nmap -p 25 -sV --script=banner 192.168.59.129
```

Banner obtained:

```text
220 metasploitable.localdomain ESMTP Postfix (Ubuntu)
```

## 3. SMTP Command Enumeration

Command:

```bash
nmap -p 25 --script smtp-commands 192.168.59.129
```

Advertised capabilities:

- PIPELINING
- SIZE 10240000
- VRFY
- ETRN
- STARTTLS
- ENHANCEDSTATUSCODES
- 8BITMIME
- DSN

## 4. SMTP Recipient Verification Test

Connected using Netcat:

```bash
nc -nv 192.168.59.129 25
```

Commands tested:

```text
EHLO kali.local
VRFY root
VRFY msfadmin
```

Both usernames received:

```text
252 2.0.0
```

A nonexistent username was tested:

```text
VRFY definitelynotarealuser123
```

Response:

```text
550 5.1.1 User unknown
```

**Finding:** Different responses for the tested names suggest that the server may disclose information about local recipients. The 252 responses do not independently confirm mailbox existence.

## 5. SMTP Open Relay Test

Command:

```bash
nmap -p 25 --script smtp-open-relay 192.168.59.129
```

Result:

```text
Server doesn't seem to be an open relay, all tests failed
```

**Finding:** No open relay was detected by this test.

## 6. STARTTLS and Certificate Assessment

Command:

```bash
openssl s_client -starttls smtp -connect 192.168.59.129:25
```

Observed results:

| Property | Result |
|---|---|
| TLS handshake | Successful |
| Protocol | TLS 1.0 |
| Cipher | DHE-RSA-AES256-SHA |
| RSA public key | 1024-bit |
| DH temporary key | 1024-bit |
| Certificate | Self-signed |
| Certificate expiry | April 16, 2010 |
| Certificate signature | SHA-1 |

**Findings:**

1. The server supports STARTTLS.
2. TLS 1.0 is obsolete.
3. The certificate is self-signed and expired.
4. The 1024-bit RSA and DH keys are weak by modern standards.
5. The certificate uses a deprecated SHA-1 signature algorithm.

## 7. Security Recommendations

- Upgrade and properly configure the Postfix server.
- Disable obsolete TLS versions and weak cipher suites.
- Use a trusted, valid certificate with modern cryptographic parameters.
- Restrict unnecessary SMTP commands and reduce recipient information disclosure.
- Maintain proper SMTP relay restrictions.
- Monitor SMTP authentication and mail activity.

## 8. Conclusion

The assessment identified several security weaknesses in the Postfix SMTP service, including potential recipient information disclosure and outdated TLS configuration.

The SMTP open relay test did not identify an open relay.

The assessment was conducted against an authorized Metasploitable 2 virtual machine in an isolated lab environment.