# CEH v13 - Module 11: Session Hijacking - Practice Questions

> Exam domain: 4. Network and Perimeter Hacking (24%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M11-Q01.** What are the three phases of session hijacking?

- A) Tracking the connection, desynchronizing the connection, injecting the attacker's commands
- B) Reconnaissance, weaponization, delivery
- C) Sniffing, spoofing, flooding
- D) Scanning, enumeration, exploitation

**M11-Q02.** Which of the following is a network-level session hijacking technique?

- A) Session fixation
- B) Session sidejacking
- C) TCP/IP hijacking
- D) Cookie theft with XSS

**M11-Q03.** What happens in a session fixation attack?

- A) The attacker poisons DNS
- B) The attacker floods the server
- C) The attacker sets a known session ID in the victim's browser before login
- D) The attacker guesses the password

**M11-Q04.** What is session sidejacking?

- A) Sniffing a session cookie sent over an unencrypted connection
- B) Brute-forcing a password
- C) Guessing the ISN
- D) Injecting SQL into the login form

**M11-Q05.** Why are predictable session tokens dangerous?

- A) They expire too quickly
- B) Attackers can guess or calculate valid session IDs
- C) They use too much entropy
- D) They require encryption

**M11-Q06.** What does the CRIME attack exploit?

- A) Open DNS resolvers
- B) Information leaked through TLS/SPDY compression
- C) Predictable ISNs
- D) Weak SSL certificates

**M11-Q07.** What is an ACK storm?

- A) A burst of ICMP replies
- B) An endless loop of ACKs caused by mismatched sequence numbers after hijacking
- C) A flood of SYN packets
- D) A DNS amplification attack

**M11-Q08.** At which OSI layer does IPsec operate?

- A) Application layer (Layer 7)
- B) Transport layer (Layer 4)
- C) Network layer (Layer 3)
- D) Data link layer (Layer 2)

**M11-Q09.** Which IPsec protocol provides encryption (confidentiality)?

- A) AH
- B) IKE only
- C) ESP
- D) ISAKMP only

**M11-Q10.** Which IPsec mode secures data between two hosts on the same LAN by protecting only the payload?

- A) ESP in tunnel mode
- B) ESP in transport mode
- C) IKE in main mode
- D) AH in tunnel mode

**M11-Q11.** Which IPsec mode is typically used for gateway-to-gateway VPNs?

- A) Aggressive mode
- B) Transport mode
- C) Quick mode
- D) Tunnel mode

**M11-Q12.** What does HSTS do?

- A) Forces browsers to use HTTPS and upgrades insecure connections
- B) Encrypts DNS queries
- C) Blocks cookies
- D) Randomizes ISNs

**M11-Q13.** How should a web application prevent session fixation?

- A) Reuse the pre-login session ID
- B) Put the session ID in the URL
- C) Use sequential session IDs
- D) Issue a new session ID after successful authentication

**M11-Q14.** Which statement correctly contrasts spoofing and hijacking?

- A) Spoofing pretends to be another user; hijacking takes over an existing authenticated session
- B) They are the same technique
- C) Hijacking only happens at Layer 2
- D) Spoofing only happens in wireless networks

**M11-Q15.** What does a man-in-the-browser attack do?

- A) Floods the network
- B) Poisons the DNS cache
- C) Cracks Wi-Fi keys
- D) A Trojan modifies pages and transactions inside the victim's browser


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M11-Q01 | **A** | The attacker tracks the session, breaks the sync between client and server, then injects commands. |
| M11-Q02 | **C** | Application-level attacks target session IDs; network-level attacks target TCP/UDP sessions. |
| M11-Q03 | **C** | After the victim authenticates, the attacker reuses the known ID. |
| M11-Q04 | **A** | HTTPS and secure cookies prevent it. |
| M11-Q05 | **B** | Tokens must be long and random. |
| M11-Q06 | **B** | CRIME = Compression Ratio Info-leak Made Easy. |
| M11-Q07 | **B** | Both sides keep sending ACKs because their sequence numbers disagree. |
| M11-Q08 | **C** | 📌 IPsec secures traffic at the IP layer. |
| M11-Q09 | **C** | AH provides integrity and authentication without encryption. |
| M11-Q10 | **B** | 📌 Transport mode protects the payload end to end; tunnel mode encapsulates the whole packet. |
| M11-Q11 | **D** | The entire original packet is encapsulated. |
| M11-Q12 | **A** | It helps prevent SSL stripping and session sniffing. |
| M11-Q13 | **D** | Regenerating the ID invalidates any value the attacker planted. |
| M11-Q14 | **A** | Hijacking takes over a session already in progress. |
| M11-Q15 | **D** | It can alter transactions without the user noticing. |
