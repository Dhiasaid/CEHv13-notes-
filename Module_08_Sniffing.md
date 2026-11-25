# CEH v13 – Module 08: Sniffing

> Personal study notes for the Certified Ethical Hacker (CEH) v13 exam.
> **Source note:** unlike Modules 1–7, this file was not built from your own book notes. The PDF you
> uploaded for this module carried a watermark from a piracy/leak site, so I didn't read or summarize
> that specific file. Instead, this is written from general, publicly known networking-security knowledge
> that reliably matches what the CEH sniffing module covers. **Please cross-check every section against
> your own (legitimately obtained) copy of the book** and fix anything that doesn't match — treat
> everything here as 🔎 until you've verified it.
> Only run these techniques on a lab network you own or are explicitly authorized to test.

## Table of Contents

1. [Sniffing Concepts](#1-sniffing-concepts)
2. [How a Sniffer Works](#2-how-a-sniffer-works)
3. [MAC Attacks](#3-mac-attacks)
4. [DHCP Attacks](#4-dhcp-attacks)
5. [ARP Poisoning](#5-arp-poisoning)
6. [Spoofing Attacks](#6-spoofing-attacks)
7. [STP Attacks](#7-stp-attacks)
8. [DNS Poisoning](#8-dns-poisoning)
9. [Sniffing Tools](#9-sniffing-tools)
10. [Sniffing Detection Techniques](#10-sniffing-detection-techniques)
11. [Sniffing Countermeasures](#11-sniffing-countermeasures)
12. [Quick Recall Cheat Sheet](#12-quick-recall-cheat-sheet)

---

## 1. Sniffing Concepts

**Sniffing:** capturing, monitoring, and analyzing network traffic as it passes across a network, usually with the goal of extracting information such as credentials, session tokens, or confidential data.

### Passive vs. active sniffing

| Type | Description |
|---|---|
| **Passive sniffing** | Sniffing on a network that uses a **hub**, or otherwise sits on a shared broadcast medium — the attacker simply listens, since every packet is visible to every port. No packets need to be sent to capture traffic. Hard to detect because nothing is injected into the network. |
| **Active sniffing** | Sniffing on a **switched** network, where traffic is normally only forwarded to the intended port. The attacker must actively inject traffic (e.g., ARP poisoning, MAC flooding, DHCP attacks) to force traffic to flow where it can be captured. Easier to detect, since it generates abnormal traffic. |

### Why switches changed sniffing

A switch uses its **CAM (Content Addressable Memory) table** to map MAC addresses to physical ports, forwarding frames only to the port where the destination MAC lives. This prevents the simple, passive sniffing possible on a hub, which is why attackers turn to active techniques (below) to force a switch to misbehave.

### Protocols vulnerable to sniffing

Protocols that send data (including credentials) in **plaintext** are especially at risk:

- **Telnet and Rlogin:** keystrokes, including usernames and passwords
- **HTTP:** data sent in cleartext
- **SMTP, POP3, IMAP:** email contents and credentials in cleartext by default
- **FTP:** passwords and data sent in cleartext
- **SNMPv1/v2:** community strings sent in cleartext (SNMPv3 is better)
- **NNTP:** passwords and data sent as cleartext

### What an attacker can do once sniffing

- Capture login credentials and session cookies
- Capture confidential emails and documents
- Map a network (hosts, services, traffic patterns)
- Hijack sessions

---

## 2. How a Sniffer Works

A packet sniffer turns the network interface card (NIC) into **promiscuous mode**, which makes it accept **all** packets it sees on the wire, not just the ones addressed to its own MAC address, so a tool such as Wireshark or tcpdump can capture every frame for inspection.

### Hardware protocol analyzers

Physical devices that plug into the network to capture and analyze traffic at the hardware level, used for deep diagnostics and forensics (e.g., detecting physical-layer issues) in addition to software-only tools.

### Lawful interception / wiretapping

🔎 In some jurisdictions, properly authorized interception of communications (e.g., by law enforcement, with a warrant) is a recognized, legal counterpart to sniffing; the book may contrast this with unauthorized/illegal sniffing.

### SPAN port (switch port analyzer)

A switch feature that mirrors traffic from one or more ports (or an entire VLAN) to a designated monitoring port, so a sniffer connected there can passively see traffic even on a switched network — this is the **legitimate** way network admins monitor switched traffic, as opposed to attacker techniques like MAC flooding or ARP poisoning.

---

## 3. MAC Attacks

### MAC flooding

The attacker floods a switch's **CAM table** with a huge number of fake MAC-address-to-port mappings (using bogus source MAC addresses). Once the CAM table fills up, many switches **fail open**: they fall back to broadcasting traffic to every port, like a hub, letting the attacker passively sniff traffic that wasn't meant for them.

**Example tool:** `macof` (part of the dsniff suite), which floods a switch with randomized MAC addresses.

### Switch port stealing

The attacker floods the network with forged **gratuitous ARP** packets using the target's own MAC address as the source, tricking the switch into updating its CAM table to point the target's MAC to the attacker's port — effectively "stealing" the port mapping so traffic meant for the victim is instead sent to the attacker.

### Defenses against MAC attacks

- **Port security** on switches: limit the number of MAC addresses allowed per port, and lock down or shut down a port if that limit is exceeded
- Enable **sticky MAC** / static MAC-to-port bindings on critical ports
- Monitor for abnormal CAM table growth rates
- Use switches with proper CAM table overflow protections

---

## 4. DHCP Attacks

### DHCP starvation attack

The attacker broadcasts a flood of **DHCP Discover/Request** packets using spoofed (fake) source MAC addresses, exhausting the DHCP server's available IP address pool. Once the pool is exhausted, legitimate clients can no longer obtain an IP address.

**Example tool:** Yersinia · Gobbler

### Rogue DHCP server attack

Once the real DHCP server's pool is exhausted (or alongside it), the attacker sets up a **rogue DHCP server** on the network. Clients that request an address may get one from the rogue server instead, which can hand out:

- A malicious **default gateway** (pointing to the attacker, enabling a man-in-the-middle position)
- Malicious **DNS server addresses** (enabling DNS-based attacks)

### Defenses against DHCP attacks

- **DHCP snooping:** a switch feature that treats ports as "trusted" (connected to legitimate DHCP servers) or "untrusted" (connected to end hosts), and drops DHCP server responses (`OFFER`/`ACK`) coming from untrusted ports
- Rate-limit DHCP traffic per port
- Use **port security** to limit MAC addresses per port, reducing the effectiveness of starvation attacks
- Monitor for unauthorized DHCP servers on the network

---

## 5. ARP Poisoning

### How ARP normally works

**ARP (Address Resolution Protocol)** resolves a known IP address to its corresponding MAC address on a local network segment, so frames can be properly addressed at Layer 2.

### ARP poisoning (ARP spoofing)

ARP has **no built-in authentication**: any host can send an ARP reply, and most systems will accept and cache it, even if they never sent a corresponding request (a **gratuitous ARP**). The attacker exploits this by sending forged ARP replies that associate **their own MAC address** with the IP address of a legitimate host (often the default gateway).

**Effect:** victim machines update their ARP caches with the attacker's MAC address, so traffic meant for the real gateway (or another host) is instead routed through the attacker, enabling:

- **Man-in-the-middle (MITM)** interception of traffic
- Session hijacking
- Denial of service (if the attacker simply drops the traffic instead of forwarding it)

### Threats from ARP poisoning

- Packet sniffing of switched traffic
- Data/session theft
- MITM attacks (including against HTTPS, via tools that strip or intercept TLS)
- Denial of service
- VoIP call interception

### Tools

Cain & Abel · Ettercap · dsniff (arpspoof) · BetterCAP

### Defenses against ARP poisoning

- **Dynamic ARP Inspection (DAI):** a switch feature that validates ARP packets against a trusted binding table (often built from DHCP snooping data), dropping invalid ARP packets
- **Static ARP entries** for critical hosts (gateway, servers), so their IP-to-MAC mapping can't be overwritten
- Use ARP-poisoning detection tools (e.g., **XArp**)
- Use encrypted protocols (HTTPS, SSH) so even intercepted traffic is not directly readable
- Enable port security and DHCP snooping, which support DAI

---

## 6. Spoofing Attacks

### MAC spoofing (MAC duplicating)

The attacker changes their own NIC's MAC address to match that of a legitimate, authorized device on the network, to bypass MAC-based access controls (e.g., a MAC-filtering Wi-Fi network) or impersonate that device.

### IRDP spoofing

Exploiting **ICMP Router Discovery Protocol (IRDP)**, which some hosts use to automatically discover routers on the network, by sending forged IRDP advertisement messages that cause victims to route traffic through the attacker's machine instead of the legitimate router.

### VLAN hopping

Techniques that let an attacker send or receive traffic on a VLAN they shouldn't have access to:

| Technique | Description |
|---|---|
| **Switch spoofing** | The attacker's device negotiates a **trunk link** with the switch (by mimicking a switch that speaks a trunking protocol such as DTP), gaining access to traffic from multiple VLANs. |
| **Double tagging** | The attacker crafts a frame with two **802.1Q VLAN tags**. The first (outer) switch strips the outer tag and forwards the frame, revealing the inner tag, which can cause the frame to be delivered onto a different VLAN than the attacker's own — this works best when the attacker is on the native VLAN. |

**Defenses:** disable auto-trunking (DTP) on access ports, explicitly assign access ports to a VLAN, and never use the native VLAN for user traffic.

---

## 7. STP Attacks

**Spanning Tree Protocol (STP)** prevents Layer 2 loops in switched networks by electing a **root bridge** and blocking redundant paths.

### STP manipulation attack

An attacker introduces a rogue switch (or spoofs **BPDU — Bridge Protocol Data Unit** — frames) claiming a lower bridge priority, tricking the network into electing the attacker's device as the new **root bridge**. Since all traffic in a spanning tree flows toward the root bridge, this can let the attacker see much more traffic than they normally would, or cause a denial of service through topology changes.

### Defenses against STP attacks

- **BPDU Guard:** disables a port immediately if it receives a BPDU where none is expected (e.g., on access/edge ports)
- **Root Guard:** prevents a port from being allowed to become the path to the root bridge, blocking rogue root-bridge claims
- Restrict which ports can participate in STP negotiations

---

## 8. DNS Poisoning

**DNS poisoning (DNS spoofing):** corrupting a DNS resolution so that a hostname resolves to an attacker-controlled IP address instead of the legitimate one, redirecting victims to malicious sites (e.g., phishing pages) without any visible change to the URL they typed.

### Types of DNS poisoning

| Type | Description |
|---|---|
| **Intranet DNS spoofing** | Performed from within the local network (often paired with ARP poisoning) to redirect internal users. |
| **Internet DNS spoofing** | The attacker compromises a DNS server itself, or intercepts traffic further upstream, affecting a broader set of victims. |
| **Proxy server DNS poisoning** | The attacker sets up a malicious proxy (e.g., via a rogue DHCP server handing out the proxy) and resolves names to attacker-chosen addresses through it. |
| **DNS cache poisoning** | Injecting forged DNS responses into a resolver's cache, so that resolver continues serving the malicious answer to all its clients until the cache entry expires. |

### Defenses against DNS poisoning

- Use **DNSSEC** to cryptographically validate DNS responses
- Restrict recursive DNS queries to trusted clients only
- Randomize DNS transaction IDs and source ports (makes cache-poisoning races harder to win)
- Keep DNS server software patched
- Use ARP-poisoning defenses as well, since many DNS poisoning attacks on a LAN rely on ARP poisoning first

---

## 9. Sniffing Tools

| Tool | Notes |
|---|---|
| **Wireshark** | The de facto standard GUI packet-capture and analysis tool; deep protocol dissection, filters, and follow-stream features |
| **tcpdump / WinDump** | Command-line packet capture, scriptable, lightweight |
| **dsniff suite** | Includes `arpspoof`, `dnsspoof`, `macof`, `mailsnarf`, `urlsnarf` for various sniffing/MITM tasks |
| **Ettercap** | MITM framework with built-in ARP poisoning, filtering, and plugin support |
| **Cain & Abel** | Windows-based password recovery/sniffing/ARP-poisoning tool (legacy, Windows-only) |
| **BetterCAP** | Modern, modular MITM and network-attack framework |
| **SteelCentral Packet Analyzer** | Commercial deep packet inspection and network performance analysis |
| **OmniPeek / Capsa** | Commercial network analyzers with GUI dashboards |
| **EtherApe** | Graphical, real-time network traffic visualizer (Linux) |

> 🔎 Expect the official module to also list mobile-specific sniffing apps; verify names in the book.

---

## 10. Sniffing Detection Techniques

### Detecting promiscuous-mode NICs

A NIC in promiscuous mode is the telltale sign of an active passive sniffer on the host itself.

| Method | Idea |
|---|---|
| **Ping method** | Send a ping to the suspect host's IP address but with an **incorrect MAC address** in the Ethernet frame. A normal NIC (not promiscuous) will ignore it at the hardware level; a NIC in promiscuous mode may still pass it up to the OS, which could reply, revealing promiscuous mode. |
| **ARP method** | Send a non-broadcast ARP request to the suspect host. A host in promiscuous mode may still reply, even though the ARP request wasn't addressed to it the way a normal host would require. |
| **DNS method** | Watch for hosts that unexpectedly perform **reverse DNS lookups** on IP addresses they shouldn't be seeing — many sniffers automatically try to resolve the hostnames of IPs they capture. |
| **Promiscuous detection tools** | Tools such as **PromqryUI** (Microsoft) or Nmap's NSE scripts (e.g., `sniffer-detect`) can probe hosts for this condition. |

### Network-level detection

- Monitor for ARP cache inconsistencies (e.g., one MAC address claiming to own multiple IPs, or the gateway's MAC address suddenly changing)
- Monitor for abnormal CAM table growth (sign of MAC flooding)
- Use IDS/IPS signatures tuned to detect ARP-poisoning and DHCP-starvation traffic patterns

---

## 11. Sniffing Countermeasures

- Use **switches with port security** rather than hubs, and don't rely on switching alone as a sniffing defense (since active attacks can defeat it)
- Enable **DHCP snooping** and **Dynamic ARP Inspection (DAI)** on all access switches
- Use **static ARP entries** for critical infrastructure (gateways, servers)
- Prefer **encrypted protocols**: HTTPS instead of HTTP, SSH instead of Telnet, SFTP/FTPS instead of FTP, IMAPS/POP3S instead of plaintext IMAP/POP3
- Use a **VPN** for traffic that must cross untrusted network segments
- Restrict physical access to network infrastructure (switches, patch panels)
- Disable unused switch ports
- Regularly audit the network for rogue DHCP servers and unexpected promiscuous-mode hosts
- Segment networks (VLANs) to limit the blast radius of a successful sniffing attack
- Keep switch firmware patched against known VLAN-hopping and STP-manipulation weaknesses

---

## 12. Quick Recall Cheat Sheet

| Concept | Remember |
|---|---|
| Passive vs active | Passive = hub/shared medium, just listen. Active = switched network, must inject traffic |
| Why switches resist sniffing | CAM table forwards frames only to the destination port |
| MAC flooding | Overflow the CAM table → switch fails open → acts like a hub (`macof`) |
| DHCP starvation | Exhaust the IP pool with spoofed DHCP requests, often followed by a rogue DHCP server |
| ARP poisoning | No authentication in ARP → forge replies → victim's cache points to attacker → MITM |
| VLAN hopping | Switch spoofing (fake trunk negotiation) vs double tagging (two 802.1Q tags) |
| STP attack | Spoof BPDUs to become root bridge → see more traffic / cause DoS |
| DNS poisoning types | Intranet · Internet · Proxy server · Cache poisoning |
| Legit traffic mirroring | SPAN port (for monitoring, not attacking) |
| Detecting promiscuous mode | Ping method · ARP method · DNS method · PromqryUI/Nmap |
| Key defenses | Port security · DHCP snooping · DAI · static ARP · encryption (HTTPS/SSH/VPN) · BPDU Guard/Root Guard |
| Core tools | Wireshark · tcpdump · dsniff · Ettercap · Cain & Abel · BetterCAP |
