# CEH Module 16 — Hacking Wireless Networks

*Study summary of the EC-Council CEHv13 official curriculum (140 pages). The source was image-only and read via OCR, so some details may be imperfect. Verify critical items against the original.*

**Module objectives:** wireless concepts, wireless encryption, wireless threats, wireless hacking methodology, wireless attack countermeasures.

---

## 1. Wireless Concepts

### Key terms
| Term | Meaning |
|---|---|
| **SSID** | Service Set Identifier: the network name (up to 32 characters) |
| **BSSID** | The **MAC address of the access point** that set up the Basic Service Set (BSS) |
| **ESSID / ESS** | The extended service set: multiple APs sharing one SSID |
| **Association** | The process of connecting a wireless device to an AP |
| **Hotspot** | A public place with Wi-Fi access |
| **ISM band** | Industrial, Scientific, and Medical frequency band (used by Wi-Fi, Bluetooth, etc.) |
| **Wi-Fi** | WLAN based on **IEEE 802.11** |
| **Access Point (AP)** | Connects wireless clients to a wired network (software APs or hardware APs) |

### Types of wireless networks
1. **Extension to a wired network:** an AP acts like a switch between the wired LAN and wireless clients.
2. **Multiple access points:** several APs cover a larger area (roaming).
3. **LAN-to-LAN wireless network:** connects separate LANs through APs.
4. **3G/4G/5G hotspot:** mobile device shares its cellular connection.

### Wi-Fi standards (IEEE 802.11)
| Standard | Notes |
|---|---|
| **802.11a** | 5 GHz, OFDM, up to 54 Mbps |
| **802.11b** | 2.4 GHz, DSSS, up to 11 Mbps |
| **802.11g** | 2.4 GHz, OFDM, up to 54 Mbps |
| **802.11n** | 2.4/5 GHz, **MIMO**-OFDM, up to 600 Mbps |
| **802.11ac** | 5 GHz, higher throughput (Wi-Fi 5) |
| **802.11ax** | **Wi-Fi 6/6E**, 1024-QAM, much higher speed and efficiency |
| **802.11be** | **Wi-Fi 7**, up to ~30 Gbps, **Multi-Link Operation (MLO)** |
| **802.11d** | Regulatory domain support (global portability) |
| **802.11e** | **QoS** (voice, video prioritization) |
| **802.11i** | Improved security (WPA2) |
| **802.15** | WPAN standards; **802.15.1 = Bluetooth**, **802.15.4 = ZigBee** (low-rate, mesh, 250 Kbps) |

### Modulation / spread spectrum
**DSSS**, **FHSS**, **OFDM**, **MIMO**, infrared (IR).

### Authentication process (Wi-Fi)
- **Open system:** no real authentication.
- **Shared key:** challenge-response using WEP keys.
- **WPA/WPA2-Personal (PSK):** one shared password for the network.
- **WPA/WPA2-Enterprise (802.1X):** a centralized **RADIUS** server gives each user unique credentials (username/password or certificate).

### Antenna types
| Type | Notes |
|---|---|
| **Omnidirectional** | Radiates 360° horizontally |
| **Directional** | Focuses signal in one direction (long range) |
| **Parabolic grid** | Very directional, long range |
| **Yagi** | Unidirectional, high gain |
| **Dipole** | Half-wavelength, bilaterally symmetrical |
| **Reflector** | Used to concentrate or redirect signal |

---

## 2. Wireless Encryption

### Comparison table
| | **WEP** | **WPA** | **WPA2** | **WPA3** |
|---|---|---|---|---|
| Algorithm | RC4 | RC4 + **TKIP** | **AES-CCMP** | **AES-GCMP-256** |
| IV size | 24-bit | 48-bit | 48-bit | n/a (arbitrary) |
| Key length | 40/104-bit | 128-bit | 128-bit | 192-bit (Enterprise) |
| Key management | None | 4-way handshake | 4-way handshake | ECDH / ECDSA |
| Integrity | CRC-32 | Michael MIC + CRC-32 | CBC-MAC | BIP-GMAC-256 |
| Status | Broken | Should be replaced | Standard (802.11i) | Current best |

### WEP (Wired Equivalent Privacy)
- Part of 802.11b; designed to give wired-like privacy.
- **RC4** stream cipher with a **24-bit IV**; integrity via **CRC-32**.
- **Flaws:**
  - IV is short and sent in cleartext, so IVs repeat and can be collected.
  - No key distribution method; PSKs rarely change.
  - CRC-32 doesn't guarantee cryptographic integrity (bit-flipping).
  - Vulnerable to known-plaintext attacks.
  - Weak key-scheduling algorithm.
- Easily cracked from passively captured traffic.

