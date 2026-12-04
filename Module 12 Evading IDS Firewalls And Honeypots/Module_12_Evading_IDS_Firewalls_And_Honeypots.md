# CEH Module 12 — Evading IDS, Firewalls, and Honeypots

*Study summary of the EC-Council official curriculum (115 slides). The source was image-only and read via OCR, so verify critical details against the original.*

---

## 1. IDS, IPS, and Firewall Concepts

### Intrusion Detection System (IDS)
- Monitors inbound/outbound traffic and **alerts** security staff. It is **passive** (detects, does not block).
- **Detection methods**
  - **Signature recognition (misuse detection):** matches traffic against known attack patterns. Good for known attacks; can cause false positives; misses new attacks.
  - **Anomaly detection:** compares behavior to a baseline of "normal".
  - **Protocol anomaly detection:** flags deviations from protocol specifications (unusual structure, sequence, timing).
- **Types**
  - **NIDS** (network-based): sensor in promiscuous mode, inspects network traffic.
  - **HIDS** (host-based): analyzes the behavior of a single system.

### General Indications of Intrusion
| Area | Signs |
|---|---|
| File system | New/unknown files, modified or deleted files, changed attributes |
| Network | Bandwidth spikes, repeated service probes, repeated remote logins, connections from outside the expected range, unusual outbound traffic, unexpected firewall/config changes, sudden log floods |
| System | Short/incomplete/missing logs, wrong log permissions, slow performance, crashes |

### Intrusion Prevention System (IPS)
- **Active** IDS placed **inline** between source and destination.
- Detects **and blocks**: drops malicious packets, filters traffic, logs activity, generates alerts.
- Types: **host-based** and **network-based**.
- Advantage over IDS: can block/stop illegal packets and prevent direct attacks.

### Firewalls
**Architectures**
- **Bastion host:** hardened host exposed to the internet, typically with a public and a private interface.
- **Screened subnet / DMZ:** buffer zone between the internet and the internal network; hosts public-facing services (web, mail, FTP).
- **Multi-homed firewall:** multiple NICs connecting separate network segments.

**By configuration**
- **Network-based** (perimeter appliance, e.g., Cisco ASA, FortiGate)
- **Host-based** (software on a single system, e.g., Microsoft Defender Firewall)

**By working mechanism**
| Type | Layer / Key idea |
|---|---|
| Packet filtering | Network/Transport. Checks IP, port, protocol against rules. Fast, shallow |
| Circuit-level gateway | Session layer. Validates TCP handshakes/sessions |
| Application-level firewall | Application layer. Inspects content |
| Stateful multilayer inspection | Tracks connection state; combines packet filtering and application filtering; can do deep packet inspection |
| Application proxy | Acts as an intermediary for specific services (e.g., FTP proxy allows only FTP) |
| NAT | Hides internal addressing; maps internal to external addresses |
| VPN | Encapsulation and encryption over untrusted networks |
| NGFW | Deep packet inspection, application awareness, integrated IPS, threat intelligence. Can add latency |

**Firewall limitations**
- Cannot stop **insider attacks** or **social engineering**
- Cannot stop attacks from **already-infected devices** that join the network
- Weak against **zero-days**
- Cannot inspect **tunneled traffic**
- Cannot fix a **faulty design/configuration**
- Not a replacement for **antivirus**
- Can be a **bottleneck / single point of failure**

### Tools
- **IDS/IPS & rule tools:** Snort (rule structure: action, protocol, IPs, ports, direction operator, options), YARA (malware rules), Trellix IPS
- **Firewalls:** Cisco Secure Firewall ASA, Palo Alto, FortiGate, Check Point, Juniper, pfSense, IPFire, SonicWall, Sophos, WatchGuard, ZoneAlarm, Comodo

---

## 2. Evasion Techniques (Overview)

