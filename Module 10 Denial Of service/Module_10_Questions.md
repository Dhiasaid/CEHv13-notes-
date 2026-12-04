# CEH v13 - Module 10: Denial-of-Service - Practice Questions

> Exam domain: 4. Network and Perimeter Hacking (24%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M10-Q01.** What distinguishes a DDoS attack from a DoS attack?

- A) It needs physical access
- B) It only uses ICMP
- C) It uses many compromised systems (a botnet)
- D) It only targets DNS

**M10-Q02.** What is the best defense against SYN flood attacks?

- A) Opening more ports
- B) Using UDP instead
- C) Disabling ICMP
- D) SYN cookies

**M10-Q03.** In a smurf attack, what does the attacker send?

- A) TCP SYN packets with large windows
- B) ICMP echo requests to a broadcast address with a spoofed victim source
- C) Slow HTTP headers
- D) Oversized UDP packets

**M10-Q04.** What is a ping of death?

- A) Spoofing DNS replies
- B) Flooding with SYN packets
- C) Sending an oversized or malformed ICMP packet that crashes the target
- D) Sending slow HTTP requests

**M10-Q05.** What does Slowloris do?

- A) Keeps many connections open by sending partial HTTP headers slowly
- B) Floods UDP port 53
- C) Sends oversized ICMP packets
- D) Poisons ARP caches

**M10-Q06.** Which attack exploits public NTP servers to amplify traffic towards a victim?

- A) Smurf attack
- B) NTP amplification
- C) Teardrop attack
- D) Fraggle attack

**M10-Q07.** Volumetric attacks are measured in which unit?

- A) Connections per hour
- B) Bits per second (bps)
- C) Packets per second
- D) Requests per second

**M10-Q08.** Many internal hosts are sending data to a single blacklisted public IP. What kind of attack is happening?

- A) ARP poisoning
- B) Rainbow table attack
- C) Botnet activity (the internal hosts are compromised)
- D) Smurf attack

**M10-Q09.** What is PDoS (phlashing)?

- A) An attack that permanently damages hardware through malicious firmware
- B) A temporary SYN flood
- C) A zero-day worm
- D) A DNS amplification attack

**M10-Q10.** What are reflectors in a DRDoS attack?

- A) Innocent servers that send their replies to the spoofed victim
- B) Compromised zombies
- C) The victim's firewalls
- D) The attacker's command servers

**M10-Q11.** What does black hole filtering do?

- A) Load balances requests
- B) Mirrors traffic to an IDS
- C) Encrypts all traffic
- D) Drops traffic matching a route (such as attack traffic) before it reaches the target

**M10-Q12.** Which RFC describes ingress filtering to block spoofed source addresses?

- A) RFC 2616
- B) RFC 3704
- C) RFC 1918
- D) RFC 791

**M10-Q13.** What does the TCP SACK panic vulnerability cause?

- A) An ARP storm
- B) A password leak
- C) A DNS cache poison
- D) A kernel panic through a crafted low-MSS and SACK sequence

**M10-Q14.** Which vulnerability (CVE-2023-44487) abuses HTTP/2 stream cancellation for DDoS?

- A) Shellshock
- B) Heartbleed
- C) HTTP/2 Rapid Reset
- D) EternalBlue

**M10-Q15.** What are the two TCP Intercept modes on a Cisco router?

- A) Intercept mode and watch mode
- B) Active mode and passive mode
- C) Strict mode and loose mode
- D) Block mode and allow mode


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M10-Q01 | **C** | DoS has a single source; DDoS is distributed. |
| M10-Q02 | **D** | SYN cookies avoid allocating state until the handshake completes. |
| M10-Q03 | **B** | Every host on the broadcast network replies to the victim. |
| M10-Q04 | **C** | Older systems crashed when reassembling oversized packets. |
| M10-Q05 | **A** | It exhausts the web server's connection pool. |
| M10-Q06 | **B** | A small spoofed request produces a large reply directed at the victim. |
| M10-Q07 | **B** | Protocol attacks use packets per second; application-layer attacks use requests per second. |
| M10-Q08 | **C** | 📌 Compromised machines contacting a C2 or attacker IP indicate bots. |
| M10-Q09 | **A** | The device may need replacement ('bricking'). |
| M10-Q10 | **A** | The reflection makes the attack harder to trace. |
| M10-Q11 | **D** | Remotely triggered black hole routing discards the traffic. |
| M10-Q12 | **B** | RFC 3704 recommends ingress filtering for multihomed networks. |
| M10-Q13 | **D** | Mitigation: patch and block low-MSS connections. |
| M10-Q14 | **C** | Attackers open and immediately reset many streams. |
| M10-Q15 | **A** | Intercept answers SYNs on behalf of the server; watch mode monitors and resets half-open connections. |