### WPA
- Defined by **802.11i** as an interim fix for WEP.
- **TKIP**: RC4 with **per-packet key mixing**, a **64-bit MIC (Michael)**, extended IVs, and a **rekeying** mechanism, with a sequence counter to stop replay attacks.
- Issues: PSK dictionary attacks, no forward secrecy, TKIP weaknesses, predictable GTK from an insecure RNG.

### WPA2
- Mandatory **AES** with **CCMP** (Counter Mode with CBC-MAC Protocol).
- **WPA2-Personal:** PSK from a passphrase of **8–63 ASCII characters**.
- **WPA2-Enterprise:** EAP and RADIUS (802.1X), with individual credentials.
- Issues: weak passwords, no forward secrecy, **KRACK**, **Hole196**, DoS and MITM possibilities.

### WPA3
- Announced in **January 2018**.
- **WPA3-Personal:** uses **SAE (Simultaneous Authentication of Equals)**, the **Dragonfly** key exchange. It resists **offline dictionary attacks** and key recovery, and provides forward secrecy. It protects even weak passwords better.
- **WPA3-Enterprise:** **GCMP-256** authenticated encryption, **HMAC-SHA-384** key derivation, **ECDSA-384** key exchange, **BIP-GMAC-256** for frame protection.
- Issues: **Dragonblood** vulnerabilities, higher processing demand, slow adoption, and downgrade attacks through backward-compatibility modes.

### Related terms
**TKIP**, **AES**, **CCMP**, **RADIUS**, **PEAP** (EAP inside a TLS tunnel), **EAP**.

---

## 3. Wireless Threats

### Misconfiguration and association-based
- **Misconfigured AP:** an authorized AP with weak settings (default SSID/passwords, broadcast SSID, weak encryption). It is hard to detect because it is a legitimate device.
- **Ad hoc associations:** client-to-client connections without an AP; weak authentication and encryption.
- **Promiscuous client:** a client that automatically connects to the strongest signal.
- **Client mis-association:** the client connects to a rogue AP outside the corporate perimeter (spoofed SSID).
- **Unauthorized association:** a user or attacker connects to the network without authorization (soft APs, accidental associations).
- **Rogue AP:** an unauthorized AP plugged into the network, acting as a backdoor.
- **Honeypot AP** and **evil twin** (see Section 5).

### Threat categories
| Category | Examples |
|---|---|
| **Availability / DoS** | Disassociation and de-authentication floods, beacon flood, authenticate flood, EAP-failure attacks, ARP cache poisoning, jamming, AP theft, **CSMA/CA clear channel assessment** abuse, routing attacks |
| **Authentication attacks** | **PSK cracking** (Cowpatty, Fern Wifi Cracker), **LEAP cracking** (Asleap, THC-LEAPcracker), VPN login cracking (ike_scan, IKECrack, THC-pptp-bruter), identity theft, shared-key guessing, application login theft |
| **Integrity attacks** | Data-frame injection (Airpwn-ng), WEP injection, **bit-flipping**, extensible-authentication replay, **initialization-vector replay**, RADIUS replay |
| **Confidentiality attacks** | **Eavesdropping**, traffic analysis, cracking WEP keys, evil twin AP, **MITM**, session hijacking |
| **Access-control attacks** | War driving, rogue APs, ad hoc associations, **MAC spoofing**, 802.1X RADIUS cracking |

### Other threats
- **Wireless sensor network attacks:** **wormhole** (tunneling packets to another location), **sinkhole** (a malicious node advertised as the shortest route), selective forwarding.
- **Inter-chip privilege escalation / wireless co-existence attack:** exploits shared combo chips (Bluetooth + Wi-Fi) to attack one chip from another.
- **Viruses/malware** on wireless devices.

---

## 4. Wireless Hacking Methodology

1. **Wi-Fi discovery**
2. **Wireless traffic analysis**
3. **Launch wireless attacks**
4. **Crack Wi-Fi encryption**
5. **Compromise the Wi-Fi network**

### Step 1 — Wi-Fi discovery
- **Footprinting:**
  - **Passive:** sniff airwaves to find APs, SSIDs, and live clients without transmitting.
  - **Active:** send a **probe request** (with the SSID, or an empty SSID) and see which APs answer.
- **Finding Wi-Fi networks in range:** **war driving** with a laptop, external antenna, and discovery software. Tools: **inSSIDer, NetSurveyor, Acrylic Wi-Fi, NetSpot, Wi-Fi Scanner, WirelessMon, Ekahau, Kismet**.
- **Warchalking:** symbols drawn to mark available networks (open node, closed node, WEP node, etc.).
- **Finding WPS-enabled APs:** the **Wash** utility (shows if WPS is locked or unlocked).

