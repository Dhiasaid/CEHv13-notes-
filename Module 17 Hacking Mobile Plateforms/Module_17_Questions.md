# CEH v13 - Module 17: Hacking Mobile Platforms - Practice Questions

> Exam domain: 7. Mobile, IoT and OT Hacking (10%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M17-Q01.** Which risk is M1 in the OWASP Mobile Top 10 (2024)?

- A) Insufficient cryptography
- B) Insecure data storage
- C) Insecure communication
- D) Improper credential usage

**M17-Q02.** What is SMiShing?

- A) Phishing via voice calls
- B) Phishing via email attachments
- C) Phishing carried out through SMS messages
- D) Phishing via QR codes

**M17-Q03.** What is bluesnarfing?

- A) Cloning a Bluetooth headset
- B) Stealing information from a device over Bluetooth
- C) Jamming Bluetooth
- D) Taking full control of a device over Bluetooth

**M17-Q04.** What is bluebugging?

- A) Gaining control of a device over Bluetooth to make calls or send messages
- B) Scanning for discoverable devices
- C) Reading contacts only
- D) Jamming the radio

**M17-Q05.** What does rooting do on Android?

- A) Encrypts the device
- B) Locks the bootloader
- C) Updates the baseband
- D) Gives privileged control of the OS by placing an su binary

**M17-Q06.** Which jailbreak type keeps the device jailbroken after every reboot without a computer?

- A) Untethered
- B) Semi-untethered
- C) Semi-tethered
- D) Tethered

**M17-Q07.** Which jailbreak type needs a computer to boot into jailbroken mode but boots normally otherwise?

- A) Semi-untethered
- B) Untethered
- C) Semi-tethered
- D) Tethered

**M17-Q08.** What is Agent Smith?

- A) A Bluetooth worm
- B) Malware that replaces legitimate Android apps and shows fraudulent ads
- C) A banking Trojan for SIM cards
- D) An iOS jailbreak tool

**M17-Q09.** Why is SS7 vulnerable?

- A) Operators trust each other and the protocol has weak authentication
- B) It has no signaling
- C) It uses open Wi-Fi
- D) It uses WEP encryption

**M17-Q10.** Simjacker exploits which component?

- A) The S@T Browser on SIM cards
- B) The baseband firmware
- C) The Bluetooth stack
- D) The app store

**M17-Q11.** What can an MDM solution do that is useful if a device is lost?

- A) Reinstall the SIM
- B) Change the carrier
- C) Remotely lock or wipe the device
- D) Increase battery life

**M17-Q12.** Which attack abuses iTunes Wi-Fi sync after the user taps 'Trust This Computer'?

- A) Jailbreaking
- B) Trustjacking
- C) Bluesnarfing
- D) Smishing

**M17-Q13.** Which exposed service on port 5555 lets attackers control Android devices?

- A) Telnet
- B) Android Debug Bridge (ADB) over TCP
- C) SMB
- D) RDP

**M17-Q14.** Which framework helps find an Android app's attack surface (exported components)?

- A) Responder
- B) HoneyBOT
- C) drozer
- D) Reaver

**M17-Q15.** Which framework performs static and dynamic analysis of mobile apps?

- A) Gobuster
- B) Whonix
- C) Cowrie
- D) MobSF (Mobile Security Framework)


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M17-Q01 | **D** | M9 is insecure data storage; M10 is insufficient cryptography. |
| M17-Q02 | **C** | Vishing is voice phishing. |
| M17-Q03 | **B** | Bluebugging is the takeover attack. |
| M17-Q04 | **A** | The attack requires no user knowledge. |
| M17-Q05 | **D** | Rooting removes sandbox protections and voids warranties. |
| M17-Q06 | **A** | Semi-untethered needs an on-device app to re-jailbreak after reboot. |
| M17-Q07 | **C** | A tethered device may not boot at all without the computer. |
| M17-Q08 | **B** | It disguises itself as popular apps. |
| M17-Q09 | **A** | Attackers can intercept calls and SMS and bypass SMS-based OTPs. |
| M17-Q10 | **A** | A malicious SMS makes the SIM run commands. |
| M17-Q11 | **C** | MDM also enforces passcodes and encryption. |
| M17-Q12 | **B** | The attacker can later access the device remotely. |
| M17-Q13 | **B** | Leaving TCP debugging enabled allows remote shell access. |
| M17-Q14 | **C** | drozer interacts with Android apps and IPC endpoints. |
| M17-Q15 | **D** | MobSF analyzes APK and IPA files automatically. |
