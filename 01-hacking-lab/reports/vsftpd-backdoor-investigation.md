# vsftpd 2.3.4 Backdoor Investigation

## 1. Objective

Investigate whether the FTP service running on Metasploitable 2 is affected by CVE-2011-2523, a backdoor vulnerability associated with a compromised vsftpd 2.3.4 distribution.

The objective was to determine whether the backdoor was actually present and whether it allowed remote command execution.

## 2. Background

CVE-2011-2523 concerns a compromised distribution of vsftpd 2.3.4. Malicious code in that distribution could expose a remote command shell under specific conditions.

Identifying the version alone is insufficient to establish vulnerability. Actual validation is necessary.

## 3. Initial Service Detection

**Command:**

```bash
nmap -p 21 -sV 192.168.59.129
```

**Result:**

- Port 21: Open
- Service: FTP
- Reported version: vsftpd 2.3.4

The detected version was associated with the historical backdoor vulnerability and required further investigation.

## 4. Backdoor Port Investigation

**Command:**

```bash
nmap -p 6200 192.168.59.129
```

**Result:**

- Port 6200: Closed

The expected backdoor listener was not available during this initial check. This result alone was insufficient to determine whether the vulnerable backdoor was present.

## 5. Vulnerability Validation

**Command:**

```bash
nmap -p 21 --script ftp-vsftpd-backdoor 192.168.59.129
```

**Result:**

Nmap identified the service as:

- Vulnerability: vsFTPd version 2.3.4 backdoor
- State: VULNERABLE (Exploitable)
- CVE: CVE-2011-2523
- Test command: `id`
- Execution result: `uid=0(root) gid=0(root)`

The detection script successfully triggered the backdoor and executed the `id` command. The returned identity confirms that the command ran with root-level privileges.

This provides direct evidence of successful remote command execution through the backdoor.

## 6. Evidence Summary

| Check | Result |
|---|---|
| FTP service | Open |
| Reported version | vsftpd 2.3.4 |
| Initial TCP port 6200 check | Closed |
| Nmap backdoor detection | Vulnerable |
| Remote command execution | Successful |
| Executed command | `id` |
| Execution privileges | Root (UID 0) |
| CVE | CVE-2011-2523 |

## 7. Security Impact

Successful exploitation of this backdoor can allow an unauthenticated remote attacker to execute commands with root privileges.

Potential consequences include:

- Complete compromise of the affected system.
- Unauthorized access to sensitive files and application data.
- Modification or deletion of system files.
- Installation of malicious software.
- Access to other systems reachable from the compromised host.

This represents a critical security risk.

## 8. Assessment

**Finding: Confirmed remote command execution through the vsftpd 2.3.4 backdoor.**

The investigation progressed from version identification to successful vulnerability validation.

The successful execution of the `id` command with UID 0 establishes that the backdoor provides root-level command execution in the tested lab environment.

## 9. Remediation

- Remove the compromised vsftpd distribution.
- Replace it with a verified, supported version obtained from a trusted source.
- Upgrade the operating system and FTP service.
- Restrict FTP access to trusted hosts and networks.
- Disable FTP if it is not required.
- Prefer secure file-transfer protocols such as SFTP.
- Review system logs and inspect the host for unauthorized changes.
- Rotate credentials and secrets that may have been exposed.

## 10. Conclusion

The investigation confirmed that the Metasploitable 2 target is vulnerable to CVE-2011-2523.

Nmap's dedicated detection script successfully triggered the backdoor and executed a system command with root privileges.

The result demonstrates a critical remote command execution vulnerability and highlights the danger of compromised software distributions.

## 11. References

- NIST: https://nvd.nist.gov/vuln/detail/CVE-2011-2523
- CVE: https://www.cve.org/CVERecord?id=CVE-2011-2523