### Step 2 — Wireless traffic analysis
- Determine broadcast SSID, number of APs, authentication methods in use, possible SSID recovery, and weaknesses.
- Tools: **Wireshark**, Omnipeek, CommView for Wi-Fi, Kismet, Riverbed packet analyzers. Wireshark can decrypt packets when given the WPA-PSK key.
- **Choosing the optimal Wi-Fi card:** the chipset matters; tools such as Aircrack-ng and KisMAC only work with certain chipsets. The card must support **monitor mode** and **packet injection**.

### Step 3 — Launching attacks (overview)

**Aircrack-ng suite**
| Tool | Function |
|---|---|
| **airmon-ng** | Enables monitor mode |
| **airodump-ng** | Captures packets and lists APs/clients |
| **aireplay-ng** | Injects frames (e.g. de-authentication) |
| **aircrack-ng** | Cracks WEP/WPA/WPA2 keys |
| **airdecap-ng** | Decrypts captured packets |
| **airbase-ng** | Creates a fake AP |
| **airolib-ng** | Stores and manages ESSIDs/password lists |
| **airgraph-ng** | Graphs client–AP relationships |

**Attacks**
| Attack | Concept |
|---|---|
| **Detecting hidden SSIDs** | Hiding the SSID is "security through obscurity". It can be revealed by capturing probe/association frames (airodump-ng) or by brute-forcing it (mdk3). Hidden SSID adds no real security |
| **Denial of service** | **Disassociation** (destroys the client–AP connection; client stays authenticated) and **de-authentication** (forged de-auth frames flood the client, forcing it to reconnect) |
| **MITM** | Attacker clones the AP's MAC (BSSID) and ESSID, forces the victim off the real AP with de-auth, and the victim reconnects to the forged AP on another channel |
| **MAC spoofing** | Copy the MAC of an authorized client to bypass **MAC filtering** (e.g. Technitium MAC Address Changer) |
| **Wireless ARP poisoning** | ARP has no verification, so the attacker poisons ARP caches to redirect traffic (Ettercap: scan hosts, pick targets, MITM → ARP poisoning) |
| **Rogue AP** | Unauthorized AP placed in the network. **MANA toolkit** can create one |
| **Evil twin** | A malicious AP imitating a legitimate SSID (often a hotspot) to lure users and capture their data |
| **KRACK (Key Reinstallation Attack)** | Exploits the **WPA2 4-way handshake** by forcing the **reinstallation of an already-used key** (nonce reset), allowing decryption and replay. Affects virtually all WPA2 networks |
| **Jamming** | Overwhelming the RF spectrum with noise (e.g. 2.4 GHz) to cause DoS. CSMA/CA requires silence before transmitting, so clients cannot send |
| **aLTEr attack** | A fake (virtual) cell tower between the user and the real LTE tower. The attacker manipulates traffic (e.g. **DNS spoofing**) to redirect users |
| **Wi-Jacking** | De-authenticate the victim, lure them to a malicious network (KARMA attack), then use a malicious page to extract the victim's router credentials and Wi-Fi PSK |
| **RFID cloning** | Copy data from a legitimate RFID tag to a new one (iCopy-X, RFIDler) |

### Step 4 — Cracking Wi-Fi encryption
- **WEP cracking:** collect enough **IVs** from traffic (aircrack-ng, Fern Wifi Cracker), optionally speeding this up by injecting packets.
- **WPA/WPA2 cracking:**
  - Needs the **4-way handshake**, captured when a client connects.
  - A **de-authentication** attack forces a client to reconnect, so the handshake can be captured.
  - The captured handshake is attacked **offline** with a **dictionary or brute-force** attack (aircrack-ng, hashcat, Fern Wifi Cracker, Cowpatty).
  - Success depends on password strength.
- **WPA3 cracking:** **Dragonblood** vulnerabilities allow:
  - **Downgrade attacks** (rogue AP forces clients into WPA2 via backward compatibility).
  - **Side-channel attacks**: **timing-based** and **cache-based** leakage during the Dragonfly handshake.
  - **Denial of service** against the handshake.
  - Tools named: Dragonslayer, Dragonforce, Dragondrain, Dragontime.
- **WPS cracking:** **Reaver** brute-forces the **WPS PIN** (8 digits, validated in two halves) to recover the WPA/WPA2 passphrase. The **Wash** tool finds WPS-enabled APs. Many routers lock after repeated failures.

### Step 5 — Compromise the network
After obtaining access, the attacker can sniff traffic, attack hosts, pivot into the internal network, and use ARP poisoning and MITM for further compromise.

---

## 5. Countermeasures

### Wireless security layers
- **Wireless signal security:** monitor the RF spectrum with a **WIDS**; alarms for unauthorized devices, RF interference, and rogue APs.
- **Connection security:** per-frame/packet authentication against MITM.
- **Device security** and **data protection**.

