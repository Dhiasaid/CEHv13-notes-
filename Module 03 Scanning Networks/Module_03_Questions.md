# CEH v13 - Module 03: Scanning Networks - Practice Questions

> Exam domain: 2. Reconnaissance Techniques (17%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M03-Q01.** Which Nmap option performs host discovery without a port scan?

- A) -Pn
- B) -sn
- C) -sV
- D) -sS

**M03-Q02.** Which scan sends a SYN, receives a SYN/ACK, and then sends an RST (half-open)?

- A) TCP connect scan (-sT)
- B) UDP scan (-sU)
- C) TCP SYN scan (-sS)
- D) ACK scan (-sA)

**M03-Q03.** Which flags does an Xmas scan set?

- A) SYN and FIN
- B) FIN, URG and PSH
- C) ACK and RST
- D) SYN and ACK

**M03-Q04.** How does an RFC-compliant host respond to a FIN, NULL or Xmas probe on a closed port?

- A) SYN/ACK
- B) ICMP port unreachable
- C) No response
- D) RST

**M03-Q05.** What is an ACK scan (-sA) mainly used for?

- A) OS fingerprinting
- B) Finding open ports reliably
- C) Brute forcing services
- D) Mapping firewall rule sets (filtered vs unfiltered ports)

**M03-Q06.** Which scan uses a zombie host's IP ID sequence to hide the scanner's identity?

- A) FIN scan
- B) SCTP INIT scan
- C) Xmas scan
- D) Idle scan (-sI)

**M03-Q07.** Which Nmap timing template is the slowest and best for evading an IDS?

- A) -T0 (paranoid)
- B) -T3 (normal)
- C) -T5 (insane)
- D) -T4 (aggressive)

**M03-Q08.** What does the -oX option do in Nmap?

- A) Saves grepable output
- B) Saves the results in XML format
- C) Saves normal text output
- D) Prints only open ports

**M03-Q09.** A scan shows open ports 21, 23, 80, 139, 515, 631 and 9100. What is the host most likely?

- A) A Linux web server
- B) A domain controller
- C) A network printer
- D) A Cisco router

**M03-Q10.** Which Nmap option sends decoy IP addresses to hide the real source of a scan?

- A) -f
- B) --badsum
- C) -D
- D) -g

**M03-Q11.** Which Nmap option fragments probe packets to evade simple packet filters?

- A) -sI
- B) -sV
- C) -f
- D) -O

**M03-Q12.** A reply with an initial TTL of 128 most likely comes from which kind of host?

- A) A Windows host
- B) A host behind a proxy
- C) A Linux/Unix host
- D) A Cisco network device

**M03-Q13.** What does a closed port typically return in a UDP scan?

- A) ICMP port unreachable
- B) RST
- C) SYN/ACK
- D) FIN

**M03-Q14.** Which host discovery method is most reliable on the local subnet?

- A) UDP ping (-PU)
- B) ARP ping (-PR)
- C) TCP ACK ping (-PA)
- D) ICMP echo ping (-PE)

**M03-Q15.** Which countermeasure helps against IP spoofing?

- A) Ingress and egress filtering
- B) Using predictable ISNs
- C) Relying on trust relationships
- D) Leaving all ports open


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M03-Q01 | **B** | -sn is a ping scan; -Pn does the opposite (skips host discovery). |
| M03-Q02 | **C** | The SYN scan never completes the three-way handshake, which is why it is called stealth. |
| M03-Q03 | **B** | Xmas = FIN + URG + PSH (the packet is 'lit up like a Christmas tree'). |
| M03-Q04 | **D** | Closed ports reply with RST; open (or filtered) ports give no response. |
| M03-Q05 | **D** | ACK scans cannot tell open from closed, but show whether a stateless firewall filters a port. |
| M03-Q06 | **D** | The idle scan infers port state from the zombie's IPID changes. |
| M03-Q07 | **A** | 📌 -T0 paranoid and -T1 sneaky are used to evade IDS; -T4 and -T5 are fast and noisy. |
| M03-Q08 | **B** | 📌 -oN = normal, -oX = XML, -oG = grepable, -oA = all three formats. |
| M03-Q09 | **C** | 📌 Ports 515 (LPD), 631 (IPP) and 9100 (raw print) point to a printer. |
| M03-Q10 | **C** | -D lets you specify decoys; -g sets the source port; -f fragments packets. |
| M03-Q11 | **C** | -f splits the IP header and payload into small fragments. |
| M03-Q12 | **A** | Typical initial TTLs: Windows 128, Linux/Unix 64, Cisco 255. |
| M03-Q13 | **A** | UDP has no handshake; closed ports answer with ICMP type 3, code 3. |
| M03-Q14 | **B** | ARP cannot be blocked by host firewalls on the same segment. |
| M03-Q15 | **A** | Filtering packets with impossible source addresses blocks most spoofed traffic. |
