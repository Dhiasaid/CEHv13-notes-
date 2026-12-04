# CEH v13 - Module 16: Hacking Wireless Networks - Practice Questions

> Exam domain: 6. Wireless Network Hacking (5%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M16-Q01.** Which cipher and IV length does WEP use?

- A) RC4 with a 128-bit IV
- B) 3DES with a 24-bit IV
- C) RC4 with a 24-bit IV
- D) AES with a 48-bit IV

**M16-Q02.** Which encryption protocol does WPA use?

- A) AES-CCMP
- B) TKIP
- C) SAE
- D) GCMP-256

**M16-Q03.** Which encryption does WPA2 mandate?

- A) RC4 with TKIP
- B) AES with CCMP
- C) DES
- D) RC5

**M16-Q04.** Which key exchange does WPA3-Personal use to resist offline dictionary attacks?

- A) Pre-shared key handshake only
- B) WPS PIN exchange
- C) TKIP rekeying
- D) Simultaneous Authentication of Equals (SAE, Dragonfly)

**M16-Q05.** KRACK exploits which part of WPA2?

- A) The four-way handshake (key reinstallation)
- B) The RADIUS server
- C) The beacon frame
- D) The WPS PIN

**M16-Q06.** Which set of vulnerabilities affects WPA3?

- A) BlueBorne
- B) Dragonblood
- C) Heartbleed
- D) Shellshock

**M16-Q07.** What is the BSSID?

- A) The MAC address of the access point
- B) The network name
- C) The IP address of the router
- D) The channel number

**M16-Q08.** What is an evil twin?

- A) A malicious AP that imitates a legitimate SSID to lure users
- B) An AP with two antennas
- C) A VPN gateway
- D) A duplicate router for failover

**M16-Q09.** What is a rogue access point?

- A) A secondary AP for roaming
- B) A mobile hotspot owned by IT
- C) An unauthorized AP connected to the organization's network
- D) A mesh node

**M16-Q10.** Why do attackers send de-authentication frames?

- A) To enable WPS
- B) To change the channel
- C) To increase signal strength
- D) To force clients to reconnect so the WPA handshake can be captured

**M16-Q11.** Which Aircrack-ng tool captures packets and lists APs and clients?

- A) airbase-ng
- B) airdecap-ng
- C) airodump-ng
- D) aircrack-ng

**M16-Q12.** Which tool brute forces the WPS PIN to recover a WPA/WPA2 passphrase?

- A) Wash
- B) Kismet
- C) Reaver
- D) Ettercap

**M16-Q13.** What is the security value of hiding (cloaking) the SSID?

- A) It encrypts all traffic
- B) Very little, because the SSID is revealed in probe and association frames
- C) It prevents sniffing entirely
- D) It blocks de-auth attacks

**M16-Q14.** How can MAC filtering be bypassed?

- A) By spoofing the MAC address of an authorized client
- B) By disabling DHCP
- C) By using a longer SSID
- D) By changing the channel

**M16-Q15.** Which 802.11 standard operates only at 5 GHz with a maximum of 54 Mbps?

- A) 802.11b
- B) 802.11g
- C) 802.11n
- D) 802.11a


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M16-Q01 | **C** | The short, reused IV makes WEP easy to crack. |
| M16-Q02 | **B** | WPA (RC4 + TKIP) was an interim fix for WEP. |
| M16-Q03 | **B** | WPA2 implements 802.11i. |
| M16-Q04 | **D** | SAE also provides forward secrecy. |
| M16-Q05 | **A** | Resetting the nonce allows decryption and replay. |
| M16-Q06 | **B** | It includes downgrade and side-channel attacks. |
| M16-Q07 | **A** | The SSID is the network name. |
| M16-Q08 | **A** | A rogue AP is an unauthorized AP on your network; an evil twin imitates a legitimate one. |
| M16-Q09 | **C** | It creates a backdoor into the wired network. |
| M16-Q10 | **D** | The captured handshake is then attacked offline. |
| M16-Q11 | **C** | aircrack-ng cracks keys; aireplay-ng injects frames; airmon-ng enables monitor mode. |
| M16-Q12 | **C** | Wash only identifies WPS-enabled APs. |
| M16-Q13 | **B** | Hidden SSIDs can be discovered with airodump-ng. |
| M16-Q14 | **A** | MAC addresses are visible in frames and easy to clone. |
| M16-Q15 | **D** | 802.11b/g use 2.4 GHz; 802.11n uses MIMO and reaches 600 Mbps. |
