# CEH v13 - Module 12: Evading IDS, Firewalls, and Honeypots - Practice Questions

> Exam domain: 4. Network and Perimeter Hacking (24%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M12-Q01.** Which system sits inline and can actively block malicious traffic?

- A) NIDS in promiscuous mode
- B) Honeypot
- C) IPS
- D) IDS

**M12-Q02.** Session splicing sends an attack across many small packets. Which tool can perform it?

- A) Nessus
- B) Wireshark
- C) Aircrack-ng
- D) Whisker

**M12-Q03.** Why does session splicing evade some IDS?

- A) It changes the MAC address
- B) It encrypts the payload
- C) The attack signature is split across packets and never appears in a single one
- D) It uses a different port

**M12-Q04.** A host answers connections but advertises a TCP window size of zero. What does that suggest?

- A) A stateful firewall
- B) A Layer 4 tar pit such as LaBrea
- C) A Windows server
- D) A load balancer

**M12-Q05.** Which clue suggests a honeypot running in VMware?

- A) A TTL of 255
- B) A network card MAC address with a VMware OUI
- C) An open port 3389
- D) A closed port 80

**M12-Q06.** HoneyBOT is what type of honeypot?

- A) A medium-interaction honeypot for Windows
- B) A hardware honeypot
- C) A pure honeypot
- D) A database honeypot

**M12-Q07.** Which interaction level of honeypot carries the highest risk but gives the most information?

- A) Low-interaction
- B) Medium-interaction
- C) High-interaction
- D) Emulated-only

**M12-Q08.** Which firewall type validates TCP handshakes at the session layer?

- A) Next-generation firewall
- B) Application-level proxy
- C) Packet-filtering firewall
- D) Circuit-level gateway

**M12-Q09.** Which firewall tracks connection state and combines packet filtering with application inspection?

- A) Stateful multilayer inspection firewall
- B) NAT device
- C) Circuit-level gateway
- D) Packet-filtering router

**M12-Q10.** What is a screened subnet (DMZ)?

- A) A VPN tunnel
- B) A buffer zone between the internet and the internal network for public services
- C) A honeypot network
- D) A VLAN for printers

**M12-Q11.** Why can firewalls rarely block banner grabbing?

- A) It uses encrypted payloads
- B) It runs over ICMP
- C) It uses spoofed MAC addresses
- D) It uses a legitimate, allowed connection to the service

**M12-Q12.** DNS tunneling hides data inside which kind of traffic?

- A) ARP requests
- B) DHCP leases
- C) DNS queries and responses on port 53
- D) NTP packets

**M12-Q13.** Which countermeasure helps against fragmentation-based IDS evasion?

- A) Use bigger MTU only
- B) Reassemble fragments and normalize traffic before inspection
- C) Allow overlapping fragments
- D) Disable the IDS

**M12-Q14.** Which open-source tool uses rules made of action, protocol, addresses, ports and options?

- A) Snort
- B) Responder
- C) Hashcat
- D) Maltego

**M12-Q15.** Which IDS method can detect previously unknown attacks by comparing behavior to a baseline?

- A) Anomaly detection
- B) Port mirroring
- C) Banner grabbing
- D) Signature recognition


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M12-Q01 | **C** | An IDS only detects and alerts; an IPS prevents. |
| M12-Q02 | **D** | 📌 Whisker (a CGI scanner) supports session splicing to evade IDS. |
| M12-Q03 | **C** | An IDS that does not reassemble the stream misses the signature. |
| M12-Q04 | **B** | Tar pits trap scanners by keeping connections stalled. |
| M12-Q05 | **B** | VMware virtual NICs use known MAC address prefixes. |
| M12-Q06 | **A** | Cowrie is another example (SSH/Telnet). |
| M12-Q07 | **C** | High-interaction honeypots run real operating systems and services. |
| M12-Q08 | **D** | It does not inspect the payload. |
| M12-Q09 | **A** | It is the most common modern firewall design. |
| M12-Q10 | **B** | Web, mail and DNS servers are often placed there. |
| M12-Q11 | **D** | The connection looks like a normal client request. |
| M12-Q12 | **C** | Tools: iodine and dnscat2. |
| M12-Q13 | **B** | A traffic normalizer removes ambiguity. |
| M12-Q14 | **A** | Snort is an IDS/IPS with a rule language. |
| M12-Q15 | **A** | Signature-based IDS only recognizes known patterns. |
