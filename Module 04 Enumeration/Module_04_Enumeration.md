# CEH v13 – Module 04: Enumeration

> Personal study notes for the Certified Ethical Hacker (CEH) v13 exam.
> Items marked 🔎 are additions or points to verify against the book.
> Run these techniques only against systems you are explicitly authorized to test (e.g., your own lab).

## Table of Contents

1. [Enumeration Concepts](#1-enumeration-concepts)
2. [Services and Ports to Enumerate](#2-services-and-ports-to-enumerate)
3. [NetBIOS Enumeration](#3-netbios-enumeration)
4. [SNMP Enumeration](#4-snmp-enumeration)
5. [LDAP Enumeration](#5-ldap-enumeration)
6. [NTP and NFS Enumeration](#6-ntp-and-nfs-enumeration)
7. [SMTP and DNS Enumeration](#7-smtp-and-dns-enumeration)
8. [Other Enumeration Techniques](#8-other-enumeration-techniques)
9. [Enumeration Countermeasures](#9-enumeration-countermeasures)
10. [Key Definitions](#10-key-definitions)
11. [Quick Recall Cheat Sheet](#11-quick-recall-cheat-sheet)

---

## 1. Enumeration Concepts

### Learning objectives

- Describe enumeration concepts
- Explain techniques for **NetBIOS, SNMP, LDAP/AD, NTP, SMTP and DNS** enumeration
- Explain other techniques: **IPsec, VoIP, RPC, Linux/Unix, SMB**
- Apply enumeration countermeasures

### Definition

**Enumeration** is the process of extracting **usernames, machine names, network resources, shares, and services** from a system or network.

### Information obtained

- Network resources and shares
- Routing tables
- Audit and service settings
- SNMP and FQDN details
- Machine names
- Users and groups
- Applications and banners

> **IPC** = Inter-Process Communication

### Enumeration techniques

- Extract usernames using **email IDs**
- Extract usernames using **default passwords**
- **Brute force Active Directory**
- Extract information using **DNS zone transfer** (replicates DNS data across DNS servers or backs up DNS files)
- Extract **user groups from Windows**
- Extract usernames using **SNMP**
- Extract network resources and topology using **SNMP**

> **SNMP** is an application-layer standard protocol used to **monitor, configure, and manage network devices** (routers, switches, servers, printers, firewalls) across IP networks.

---

## 2. Services and Ports to Enumerate

- **TCP:** connection-oriented; reliable multi-process communication.
- **UDP:** connectionless; carries short messages.

| Service | Port |
|---|---|
| FTP | 20/21 |
| SSH | 22 |
| Telnet | 23 |
| SMTP | 25 |
| DNS | 53 |
| TFTP | 69 (UDP) |
| Microsoft RPC | 135 |
| NetBIOS name service | 137 (UDP) |
| NetBIOS session service | 139 (TCP) |
| SNMP | 161 (UDP) |
| SNMP trap | 162 (UDP) |
| BGP | 179 |
| LDAP | 389 (636 = LDAPS) |
| SMB | 445 |
| IKE | 500 (UDP) |
| NFS | 2049 |
| Global Catalog service | 3268 |
| SIP | 5060 |

> 🔎 Your original table had the port/service columns swapped on several rows. This version is corrected. Also add NetBIOS datagram service = **138** and NTP = **123 (UDP)**.

**Notes**

- **LDAP:** open, vendor-neutral application protocol used to **query, maintain, and authenticate** directory service data over a network.
- **IKE (Internet Key Exchange):** security protocol that sets up a **safe, encrypted, authenticated channel** between two devices, most commonly for **VPNs using IPsec**.
- **Global Catalog service:** core Active Directory component that lets users, applications, and domain controllers **search objects across an entire multi-domain forest** from a single point.
- **SIP:** port 5060 is the default for **unencrypted** SIP signaling in VoIP and multimedia communications.

---

## 3. NetBIOS Enumeration

**NetBIOS (Network Basic Input/Output System)** is a legacy **API** operating at the **session layer** of the OSI model. It lets applications on separate computers communicate and share resources (files, printers) over a LAN.

- Enumerating Windows systems by taking advantage of this API.
- **NetBIOS name:** 16-character ASCII string: **15 characters for the device name, 1 for the service/record type**.
- To enumerate NetBIOS names, **file and printer sharing must be enabled**.
- Microsoft does **not support NetBIOS name resolution for IPv6**.

### What you can obtain

- List of computers that belong to a domain
- List of **shares** on individual hosts
- Policies and passwords

### `nbtstat`

Windows utility that helps troubleshoot **NetBIOS name resolution** problems.

> 🔎 Your notes wrote "nbstat"; the real command is **`nbtstat`** (e.g., `nbtstat -a <name>`, `nbtstat -A <IP>`, `nbtstat -c`, `nbtstat -n`).

### 🔎 Common NetBIOS suffix codes (worth memorizing)

| Code | Meaning |
|---|---|
| `<00>` | Workstation service / domain name |
| `<03>` | Messenger service (logged-in user) |
| `<20>` | File server service |
| `<1B>` | Domain master browser |
| `<1C>` | Domain controllers |
| `<1D>` | Master browser |

### NetBIOS enumeration tools

- NetBIOS Enumerator
- Nmap
- Global Network Inventory
- Advanced IP Scanner
- Hyena
- Nsauditor Network Security Auditor

### Enumerating user accounts with PsTools

PsTools help control and manage **remote systems from the command line**.

| Tool | Purpose |
|---|---|
| **PsExec** | Execute processes on other systems |
| **PsFile** | Show files opened remotely on a system |
| **PsGetSid** | Display/translate the **SID** (security identifier) of a security principal |
| **PsKill** | Kill processes by name or ID |
| **PsInfo** | Show system information |
| **PsList** | Show process information |
| **PsLoggedOn** | Show who is logged on |
| **PsLogList** | Dump event log records |
| **PsPasswd** | Change account passwords |
| **PsShutdown** | Shut down/restart a computer |

### Enumerating shared resources: `net view`

CLI utility that displays the **list of computers in a workgroup** or the **shared resources on a specified computer**.

> You can use **sgpt** (ShellGPT) for NetBIOS enumeration with AI.

---

## 4. SNMP Enumeration

SNMP lets network admins **manage network devices remotely**. Common vulnerability: **lack of auditing**.

- Application-layer protocol running over **UDP**, managing routers, hubs, and switches on an IP network.
- SNMP agents run on Windows/Unix networks and on networking devices.

### Software components

- **SNMP agent** (on the managed device)
- **SNMP management station** (manager)

### Community strings (the "two passwords")

| String | Access |
|---|---|
| **Read community string** | Read-only (default usually `public`) |
| **Read/write community string** | Read and modify (default usually `private`) |

### What attackers extract

Hosts, routers, devices, shares, **ARP tables, routing tables**, device-specific information, and traffic statistics.

### How SNMP works

1. **Initialization:** communication between agent and manager (**UDP port 161**)
2. **Discovery:** the manager discovers agents
3. **Information exchange**
4. **Monitoring and management**

### MIB and OID

- **MIB (Management Information Base):** virtual database containing a formal description of all network objects SNMP manages.
- **OID (Object Identifier):** numeric name given to an object; begins at the **root of the MIB tree**.

### Tools and commands

**SnmpWalk:** command-line tool that scans many SNMP nodes quickly to find the variables available on the target.

```bash
snmpwalk -v1 -c public <target IP>
```

**Nmap:** use the `snmp-processes` NSE script.

```bash
nmap -sU -p 161 --script=snmp-processes <target>
```

**Other tools:** snmp-check · SoftPerfect Network Scanner

> AI: you can use **sgpt** here too.

---

## 5. LDAP Enumeration

**LDAP** is an Internet protocol for accessing **distributed directory services**. It uses **TCP 389**, and **TCP 636** for secure LDAP (LDAPS).

### Enumerating with Python (`ldap3`)

```bash
pip3 install ldap3
```

```python
>>> import ldap3
>>> server = ldap3.Server('Target IP Address', get_info=ldap3.ALL, port=389)
>>> connection = ldap3.Connection(server)
>>> connection.bind()
True
>>> server.info
```

Retrieve directory objects:

```python
>>> connection.search(search_base='DC=DOMAIN,DC=DOMAIN',
...                   search_filter='(&(objectClass=*))',
...                   search_scope='SUBTREE', attributes='*')
True
>>> connection.entries
```

Dump user password attributes:

```python
>>> connection.search(search_base='DC=DOMAIN,DC=DOMAIN',
...                   search_filter='(&(objectClass=person))',
...                   search_scope='SUBTREE', attributes='userPassword')
True
>>> connection.entries
```

### Automated LDAP enumeration (Nmap)

Use the `ldap-brute` NSE script:

```bash
nmap -p 389 --script ldap-brute --script-args ldap.base='"cn=users,dc=CEH,dc=com"' <target IP>
```

> 🔎 Your heading said "Automated LDAP injection"; check the book's exact title. The command above is cleaned up (the original had typographic dashes/quotes that break in a terminal).

### LDAP enumeration tools

- Softerra LDAP Administrator
- ldapsearch
- AD Explorer
- LDAP Admin Tool
- LDAP Account Manager

---

## 6. NTP and NFS Enumeration

### NTP

Protocol that **synchronizes the clocks of networked computers**. Uses **UDP port 123**.

Attackers can obtain: lists of **connected hosts**, **client IP addresses**, information about them, and **internal IPs**.

| Commands | Tools |
|---|---|
| `ntpdate` · `ntptrace` · `ntpdc` · `ntpq` | PRTG Network Monitor · Nmap · Wireshark · udp-proto-scanner · NTP Server Scanner |

### NFS

A file system protocol that lets users **access, view, store, and update files over a remote server**.

- `rpcinfo`: enumerate NFS (RPC) services
- Attackers enumerate NFS to identify **exported directories**, **connected clients**, etc.
- `showmount`: view the list of shared files and directories (e.g., `showmount -e <target>`)

**NFS enumeration tools:** RPCScan · SuperEnum

---

## 7. SMTP and DNS Enumeration

### SMTP enumeration

- Mail systems use SMTP with **POP3 and IMAP** (users store messages on the server mailbox and download them when needed).
- SMTP uses **MX (mail exchange) servers** to direct mail via DNS.
- Ports: **TCP 25, 2525, 587**

**SMTP commands used for enumeration**

| Command | Purpose |
|---|---|
| `VRFY` | Verify whether a user/mailbox exists |
| `EXPN` | Expand a mailing list/alias |
| `RCPT TO` | Specify a recipient (server reply reveals valid users) |

**Nmap**

```bash
nmap -p 25,465,587 --script=smtp-commands <target>
```

> 🔎 Your note had port `365`; SMTPS is **465**.

**Metasploit**

```
msf> use auxiliary/scanner/smtp/smtp_enum
msf auxiliary(smtp_enum) >
```

**Tools:** NetScanTools Pro · smtp-user-enum

**AI:** e.g., prompt sgpt: *"perform SMTP enumeration on target IP x.x.x.x"*

### DNS enumeration using zone transfer

**DNS zone transfer:** transferring a copy of the zone file from the **primary DNS server to a secondary** DNS server. Misconfigured servers may hand it to anyone.

- `dig`: query DNS name servers (🔎 e.g., `dig axfr @<ns> <domain>`)
- `nslookup`: on Windows, query name servers and retrieve information about target host addresses
- `dnsrecon`

### DNS cache snooping

The attacker queries a DNS server to see whether a **specific record is stored in its cache** (A, CNAME, PTR, CERT, SRV, MX...).

| Method | How |
|---|---|
| **Non-recursive** | Send a query with the **Recursion Desired (RD) bit set to 0** (`+norecurse`) |
| **Recursive** | Send a recursive query with the **`+recurse`** option |

### DNSSEC zone walking

Attacker attempts to obtain **internal records** if the DNS zone is not properly configured. 🔎 (It walks the chain of NSEC/NSEC3 records.)

**Tools:** LDNS · DNSRecon

### DNS enumeration with OWASP Amass

Maps the target network and discovers potential attack surfaces.

```bash
amass enum -d <target>
amass enum -passive -d <target> -src
amass enum -active -d <target> -brute -w /usr/share/wordlist/amass/all.txt
```

### Nmap for DNS

- `dns-brute`: DNS brute-force enumeration
- 🔎 DNSSEC enumeration scripts such as `dns-nsec-enum`
- AI can help with these too.

---

## 8. Other Enumeration Techniques

### IPsec enumeration

IPsec secures communication between VPN endpoints using **ESP (Encapsulating Security Payload)**, **AH (Authentication Header)**, and **IKE (Internet Key Exchange)**.

```bash
nmap -sU -p 500 <target>
nmap -sU -p 500 --script=ike-version 10.10.1.22
ike-scan -M <target gateway>
```

> 🔎 Your notes had `-sU p 500` and `ika-scan`; corrected to `-sU -p 500` and `ike-scan`.

### VoIP enumeration

VoIP has replaced the traditional **PSTN** in corporate and home environments, using Internet infrastructure for voice calls.

- **svmap** (SIPVicious): identifies **SIP devices and PBX servers**.

### RPC enumeration

RPC is a technology for creating **distributed client/server programs**.

**Components:** client · server · endpoint · endpoint mapper · client stub · server stub

### Unix/Linux user enumeration

- `rusers`
- `rwho`
- `finger`

### SMB enumeration

**SMB** is a transport protocol used largely by Windows to provide **shared access to files, printers, and serial ports**, plus **remote access to Windows services**.

```bash
nmap -p 445 -A <target>
nmap -p 445 --script smb-protocols <target>
nmap -p 139 --script smb-protocols <target IP>
```

> AI: use **sgpt** for SMB enumeration, or create and run **custom scripts** to automate enumeration tasks with AI.

---

## 9. Enumeration Countermeasures

### SNMP

- Remove the SNMP agent or **turn off the SNMP service**
- **Change default community strings**
- **Upgrade to SNMPv3**
- Implement the group policy security option (restrict anonymous access)
- **Block TCP/UDP port 161**
- Encrypt with IPsec
- Configure ACLs
- Audit network traffic

### LDAP

- Use **SSL** to encrypt traffic
- Choose usernames different from email addresses and **enable account lockout**
- Restrict access to Active Directory (e.g., with software such as Citrix)
- Use NTLM, Kerberos, or another strong authentication mechanism
- **Log access** to AD services
- Deploy **canary accounts** to mislead attackers
- Enable **MFA**
- **Disable anonymous bind** to the LDAP directory
- Configure ACLs to limit what authenticated users can see and do

### NFS

- Implement proper permissions
- Firewall rules to **block NFS port 2049**
- Proper configuration
- Enable **NFS tunneling** (🔎 over SSH)
- Restrict SUID/SGID use
- Configure deep packet inspection

### SMTP

- Ignore email messages to unknown recipients
- Exclude sensitive information from mail servers
- **Disable open relay**
- Limit the number of accepted connections
- **Disable `EXPN`, `VRFY`, and `RCPT TO`** enumeration
- Configure SMTP servers properly

### SMB

- Make sure **Windows Firewall** (or equivalent) is enabled
- Install the latest **security patches**
- Implement proper authentication mechanisms
- Implement strong permissions
- Regularly audit system logs
- Perform active system monitoring
- Use secure **VPNs** for remote access

### DNS

- Restrict resolver access
- **Randomize source ports**
- Audit DNS zones
- Patch known vulnerabilities
- Monitor nameservers
- Minimal DNS 🔎 (minimize the information exposed)

---

## 10. Key Definitions

- **Resolver:** the first stop in the DNS lookup process when a device tries to visit a website.
- **DNS zone:** a distinct portion of the DNS namespace managed by a particular organization or administrator for granular control.
- **Security hardening:** reducing the attack surface by **eliminating unnecessary features, closing unused ports, locking down default configurations, and enforcing strict user permissions**.

---

## 11. Quick Recall Cheat Sheet

| Protocol | Port | Key tools / commands | Main countermeasure |
|---|---|---|---|
| **NetBIOS** | 137/138/139 | `nbtstat`, `net view`, PsTools, NetBIOS Enumerator | Disable file/printer sharing, block ports |
| **SMB** | 445 | `nmap --script smb-protocols` | Firewall, patches, strong permissions |
| **SNMP** | 161/162 (UDP) | `snmpwalk`, snmp-check, `snmp-processes` | SNMPv3, change community strings |
| **LDAP** | 389 / 636 | ldapsearch, AD Explorer, `ldap-brute`, `ldap3` | SSL, disable anonymous bind, MFA |
| **NTP** | 123 (UDP) | `ntpdate`, `ntptrace`, `ntpdc`, `ntpq` | Restrict queries, monitor |
| **NFS** | 2049 | `rpcinfo`, `showmount`, RPCScan, SuperEnum | Block 2049, proper permissions |
| **SMTP** | 25/465/587 | `VRFY`, `EXPN`, `RCPT TO`, smtp-user-enum, `smtp_enum` | Disable VRFY/EXPN/RCPT TO, no open relay |
| **DNS** | 53 | `dig`, `nslookup`, DNSRecon, Amass, `dns-brute` | Restrict zone transfers, randomize ports |
| **IPsec/IKE** | 500 (UDP) | `ike-scan`, `ike-version` NSE | Harden VPN gateway |
| **VoIP/SIP** | 5060 | `svmap` | Encrypt SIP, restrict access |
| **Unix/Linux** | n/a | `rusers`, `rwho`, `finger` | Disable r-services |
| **RPC** | 135 | `rpcinfo` | Block at firewall |
