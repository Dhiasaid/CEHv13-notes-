# CEH v13 - Module 18: IoT and OT Hacking - Practice Questions

> Exam domain: 7. Mobile, IoT and OT Hacking (10%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M18-Q01.** Which is OWASP IoT Top 10 item #1?

- A) Weak, guessable or hardcoded passwords
- B) Insecure default settings
- C) Lack of physical hardening
- D) Insecure network services

**M18-Q02.** Which lightweight publish/subscribe protocol is widely used by IoT devices?

- A) FTP
- B) MQTT
- C) SMTP
- D) SNMP

**M18-Q03.** Which short-range wireless technology is based on IEEE 802.15.4 and supports mesh networking?

- A) NFC
- B) Wi-Fi 6
- C) LTE-M
- D) Zigbee

**M18-Q04.** What made the Mirai botnet possible?

- A) Open DHCP servers
- B) Weak WPA2 keys
- C) Zero-day firmware exploits only
- D) Default credentials on exposed IoT devices

**M18-Q05.** What makes BlueBorne dangerous?

- A) It needs root access
- B) It can compromise devices over Bluetooth without pairing or user interaction
- C) It needs a phishing email
- D) It needs a USB cable

**M18-Q06.** How does a rolling code attack work?

- A) The attacker brute forces the PIN
- B) The attacker sniffs Wi-Fi
- C) The attacker jams and captures a key fob code, then replays it later
- D) The attacker cracks WEP

**M18-Q07.** What does an FCC ID help an attacker or tester find?

- A) Firmware signatures
- B) Device specifications, internal photos and frequencies
- C) Admin passwords
- D) Open ports

**M18-Q08.** Which search engine is commonly used to find exposed IoT devices?

- A) Aircrack-ng
- B) Shodan
- C) Hashcat
- D) Wireshark

**M18-Q09.** Which Purdue Model level is the physical process (sensors and actuators)?

- A) Level 0
- B) Level 3
- C) Level 5
- D) Level 1

**M18-Q10.** Which level is the industrial DMZ between IT and OT?

- A) Level 2
- B) Level 4
- C) Level 3.5
- D) Level 0

**M18-Q11.** What are the default port and key weakness of Modbus/TCP?

- A) TCP 20000, with signed messages
- B) UDP 47808, with mandatory TLS
- C) TCP 102, with strong encryption
- D) TCP 502, with no built-in authentication or encryption

**M18-Q12.** Which port does Siemens S7 communication use?

- A) TCP 102
- B) TCP 2404
- C) TCP 502
- D) UDP 47808

**M18-Q13.** Which protocol uses UDP port 47808 in building automation?

- A) Modbus
- B) DNP3
- C) BACnet
- D) Omron FINS

**M18-Q14.** What is the role of an HMI in an ICS?

- A) It gives operators a graphical view and control of the process
- B) It stores the PLC firmware
- C) It routes traffic between VLANs
- D) It runs the field sensor

**M18-Q15.** Which tool is commonly used to analyze and extract IoT firmware images?

- A) Dirhunt
- B) Reaver
- C) Binwalk
- D) Hydra


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M18-Q01 | **A** | Default credentials are the main reason IoT botnets spread. |
| M18-Q02 | **B** | CoAP is another IoT protocol. |
| M18-Q03 | **D** | Bluetooth is 802.15.1. |
| M18-Q04 | **D** | Mirai scanned for Telnet with default passwords. |
| M18-Q05 | **B** | It affects many operating systems. |
| M18-Q06 | **C** | Tools: HackRF One and RFCrack. |
| M18-Q07 | **B** | FCC filings are public. |
| M18-Q08 | **B** | Censys and FOFA are alternatives. |
| M18-Q09 | **A** | Level 1 is basic control (PLCs). |
| M18-Q10 | **C** | It separates the enterprise zone from the manufacturing zone. |
| M18-Q11 | **D** | Anyone who can reach the device can send commands. |
| M18-Q12 | **A** | The s7-info Nmap script queries it. |
| M18-Q13 | **C** | DNP3 uses 20000; IEC 60870-5-104 uses 2404. |
| M18-Q14 | **A** | PLCs execute control logic; HMIs display and control. |
| M18-Q15 | **C** | Firmware Mod Kit and QEMU are also used. |
