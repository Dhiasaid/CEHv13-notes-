# Module 11: Session Hijacking: Summary

*Source: EC-Council CEH v13, Ethical Hacking and Countermeasures (Exam 312-50), demo version, pp. 1155-1204*

---

## 1. Learning Objectives

- Describe session hijacking concepts
- Understand application-level and network-level session hijacking
- Know the common session hijacking tools
- Apply detection, prevention, and countermeasure strategies

---

## 2. Session Hijacking Concepts

### What is session hijacking?
An attacker takes over a valid, already-authenticated session (typically a TCP or HTTP session) between a client and a server. Because authentication usually happens only at the start of a session, the attacker can bypass it and act with the victim's privileges. Consequences include identity theft, information theft, fraud, man-in-the-middle (MITM) attacks, and denial of service (DoS).

### Why it succeeds
- No account lockout for invalid session IDs (enables brute forcing)
- Weak or short session ID generation (predictable patterns based on time, IP, or sequence)
- Insecure handling of session IDs (DNS poisoning, XSS, browser bugs)
- Indefinite session timeouts (e.g., "remember me")
- TCP/IP design flaws affect virtually all hosts
- Countermeasures fail without encryption or proper transport security

### The hijacking process (3 phases)
| Phase | Description |
|---|---|
| **Tracking the connection** | Sniff traffic or scan with a tool like Nmap to find a target; capture sequence/acknowledgment numbers |
| **Desynchronizing the connection** | Make the server and client's SEQ/ACK numbers mismatch (e.g., via null data, RST, or SYN/RST manipulation). Using FIN can cause an "ACK storm" that reveals the attack |
| **Injecting the attacker's packet** | Inject data or act as a man-in-the-middle, reading and altering traffic |

The overall flow is: **Sniff → Monitor → Desynchronize → Predict session ID → Inject commands**.

### Types of session hijacking
- **Passive:** the attacker only observes and records traffic (e.g., sniffing passwords)
- **Active:** the attacker takes over the session by breaking one side's connection or participating directly (e.g., MITM)

### Levels (OSI model)
- **Network-level:** intercepting packets in TCP/UDP sessions; doesn't need per-application tailoring
- **Application-level:** obtaining HTTP session IDs to control or create sessions; the two levels often occur together

### Spoofing vs. hijacking
| | Spoofing | Hijacking |
|---|---|---|
| Method | Attacker impersonates a user/machine and starts a **new** session using stolen credentials | Attacker takes over an **existing** active session |
| Sequence numbers | Not required (unless blind) | Must be known or predicted |
| Effect on victim | None necessarily | Victim may lose access |

Key related ideas:
- **Blind hijacking:** the attacker predicts sequence numbers but cannot see responses
- **Source routing** lets traffic return to the attacker
- IP spoofing/hijacking fails against per-packet integrity checks or encrypted sessions (SSL, PPTP)

---

## 3. Application-Level Session Hijacking

### Ways to obtain a session ID
- **Stealing:** sniffing (Wireshark, Riverbed), physical access, memory or file access
- **Guessing:** works only with weak or flawed ID generation
- **Brute forcing:** trying all permutations; a DSL line can try about 1,000 IDs per second. If the range is small, it's called *session prediction*

### Techniques for compromising session tokens
Session sniffing, predictable tokens, MITM, man-in-the-browser, XSS, CSRF, session replay, session fixation, CRIME, Forbidden attack, session donation, PetitPotam.

