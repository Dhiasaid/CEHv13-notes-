# CEH v13 - Module 08: Sniffing - Practice Questions

> Exam domain: 4. Network and Perimeter Hacking (24%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M08-Q01.** Which NIC mode lets a sniffer capture all frames on a segment?

- A) Half-duplex mode
- B) Loopback mode
- C) Promiscuous mode
- D) Monitor-off mode

**M08-Q02.** Why is sniffing on a switched network harder than on a hub?

- A) Switches block ICMP
- B) Switches use TTL filtering
- C) Switches encrypt traffic
- D) The switch's CAM table forwards frames only to the destination port

**M08-Q03.** What happens when a switch's CAM table is flooded using macof?

- A) The switch shuts down
- B) All traffic is encrypted
- C) The switch fails open and behaves like a hub
- D) The switch drops all frames

**M08-Q04.** What does a DHCP starvation attack do?

- A) Exhausts the DHCP address pool with spoofed requests
- B) Poisons ARP caches
- C) Floods the CAM table
- D) Spoofs BPDUs

**M08-Q05.** Which switch feature defends against rogue DHCP servers?

- A) VLAN trunking
- B) Spanning tree
- C) DHCP snooping
- D) Port mirroring

**M08-Q06.** Which switch feature validates ARP packets to stop ARP poisoning?

- A) BPDU Guard
- B) Root Guard
- C) Dynamic ARP Inspection (DAI)
- D) Port mirroring

**M08-Q07.** What does port security do?

- A) Limits which and how many MAC addresses can use a switch port
- B) Blocks IPv6
- C) Encrypts the port traffic
- D) Mirrors all traffic

**M08-Q08.** Which VLAN hopping technique inserts two 802.1Q tags?

- A) STP root takeover
- B) Double tagging
- C) ARP poisoning
- D) Switch spoofing

**M08-Q09.** Which feature helps stop an attacker from becoming the root bridge with spoofed BPDUs?

- A) DHCP snooping
- B) Port security
- C) DAI
- D) BPDU Guard / Root Guard

**M08-Q10.** What is a SPAN port used for?

- A) Blocking ARP
- B) Legitimate traffic mirroring for monitoring
- C) Encrypting VLANs
- D) Routing between VLANs

**M08-Q11.** An attacker uses a rogue AP for MITM and injects HTML into HTTP connections. Which tool did they most likely use?

- A) Hydra
- B) Nikto
- C) Nmap
- D) Ettercap

**M08-Q12.** Which Wireshark display filter shows traffic to or from 192.168.1.10?

- A) ip == 192.168.1.10
- B) ip.addr == 192.168.1.10
- C) src = 192.168.1.10
- D) host 192.168.1.10

**M08-Q13.** Which suite is known for sniffing passwords and includes tools such as dsniff and arpspoof?

- A) Burp Suite
- B) dsniff
- C) OpenVAS
- D) Aircrack-ng

**M08-Q14.** Which technique encrypts traffic to defeat sniffing?

- A) Using HTTPS, SSH and VPNs
- B) Using static IP addresses
- C) Disabling DHCP
- D) Using Telnet and FTP

**M08-Q15.** Which is a type of DNS poisoning listed in the course?

- A) Proxy server DNS poisoning
- B) Kernel DNS poisoning
- C) VLAN DNS poisoning
- D) Port DNS poisoning


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M08-Q01 | **C** | In promiscuous mode the NIC passes all frames to the OS. |
| M08-Q02 | **D** | Hubs broadcast to all ports; switches do not. |
| M08-Q03 | **C** | That lets an attacker sniff traffic from other ports. |
| M08-Q04 | **A** | It is often followed by a rogue DHCP server. |
| M08-Q05 | **C** | Only trusted ports may send DHCP offers. |
| M08-Q06 | **C** | DAI checks ARP packets against the DHCP snooping binding table. |
| M08-Q07 | **A** | It mitigates MAC flooding and spoofing. |
| M08-Q08 | **B** | Switch spoofing instead imitates a trunk port. |
| M08-Q09 | **D** | These STP protection features reject unexpected BPDUs. |
| M08-Q10 | **B** | SPAN copies traffic from one port to a monitoring port. |
| M08-Q11 | **D** | 📌 Ettercap supports MITM attacks and content filters that can modify traffic. |
| M08-Q12 | **B** | 'host x' is a capture filter (BPF), not a display filter. |
| M08-Q13 | **B** | dsniff is a classic password sniffing and MITM toolset. |
| M08-Q14 | **A** | Encryption makes captured data unreadable. |
| M08-Q15 | **A** | Types: intranet, internet, proxy server, and DNS cache poisoning. |
