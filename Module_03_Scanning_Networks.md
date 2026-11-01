# CEH v13 – Module 03: Scanning Networks

> Personal study notes for the Certified Ethical Hacker (CEH) v13 exam.
> Items marked 🔎 are additions or points to verify against the book.
> Only scan systems you are explicitly authorized to test.

## Table of Contents

1. [Network Scanning Concepts](#1-network-scanning-concepts)
2. [TCP Communication Basics](#2-tcp-communication-basics)
3. [Scanning Tools](#3-scanning-tools)
4. [Host Discovery](#4-host-discovery)
5. [Common Ports and Services](#5-common-ports-and-services)
6. [Port and Service Discovery](#6-port-and-service-discovery)
7. [Nmap Scan Time Reduction](#7-nmap-scan-time-reduction)
8. [OS Discovery (Banner Grabbing / Fingerprinting)](#8-os-discovery-banner-grabbing--fingerprinting)
9. [Scanning Beyond IDS and Firewalls](#9-scanning-beyond-ids-and-firewalls)
10. [Proxies and Anonymizers](#10-proxies-and-anonymizers)
11. [Network Scanning Countermeasures](#11-network-scanning-countermeasures)
12. [Quick Recall Cheat Sheet](#12-quick-recall-cheat-sheet)

---

## 1. Network Scanning Concepts

**Scanning** is an extended form of reconnaissance.

**Network scanning:** procedures to **identify hosts, ports, and services** in a network.
**Purpose:** discover **exploitable communication channels**.

### Learning objectives

- Describe network scanning concepts
- Use various scanning tools
- Perform host discovery to check for live systems
- Perform port and service discovery using various scanning technologies
- Perform OS discovery
- Scan beyond IDS and firewalls
- Explain network scanning countermeasures

### Types of scanning

- **Port scanning**
- **Network scanning**
- **Vulnerability scanning**

### Objectives of network scanning

- Discover the network's **live hosts**
- Discover the **OS and system architecture** of the target
- Discover the **services running/listening** on the target
- Identify **specific applications or versions** of a service
- Identify **vulnerabilities** in network systems
- **Map out the topology** of the network

---

## 2. TCP Communication Basics

TCP is **connection-oriented** and uses a **three-way handshake**.

```
Client                 Server
  | ---- SYN ---------> |
  | <--- SYN/ACK ------ |
  | ---- ACK ---------> |
  |   connection open   |
```

### TCP flags

| Flag | Meaning |
|---|---|
| **SYN** | Initiates a connection (synchronize) |
| **ACK** | Acknowledges received data |
| **FIN** | Gracefully closes a connection |
| **RST** | Resets/aborts a connection |
| **PSH** | Push data to the application immediately |
| **URG** | Data in the packet is urgent |

---

## 3. Scanning Tools

| Tool | Notes |
|---|---|
| **Nmap** | The main scanner (⭐ my favorite) |
| **Hping3** | Packet crafting and scanning; can be combined with AI |
| **Metasploit** | Exploitation framework with scanning modules |
| **NetScanTools Pro** | Network scanning toolkit |
| **sx** | Network scanner (ARP, ICMP, TCP scans) |
| **RustScan** | Very fast port scanner |
| **MegaPing** | Network scanning toolkit |
| **SolarWinds Engineer's Toolset** | Network management/diagnostic suite |
| **PRTG Network Monitor** | Network monitoring |

---

## 4. Host Discovery

Discovering **live hosts** in the network.

### Nmap host discovery techniques

| Technique | Nmap option |
|---|---|
| ARP ping scan | `-PR` |
| UDP ping scan | `-PU` |
| ICMP echo ping (also used for ping sweep) | `-PE` |
| ICMP timestamp ping | `-PP` |
| ICMP address mask ping | `-PM` |
| TCP SYN ping | `-PS` |
| TCP ACK ping | `-PA` |
| IP protocol ping | `-PO` |
| Ping scan only (no port scan) | `-sn` |

> `-sP` is the older name for `-sn`.
> You can use **sgpt** (ShellGPT) to generate host discovery commands with AI.

### Example Nmap commands

```bash
# ICMP echo ping sweep on a /24 network, no port scan
nmap -sn -PE 10.10.1.0/24

# Read targets from a file, aggressive timing, save normal output, verbose
nmap -T4 -iL scan.txt -oN scan2.txt -v
```

> 🔎 Your original had `-v0`; I assumed `-v` (verbose). Check the book.

### Ping sweep tools

- Angry IP Scanner
- SolarWinds Engineer's Toolset
- NetScanTools Pro
- Colasoft Ping Tool
- Advanced IP Scanner
- OpUtils

---

## 5. Common Ports and Services

🔎 Added as a quick-reference table (replaces the image link).

| Port | Service | Port | Service |
|---|---|---|---|
| 20/21 | FTP | 143 | IMAP |
| 22 | SSH | 161/162 | SNMP |
| 23 | Telnet | 389 | LDAP |
| 25 | SMTP | 443 | HTTPS |
| 53 | DNS | 445 | SMB |
| 67/68 | DHCP | 514 | Syslog |
| 69 | TFTP | 1433 | MS SQL |
| 80 | HTTP | 3306 | MySQL |
| 110 | POP3 | 3389 | RDP |
| 123 | NTP | 137-139 | NetBIOS |
| 135 | MS RPC | 111 | RPC (Unix) |

---

## 6. Port and Service Discovery

### Port scanning techniques

- TCP scanning
- UDP scanning
- SCTP scanning
- SSDP scanning
- IPv6 scanning

> You can also use **sgpt** for port scanning commands.

### Summary table

| Scan | Nmap | Probe sent | Open port | Closed port |
|---|---|---|---|---|
| **TCP connect (full)** | `-sT` | Full 3-way handshake | Handshake completes | RST |
| **Stealth / SYN (half-open)** | `-sS` | SYN | SYN/ACK, then attacker sends RST | RST |
| **Xmas** | `-sX` | FIN + URG + PSH | No response | RST |
| **FIN** | `-sF` | FIN | No response | RST |
| **NULL** | `-sN` | No flags | No response | RST |
| **Maimon** | `-sM` | FIN/ACK | No response | RST |
| **ACK flag probe** | `-sA` | ACK | (not used to find open ports) | RST = unfiltered |
| **IDLE / IPID** | `-sI` | Spoofed SYN via a zombie | See below | See below |
| **UDP** | `-sU` | UDP packet | Usually no response | ICMP port unreachable |
| **SCTP INIT** | `-sY` | INIT | INIT-ACK | ABORT |
| **SCTP COOKIE ECHO** | `-sZ` | COOKIE ECHO | No response | ABORT |
| **List** | `-sL` | None (DNS only) | n/a | n/a |

### TCP full scan (`-sT`)

Completes the full three-way handshake. Reliable but easily logged.

### Stealth scan / half-open (`-sS`)

**Resets the TCP connection before the handshake completes.** Used mostly to **bypass firewall rules** and avoid logging.

### Inverse TCP flag scan

Sends **abnormal TCP packets** (unusual flags or no flags) to determine whether a port is open or closed.

- **Advantages:** avoids many IDS and logging systems; highly stealthy.
- Closed port → **RST**; open port → **no response**.

#### Xmas scan (`-sX`)

Sends a TCP frame with the **FIN, URG, and PSH** flags set. Attackers use it to find closed ports via the **RST** response.

- Relies on **RFC 793 behavior (BSD-derived networking code)**. It **does not work against Windows** systems.

#### FIN scan (`-sF`) and NULL scan (`-sN`)

Same idea with only the FIN flag (FIN scan) or no flags at all (NULL scan).

#### TCP Maimon scan (`-sM`)

The probe is **FIN/ACK**.

### ACK flag probe scan (`-sA`)

Used to detect whether a port is **filtered** (firewall behavior), not to find open ports.

- **TTL-based** ACK flag probe scanning
- **Window-based** ACK flag probe scanning

### IDLE / IPID header scan (`-sI`)

A TCP port scan that sends packets with a **spoofed source address** (a "zombie") to determine which services are available, without revealing the scanner's IP.

**Steps:**

1. Choose a **zombie** and probe its current **IP ID (IPID)** number.
2. Send a spoofed SYN to the target using the zombie's address.
3. Probe the zombie's IPID again and compare.

🔎 If the IPID increased by 2, the port is **open**; if by 1, it is **closed/filtered**.

### UDP scan (`-sU`)

- **No three-way handshake**; more challenging than TCP scanning.
- Uses **ICMP** (port unreachable) to determine whether a port is closed.
- **Advantage:** faster (as noted in the book). 🔎 In practice UDP scans are often slow because of ICMP rate limiting. Verify wording.
- **Disadvantage:** gives information about **ports only**.

### SCTP scans

SCTP is an **alternative to TCP and UDP** (a combination of both), supporting **multi-homing and multi-streaming**.

- **SCTP INIT scan (`-sY`):** stealthy and unobtrusive. Open = **INIT-ACK**, closed = **ABORT**.
- **SCTP COOKIE ECHO scan (`-sZ`):** **not blocked by non-stateful firewall rule sets**, unlike the INIT scan. Drawback: it **cannot clearly differentiate** open ports from filtered ones (no response).

### SSDP scan

SSDP is a network protocol that communicates with machines by querying them via **routable IPv4 or IPv6 multicast addresses** (used by UPnP devices).

### List scan (`-sL`)

Host discovery is **indirect**: it lists targets and performs reverse DNS without sending probes to them.

### IPv6 scan (`-6`)

- More difficult and complicated
- Many tools **do not support IPv6**

### Service version discovery (`-sV`)

Helps attackers obtain information about **running services and their versions** on the target.

---

## 7. Nmap Scan Time Reduction

- Omit non-critical tests
- Optimize timing parameters
- Separate and optimize UDP scans
- Upgrade Nmap
- Execute concurrent Nmap instances
- Scan from a favorable network location
- Increase available bandwidth and CPU time

---

## 8. OS Discovery (Banner Grabbing / Fingerprinting)

### Active banner grabbing

Based on the principle that **each OS's IP stack responds uniquely to specially crafted TCP packets**.

### Passive banner grabbing

Instead of scanning the target, it **captures packets via sniffing** and studies telltale signs that reveal the OS.

**Methods:** banner grabbing from error messages · sniffing network traffic · banner grabbing from page extensions/page execution

### Fields examined

- **TTL**
- **TCP window size**
- **DF (Don't Fragment) bit**
- **TOS (Type of Service)**

🔎 Typical default TTL values: Linux/Unix ≈ **64**, Windows ≈ **128**, Cisco/network devices ≈ **255**.

### Why attackers do it

To identify the OS and determine **vulnerabilities and exploits** that might work for further attacks.

### How to do it

- Identify by **TTL**
- **Wireshark**
- **Nmap** (`-O`)
- **Unicornscan**
- **Nmap Script Engine** (`-sC`)
- **IPv6 fingerprinting**
- AI assistance with **sgpt**

---

## 9. Scanning Beyond IDS and Firewalls

| Technique | Key points |
|---|---|
| **SYN/FIN scanning using IP fragments** | Splits probe packets into small fragments so IDS/firewalls have difficulty reassembling and inspecting them (`-f`, `--mtu`). 🔎 Verify the book's wording ("avoid false..."). |
| **Source routing** | The IP options field stores a list of IP addresses the packet must travel through to its destination. |
| **Source port manipulation** | Use a trusted source port (e.g., 53 or 80) to slip past filters: `-g` or `--source-port`. |
| **IP address decoy** | Fake source IPs mixed with the real one, so the target can't tell which host is really scanning. |
| **IP address spoofing** | Altering packet headers to pretend to be a legitimate host. |
| **MAC address spoofing** | Pretending to be a legitimate host at layer 2; Nmap can do it with `--spoof-mac`. |
| **Custom packets** | Craft packets with tools such as **Colasoft Packet Builder** (or Hping3). |
| **Randomizing host order** | `--randomize-hosts` |
| **Sending bad checksums** | Bogus TCP/UDP checksums to evade certain firewall rule sets: `--badsum`. |
| **Proxy servers / chaining** | See next section. |

### IP address decoy

A fake source IP used during a scan to make it **harder to identify the real scanning machine**. To the target, the decoys and the real host all appear to be scanning.

```bash
# 10 random decoys
nmap -D RND:10 [target]

# Manually specified decoys (ME = your real IP position)
nmap -D decoy1,decoy2,decoy3,...,ME,... [target]
```

### IP address spoofing

A hijacking technique where the attacker alters packet headers and sends request packets to a target while **pretending to be a legitimate host**.

### Randomizing host order and bad checksums

- Randomize target order: `--randomize-hosts`
- Bogus checksums: `--badsum` (a real host drops them, but a firewall/IDS may respond, revealing its presence)

---

## 10. Proxies and Anonymizers

### Proxy server

An application that serves as an **intermediary** for connecting with other computers. Commonly used to **save bandwidth** (caching).

**How it works:** you request a web page, the proxy receives it, sends the request to the real server **on your behalf**, then returns the response to you.

### Why attackers use proxies

It is easier to attack a system than to **conceal the attack source**, so the main challenge is **hiding their identity** so they cannot be traced. Free proxy servers are readily available.

### Proxy chaining

Increases anonymity: **the more proxies in the chain, the greater the anonymity**.

### Proxy tools

- Proxy Switcher
- CyberGhost VPN
- Burp Suite
- Tor
- Hotspot Shield
- Proxifier
- IPRoyal Residential Proxy

### Anonymizers

An intermediate server between the user and a website that accesses the site on the user's behalf, making web surfing **untraceable**. It also lets users **bypass Internet censorship**.

**Uses:**

- Ensuring privacy
- Accessing government-restricted content
- Protection against online attacks
- **Bypassing IDS and firewall rules**

**Types:**

- Networked anonymizers
- Single-point anonymizers

**Anonymity tools / OSes:** Whonix · Tails

### Censorship circumvention tools

- AstrillVPN
- Tails (live OS routed through Tor)

---

## 11. Network Scanning Countermeasures

### Ping sweep countermeasures

DMZ · ACLs · NAT

### Port scanning countermeasures

IDS · NAT · VLANs

### Banner grabbing countermeasures

- Disable or change banners
- Hide file extensions from web pages
- Packet filtering
- IDS/IPS systems

### IP spoofing detection techniques

- **Direct TTL probes**
- **IP identification number**
- **TCP flow control method**

### IP spoofing countermeasures

- Avoid trust relationships
- Use firewalls and filtering (ACLs)
- Use **random ISNs** (initial sequence numbers)
- **Ingress** filtering
- **Egress** filtering
- Use encryption
- SYN flooding countermeasures

**Tool:** ExtraHop

---

## 12. Quick Recall Cheat Sheet

| Concept | Remember |
|---|---|
| Scan types | Port · Network · Vulnerability |
| Ping scan, no ports | `-sn` |
| Host discovery flags | `-PR` ARP · `-PU` UDP · `-PE` ICMP echo · `-PP` timestamp · `-PM` mask · `-PS` TCP SYN · `-PA` TCP ACK · `-PO` IP proto |
| TCP full / stealth | `-sT` / `-sS` |
| Inverse TCP scans | `-sX` Xmas (FIN+URG+PSH) · `-sF` FIN · `-sN` NULL · `-sM` Maimon (FIN/ACK) |
| Inverse scan responses | Closed = RST, open = no response |
| ACK scan | `-sA`, finds firewall filtering |
| Idle scan | `-sI`, spoofed zombie, IPID |
| UDP / SCTP | `-sU` · `-sY` INIT · `-sZ` COOKIE ECHO |
| Version / OS / scripts | `-sV` · `-O` · `-sC` |
| Evasion flags | `-D` decoy · `-g` source port · `--spoof-mac` · `--randomize-hosts` · `--badsum` · `-f` fragments |
| Banner fingerprint fields | TTL · window size · DF bit · TOS |
| Anonymity | Proxy chaining · Anonymizers · Tor · Whonix · Tails |
| Spoofing countermeasures | Ingress/egress filtering · random ISN · encryption · avoid trust relationships |