### IDS/Firewall evasion categories
| Category | Techniques |
|---|---|
| Recon / identification | Port scanning, firewalking, banner grabbing (a firewall doesn't block it because the connection looks legitimate) |
| Address-based | IP address spoofing, source routing, using an IP instead of a URL, anonymous surfing sites, proxy servers |
| Fragmentation | Tiny fragments |
| Tunneling | ICMP, ACK, HTTP, SSH, DNS tunneling (tools: HTTPort/HTTHost; iodine and dnscat2 for DNS over port 53) |
| Application layer | XSS, obfuscation, HTML smuggling |
| Other | Through external systems, man-in-the-middle, through content |

### IDS-specific evasion
- Insertion attack, evasion attack, DoS against the IDS
- Obfuscation and Unicode evasion
- False-positive generation (flooding the IDS with noise)
- Session splicing and fragmentation attacks
- TTL attacks
- Invalid RST packets
- Urgency flag abuse
- Polymorphic shellcode and ASCII shellcode
- Application-layer attacks
- Desynchronization
- **Domain Generation Algorithms (DGAs):**
  - *Character-based:* random letters/numbers
  - *PRNG-based:* seeded sequences (often date/time)
  - *Dictionary-based:* word combinations that look readable
  - *High-collision:* mimic real domains and popular TLDs

### NAC evasion
- **VLAN hopping**
- **Using a pre-authenticated device**

### Endpoint security (EDR/AV) evasion
- Ghostwriting, abusing application whitelisting, dechaining macros
- Hosting phishing sites, passing encoded commands, shellcode encryption
- Fast-flux DNS, timing-based evasion
- Signed binary proxy execution
- Thread call-stack spoofing
- **AMSI** (Antimalware Scan Interface) bypass
- Script-based techniques (VBScript, persistence mechanisms)

---

## 3. Honeypots

**Definition:** decoy systems that lure attackers so defenders can log their tools, tactics, and techniques (TTPs) and get early warning.

### Classification by interaction level
| Level | Notes |
|---|---|
| Low-interaction | Emulates a few services; limited info; low risk |
| Medium-interaction | Emulates more of the OS/services |
| High-interaction | Real OS and services; most info, highest risk |
| Pure honeypot | Full production-like system |

### Classification by deployment
- **Production honeypots:** inside the production network; limited information; find internal flaws and attackers
- **Research honeypots:** gather detailed attacker information for study

### Classification by purpose
- **Database honeypots:** fake vulnerable databases (SQL injection, enumeration)
- **Spam honeypots:** open mail relays/proxies to catch spammers
- **Email honeypots (email traps):** fake addresses to attract malicious mail
- **Spider honeypots:** target web crawlers
- **Malware honeypots:** attract malware samples

### Tools
HoneyBOT (medium-interaction, Windows), Cowrie (SSH/Telnet), Blumira, Nerowarm, Valhala

### How attackers detect honeypots
1. **Fingerprinting running services** (e.g., with Nmap): discrepancies between claimed and actual behavior
2. **Response time analysis:** honeypots are often slower or inconsistent due to logging
3. **Unexpected open ports:** more open ports than a normal server
4. **System configuration and metadata:** default settings, banners, inconsistencies
5. **Tar pits**
   - *Layer 4 (e.g., LaBrea):* TCP window size reduced to **zero** while it keeps acknowledging packets
   - *Layer 2:* responses from a special "black-hole" MAC (`0:0:f:ff:ff:ff`); detectable via ARP responses
6. **Honeypots on VMware:** identified by the VMware MAC address prefix (IEEE OUI)

---

## 4. Countermeasures

### Against IDS evasion
- Shut down switch ports tied to known attack hosts
- Analyze ambiguous traffic in depth
- Terminate malicious sessions with TCP **FIN or RST**
- Watch for non-zero **NOP opcodes** (polymorphic shellcode)
- Use a **traffic normalizer** to remove ambiguity before the IDS sees traffic
- Ensure the IDS **reassembles fragments** and handles **overlapping fragments**
- Deploy the IDS after analyzing topology, traffic, and number of hosts
- Block ICMP TTL-expired packets at the external interface
- Harden routers/modems; define DNS servers for client resolvers
- Train users; patch systems and network devices

### Against firewall evasion
- Filter known intruder IPs
- **Default-deny** rule set; allow only required services
- Run firewall services under a **dedicated user**, not admin/root
- Use a protected **remote syslog server**; review logs regularly
- Disable FTP by default
- Review inbound/outbound rules; run regular risk queries on rules
- Control who can change the configuration; document changes
- Control **physical access**; back up rule sets and configs

### Against NAC and endpoint evasion
- **Zero-trust** approach
- **MFA**, **RBAC**, **least privilege**
- **Network segmentation** and **VLANs**
- **MAC address filtering**
- **Application whitelisting** and **code-signing**
- **Sandboxing** suspicious files
- **SIEM** integration and log centralization
- Signature-less detection (anomaly detection, AI)
- Layered defense: firewall + IDS + IPS
- Decoys / honeypots
- Regular audits, vulnerability assessments, and penetration tests
- ASLR, DEP, and regular OS/application/firmware patching

---

## 5. Exam Quick-Recall

- **IDS** = passive, detects. **IPS** = active, inline, prevents.
- Know each firewall type and its **OSI layer**.
- **Banner grabbing** isn't blocked by firewalls because it looks like a legitimate connection.
- **Tunneling types:** ICMP, ACK, HTTP, SSH, DNS (DNS uses port 53).
- **DGA types:** character, PRNG, dictionary, high-collision.
- **Tar pit tells:** zero TCP window (Layer 4); black-hole MAC (Layer 2).
- **Honeypot tells:** slow responses, odd open ports, service mismatches, VMware MAC.
- **Core defenses:** normalize and reassemble traffic, default-deny, least privilege, segmentation, layered defense, and monitoring with SIEM.
