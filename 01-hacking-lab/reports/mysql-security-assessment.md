# MySQL Security Assessment

## 1. Overview

| Field | Details |
|---|---|
| Target | Metasploitable 2 |
| Target IP | 192.168.59.129 |
| Service | MySQL |
| Port | 3306/tcp |
| Version | 5.0.51a-3ubuntu5 |
| Platform | Ubuntu |
| Assessment Type | Network Service Enumeration |
| Status | Completed |

## 2. Objective

Assess the MySQL service running on Metasploitable 2 to identify its version, authentication weaknesses, database exposure, and privilege configuration.

## 3. Service Discovery

Command:

```bash
nmap -Pn -p 3306 --reason --host-timeout 15s 192.168.59.129
```

Finding:

- TCP port 3306 was open.
- MySQL service was accessible over the network.

## 4. MySQL Version Detection

Command:

```bash
mysql --skip-ssl -h 192.168.59.129 -u root
```

Observed server version:

```text
5.0.51a-3ubuntu5
```

The server runs an outdated MySQL release.

## 5. Authentication Testing

The remote root account allowed login without providing a password.

Command:

```bash
mysql --skip-ssl -h 192.168.59.129 -u root
```

Result: Successful authentication.

## 6. Database Enumeration

Command:

```sql
SHOW DATABASES;
```

Discovered databases:

- information_schema
- dvwa
- metasploit
- mysql
- owasp10
- tikiwiki
- tikiwiki195

## 7. User Enumeration

Command:

```sql
SELECT USER(), CURRENT_USER();
```

Result:

```text
USER()        = root@192.168.59.128
CURRENT_USER() = root@%
```

The root account was configured to accept connections from any host, subject to network and server restrictions.

## 8. Server Information

Command:

```sql
SHOW VARIABLES LIKE 'version%';
```

Results:

```text
version                 5.0.51a-3ubuntu5
version_comment         (Ubuntu)
version_compile_machine i486
version_compile_os      debian-linux-gnu
```

## 9. Privilege Enumeration

Command:

```sql
SHOW GRANTS FOR CURRENT_USER();
```

Result:

```sql
GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' WITH GRANT OPTION
```

This confirms that the remote root account has all database privileges and can grant privileges to other accounts.

## 10. Security Findings

### Finding 1: Passwordless Remote Root Access

**Severity: Critical**

The MySQL root account permitted remote authentication without a password.

**Impact:**
An unauthorized party with network access could potentially obtain administrative database access.

### Finding 2: Excessive Database Privileges

**Severity: Critical**

The remote root account had all privileges on every database and could grant privileges to other accounts.

**Impact:**
An attacker gaining access could read, modify, or delete database information and potentially create other privileged accounts.

### Finding 3: Unrestricted Host Configuration

**Severity: High**

The account was configured as `root@%`, allowing connection attempts from any host subject to network restrictions.

**Impact:**
This increases the potential attack surface.

### Finding 4: Outdated MySQL Version

**Severity: High**

The server was running MySQL 5.0.51a, an obsolete release.

**Impact:**
Legacy software may contain known security vulnerabilities and lacks modern security support.

### Finding 5: TLS Compatibility Issue

The default Kali MySQL client encountered a TLS/SSL negotiation error.

Using `--skip-ssl` allowed a successful connection.

This demonstrates a compatibility problem with the legacy server, not proof that all MySQL traffic is unencrypted.

## 11. Recommendations

1. Require strong passwords for all database accounts.
2. Disable remote root login.
3. Restrict database access to trusted hosts.
4. Apply least-privilege permissions.
5. Upgrade to a supported MySQL or MariaDB release.
6. Configure modern TLS encryption.
7. Monitor database authentication attempts.
8. Regularly audit database accounts and privileges.

## 12. Conclusion

The assessment identified multiple serious security weaknesses in the MySQL service running on Metasploitable 2.

The most significant findings were passwordless remote root authentication, unrestricted host configuration, and excessive database privileges.

These weaknesses demonstrate why secure authentication, access restrictions, privilege management, and software maintenance are essential for database security.

**Assessment Status:** Completed

**Environment:** Authorized Metasploitable 2 Lab