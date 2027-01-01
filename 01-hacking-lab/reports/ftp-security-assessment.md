# FTP Security Assessment

## 1. Objective

Assess the FTP service running on the Metasploitable 2 machine, investigate anonymous authentication, and evaluate the security of the identified FTP implementation.

## 2. Target Information

| Property | Value |
|---|---|
| Target IP | `192.168.59.129` |
| Port | `21/tcp` |
| Service | FTP |
| Version | vsftpd 2.3.4 |
| Target Environment | Metasploitable 2 |

## 3. Service Enumeration

### Service and banner detection

**Command:**

```bash
nmap -p 21 -sV --script=banner 192.168.59.129
```

**Result:**

- Port 21: Open
- Service: FTP
- Version: vsftpd 2.3.4

### FTP authentication checks

**Command:**

```bash
nmap -p 21 --script ftp-syst,ftp-anon 192.168.59.129
```

**Result:**

Anonymous FTP login was allowed (FTP response code 230).

## 4. Anonymous Access Test

Connected using the FTP client:

```bash
ftp 192.168.59.129
```

**Authentication:**

- Username: `anonymous`
- Password: Blank

**Commands executed:**

```text
pwd
ls -la
quit
```

### Observations

- Anonymous login was successful.
- The remote directory was `/`.
- Directory listing completed successfully.
- Only `.` and `..` were visible.
- No files or additional directories were exposed.

## 5. Backdoor Vulnerability Investigation

The identified vsftpd 2.3.4 version is associated with CVE-2011-2523, a backdoor vulnerability involving a compromised software distribution.

### Initial investigation

**Command:**

```bash
nmap -p 6200 192.168.59.129
```

**Result:**

TCP port 6200 was closed during the initial check.

This result did not establish whether the backdoor was present.

### Vulnerability validation

**Command:**

```bash
nmap -p 21 --script ftp-vsftpd-backdoor 192.168.59.129
```

**Result:**

Nmap reported:

- Vulnerability: vsFTPd version 2.3.4 backdoor
- State: VULNERABLE (Exploitable)
- CVE: CVE-2011-2523
- Test command: `id`
- Execution result: `uid=0(root) gid=0(root)`

The detection script successfully triggered the backdoor and executed a system command with root-level privileges.

This confirms unauthenticated remote command execution in the tested lab environment.

## 6. Security Findings

### Finding 1: Confirmed vsftpd 2.3.4 Backdoor

**Severity:** Critical

**CVE:** CVE-2011-2523

**Evidence:** Nmap's `ftp-vsftpd-backdoor` script successfully executed the `id` command and returned `uid=0(root) gid=0(root)`.

**Impact:** An unauthenticated remote attacker could potentially execute commands with root privileges, resulting in complete system compromise.

### Finding 2: Anonymous FTP Authentication Enabled

**Severity:** Medium

**Evidence:** Nmap reported `Anonymous FTP login allowed (FTP code 230)`, and manual FTP login was successful.

**Impact:** Unauthorized users can access the FTP service without individual authentication. The actual exposure depends on directory permissions and accessible resources.

**Limitations:** No sensitive file exposure or unauthorized write access was demonstrated during this assessment.

## 7. Recommendations

- Remove the compromised vsftpd distribution and install a verified, supported version from a trusted source.
- Upgrade the operating system and FTP service.
- Disable anonymous FTP access unless explicitly required.
- Restrict FTP access to authorized hosts and networks.
- Prefer SFTP or another secure file-transfer protocol.
- Review directory permissions and access controls.
- Inspect system logs and check for unauthorized modifications.
- Rotate credentials and secrets that may have been exposed.
- Monitor the service for suspicious authentication and connection activity.

## 8. Conclusion

The FTP assessment identified two security issues on the Metasploitable 2 target.

First, anonymous FTP authentication was successfully verified, although no sensitive files or unauthorized write access were demonstrated.

Second, the vsftpd 2.3.4 backdoor associated with CVE-2011-2523 was successfully validated. Nmap executed a system command and returned root-level privileges.

The confirmed backdoor represents a critical remote command execution vulnerability and demonstrates the potential for complete compromise of the target system.

For detailed validation evidence, see [vsftpd-backdoor-investigation.md](vsftpd-backdoor-investigation.md).