### General best practices
| Area | Recommendations |
|---|---|
| **Configuration** | Change the default SSID and router/admin passwords; disable remote management; enable the router firewall; keep **firmware updated**; place APs in secured locations; limit signal range (transmission power, central placement) |
| **Encryption** | Use **WPA3** where possible; otherwise **WPA2 with AES**; **disable TKIP and WEP**; avoid WPA/WEP |
| **Passwords** | At least **12–16 characters** with mixed upper/lower case, numbers, and symbols; do not use the SSID or company name in the passphrase |
| **WPS** | **Turn off WPS** (prevents PIN brute force) |
| **SSID** | Change defaults; SSID cloaking has limited value; avoid identifying names |
| **Authentication** | **802.1X with RADIUS** for enterprises; **MFA**; manage certificates; enable **server verification** on clients to prevent evil twin / MITM |
| **Network design** | **VLANs / separate SSIDs**, separate **guest network**, firewall or packet filter between AP and the corporate intranet, **MAC filtering / ACLs** (limited, since MACs can be spoofed), close unneeded ports and services |
| **Client protection** | Use VPNs on public Wi-Fi, avoid auto-connect, use mobile security tools (e.g. Zimperium) |

### Defense against aLTEr / DNS attacks
- Encrypt DNS: **DNS over HTTPS**, **DNS over TLS** (RFC 7858, RFC 8310), **DNSSEC**; use trusted resolvers.

### Detecting and blocking rogue APs
- **Detection:**
  - **RF scanning** with sensors (re-purposed APs that only capture and analyze).
  - APs that detect neighbors and expose them via MIBs.
  - Network management software that detects devices on the wired side.
  - A **WIDS/WIPS**.
- **Blocking:**
  - Deny service to clients of the rogue AP (DoS against it).
  - **Block the switch port** it is plugged into, or physically locate and remove it.
  - **WIPS** with automatic containment.
  - **ACLs**, **802.1X**, and a **whitelist of authorized MAC addresses**.

### WIPS
- A **Wireless Intrusion Prevention System** monitors the spectrum, detects attacks (rogue APs, evil twins, MITM, DoS, MAC spoofing, etc.) and blocks them automatically.
- Components (Cisco example): **APs in monitor mode**, a **Mobility Services Engine** for alarm aggregation, local-mode APs, and a wireless LAN controller.
- Examples: Cisco Adaptive Wireless IPS, WatchGuard Wi-Fi Cloud WIPS, Aruba RFProtect.

### Wi-Fi security auditing tools
**Fern Wifi Cracker**, **OSWA-Assistant**, **BoopSuite**, **Wifite**, and similar tools used to audit your own wireless network.

---

## 6. Exam Quick-Recall

- **BSSID = AP's MAC address**; **SSID = network name**; **ESS = multiple APs, one SSID**.
- **802.11 standards:** a (5 GHz, 54 Mbps), b (2.4 GHz, 11 Mbps), g (2.4 GHz, 54 Mbps), n (MIMO, 600 Mbps), ac (Wi-Fi 5), ax (Wi-Fi 6), be (Wi-Fi 7). **802.11i** = security; **802.11e** = QoS; **802.15.1** = Bluetooth; **802.15.4** = ZigBee.
- **WEP:** RC4 + 24-bit IV + CRC-32, broken. **WPA:** RC4 + **TKIP**. **WPA2:** **AES-CCMP**. **WPA3:** **AES-GCMP-256**, **SAE (Dragonfly)**.
- **WPA2-PSK passphrase:** 8–63 ASCII characters.
- **WPA3 weakness names:** Dragonblood (downgrade, timing/cache side-channel). **WPA2 weakness:** **KRACK** (4-way handshake key reinstallation).
- **De-authentication attack** forces a reconnect so the handshake can be captured; the offline dictionary attack then cracks the PSK.
- **Aircrack-ng suite:** airmon-ng (monitor mode), airodump-ng (capture), aireplay-ng (inject), aircrack-ng (crack).
- **Reaver** attacks the **WPS PIN**; **Wash** finds WPS APs.
- **Rogue AP vs evil twin:** rogue = unauthorized AP in your network; evil twin = AP imitating a legitimate SSID.
- **Hidden SSID** is not a real security measure; **MAC filtering** can be bypassed with MAC spoofing.
- **Jamming** abuses CSMA/CA. **aLTEr** uses a fake cell tower. **Wormhole/sinkhole** target sensor-network routing.
- **Best defenses:** WPA3 (or WPA2-AES), strong long passphrase, **disable WPS and TKIP**, **802.1X/RADIUS**, WIPS, segmentation, firmware updates.
