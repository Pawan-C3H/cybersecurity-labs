# DNS Security Assessment

## 1. Overview

This assessment examined the DNS service running on the Metasploitable 2 virtual machine.

- **Target IP:** `192.168.59.129`
- **Ports:** TCP 53 and UDP 53
- **Service:** DNS
- **Implementation:** ISC BIND 9.4.2
- **Environment:** VMware Host-only network (VMnet1)

## 2. Service Enumeration

Command:

```bash
nmap -p 53 -sV --script=banner 192.168.59.129
```

Result:

- TCP port 53 open.
- ISC BIND 9.4.2 identified.

## 3. DNS Version Disclosure

Command:

```bash
nmap -p 53 --script dns-nsid 192.168.59.129
```

Result:

```text
bind.version: 9.4.2
```

**Finding:** The DNS server exposes its software version through the DNS NSID/version.bind query.

## 4. DNS Zone Transfer Test

Command:

```bash
dig @192.168.59.129 metasploitable.localdomain AXFR
```

Result:

```text
Transfer failed.
```

A subsequent SOA query returned `SERVFAIL`.

**Finding:** Zone transfer was unsuccessful. However, because the authoritative zone was not confirmed, this test does not conclusively establish that zone transfers are properly restricted.

## 5. UDP DNS and Recursion Test

Command:

```bash
sudo nmap -sU -p 53 -sV --script=dns-nsid,dns-recursion 192.168.59.129
```

Results:

- UDP port 53 open.
- ISC BIND 9.4.2 identified.
- Nmap reported that recursion appears to be enabled.

## 6. Recursive Resolution Test

Command:

```bash
dig @192.168.59.129 example.com A
```

Result:

```text
status: SERVFAIL
flags: qr rd ra
ANSWER: 0
```

**Finding:** The server advertises recursion availability, but the external DNS query failed. Successful recursive resolution was not demonstrated.

The isolated host-only environment may prevent upstream DNS resolution.

## 7. Security Findings

1. **DNS version disclosure:** The server exposes its BIND version.
2. **Legacy DNS software:** BIND 9.4.2 is outdated and should be upgraded.
3. **Recursion availability:** The server advertises recursion, but successful external resolution was not confirmed.
4. **Zone transfer:** The attempted transfer failed, but proper access restrictions remain unverified.

## 8. Recommendations

- Upgrade BIND to a supported version.
- Restrict DNS recursion to authorized clients.
- Restrict zone transfers to authorized secondary DNS servers.
- Limit unnecessary version information disclosure.
- Monitor DNS queries and server activity.
- Review DNS configuration and access-control policies.

## 9. Conclusion

The assessment identified DNS version disclosure and advertised recursion on the Metasploitable 2 DNS service.

The zone transfer and external recursive resolution tests were inconclusive or unsuccessful. No unauthorized zone transfer or successful open-resolver behavior was confirmed.

Testing was conducted in an authorized, isolated virtual lab environment.