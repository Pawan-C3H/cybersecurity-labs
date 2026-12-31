# FTP Security Assessment

## 1. Objective

Assess the FTP service running on the Metasploitable 2 machine and investigate anonymous authentication.

## 2. Target Information

| Property | Value |
|---|---|
| Target IP | `192.168.59.129` |
| Port | `21/tcp` |
| Service | FTP |
| Version | vsftpd 2.3.4 |

## 3. Enumeration

### Service and banner detection

```bash
nmap -p 21 -sV --script=banner 192.168.59.129
```

Result: vsFTPd 2.3.4 identified.

### FTP authentication checks

```bash
nmap -p 21 --script ftp-syst,ftp-anon 192.168.59.129
```

Result: Anonymous FTP login allowed (FTP response code 230).

## 4. Anonymous Access Test

Connected using the FTP client:

```bash
ftp 192.168.59.129
```

Username: `anonymous`

Password: Blank

Commands executed:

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

## 5. Security Findings

**Finding:** Anonymous FTP authentication enabled.

**Evidence:** Nmap reported `Anonymous FTP login allowed (FTP code 230)`.

**Potential impact:** Unauthorized users who can reach the FTP service may gain access to resources intended for authenticated users.

**Limitations:** No sensitive file exposure or unauthorized write access was demonstrated during this assessment.

## 6. Recommendations

- Disable anonymous FTP if public access is unnecessary.
- Restrict FTP access to authorized users.
- Prefer SFTP or another encrypted file-transfer protocol.
- Restrict network access to the FTP service.
- Review directory permissions.

## 7. Conclusion

Anonymous FTP authentication was successfully verified. However, the accessible root directory contained no visible files or additional directories.

Further investigation is required before determining the full security impact.
