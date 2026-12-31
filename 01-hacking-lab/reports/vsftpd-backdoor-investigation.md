# vsftpd 2.3.4 Backdoor Investigation

## 1. Objective

Investigate whether the FTP service on Metasploitable 2 is affected by CVE-2011-2523, a backdoor vulnerability associated with a compromised vsftpd 2.3.4 distribution.

## 2. Background

CVE-2011-2523 concerns a compromised distribution of vsftpd 2.3.4. Malicious code in that distribution could create a remote command shell under specific conditions.

The presence of the version string alone does not prove that the compromised code is installed.

## 3. Initial Service Detection

Command:

```bash
nmap -p 21 -sV 192.168.59.129
```

Result:

- Port 21: Open
- Service: FTP
- Reported version: vsftpd 2.3.4

## 4. Backdoor Port Investigation

Command:

```bash
nmap -p 6200 192.168.59.129
```

Result:

- Port 6200: Closed

The expected backdoor listener was not available during this test.

## 5. Assessment

| Check | Result |
|---|---|
| FTP service | Open |
| Reported version | vsftpd 2.3.4 |
| TCP port 6200 | Closed |
| Backdoor presence | Not confirmed |
| CVE-2011-2523 exploitability | Not established |

## 6. Conclusion

The target reports vsftpd 2.3.4, a version associated with the historical CVE-2011-2523 incident.

However, TCP port 6200 was closed during the investigation. The available evidence is insufficient to confirm that the compromised distribution or its backdoor is present.

The vulnerability must not be reported as confirmed or exploitable based on version identification alone.

## 7. Reference

- NIST: https://nvd.nist.gov/vuln/detail/CVE-2011-2523
- CVE: https://www.cve.org/CVERecord?id=CVE-2011-2523
