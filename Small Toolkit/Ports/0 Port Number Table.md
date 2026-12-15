
| Port      | Protocol | Common Service / Usage                                                  | Notes / OSCP Relevance                                                               |     |
| --------- | -------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | --- |
| 20        | TCP      | FTP Data Transfer                                                       | FTP active mode; OSCP: brute-force, anonymous login                                  |     |
| 21        | TCP      | [[21 FTP]] Control                                                      | FTP login, banner grabbing                                                           |     |
| 22        | TCP      | [[22 SSH]]                                                              | Remote shell access; OSCP: password/credential attacks                               |     |
| 23        | TCP      | Telnet                                                                  | Unencrypted remote login; legacy, useful for practice                                |     |
| 25        | TCP      | [[25 SMTP\|SMTP]]                                                       | Email transfer; OSCP: mail relay misconfig                                           |     |
| 53        | TCP/UDP  | [[53 DNS\|DNS]]                                                         | Domain name resolution; UDP common, TCP for zone transfer                            |     |
| 67        | UDP      | DHCP Server                                                             | Dynamic IP assignment                                                                |     |
| 68        | UDP      | DHCP Client                                                             | Dynamic IP assignment                                                                |     |
| 69        | UDP      | TFTP                                                                    | Trivial File Transfer; unauthenticated uploads possible                              |     |
| 79        | TCP      | [[79 Finger\|Finger]]                                                   |                                                                                      |     |
| 80        | TCP      | [[80 - WEB\|HTTP]] \| [[80 WebDAV]]                                     | Web services; OSCP: web app enumeration                                              |     |
| 88        | TCP      | Kerberos                                                                | Kerberos Authen Protocol for secure, ticket-based network authentication (microsoft) |     |
| 110       | TCP      | [[110 POP3]]                                                            | Email retrieval                                                                      |     |
| 111       | TCP/UDP  | [[111 2049 NFS]]                                                        | Common on Linux; OSCP: NFS enumeration                                               |     |
| 123       | UDP      | [[123 NTP\|NTP]]                                                        | Time synchronization                                                                 |     |
| 135       | TCP      | [[445 MSRPC]]                                                           | Microsoft Remote Procedure Call Service                                              |     |
| 137       | UDP      | NetBIOS Name Service                                                    | Windows name resolution; enumeration with nbtscan                                    |     |
| 138       | UDP      | NetBIOS Datagram                                                        | Windows LAN communication                                                            |     |
| 139       | TCP      | NetBIOS Session [[139 445 SMB\|SMB]]                                    | SMB over NetBIOS; OSCP: Windows share enumeration                                    |     |
| 143       | TCP      | [[143 993 IMAP\|IMAP]]                                                  | Email retrieval                                                                      |     |
| 161       | UDP      | [[161 SNMP]]                                                            | Network management; OSCP: community string enumeration                               |     |
| 162       | UDP      | [[161 SNMP]] Trap                                                       | Alerts                                                                               |     |
| 179       | TCP      | BGP                                                                     | Border Gateway Protocol (rare for OSCP labs)                                         |     |
| 389       | TCP/UDP  | [[389 LDAP\|LDAP]]                                                      | Directory services; OSCP: user enumeration                                           |     |
| 443       | TCP      | HTTPS                                                                   | Secure web; OSCP: web app enumeration, SSL/TLS tests                                 |     |
| 445       | TCP      | [[139 445 SMB\|SMB]] [[445 MSRPC\|MSRPC]]                               | Windows file sharing; OSCP: SMB enumeration, exploit                                 |     |
| 464       | TCP      | kpasswd                                                                 | Kerberos Change & Set Password Protocol                                              |     |
| 465       | TCP      | [[465 SMTPS\|SMTPS]]                                                    | Secure SMTP                                                                          |     |
| 514       | UDP      | Syslog                                                                  | Log collection                                                                       |     |
| 515       | TCP      | [[515 Printer]]                                                         | Printer service                                                                      |     |
| 520       | UDP      | RIP                                                                     | Routing Information Protocol                                                         |     |
| 546       | UDP      | DHCPv6 Client                                                           | IPv6 Dynamic IP                                                                      |     |
| 547       | UDP      | DHCPv6 Server                                                           | IPv6 Dynamic IP                                                                      |     |
| 587       | TCP      | SMTP (Submission)                                                       | Outbound mail submission                                                             |     |
| 593       | TCP      | RPC over HTTP                                                           | HTTP RPC Ephemeral Mapper                                                            |     |
| 623       | TCP      | [[623 IPMI\|IPMI]]                                                      |                                                                                      |     |
| 631       | TCP/UDP  | IPP / CUPS                                                              | Printing service                                                                     |     |
| 636       | TCP      | LDAPS                                                                   | Secure LDAP                                                                          |     |
| 989       | TCP      | FTPS Data                                                               | FTP over TLS                                                                         |     |
| 990       | TCP      | FTPS Control                                                            | FTP over TLS                                                                         |     |
| 993       | TCP      | [[143 993 IMAP\|IMAPS]]                                                 | Secure IMAP                                                                          |     |
| 995       | TCP      | POP3S                                                                   | Secure POP3                                                                          |     |
| 1080      | TCP      | SOCKS Proxy                                                             | OSCP: pivoting and tunneling                                                         |     |
| 1433      | TCP      | [[1433 MSSQL\|Microsoft SQL Server]]                                    | OSCP: database enumeration/exploitation                                              |     |
| 1434      | UDP      | MS SQL Monitor                                                          | SQL Server discovery                                                                 |     |
| 1521      | TCP      | [[1521 Oracle TNS\|Oracle DB]]                                          | Database enumeration                                                                 |     |
| 1723      | TCP/UDP  | PPTP VPN                                                                | Legacy VPN                                                                           |     |
| 1978      | TCP      | [[WifiMouse\|MouseServer.exe]]                                          |                                                                                      |     |
| 2049      | TCP/UDP  | [[111 2049 NFS\|NFS]]                                                   | Linux/Unix file sharing; OSCP: enumeration/exploitation                              |     |
| 2082      | TCP      | cPanel                                                                  | Hosting control panel                                                                |     |
| 2083      | TCP      | cPanel SSL                                                              | Secure hosting control panel                                                         |     |
| 2095      | TCP      | Webmail                                                                 | Hosting email access                                                                 |     |
| 2096      | TCP      | Webmail SSL                                                             | Secure webmail                                                                       |     |
| 2121      | TCP      | [[21 FTP\|FTP]]                                                         | FTP                                                                                  |     |
| 2181      | TCP      | Zookeeper                                                               |                                                                                      |     |
| 2375      |          | Docker API                                                              |                                                                                      |     |
| 3000      | TCP      | (Node.js Express framework)[[GOGS Port 3001 3000]]                      | Root Potential \| ss -tlpn                                                           |     |
| 3001      | TCP      | (Gogs)[[GOGS Port 3001 3000]]                                           | Root potential \ ss -tlpn                                                            |     |
| 3128      | TCP      | Squid Proxy                                                             | HTTP proxy; pivoting possible                                                        |     |
| 3145      | TCP      | [[zFTP reverse shell\|zftp]]                                            | zftp-admin                                                                           |     |
| 3268      | TCP      | [[389 LDAP\|LDAP]]                                                      |                                                                                      |     |
| 3269      | TCP      | Global Catalog LDAPS                                                    |                                                                                      |     |
| 3306      | TCP      | [[3306 MySQL\|MySQL / MariaDB]]                                         | Database enumeration/exploitation                                                    |     |
| 3389      | TCP      | [[3389 RDP\|RDP]]                                                       | Remote Desktop; OSCP: brute-force if allowed                                         |     |
| 3690      | TCP      | SVN                                                                     | Version control                                                                      |     |
| 4848      | TCP      | [[4848 Oracle GlassFish]]                                               |                                                                                      |     |
| 5000      | TCP      | [[jdwp-shellifier\| Java trigger]]                                      |                                                                                      |     |
| 5432      | TCP      | [[Synced OSCP Notes/OSCP Main Notes/Cheatsheets/PostgresSQL]]           | Database enumeration/exploitation                                                    |     |
| 5900      | TCP      | [[dosbox\|VNC]]                                                         | Remote GUI access ( Internal Port )                                                  |     |
| 5901      | TCP      | [[dosbox\|VNC]]                                                         | Remote GUI access ( Internal Port )                                                  |     |
| 5985      | TCP      | [[Synced OSCP Notes/Small Toolkit/Tools/Evil-Winrm\|Evil-Winrm]] (HTTP) | Windows Remote Management; remote PowerShell access                                  |     |
| 5986      | TCP      | [[Synced OSCP Notes/Small Toolkit/Tools/Evil-Winrm\|Evil-Winrm]] (HTTP) | Encrypted WinRM; remote PowerShell access                                            |     |
| 6000–6005 | TCP      | X11 Display                                                             | Linux graphical remote access; OSCP rarely needed                                    |     |
| 6379      | TCP      | [[6379 Redis \| Redis]]                                                 | In-memory database; OSCP: misconfig exploitation                                     |     |
| 6667      | TCP      | IRC                                                                     | Chat protocol; OSCP: sometimes pivoting                                              |     |
| 8000      | TCP      | HTTP Alternate                                                          | Web service; OSCP: custom web apps                                                   |     |
| 8080      | TCP      | HTTP Alternate \| [[jdwp-shellifier]]                                   | Web service; OSCP: often used in labs                                                |     |
| 8338      | TCP      | HTTP                                                                    | Maltrail                                                                             |     |
| 8443      | TCP      | HTTPS Alternate                                                         | Web service                                                                          |     |
| 9000      | TCP      | Webmin                                                                  | Admin panel; OSCP: misconfiguration enumeration                                      |     |
| 9090      | TCP      | HTTP Alternate                                                          | Web service                                                                          |     |
| 9389      | TCP      | Active Directory Web Services                                           |                                                                                      |     |
| 10050     | TCP      | Zabbix                                                                  | Server to Agent                                                                      |     |
| 10051     | TCP      | Zabbix                                                                  | Agent to Server                                                                      |     |
| 10161     | TCP      | [[161 SNMP\|SNMP]]                                                      |                                                                                      |     |
| 10162     | TCP      | [[161 SNMP\|SNMP]]                                                      |                                                                                      |     |
| 33060     | TCP      | [[3306 MySQL\|MySQL / MariaDB]]                                         | Database enumeration/exploitation                                                    |     |
| 39605     | TCP      | Java RMI                                                                |                                                                                      |     |
