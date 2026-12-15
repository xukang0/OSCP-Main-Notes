```dataviewjs
const page = dv.page("Synced OSCP Notes/Top/Active Machine");const ip = page?.IP ?? "NO IP FOUND";
const discoveredDomain = page?.["Discovered Web Domain"] ?? "NO DOMAIN FOUND";

const command = `dig @${ip} ${discoveredDomain}`;

dv.paragraph("```bash\n" + command + "\n```");
```
```dataviewjs
const page = dv.page("Synced OSCP Notes/Top/Active Machine");const ip = page?.IP ?? "NO IP FOUND";
const discoveredDomain = page?.["Discovered Web Domain"] ?? "NO DOMAIN FOUND";

const command = `dig axfr @${ip} ${discoveredDomain}`;

dv.paragraph("```bash\n" + command + "\n```");
```
**A. Identify DNS records**

```
dig @<TARGET_IP> <DOMAIN> ANY
dig @<TARGET_IP> <DOMAIN> NS
dig @<TARGET_IP> <DOMAIN> MX
```

**B. Attempt a DNS zone transfer (AXFR)**

```
dig axfr @<TARGET_IP> <DOMAIN>
```

High value if successful

A misconfigured DNS server may disclose its entire DNS zone, including subdomains and host records.

**C. Brute-force subdomains**

Using DNSRecon:

```
dnsrecon -d <DOMAIN> -D /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -t brt
```

Or DNSenum:

```
dnsenum <DOMAIN>
```

DNSenum performs record enumeration, zone-transfer attempts and dictionary-based subdomain brute forcing.

Kali Linux Tools+1

## **3. Important for AD enumeration**

If you're dealing with an Active Directory environment, DNS can be particularly valuable.

Look for SRV records:

```
dig @<DC_IP> _ldap._tcp.dc._msdcs.<DOMAIN> SRV
```

```
dig @<DC_IP> _kerberos._tcp.<DOMAIN> SRV
```

These can reveal domain controllers and services associated with the domain.