| Technique | Summary |
|---|---|
| **Sniffing** | Capture HTTP traffic to extract session IDs and replay them before the victim does |
| **Predicting tokens** | Exploit sequential tokens, timestamp-based tokens, small token spaces, missing rate limiting, and weak/predictable PRNGs |
| **MITM** | Split the TCP connection into client-attacker and attacker-server legs, reading and modifying data |
| **Man-in-the-browser** | A Trojan inside the browser alters pages and transactions invisibly, even with SSL/PKI/2FA in place; main goal is financial theft |
| **Client-side attacks** | Exploit browsers or clients via malicious links, scripts, or Trojans (e.g., proxy setting changes) |
| **XSS** | Injected malicious script steals cookies/session IDs from a victim's browser |
| **CSRF** | Forces an authenticated user's browser to send unwanted requests; exploits the site's trust in the user's browser (also called one-click attack or session riding) |
| **Session replay** | Capture an authentication token and replay it to the server |
| **Session fixation** | Attacker fixes a known session ID in the victim's browser *before* login (via URL, hidden form field, or cookie). Phases: set-up, fixation, entrance |
| **Proxy servers** | Victim is lured to an attacker-controlled proxy that relays traffic and captures the session |
| **CRIME** | Exploits TLS/SPDY compression to infer the authentication cookie by observing changes in compressed length |
| **Forbidden attack** | MITM exploiting reused cryptographic nonces in TLS (AES-GCM) to hijack HTTPS sessions |
| **Session donation** | Attacker "donates" their own session ID to the victim so the victim's entered data ends up in the attacker's account |

---

## 4. Network-Level Session Hijacking

### Background: TCP three-way handshake
1. Client sends **SYN** with its initial sequence number (ISN)
2. Server replies **SYN+ACK** with its own ISN
3. Client sends **ACK**, and the connection is established

Hijacking requires knowing the **IP addresses, port numbers, and sequence numbers**. The IPs and ports are easy to find; sequence numbers must be sniffed or guessed.

### Types
| Type | Summary |
|---|---|
| **TCP/IP hijacking** | Spoofed packets with predicted sequence numbers desynchronize the victim, and the attacker takes over the session; attacker and victim must share a network |
| **IP spoofing: source-routed packets** | Attacker spoofs a trusted host and uses source routing to control the packet path |
| **RST hijacking** | Injecting a spoofed reset (RST) packet with a correct ACK number to kill the victim's connection |
| **Blind hijacking** | Injecting data/commands without seeing responses (requires guessing the ISN) |
| **UDP hijacking** | UDP is connectionless with no sequencing, so the attacker simply forges a reply before the real server |
| **MITM with forged ICMP and ARP spoofing** | Redirect traffic through the attacker's host via forged ICMP error messages or forged ARP replies |
| **PetitPotam hijacking** | Coerces a Windows domain controller to authenticate to an attacker's server (via the MS-EFSRPC API), relays the NTLM authentication to AD CS to obtain a certificate, and escalates to administrator-level control of the domain |

---

## 5. Session Hijacking Tools

| Tool | Purpose |
|---|---|
| **Hetty** | HTTP toolkit with MITM proxy, request editing, and replay |
| **Caido** | Web security auditing toolkit; intercepts and replays HTTP requests |
| **bettercap** | Portable framework for attacks and recon on Wi-Fi, BLE, HID, and IPv4/IPv6 networks |
| Others | Burp Suite, OWASP ZAP, WebSploit Framework, sslstrip, JHijack |

---

## 6. Countermeasures

### Detection
- **Symptoms:** bursts of network activity, busy servers, ACK storms, repeated ARP updates, mismatched MAC addresses
- **Manual:** packet sniffers such as Wireshark and SteelCentral Packet Analyzer
- **Automatic:** IDS/IPS (alert on or block signature matches)
- **Detection tools:** USM Anywhere, Wireshark, Quantum IPS, SolarWinds Security Event Manager, IBM Security Network IPS, LogRhythm

