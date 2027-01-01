# phpMyAdmin Security Assessment

## 1. Target Information

| Parameter | Details |
|---|---|
| Target | Metasploitable 2 |
| IP Address | 192.168.59.129 |
| Service | HTTP |
| Port | 80 |
| Application | phpMyAdmin |
| Application Version | 3.1.1 |
| Web Server | Apache 2.2.8 (Ubuntu) |
| PHP Version | 5.2.4-2ubuntu5.10 |
| Testing Environment | VMware Host-only Network (VMnet1) |

## 2. Assessment Overview

The phpMyAdmin web interface was investigated to identify outdated software, exposed administrative functionality, configuration disclosure, and insecure communication.

The application was identified as phpMyAdmin 3.1.1, released on December 9, 2008.

Testing confirmed that the login interface and setup interface were accessible without prior authentication. The setup interface also allowed an unauthenticated visitor to display a generated PHP configuration file.

Configuration modification was not possible during testing because the application reported that its configuration directory was not writable.

## 3. Reconnaissance and Enumeration

### 3.1 HTTP Response Inspection

Command:

```bash
curl -I http://192.168.59.129/phpMyAdmin/
```

Observations:

- HTTP 200 OK.
- Apache 2.2.8 (Ubuntu).
- PHP 5.2.4-2ubuntu5.10.
- phpMyAdmin session cookies issued.
- Login interface publicly accessible.

### 3.2 Technology Identification

Command:

```bash
whatweb http://192.168.59.129/phpMyAdmin/
```

Identified technologies:

- Apache 2.2.8.
- PHP 5.2.4.
- phpMyAdmin.
- WebDAV support.
- HTTP cookies with HttpOnly attributes.

### 3.3 Directory Enumeration

Command:

```bash
gobuster dir -u http://192.168.59.129/phpMyAdmin/ -w /usr/share/wordlists/dirb/common.txt
```

Important discovered resources:

| Resource | HTTP Status |
|---|---:|
| ChangeLog | 200 |
| changelog | 200 |
| README | 200 |
| LICENSE | 200 |
| docs | 200 |
| calendar | 200 |
| phpmyadmin | 200 |
| setup/ | 301 |
| libraries/ | 301 |
| scripts/ | 301 |
| themes/ | 301 |
| test/ | 301 |
| .htaccess | 403 |
| .htpasswd | 403 |

The ChangeLog and setup interface provided useful version information.

## 4. Confirmed Findings

### Finding 1: Outdated phpMyAdmin Version

**Severity: High Risk / Requires Version-Specific Validation**

The publicly accessible ChangeLog identified the installed application version.

Evidence:

```text
phpMyAdmin - ChangeLog

3.1.1.0 (2008-12-09)
```

The setup interface independently identified itself as:

```text
phpMyAdmin 3.1.1 setup
```

Impact:

- The application is from 2008 and is obsolete.
- It does not receive current security maintenance.
- Historical vulnerabilities may affect this release.

Note: No specific version-based exploit was executed during this assessment.

### Finding 2: Unauthenticated Setup Interface Exposure

**Severity: Medium**

The setup interface was accessible without logging into phpMyAdmin.

Command:

```bash
curl -i http://192.168.59.129/phpMyAdmin/setup/
```

Result:

```text
HTTP/1.1 200 OK
```

The interface exposed:

- Overview.
- Features.
- Navigation frame settings.
- Main frame settings.
- Import and export settings.
- Server configuration options.

Impact:

An unauthenticated visitor can access administrative setup functionality that should not normally be publicly exposed.

Configuration modification was not demonstrated.

### Finding 3: Unauthenticated Configuration Disclosure

**Severity: Medium**

The setup configuration display workflow was accessible without prior phpMyAdmin authentication.

Command:

```bash
curl -s -L -X POST \
-d "submit_display=Display&lang=en-utf-8&convcharset=utf-8" \
http://192.168.59.129/phpMyAdmin/setup/config.php
```

The resulting page displayed generated PHP configuration:

```php
<?php
$cfg['DefaultLang'] = 'en-utf-8';
$cfg['ServerDefault'] = 1;
$cfg['UploadDir'] = '';
$cfg['SaveDir'] = '';
?>
```

Impact:

- Unauthenticated users can access the configuration display workflow.
- Internal application configuration information is exposed.
- The displayed configuration did not contain database credentials.

Limitation:

The setup interface reported that the configuration directory was not writable. The Save button was disabled.

Therefore, configuration modification and credential disclosure were not established.

### Finding 4: PHP Runtime Error and Backtrace Disclosure

**Severity: Low**

The setup interface exposed PHP runtime notices and application file paths.

Observed messages included:

```text
date_default_timezone_get()
```

And:

```text
Only variables should be passed by reference
```

The responses also exposed internal paths and function call sequences, including:

```text
./libraries/common.inc.php
./setup/lib/common.inc.php
./setup/index.php
```

Impact:

Detailed error messages and backtraces reveal internal application structure and implementation details.

### Finding 5: Insecure HTTP Communication

**Severity: High Risk**

The setup interface explicitly displayed:

```text
Insecure connection

You are not using a secure connection;
all data (including potentially sensitive information,
like passwords) is transferred unencrypted!
```

The application was accessed through HTTP rather than HTTPS.

Impact:

Credentials and other sensitive information transmitted over an unencrypted connection may be exposed to network interception.

Note: Packet-level credential interception was not performed during this assessment.

### Finding 6: Missing PHP mcrypt Extension

**Severity: Informational**

The login page displayed:

```text
Cannot load mcrypt extension.
Please check your PHP configuration.
```

This indicates that the required PHP extension was unavailable or could not be loaded.

Impact:

Some phpMyAdmin functionality may be affected by the missing extension.

No direct security exploit was established from this condition.

## 5. Authentication Testing

The phpMyAdmin login interface contained username and password fields.

Observed form fields:

```html
<input type="text" name="pma_username">
<input type="password" name="pma_password">
```

A public login page does not demonstrate authentication bypass.

Authentication bypass was not confirmed or tested.

Separately, the MySQL service was previously found to permit remote root access without a password. That is documented in the MySQL security assessment and is not evidence of a phpMyAdmin authentication bypass.

## 6. Security Recommendations

1. Replace phpMyAdmin 3.1.1 with a currently supported release.
2. Restrict access to the phpMyAdmin administrative interface.
3. Remove or disable the setup directory after configuration.
4. Require authentication for all administrative functionality.
5. Enable HTTPS and enforce secure connections.
6. Disable public display of PHP errors and stack traces.
7. Install and configure required PHP extensions according to the supported application version.
8. Apply appropriate file permissions to configuration files and directories.
9. Restrict access to sensitive application files and documentation.

## 7. Assessment Limitations

The following activities were not performed:

- phpMyAdmin authentication bypass exploitation.
- Remote code execution testing through phpMyAdmin.
- Configuration modification.
- Database credential extraction through phpMyAdmin.
- Packet-level credential interception.
- Testing of every historical phpMyAdmin vulnerability.

The assessment documents observed behavior rather than assuming that every historical vulnerability is exploitable.

## 8. Conclusion

The assessment identified an obsolete phpMyAdmin installation with publicly accessible administrative setup functionality.

Unauthenticated access to the setup interface and its configuration display workflow was confirmed. PHP runtime notices and insecure HTTP communication were also observed.

Configuration saving was disabled because the configuration directory was not writable. No authentication bypass, credential disclosure, or remote code execution through phpMyAdmin was demonstrated.

The installation should be upgraded, administrative access restricted, and HTTPS enforced.

**Assessment Status:** Completed

**Target:** Metasploitable 2 (192.168.59.129)