# CEH v13 – Module 06: System Hacking

> Personal study notes for the Certified Ethical Hacker (CEH) v13 exam.
> Items marked 🔎 are additions, corrections, or points to verify against the book.
> Only use these techniques in a lab you own or are explicitly authorized to test.

This is the longest module so far, so it's split into the five phases from the learning objectives: **gaining access → escalating privileges → maintaining access → hiding evidence → covering tracks.**

## Table of Contents

1. [Learning Objectives](#1-learning-objectives)
2. [Cracking Passwords: Windows Authentication](#2-cracking-passwords-windows-authentication)
3. [Password Cracking Concepts](#3-password-cracking-concepts)
4. [Non-Electronic and Active Online Attacks](#4-non-electronic-and-active-online-attacks)
5. [Kerberos and NTLM Attacks](#5-kerberos-and-ntlm-attacks)
6. [Other Active Online Attacks](#6-other-active-online-attacks)
7. [Passive Online and Offline Attacks](#7-passive-online-and-offline-attacks)
8. [Password Recovery / Cracking Tools and Defenses](#8-password-recovery--cracking-tools-and-defenses)
9. [LLMNR/NBT-NS and SMB Attacks](#9-llmnrnbt-ns-and-smb-attacks)
10. [Vulnerability Exploitation](#10-vulnerability-exploitation)
11. [Buffer Overflow](#11-buffer-overflow)
12. [Active Directory Enumeration and Mapping](#12-active-directory-enumeration-and-mapping)
13. [Privilege Escalation](#13-privilege-escalation)
14. [Maintaining Access](#14-maintaining-access)
15. [Hiding Files: Rootkits](#15-hiding-files-rootkits)
16. [Hiding Files: NTFS Data Streams](#16-hiding-files-ntfs-data-streams)
17. [Steganography and Steganalysis](#17-steganography-and-steganalysis)
18. [Establishing and Maintaining Persistence](#18-establishing-and-maintaining-persistence)
19. [Post Exploitation (Linux/Windows)](#19-post-exploitation-linuxwindows)
20. [Covering Tracks](#20-covering-tracks)
21. [Quick Recall Cheat Sheet](#21-quick-recall-cheat-sheet)

---

## 1. Learning Objectives

- Explain the different techniques to gain access to a system
- Apply privilege escalation techniques
- Explain different techniques to gain and maintain remote access to a system
- Describe different types of rootkits
- Explain steganography and steganalysis techniques
- Apply different techniques to hide evidence of compromise
- Apply various system hacking countermeasures

---

## 2. Cracking Passwords: Windows Authentication

### Security Accounts Manager (SAM) database

- Windows implements the SAM database as a **registry hive**, storing passwords in **hashed format**.
- The SAM file **cannot be copied directly** because it is locked with an exclusive filesystem lock while Windows is running.
- Attackers **dump the on-disk content** of the SAM file using various techniques to obtain the password hashes.
- The hashes are encrypted with the **SYSKEY** function.

### Where SAM hashes are stored

| Item | Value |
|---|---|
| **File location** | `%SystemRoot%\system32\config\SAM` |
| **Registry hive** | `HKEY_LOCAL_MACHINE\SAM` |
| **Stores** | LM or NTLM hashed passwords |

> Many later Windows versions **disable LM hashes by default**.

### Windows authentication protocols

| Protocol | Description |
|---|---|
| **NTLM** | The **default** protocol; doesn't rely on a formally published open standard, so it doesn't guarantee effective operation in all cases. Combines the **NTLM authentication protocol** and the **LAN Manager (LM) authentication protocol**, and includes LM, NTLMv1, and NTLMv2 methods. |
| **Kerberos** | A network authentication protocol providing **strong authentication through secret-key cryptography**. Uses a **KDC (Key Distribution Center)**, made up of an **AS (Authentication Server)** and a **TGS (Ticket Granting Server)**, and uses **tickets** to prove a user's identity. |

> Microsoft has **upgraded authentication from NTLM to Kerberos** as the default for domain environments, but NTLM is still used as a fallback.

### Tools to extract password hashes

| Tool | Notes |
|---|---|
| **pwdump7** | Dumps SAM password hashes |
| **Mimikatz** | Extracts passwords, hashes, PINs, and Kerberos tickets from memory |
| **DSInternals** | PowerShell module for AD/DS internals, including hash extraction |
| **Hashcat** | Password recovery / hash cracking |
| **Pycrack** | Python-based password cracking |

### NTLM authentication process (step by step)

1. The client types a username and password.
2. Windows runs the password through a **hash algorithm** and generates a hash for the entered password.
3. The client sends a **login request** to the domain controller (DC).
4. The DC generates a **"nonce"** and sends it to the client.
5. The client **encrypts the nonce** with the hash of the user's password and sends it back to the DC.
6. The DC retrieves the password hash from the **SAM** and uses it to encrypt the same nonce, then compares the two results.

> The negotiation of which authentication protocol to use between client and server is accomplished through **SSP (Security Support Provider)**.

### Kerberos authentication (concept)

Kerberos provides **strong, mutual authentication** for client/server applications through secret-key cryptography — **both the server and the user verify each other's identity**. Messages are protected against **replay attacks and eavesdropping**.

- Relies on a trusted third party, the **KDC**, made of **AS** and **TGS**.
- Provides the user with a **TGT (Ticket Granting Ticket)** to access specific services.

---

## 3. Password Cracking Concepts

**Password cracking:** recovering passwords from data transmitted by, or stored on, a computer system.

**Stated purpose:** to help a user recover a forgotten or lost password. (In practice, also used by attackers to gain unauthorized access.)

### Types of password attacks

| Type | Description |
|---|---|
| **Non-electronic** | Social engineering, dumpster diving, etc. — no direct interaction with the system. |
| **Active online** | Password guessing, brute forcing, password spraying, mask attack, hash injection, etc. — directly interacting with the live system/account. |
| **Passive online** | Monitoring or recording data passing over a communication channel, e.g., wire sniffing, MITM, replay attacks. |
| **Offline** | Recovering cleartext passwords from a dumped password hash, without touching the live system again. |

---

## 4. Non-Electronic and Active Online Attacks

### Non-electronic (social engineering)

| Technique | Description |
|---|---|
| **Shoulder surfing** | Stealing passwords by hovering near legitimate users and watching them enter credentials. 🔎 (your notes wrote "shoulder sniffing") |
| **Dumpster diving** | Checking the contents of discarded media/documents for sensitive information. |

### Dictionary attack

Using wordlists (dictionaries) to guess passwords; applicable in both **cryptanalysis** and in bypassing **authentication and access control**.

**Methods to improve a dictionary attack:**

- Use several different dictionaries
- Use string manipulations
- Tailor wordlists to the target
- Incorporate passwords from known **data breaches** into the wordlist
- Add symbols and numbers
- If a password policy is known, adjust the wordlist to match it
- Avoid triggering **account lockouts**
- Use tools that support **parallel processing**

### Brute force attack

Produces (tries) every possible key/combination to find the correct one.

> **Cryptanalysis** is a brute-force attack on encryption that searches the entire keyspace.

**Performing a brute force attack (example workflow with John the Ripper):**

```bash
# Obtain a wordlist (e.g., rockyou.txt), or build a custom one
# Create a custom dictionary of candidate passwords
john --wordlist=custom.txt --rules --stdout > candidates.txt

# Crack NTLM hashes with John the Ripper
john --format=NT hashes.txt
```

### Related attack variants

| Variant | Description |
|---|---|
| **Rule-based attack** | Used when the attacker already has **some information** about the password (format, pattern). |
| **Hybrid attack** | Combines a dictionary with brute-force/rule elements; **depends on the dictionary** used. |
| **Password spraying** | 🔎 Targets **many user accounts simultaneously** using one or a small set of commonly used passwords, to avoid account lockouts. (Your notes labeled this "syllable attack" — syllable attack is actually a different technique that builds guesses from syllables/word fragments; password spraying is the one-password-many-accounts technique described in your text.) |
| **Mask attack** | Recovers passwords from hashes using a defined **pattern/mask** (e.g., known length, character set) instead of a full dictionary. Tool: **Hashcat**, which can use `--hash-type`/hashmode options to identify the type of hash. |

**Tools:** THC-Hydra · Metasploit · Rubeus · ADFSBrute · CrackMapExec

### Password guessing

- Trying **default passwords** (lookup sites: FortyPoundHead, CIRT, RouterPasswords, Default-Password, 192-168-1-1.mobi/ip)
- Trojans/spyware **keyloggers** to capture credentials as they're typed

---

## 5. Kerberos and NTLM Attacks

### Hash injection / Pass-the-Hash

Using a captured password **hash** directly to authenticate, without ever knowing the plaintext password.

### LLMNR/NBT-NS poisoning

**LLMNR (Link-Local Multicast Name Resolution)** and **NBT-NS (NetBIOS Name Service)** are two Windows components used for **name resolution** of hosts on the same local link. They are **enabled by default** in Windows.

**Attack flow:**

1. A user tries to connect to a data-sharing resource by name.
2. If normal DNS fails, the user's machine broadcasts an **LLMNR/NBT-NS** request asking "does anyone know this hostname?"
3. The **attacker replies**, falsely claiming to be the requested resource.
4. The victim sends its credentials (hash) to the attacker, believing it's talking to the real server.

**Tools:** Responder · Internal Monologue Attack

### Cracking Kerberos passwords

| Attack | Target | Idea |
|---|---|---|
| **Kerberoasting** | TGS (Ticket Granting Service tickets) | Extract service tickets identified by **SPNs (Service Principal Names)** and crack them offline. |
| **AS-REP Roasting** | TGT (Ticket Granting Ticket) | Targets accounts with **Kerberos pre-authentication disabled**. |

#### AS-REP Roasting (step by step)

- **Prerequisite:** the target account has **"Do not require Kerberos preauthentication"** enabled, and the attacker needs DC access and (optionally) a domain account.
1. Check whether the target account has pre-auth disabled.
2. Send an **AS (Authentication Service)** request for that account.
3. The DC responds with a **TGT** for the requested account (since no pre-auth proof is required).
4. Crack the encrypted TGT offline with **John the Ripper**.

#### Kerberoasting (step by step)

Allows an attacker with valid (even low-privilege) credentials to extract **TGS tickets**, which are identified by their SPNs.

1. **Legitimate login** to the domain with any valid account.
2. Use the **TGT** to request **TGS tickets** for services with registered SPNs.
3. Use **Rubeus** to extract these TGS tickets from system memory.
4. Perform an **offline brute-force attack** on the extracted tickets with **John the Ripper**.

### Pass-the-Ticket attack

Authenticating to a Kerberos-protected system **using a stolen ticket**, without ever needing the user's password.

| Ticket type | Description |
|---|---|
| **Silver ticket** | Used to access a **specific service** that offers the targeted service (forged using the service account's hash). |
| **Golden ticket** | Forged using the **KRBTGT account's NTLM hash** (from the KDC), allowing creation of TGTs for **any profile in the AD** — effectively total domain control. |

**Tool: Mimikatz** — passes a TGT to other computers and signs in using the victim's tickets; also extracts passwords, hashes, PINs, and Kerberos tickets.

### NTLM relay attack

The attacker **intercepts and relays** NTLM authentication requests between a client and a server to **impersonate the client** and gain unauthorized access.

**Tools:** Responder · ntlmrelayx (Impacket) · Metasploit

**Steps:**

1. Install and launch **Responder**.
2. Set up the NTLM relay using `impacket-ntlmrelayx.py`.

---

## 6. Other Active Online Attacks

| Attack | Description |
|---|---|
| **Combinator attack** | Combines entries from one dictionary with entries from a second dictionary to form new candidate passwords. |
| **Fingerprint attack** | 🔎 Uses statistical fingerprints of known password patterns to generate likely candidates (verify exact definition in the book). |
| **PRINCE attack** | **P**robability **I**nfinite **C**hained **E**lements — chains together words/fragments based on probability to generate candidates (hence "PRINCE"). |
| **Toggle-case attack** | Tries different capitalization combinations of a candidate word. |
| **Markov-chain attack** | Generates candidate passwords based on the statistical likelihood of character sequences (Markov model of real passwords). |
| **GPU-based attack** | Uses GPU parallel processing to massively speed up hash cracking. |

---

## 7. Passive Online and Offline Attacks

### Passive online attacks

| Attack | Description |
|---|---|
| **Wire sniffing (packet sniffing)** | A form of wiretapping where the attacker sniffs credentials in transit by capturing network packets. |
| **MITM / replay attacks** | A third party intercepts communication between two parties **without their knowledge**, and may capture and later replay the credentials/session. |

### Offline attacks

Occur when the attacker **checks the validity of candidate passwords against an already-obtained hash**, without further interaction with the live system.

| Attack | Description |
|---|---|
| **Rainbow table attack** | Uses precomputed tables of hash-to-plaintext mappings to reverse hashes quickly. |
| **Distributed network attack (DNA)** | Splits the cracking workload across many machines on a network. The **Network Traffic dialog** helps discover network speed and the **work-unit length** used by DNA clients; a DNA client can keep working without contacting the DNA server for the duration of its work unit, and contacts the server again at the start and end of that unit. |

---

## 8. Password Recovery / Cracking Tools and Defenses

### Password recovery tools

- Elcomsoft Distributed Password Recovery
- Passware Kit Forensic
- Hashcat
- PCUnlocker
- Lazesoft Recover My Password
- Passper WinSenior

### Password cracking tools

- L0phtCrack
- THC-Hydra
- RainbowCrack

### Password salting

Adding **random strings of characters (a "salt")** to a password before computing its hash, so identical passwords don't produce identical hashes — this defeats precomputed rainbow tables.

### Defending against password cracking

- Follow password best practices
- Enable information security **auditing**
- Restrict the use of similar/reused passwords
- Don't share passwords
- Don't use cleartext protocols
- Set a password change policy
- Enable **SYSKEY**
- Monitor servers
- ...and more

### Defending against LLMNR/NBT-NS poisoning

- **Disable LLMNR**
- **Disable NBT-NS**

**Detection tools:** Vindicate · Respounder · Got-Responded 🔎 (verify tool name spelling)

### Detecting SMB attacks

- Monitor and analyze SMB traffic
- Set up alerts
- Detect failed login attempts
- Identify the use of SMB tools and scripts
- Detect unusual file and share access patterns
- Watch for suspicious network connections
- Watch for changes in SMB configurations
- Watch for ransomware indicators
- Use IDS and IPS
- Use EDR and SIEM

### Countermeasures against SMB attacks

- Disable SMB if not needed
- Patch Windows
- Limit SMB access
- Implement strong policies
- Incorporate advanced threat detection solutions
- Disable older versions of the SMB protocol (SMBv1)
- ...and more

---

## 9. LLMNR/NBT-NS and SMB Attacks

> See section 5 for the LLMNR/NBT-NS attack flow itself; this section is a placeholder in case your book treats it as its own numbered topic. Merge with section 5/8 if the book doesn't separate them. 🔎

---

## 10. Vulnerability Exploitation

### General exploitation steps

1. Identify the vulnerability
2. Determine the risk associated with it
3. Determine the capability (what the exploit can achieve)
4. Develop the exploit
5. Select a method for delivering it
6. Generate and deliver the payload
7. Gain remote access

### Vulnerability exploit and proof of concept (PoC) development

**PoC:** a demonstration of the **existence and impact** of a vulnerability in software or networks.

**Exploit sites** are used to: identify a vulnerable service, search for known exploits, download exploit code, edit the exploit, execute it, and perform post-exploitation.

**Examples:** Exploit-DB · VulDB · OSV · MITRE CVE

### Tools

| Tool | Description |
|---|---|
| **WES-NG (Windows Exploit Suggester – Next Generation)** | Python-based tool that suggests exploits for vulnerabilities found on a target Windows OS. |
| **Metasploit Framework** | A penetration-testing toolkit, exploit development platform, and research tool with hundreds of working remote exploits for various platforms. |

### Metasploit modules

| Module | Purpose |
|---|---|
| **Exploit** | Code that takes advantage of a vulnerability |
| **Payload** | Code that runs on the target after successful exploitation |
| **Auxiliary** | Supporting modules, e.g., port scanning |
| **NOPS** | No-operation instructions (padding for exploit reliability) |
| **Encoder** | Encodes payloads to avoid bad characters/detection |
| **Evasion** | Helps bypass security controls (AV/EDR) |
| **Post** (post-exploitation) | Modules used after gaining access (e.g., gathering more info, pivoting) |

### AI-powered vulnerability exploitation tools

- Nebula
- DeepExploit

---

## 11. Buffer Overflow

### Stack memory registers (x86)

| Register | Full name | Purpose |
|---|---|---|
| **EBP** | Extended Base Pointer ("StackBase") | Stores the address of the **first** data element placed on the stack (base of the current stack frame). |
| **ESP** | Extended Stack Pointer | Stores the address of the **next** data element to be stored on the stack (top of stack). |
| **EIP** | Extended Instruction Pointer | Stores the address of the **next instruction** to execute — overwriting this is the classic goal of a stack-based buffer overflow. |
| **ESI** | Extended Source Index | Maintains the source index for string operations. |
| **EDI** | Extended Destination Index | Maintains the destination index for string operations. |

### Heap-based overflow

Occurs when a block of **heap**-allocated memory is written to **without bounds checking**. This can overwrite dynamic object pointers, heap headers, heap-based data, virtual function tables, etc. Attackers exploit this to **take control of the program's execution**.

### Windows buffer overflow exploitation (methodology)

1. Perform **spiking**
2. Perform **fuzzing**
3. Identify the **offset**
4. Overwrite the **EIP** register
5. Identify **bad characters**
6. Identify the **right module**
7. Generate **shellcode**
8. Gain **root/admin access**

### Return-Oriented Programming (ROP)

An exploitation technique used to execute arbitrary malicious code **despite security protections** such as code signing and executable-space protection, by chaining together existing code fragments ("gadgets") already present in memory.

### Bypassing ASLR and DEP

| Mechanism | What it does |
|---|---|
| **ASLR (Address Space Layout Randomization)** | Randomizes the memory addresses used by system/application processes, making it harder for attackers to predict where their payload lands. |
| **DEP (Data Execution Prevention)** | Prevents code execution in memory regions not explicitly marked as executable, blocking many exploits that rely on running code from non-executable memory. |

Despite their effectiveness, determined attackers have developed bypass techniques under certain conditions (e.g., ROP, heap/JIT spraying).

### Heap spraying

Flooding the free space of a target process's **memory heap** with many copies of malicious code/payload, exploiting existing memory-based vulnerabilities (such as buffer overflows) to **bypass ASLR and DEP**. By saturating the heap, attackers increase the likelihood that their payload ends up in an executable/predictable location. Commonly used to **exploit web browsers**.

### JIT spraying

Attackers craft malicious **JavaScript** and force the target browser to execute it; the **JIT (Just-In-Time) compiler** dynamically generates machine code from it. Attackers then exploit vulnerabilities in the JIT compiler (memory corruption bugs, buffer overflows, etc.) to manipulate the generated machine code and redirect execution to their payload.

### Exploit chaining

Also called **vulnerability chaining**: a cyberattack that **combines multiple exploits/vulnerabilities** to infiltrate and compromise a target from its root level, where no single vulnerability alone would be enough.

---

## 12. Active Directory Enumeration and Mapping

### Domain mapping (BloodHound)

AD domain mapping shows the **overall architecture** of an AD domain's structure and the **trust relationships** between users and groups, in a graphical (GUI) format.

**Tool:** BloodHound

### Post-AD enumeration using PowerView

Attackers enumerate AD to extract **users, groups, domains, and other resources** from the target environment, using PowerShell tools such as **PowerView** (`PowerView.ps1`, used in CRTP training).

| Task | Command(s) |
|---|---|
| Enumerate the domain | `Get-ADDomain`, `Get-NetDomain` |
| Enumerate domain controllers | `Get-NetDomainController` |
| Enumerate domain users | `Get-NetUser` |
| Enumerate domain computers | `Get-NetComputer` |
| Enumerate domain groups | `Get-NetGroup` |
| Enumerate domain shares | `Invoke-ShareFinder` |
| Enumerate GPOs and OUs | `Get-NetGPO` |
| Enumerate ACLs | `Get-ObjectAcl -SamAccountName "users" -ResolveGUID` |
| Enumerate domain trusts/forests | `Get-NetForest`, and more |

### Domain trusts

| Trust type | Description |
|---|---|
| **One-way (unidirectional)** | Users in a **trusted domain** can access resources of a **trusting domain**, but not vice versa. |
| **Two-way (bi-directional)** | Users of **either domain** can access resources in the other. |

### Identifying insecurities with GhostPack (Seatbelt)

Attackers use **Seatbelt** to collect host information, including PowerShell security settings, Kerberos tickets, and items in the Recycle Bin, performing security checks to find insecurities that could be exploited for further attacks.

### Buffer overflow detection tools

- OllyDbg
- Veracode
- Flawfinder
- Kiuwan
- Splint
- Valgrind

### Defending against buffer overflow

- Develop programs following **secure coding practices and guidelines**
- Use **ASLR** to randomize data-region address-space locations
- **Validate arguments** and minimize code requiring root privileges
- ...and more

---

## 13. Privilege Escalation

**Privilege escalation (PVE):** going from a lower-privileged account (e.g., user) to a higher-privileged one (e.g., root/admin).

| Type | Description |
|---|---|
| **Horizontal** | Gaining access to resources with **similar** access permissions (e.g., another user's account at the same level). |
| **Vertical** | Gaining **higher** access permissions than originally held. |

### PVE using DLL hijacking

If an attacker can place a **malicious DLL** in an application's directory (where it will be loaded ahead of the legitimate one), the application will execute the malicious DLL instead.

**Tool:** Spartacus

### PVE by exploiting known vulnerabilities

Many public vulnerability repositories let attackers search for exploits based on the target's OS and installed software.

**Sites:** Exploit-DB (exploit-db.com) · VulDB (vuldb.com)

### PVE using dylib hijacking (macOS)

Similar concept to Windows DLL hijacking. macOS provides legitimate mechanisms, such as the **`DYLD_INSERT_LIBRARIES`** environment variable, that can force the loader to automatically load malicious libraries into a target running process.

### PVE using Spectre and Meltdown

| Vulnerability | Description |
|---|---|
| **Spectre** | Tricks a processor's **speculative execution** feature into exposing restricted data it predicted it might need. |
| **Meltdown** | Found in affected Intel and ARM (Apple-deployed) processors; tricks a process into accessing **out-of-bounds memory** by exploiting CPU optimization mechanisms such as speculative execution. |

### PVE using named pipe impersonation

**Named pipes** in Windows let running processes communicate legitimately via a shared "file": process A writes a message, process B reads it. Attackers exploit this mechanism to escalate privileges to an account with higher access.

### Privilege escalation by exploiting misconfigured services

If attackers can't find a zero-day, they try abusing **misconfigured services**:

| Misconfiguration | Description |
|---|---|
| **Unquoted service paths** | When a service's executable path isn't enclosed in quotation marks, Windows may try to execute an attacker-planted file earlier in the (ambiguous) path before reaching the real executable. |
| **Service object permissions** | A misconfigured service permission may let an attacker **modify or reconfigure** the service's attributes. |
| **Unattended installs** | Files that let Windows be deployed **without administrator intervention** can contain stored credentials attackers can extract. |

### Pivoting and relaying to hack external machines

Performed **after** successfully compromising a target system, to find detailed information about the wider target network and reach systems otherwise inaccessible from the attacker's own network.

| Technique | Steps |
|---|---|
| **Pivoting** — compromise a system, get a remote shell, bypass the firewall, and "pivot" through it to reach other vulnerable systems | 1. Discover live hosts in the network<br>2. Set up routing rules<br>3. Scan ports of live systems<br>4. Exploit vulnerable services |
| **Relaying** | 1. Set up port forwarding rules<br>2. Access system resources |

### PVE using misconfigured NFS

NFS (**port 2049**, via RPC) is used to share/access data over a secured intranet. A **misconfigured NFS** can let an attacker gain **root-level access** through a regular or low-privilege user account, and can expose sensitive data in transit for further attacks.

### PVE using UAC bypass

Techniques for **bypassing User Account Control (UAC)** protection:

- Bypassing UAC via memory injection
- Bypassing UAC through the `fodhelper` registry key
- Bypassing UAC through the `eventvwr` registry key
- Bypassing UAC through COM handler hijacking

### Other PVE techniques (named, not detailed in your notes)

- Abusing root/logon initialization scripts
- Modifying domain policy

### Retrieving password hashes via DCSync attack

**Stages (attack chain):**

1. External recon
2. Compromise a targeted machine
3. Internal recon
4. Local Privilege Escalation (LPE)
5. Send commands to the DC
6. Admin-level recon
7. Malicious RCE (remote code execution)
8. Gain domain admin credentials

**Tool:** Mimikatz

### PVE by abusing ADCS

🔎 Abusing **Active Directory Certificate Services** misconfigurations to escalate privileges or impersonate users (details not covered in your notes — check the book for specific ESC-style attack names if listed).

### Other privilege escalation techniques (list)

- Access token manipulation
- Parent PID spoofing
- App shimming
- Filesystem permission weakness
- Path interception
- Abusing accessibility features
- SID history injection
- COM hijacking
- Scheduled tasks (Windows or Linux)
- Launch daemon (macOS)
- Plist modification (macOS)
- SetUID and SetGID (Linux)
- Web shell
- Abusing sudo rights
- Abusing SUID/SGID permissions
- Kernel exploits
- Abusing `.` in `PATH`
- Abusing elevation control mechanisms on macOS
- ...and more

**Tools:** BeRoot · Pwncat

### Defending against privilege escalation

- Restrict interactive logon privileges
- Run users and applications with the **lowest privileges** (principle of least privilege)
- Implement **multi-factor authentication and authorization**
- ...and more

---

## 14. Maintaining Access

Techniques/tools: **backdoors · crackers · keyloggers · spyware**

### Remote Code Execution (RCE) techniques for maintaining access

- Exploitation for client execution
- WMI (Windows Management Instrumentation)
- WinRM (Windows Remote Management)

**Tool:** DameWare Remote Support

### Keyloggers

Software or hardware that records keystrokes (keystroke logging) on a target computer or network of computers.

### Spyware

Stealthy computer monitoring software that secretly records user activity on a target computer.

**Tools:** Spytech SpyAgent · Spyrix Personal Monitor

**Types of spyware:**

Desktop · Email · Internet · Child-monitoring · Screen-capturing · USB · Audio · Video · Print · Telephone

### Defending against keyloggers

- Use pop-up blockers and avoid opening junk emails
- Install anti-spyware/antivirus programs and keep signatures up to date
- Install professional firewall software and anti-keylogging software

---

## 15. Hiding Files: Rootkits

**Rootkits:** software designed to gain access to a computer **without being detected** — malware that helps attackers gain and keep unauthorized access while performing malicious activities. The ultimate goal is **root-level privileges**.

### Types of rootkits

| Type | Description |
|---|---|
| **Hypervisor level** | Runs below the OS, controlling the virtualization layer. |
| **Hardware/firmware rootkit** | Hides in device/firmware code. |
| **Kernel level** | Runs with the kernel's privileges — very hard to detect. |
| **Boot-loader level (bootkit)** | Infects the boot process before the OS loads. |
| **Application/user-mode level** | Replaces or patches normal application binaries. |
| **Library-level rootkit** | Patches system libraries/APIs. |
| **Memory rootkit** | Resides in RAM only; disappears on reboot. |

### How a rootkit works

- **Hooks:** intercepting and redirecting system function calls
- **DKOM (Direct Kernel Object Manipulation):** directly modifying kernel data structures to hide processes, drivers, etc.

### Popular rootkits

- FudModule rootkit
- FireChili rootkit

### Detecting rootkits

- Integrity-based detection
- Signature-based detection
- Heuristic/behavior-based detection
- Runtime execution path profiling
- Cross-view–based detection
- Using an alternative trusted medium (e.g., booting from a clean OS to inspect the disk)
- Analyzing memory dumps
- Virtualization-based analysis

> You can also detect rootkits by examining the **filesystem and registry** for anomalies.

### Defending against rootkits

- Reinstall the OS/apps from a **trusted source**
- Maintain well-documented, automated installation procedures
- ...and more

### Anti-rootkit tools

- GMER
- Stinger
- Avast One 🔎 (your note said "avast ne")
- TDSSKiller
- Malwarebytes Anti-Rootkit
- AVG Rootkit Scanner

---

## 16. Hiding Files: NTFS Data Streams

**NTFS** stores a file using **two data streams** alongside the file's attributes: one stores a **security descriptor**, the other stores the **actual data within the file**. This lets attackers hide data in an "alternate data stream" (ADS) attached to a normal, visible file, without changing the file's apparent size.

### How to create NTFS alternate data streams (example)

```cmd
C:\> notepad myfile.txt:lion.txt
:: click "Yes" to create the new file, enter some data, and save

C:\> notepad myfile.txt:tiger.txt
:: click "Yes" to create the new file, enter some data, and save

:: myfile.txt's visible file size stays at 0 bytes

:: to view/modify the hidden stream data again:
notepad myfile.txt:lion.txt
notepad myfile.txt:tiger.txt
```

### NTFS stream manipulation (attack example)

1. **Hide `trojan.exe` inside `readme.txt`** as an alternate data stream.
2. **Create a link** to the `trojan.exe` stream hidden inside `readme.txt`.
3. **Execute the trojan** via that link.

### Defending against NTFS stream abuse

- Delete hidden NTFS streams
- Use a third-party **file integrity checker**
- Avoid writing important data to ADSs
- ...and more

### NTFS stream detectors

- StreamArmor
- Stream Detector
- GMER
- ADS Scanner
- Streams (Sysinternals)
- AlternateStreamView

---

## 17. Steganography and Steganalysis

**Steganography:** the art of hiding data "behind" other data, **without the victim's knowledge**.

### Technical steganography

- **Invisible link**
- **Microdots**
- **Computer-based methods**

### Linguistic steganography

- **Semagrams**
- **Open codes**

### Types of steganography (by carrier)

Image · Document · Folder · Video · Audio · Whitespace · Web · SNMP 🔎 · Natural text · Hidden OS · C++ source code · Compressed data

> 🔎 Your note had "smap"; I interpreted it as **SNMP**, but it may also mean something else in context — please verify against the book.

### Whitespace steganography

**Tool:** SNOW

### Steganalysis

The process of **discovering the existence** of hidden information in a medium. It has two broad goals: **detection** and **distortion** (of the hidden message).

### Steganalysis methods

- Stego-only attack
- Known-stego attack
- Known-message attack
- Known-cover attack
- Chosen-message attack
- Chosen-stego attack
- Chi-square attack
- Distinguishing statistical attack
- Blind classifier attack

### Steganography detection tools

- Zsteg
- StegoVeritas
- Stegextract
- StegoHunt
- Steganography Studio 🔎 (your note said "steagno studio")
- VSL (Virtual Steganographic Laboratory)

---

## 18. Establishing and Maintaining Persistence

Attackers establish persistence by executing malicious code on the target device, often by tricking the victim into opening a malware-loaded file or downloading a malicious program.

### Sticky Keys attack

By replacing the Sticky Keys binary (`sethc.exe`) at the Windows logon screen, an attacker can later **restart the system and press Shift five times**, which opens a **Command Prompt window with system-level access** — without logging in.

### Abusing boot or logon autostart execution

Attackers take advantage of system **boot or logon autostart** programs to escalate privileges and run persistent attacks, by applying custom configuration settings on the compromised machine.

### Domain dominance through different paths

**Domain dominance:** taking control over critical assets such as domain controllers (DCs), gaining access to other networked resources on an ongoing basis.

| Technique | Description |
|---|---|
| **RCE on the DC** | Attackers execute malicious code on the DC via CLI to launch a domain dominance attack, maintaining persistence to act over time without detection. |
| **Attacking DPAPI (Data Protection API)** | DPAPI is Windows' unified location for cryptographically secured files, browser passwords, and other critical data. Domain controllers hold a **master key** that can decrypt DPAPI-protected files across the domain. |
| **Malicious replication** | Creates an exact copy of user data using admin credentials. |
| **Skeleton key attack** | Malware that injects false credentials into DCs, creating a **backdoor password** usable for any account. Executed with `misc::skeleton` in Mimikatz on each DC. |
| **Golden ticket attack** | A post-exploitation technique granting **complete control over the entire AD**, by compromising the **KRBTGT** account hash to forge valid TGTs. |
| **Silver ticket attack** | A post-exploitation technique that forges a fake **TGS** ticket, granting access to **only a single service**, unlike the golden ticket's domain-wide control. |
| **Persistence via AdminSDHolder** | `AdminSDHolder` is an AD object that protects high-privilege accounts/groups from accidental permission changes. The **SDProp** process periodically compares privileged accounts' permissions to AdminSDHolder's ACL and overwrites any difference — attackers who modify AdminSDHolder's own ACL can make their backdoor permissions **persist automatically**. |
| **Persistence via WMI event subscription** | Attackers use **WMI event subscriptions** to trigger execution of malicious code when specific events occur, surviving reboots. Can be set up via `wmic`, WMI-Persistence scripts, or **PowerLurk**. |

### Overpass-the-Hash attack

An extension of **pass-the-ticket** and **pass-the-hash** attacks: a credential theft-and-reuse attack that lets attackers perform malicious activities on compromised devices or environments.

**Tool:** Mimikatz

---

## 19. Post Exploitation (Linux/Windows)

### Linux post exploitation

| Category | Example commands |
|---|---|
| **Filesystem** | `find`, `chmod`, `sudo -l` |
| **Information gathering** | `ps -ef`, `mount`, `route -n`, etc. |

### Windows post exploitation

| Category | Example commands |
|---|---|
| **Hidden files** | `dir /a:h`, `findstr` |
| **Hash computing** | `Get-FileHash` |
| **Registry** | `reg query` |
| **Scheduled tasks** | `schtasks`, `tasklist /svc` |
| **WMIC** | `wmic os where primary='TRUE'` |
| **Net commands** | `net config`, `net view`, `net share` |
| **Network info** | `arp -a`, `ipconfig /all`, `getmac`, etc. |
| **Services** | `sc`, `net`, `netsh` |
| **RCE / process control** | `wmic`, `taskkill.exe`, `tasklist.exe` |
| **Sysinternals** | `psexec -i` |
| **Authenticated remote exec** | WMI exec via PowerShell, Metasploit (`msf`) |

### Defending against persistence / domain dominance

- Frequently change the **KRBTGT** password
- Use (protect) admin credentials carefully
- Grant access permissions following least privilege
- Perform regular **system patching**
- Monitor **Kerberos TGT** issuance/usage
- ...and more

---

## 20. Covering Tracks

**Covering tracks:** one of the final stages of system hacking, where the attacker tries to **hide and avoid detection** by removing the "tracks" (logs) generated while accessing the target network or computer.

### Techniques used for covering tracks

- Disabling auditing
- Manipulating logs
- Covering tracks on the network
- Covering tracks on the OS
- Deleting files
- Disabling Windows functionality
- Hiding artifacts

### Disabling auditing

One of the first steps for an attacker with command-line access: determine the **auditing status** of the target system, locate sensitive files (such as password files), and implant automatic information-gathering tools (keystroke loggers, network sniffers).

**Tool:** `auditpol`

### Cleaning logs

| Method | Notes |
|---|---|
| `clear_event_viewer_logs.bat` | Batch script to clear Event Viewer logs |
| **Meterpreter** | `clearev` command (🔎 your note had "perpretershell.prompt") |
| **PowerShell** | `Clear-EventLog` to clear PowerShell/event logs |

**Manually clearing event logs (GUI):**

Start → Control Panel → System and Security → Windows Tools → Event Viewer → right-click the log → Clear Log

**On Linux:**

```bash
cd /var/log
# open and edit/delete the relevant log file
nano /var/log/<filename.log>
```

### Clearing online tracks

- Use private browsing
- Delete browser history
- Disable stored history
- Delete private data
- Clear cookies on exit
- Clear cache
- ...etc.

### Covering Bash shell tracks

- Disabling history (`unset HISTFILE`, `HISTSIZE=0`)
- Clearing the history (`history -c`)
- Clearing the user's complete history (clearing `~/.bash_history`)
- Shredding the history file (`shred` to prevent forensic recovery)

### Covering tracks on a network

- Using **reverse HTTP shells**
- Using **reverse ICMP tunnels**
- Using **DNS tunneling**
- Using **TCP parameter manipulation**

### Covering tracks on an OS

- Windows
- UNIX/Linux

### Deleting files securely

- `cipher.exe` (Windows — can securely overwrite free disk space)

### Disabling Windows functionality (anti-forensics)

- Disable the **last access timestamp**
- Disable **Windows Hibernation**
- Disable **Windows virtual memory** (pagefile)
- Disable **System Restore points**
- Disable the **Windows Prefetch** feature
- Delete **Windows activity history**
- Delete **incognito/InPrivate browsing history**

### Hiding artifacts (Windows, Linux, macOS)

- Hiding files and folders
- Hiding users
- Hiding user accounts

### Anti-forensics techniques

- Data/file deletion
- Password protection
- Steganography
- Data hiding in filesystem structures
- Trail obfuscation
- Artifact wiping
- Overwriting data/metadata
- Program packers
- Minimizing footprints

### Track-covering tools

- CCleaner
- DBAN
- Privacy Eraser Free
- Wipe
- BleachBit 🔎 (your note said "blearchbit")
- East-Tec Eraser 🔎 (your note said "esat-etc-eraser")

### Defending against covering tracks

- Activate logging functionality on all critical systems
- Conduct **periodic audits** on IT systems to ensure logging matches security policy
- Ensure new log events **do not overwrite** old entries when the storage limit is reached (e.g., forward logs to a centralized, append-only SIEM)

---

## 21. Quick Recall Cheat Sheet

| Phase | Key techniques |
|---|---|
| **Gaining access** | Password cracking (dictionary, brute force, mask, rule-based, hybrid, spraying) · Kerberoasting / AS-REP Roasting · Pass-the-Hash / Pass-the-Ticket · LLMNR/NBT-NS poisoning · NTLM relay · Vulnerability exploitation · Buffer overflow |
| **Password attack types** | Non-electronic · Active online · Passive online · Offline |
| **Windows auth** | SAM (registry hive, SYSKEY) · NTLM (default, LM/NTLMv1/v2) · Kerberos (KDC = AS + TGS, tickets) |
| **Kerberos tickets** | Silver = one service (service hash) · Golden = whole AD (KRBTGT hash) |
| **Stack registers** | EBP (base) · ESP (top) · EIP (next instruction — the overflow target) · ESI/EDI (string ops) |
| **Overflow protections** | ASLR (randomize addresses) · DEP (block non-exec memory) · Bypasses: ROP, heap spraying, JIT spraying |
| **AD enumeration tool** | PowerView (`Get-NetUser`, `Get-NetGroup`, `Get-NetComputer`, ...) · BloodHound for mapping |
| **Privilege escalation** | Horizontal (same level) vs Vertical (higher level) · DLL/dylib hijacking · Unquoted service paths · UAC bypass · DCSync |
| **Maintaining access** | Backdoors · Keyloggers · Spyware · WMI / WinRM persistence · Skeleton key · Golden/Silver ticket · AdminSDHolder |
| **Rootkit types** | Hypervisor · Firmware · Kernel · Boot-loader · Application/user-mode · Library · Memory |
| **Rootkit mechanics** | Hooks · DKOM |
| **NTFS streams** | Hide data in an alternate data stream (`file.txt:hidden.txt`) without changing visible file size |
| **Steganography vs steganalysis** | Stego = hiding data; steganalysis = detecting hidden data |
| **Covering tracks** | Disable auditing → manipulate/clear logs → cover network tracks → cover OS tracks → delete files → disable OS features → hide artifacts |