### General protection measures
- Use encryption everywhere: HTTPS/TLS, SSH, VPNs, IPsec, SFTP/FTPS, SMB signing
- Regenerate session IDs after login and accept only server-generated IDs
- Use long, random session keys; never put session IDs in URLs
- Set cookie flags: **HTTPOnly**, **Secure**, **SameSite**
- Use timeouts (idle and absolute) and proper server-side logout and session destruction
- Use multifactor authentication and re-authentication for sensitive actions
- Monitor for anomalies (simultaneous logins, location changes), consider binding sessions to IP and user agent, and use behavioral biometrics or CAPTCHA challenges
- Disable HTTP compression (CRIME) and restrict cross-site scripts (CSRF)
- Use switched networks, configure anti-spoofing rules, and use ARPwatch or IDS for ARP poisoning
- Keep OS, browsers, and plugins patched
- Use restrictive cache headers (`Cache-Control: no-cache, no-store`, `Pragma: no-cache`)
- Enforce HTTPS on **all** pages, not just login

### Web developer guidelines
Use frameworks with secure session handling, generate long random IDs, regenerate IDs after login, expire sessions at logout, reduce cookie lifespan, and avoid creating sessions for unauthenticated users.

### Web user guidelines
- Don't click links in emails or instant messages
- Log out explicitly rather than just closing the browser
- Avoid public Wi-Fi for sensitive tasks and disable auto-connect to open networks
- Clear history and cookies after sensitive transactions
- Avoid saving passwords in the browser, use a password manager, and use one-time passwords for critical transactions
- Keep antivirus updated and review browser add-ons

### Approaches to prevent session hijacking and MITM
| Approach | Description |
|---|---|
| **HSTS** | Forces browsers to use HTTPS and auto-upgrades insecure connections |
| **Token binding** | Binds tokens to a per-connection public/private key pair so stolen tokens can't be reused |
| **DNS over HTTPS (DoH)** | Encrypts DNS queries inside HTTPS (port 443) |
| **WPA3** | Stronger wireless encryption |
| **VPN** | Encrypted tunnel between endpoints |
| **Two-factor authentication** | Extra authentication layer beyond the password |
| **Password manager** | Unique, complex credentials |
| **Zero-trust** | "Trust but verify"; authenticate everyone, including internal users |
| **PKI** | Digital certificates validate the identity of communicating parties |
| **Network segmentation** | Limits an attacker's interception and lateral movement |

### IPsec
A suite of IETF protocols that secures communication at the IP layer. Services include peer authentication, data origin authentication, integrity, confidentiality, access control, and replay protection.

- **Components:** IPsec driver, IKE, ISAKMP, Oakley, IPsec Policy Agent
- **Protocols:**
  - **AH (Authentication Header):** integrity, origin authentication, anti-replay; **no encryption**
  - **ESP (Encapsulating Security Payload):** all of AH's services **plus confidentiality**
- **Modes:**
  - **Transport mode:** encrypts only the payload; used for end-to-end host communication
  - **Tunnel mode:** encapsulates and encrypts the entire IP packet in a new one; used for gateway-to-gateway or host-to-gateway VPNs

### Prevention tools
| Tool | Purpose |
|---|---|
| **Checkmarx One SAST** | Static source-code analysis to find vulnerabilities (MITM, fixation, XSS) |
| **Fiddler** | Web debugging proxy for testing and inspecting HTTP(S) traffic |
| Others | Nessus, Invicti, Wapiti |

---

## 7. Module Summary

The module covers session hijacking concepts, the differences between active/passive and network/application-level attacks, the main attack techniques and tools, and a broad set of detection, prevention, and defense measures. The next module covers how attackers and ethical hackers evade IDS, firewalls, and other network security components.

---

## Quick Review: Key Terms

- **ISN / NSN:** Initial / Next Sequence Number
- **SYN, ACK, RST, FIN:** TCP control flags
- **ACK storm:** Endless ACK loop caused by mismatched sequence numbers
- **MITM:** Man-in-the-middle
- **XSS / CSRF:** Cross-site scripting / Cross-site request forgery
- **CRIME:** Compression Ratio Info-leak Made Easy
- **HSTS:** HTTP Strict Transport Security
- **AH / ESP:** IPsec Authentication Header / Encapsulating Security Payload
