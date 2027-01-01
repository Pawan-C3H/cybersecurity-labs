# HTTP Security Assessment

## 1. Target Information

- **Target:** Metasploitable 2
- **IP Address:** `192.168.59.129`
- **Assessment Type:** HTTP Service Security Assessment
- **Port:** TCP 80
- **Environment:** Isolated VMware Host-only Network (VMnet1)

## 2. Service Identification

Nmap and WhatWeb identified:

- Apache HTTP Server 2.2.8 (Ubuntu)
- PHP 5.2.4-2ubuntu5.10
- WebDAV support enabled
- Web application title: `Metasploitable2 - Linux`

The server exposes its software versions through HTTP response headers.

## 3. Directory Enumeration

Gobuster discovered the following paths:

| Path | HTTP Status | Observation |
|---|---:|---|
| `/phpinfo.php` | 200 | PHP configuration page |
| `/phpinfo` | 200 | PHP information response |
| `/phpMyAdmin/` | 301 | Database administration interface |
| `/dav/` | 301 | WebDAV directory |
| `/test/` | 301 | Test directory |
| `/twiki/` | 301 | TWiki application |
| `/.htaccess` | 403 | Access forbidden |
| `/.htpasswd` | 403 | Access forbidden |
| `/cgi-bin/` | 403 | Access forbidden |

## 4. PHP Information Disclosure

The publicly accessible `/phpinfo.php` page exposed detailed PHP and server configuration information.

Observed details:

- PHP version: 5.2.4
- Apache version: 2.2.8
- `display_errors`: On
- `expose_php`: On
- `session.cookie_httponly`: Off
- `session.cookie_secure`: Off
- `open_basedir`: Not configured

The page also exposed server paths, environment variables, loaded modules and configuration settings.

**Finding:** Public PHP configuration disclosure.

## 5. WebDAV Assessment

The `/dav/` directory was accessible.

An HTTP OPTIONS request returned:

- DAV classes: 1 and 2
- Methods advertised: OPTIONS, GET, HEAD, POST, DELETE, TRACE, PROPFIND, PROPPATCH, COPY, MOVE, LOCK and UNLOCK.

An unauthenticated PROPFIND request with `Depth: 1` returned:

- HTTP status: `207 Multi-Status`
- Directory metadata for `/dav/`
- Supported exclusive and shared write locks

No files or subdirectories were listed in the response.

**Finding:** Unauthenticated WebDAV metadata access is confirmed. The ability to upload, modify, move or delete files was not tested.

## 6. phpMyAdmin Assessment

The `/phpMyAdmin/` endpoint returned HTTP 200 OK and displayed a login interface.

The response exposed the PHP version and set a session cookie with the HttpOnly attribute.

The phpMyAdmin version was not identified. Authentication bypass and database access were not tested.

**Finding:** Database administration interface publicly accessible.

## 7. HTTP Security and Transport

The HTTP response disclosed Apache and PHP versions.

The inspected response did not contain the following headers:

- X-Frame-Options
- X-Content-Type-Options
- Content-Security-Policy

Port 443 was found closed, so HTTPS was not available on the standard HTTPS port.

**Finding:** Web applications are accessible over unencrypted HTTP. Credentials and session traffic sent over this connection are not protected by TLS in transit.

## 8. Automated Security Checks

- `http-methods` identified GET, HEAD, POST and OPTIONS on the root endpoint.
- `http-csrf` reported possible CSRF-related forms, but these were not manually verified.
- `http-stored-xss` did not detect stored XSS vulnerabilities.
- `http-security-headers` did not produce usable output; missing headers were assessed separately using the HTTP response.
- WhatWeb confirmed Apache, PHP and WebDAV technologies.

Automated scan results are not proof that an application is free from vulnerabilities.

## 9. Security Findings Summary

| Finding | Status |
|---|---|
| Outdated Apache and PHP versions | Confirmed |
| PHP configuration disclosure | Confirmed |
| WebDAV enabled | Confirmed |
| Unauthenticated WebDAV metadata access | Confirmed |
| Dangerous WebDAV methods advertised | Confirmed |
| Unauthenticated file modification or deletion | Not tested |
| phpMyAdmin publicly accessible | Confirmed |
| HTTPS unavailable on port 443 | Confirmed |
| Possible CSRF | Unverified |
| Stored XSS | Not detected by automated test |

## 10. Recommendations

1. Upgrade Apache and PHP to supported versions.
2. Remove publicly accessible `phpinfo.php` pages.
3. Disable WebDAV if it is not required.
4. Restrict WebDAV methods and require authentication.
5. Restrict access to phpMyAdmin through authentication and network controls.
6. Configure HTTPS and redirect HTTP traffic to HTTPS.
7. Configure appropriate HTTP security headers.
8. Investigate CSRF findings through manual application testing.

## 11. Conclusion

The HTTP service on Metasploitable 2 exposes outdated software versions, detailed PHP configuration information and an accessible phpMyAdmin interface. WebDAV is enabled and permits unauthenticated retrieval of directory metadata.

The assessment identified several security weaknesses, but did not establish unauthenticated file modification, authentication bypass, CSRF or XSS exploitability.

All testing was conducted against an intentionally vulnerable machine inside an isolated VMware host-only network.