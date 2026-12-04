# CEH v13 - Module 06: System Hacking - Practice Questions

> Exam domain: 3. System Hacking Phases and Attack Techniques (15%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M06-Q01.** Which password-cracking method takes the most time and effort?

- A) Dictionary attack
- B) Brute force attack
- C) Rule-based attack
- D) Rainbow table attack

**M06-Q02.** Why is LM hashing considered weak?

- A) Passwords are uppercased, padded to 14 characters and split into two 7-character halves
- B) It uses MD5 with a random salt
- C) It uses a 1024-bit RSA key
- D) It stores passwords in plain text

**M06-Q03.** Where does Windows store the password hashes of local accounts?

- A) The Run registry keys
- B) The SAM database
- C) NTDS.dit on every workstation
- D) The hosts file

**M06-Q04.** Which two services make up the Kerberos Key Distribution Center (KDC)?

- A) Authentication Service (AS) and Ticket Granting Service (TGS)
- B) Domain Controller and DNS
- C) Identity Provider and Service Provider
- D) Certificate Authority and Registration Authority

**M06-Q05.** A golden ticket is forged using the hash of which account?

- A) A service account
- B) KRBTGT
- C) Guest
- D) Administrator

**M06-Q06.** Which attack authenticates with a captured NTLM hash without cracking it?

- A) Brute force
- B) Rainbow table attack
- C) Dictionary attack
- D) Pass-the-hash

**M06-Q07.** Which attack requests service tickets for accounts with SPNs and cracks them offline?

- A) Kerberoasting
- B) Pass-the-ticket
- C) LLMNR poisoning
- D) DCSync

**M06-Q08.** Which tool is commonly used to poison LLMNR and NBT-NS and capture hashes?

- A) Nikto
- B) Ophcrack
- C) Responder
- D) Hashcat

**M06-Q09.** During a stack buffer overflow, which register does the attacker want to overwrite to redirect execution?

- A) EIP
- B) ESP
- C) EBP
- D) ESI

**M06-Q10.** What does ASLR do?

- A) Encrypts the stack
- B) Disables unused services
- C) Randomizes memory addresses of loaded modules
- D) Marks data pages as non-executable

**M06-Q11.** Which attack abuses directory replication to pull password data from a domain controller?

- A) Golden ticket
- B) Skeleton key
- C) LLMNR poisoning
- D) DCSync

**M06-Q12.** Which NTFS feature can hide data inside a file without changing its visible size?

- A) Volume shadow copies
- B) Alternate data streams
- C) Disk quotas
- D) Encrypting File System

**M06-Q13.** What is steganalysis?

- A) Encrypting a file
- B) Compressing a file
- C) Hiding data in an image
- D) Detecting hidden data in a carrier file

**M06-Q14.** An attacker gains access to another user's account at the same privilege level. What is this called?

- A) Vertical privilege escalation
- B) Persistence
- C) Horizontal privilege escalation
- D) Pass-the-hash

**M06-Q15.** Which is normally the first step when covering tracks on a compromised Windows system?

- A) Delete all user accounts
- B) Reboot the server
- C) Disable auditing
- D) Format the drive


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M06-Q01 | **B** | Brute force tries every possible combination; the others reduce the search space. |
| M06-Q02 | **A** | Each 7-character half can be cracked independently, which is very fast. |
| M06-Q03 | **B** | NTDS.dit holds domain accounts and exists on domain controllers only. |
| M06-Q04 | **A** | The KDC issues the TGT (AS) and service tickets (TGS). |
| M06-Q05 | **B** | Golden = KRBTGT hash (whole domain). Silver = a service account hash (one service). |
| M06-Q06 | **D** | The hash itself is used as the credential. |
| M06-Q07 | **A** | Kerberoasting targets service accounts; AS-REP roasting targets accounts without pre-authentication. |
| M06-Q08 | **C** | Responder answers name-resolution broadcasts and captures NTLM hashes. |
| M06-Q09 | **A** | EIP holds the address of the next instruction. |
| M06-Q10 | **C** | Marking data pages non-executable is DEP. |
| M06-Q11 | **D** | DCSync impersonates a domain controller to request replicated credentials. |
| M06-Q12 | **B** | Example: file.txt:hidden.txt. |
| M06-Q13 | **D** | Steganography hides data; steganalysis detects it. |
| M06-Q14 | **C** | Vertical escalation gains a higher privilege level. |
| M06-Q15 | **C** | Disable auditing, then clear or manipulate logs, and so on. |
