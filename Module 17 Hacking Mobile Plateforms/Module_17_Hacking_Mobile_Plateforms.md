# CEH Module 17 — Hacking Mobile Platforms

*Study summary of the EC-Council CEHv13 official curriculum (186 pages). The source was image-only and read via OCR, so some details may be imperfect. Verify critical items against the original.*

**Module objectives:** mobile platform attack vectors, Android hacking, iOS hacking, mobile device management (MDM), mobile security guidelines and tools.

---

## 1. Mobile Platform Attack Vectors

### Vulnerable areas in the mobile business environment
Smartphones connect over 3G/4G/5G, Bluetooth, Wi-Fi, and wired links. Threats can arise anywhere along the path: the **mobile device**, the **network (Wi-Fi/cellular)**, the **telco/service provider**, the **corporate VPN/gateway**, and the **backend servers and databases**.

### OWASP Top 10 Mobile Risks (2024)
| # | Risk | Key idea |
|---|---|---|
| **M1** | **Improper Credential Usage** | Hardcoded credentials, insecure handling of passwords/tokens |
| **M2** | **Inadequate Supply Chain Security** | Compromised third-party libraries, backdoors, stolen signing keys/certificates |
| **M3** | **Insecure Authentication/Authorization** | Weak password policy, insecure token handling, missing authorization checks |
| **M4** | **Insufficient Input/Output Validation** | Injection (SQL, command), XSS from unvalidated data |
| **M5** | **Insecure Communication** | Unencrypted or weakly encrypted data in transit, bad certificate validation |
| **M6** | **Inadequate Privacy Controls** | Excess collection or exposure of PII |
| **M7** | **Insufficient Binary Protections** | Code tampering, reverse engineering, counterfeit apps, repackaging |
| **M8** | **Security Misconfiguration** | Weak encryption/hashing settings, exposed components, debug features left on |
| **M9** | **Insecure Data Storage** | Sensitive data stored unprotected on the device |
| **M10** | **Insufficient Cryptography** | Weak algorithms, poor key management |

### Anatomy of a mobile attack
Attack points: **the device, the network, the data center (backend)**.
- **The device:**
  - *Browser-based:* phishing (small screens show short URLs and fewer warnings), framing (iFrame), clickjacking, man-in-the-middle, buffer overflow, data caching.
  - *Phone/SMS-based:* **baseband attacks** (GSM/3GPP baseband processor), **SMiShing**.
  - *Application-based:* sensitive data storage, no encryption/weak encryption, improper SSL validation, configuration manipulation, dynamic runtime injection, unintended permissions, escalated privileges, side-channel attacks, unprotected app signing keys.
  - *OS-based:* no/weak passcode, **iOS jailbreaking**, **Android rooting**, OS data caching, passwords and data accessible, carrier-loaded software, user-initiated code.
  - *Memory/media/other:* Bluetooth, NFC, malware, camera/mic abuse.
- **The network:** weak/no Wi-Fi encryption, **rogue access points**, **packet sniffing** (Wireshark), MITM, session hijacking, DNS poisoning, SSLStrip, fake SSL certificates.
- **The data center:** web-server and database attacks: **platform vulnerabilities, SQL injection, privilege escalation, data dumping, OS command execution**, and CSRF, weak authentication, cross-site attacks, session flaws, brute force.

### Mobile attack vectors (general)
Malware (viruses, rootkits), **data exfiltration**, **data tampering**, **data loss**, and exploiting OS, firmware, and app vulnerabilities.

### Security issues from app stores
- Insufficient or no **vetting** of apps lets malicious and fake apps in.
- Attackers use social engineering to get users to install apps from **outside official stores**.
- Malicious apps can steal call logs, photos, videos, documents.

### App sandboxing issues
- **Sandboxing** limits what an app can access (user data, other apps, system resources).
- A **vulnerable sandbox** lets a malicious app break out and reach other apps' data and system resources.

### Specific mobile attacks
| Attack | Description |
|---|---|
| **SMiShing (SMS phishing)** | Deceptive SMS with malicious links or phone numbers. Works because of trust in SMS, urgency, shortened URLs, limited anti-phishing protection. The attacker may buy a prepaid SIM to send bulk texts |
| **Bluesnarfing** | **Stealing information** over Bluetooth |
| **Bluebugging** | **Taking control** of a device over Bluetooth (calls, SMS, contacts, internet) without the owner's knowledge |
| **Pairing on open Bluetooth/Wi-Fi** | Discoverable Bluetooth and auto-connect Wi-Fi in public areas allow eavesdropping and interception |
| **Agent Smith** | A malicious app disguised as a legitimate one (e.g. WhatsApp, SHAREit, MX Player) replaces the real app and floods the device with ads for financial gain |
| **SS7 exploitation** | **Signaling System 7** relies on mutual trust between operators with no authentication, so attackers can intercept calls and texts (MITM), track location, and bypass SMS-based OTPs |
| **Simjacker** | Exploits the **S@T Browser** on SIM cards: a malicious SMS makes the SIM run commands (location capture, call monitoring, forcing browser to malicious sites, DoS) |
| **Call spoofing** | Manipulating caller ID (SpoofCard, SpoofTel, Fake Caller ID) |
| **OTP hijacking** | Via **SIM swap** (social engineering the telecom to move the victim's number), **lock-screen notifications**, SS7, and **OTP-bypass phishing tools** |
| **Camfecting** | Using a **RAT** to take over camera/mic (and can disable the camera LED) |
| **Android camera hijack** | Abuse of storage/camera permissions |

---

## 2. Hacking Android OS

### Android architecture (layers)
1. **Applications** (system apps and third-party apps)
2. **Application framework** (Activity Manager, Content Providers, Telephony Manager, Resource Manager, Notification Manager, Location Manager, Window Manager, etc.)
3. **Libraries and Android Runtime** (ART, Dalvik VM, core libraries, OpenGL, SQLite, WebKit)
4. **Hardware Abstraction Layer (HAL)**
5. **Linux kernel:** drivers (binder IPC, display, camera, Bluetooth, Wi-Fi, USB), memory, power, and security management

### Android Device Administration API
System-level device-administration features for enterprise apps. Supported policies include password enabled, **minimum password length**, **alphanumeric/complex password**, **password expiration**, **password history**, **maximum failed password attempts** (then wipe), **storage encryption**, **camera disabling**, and lock timeout.

### Android rooting
- **Rooting** gives privileged ("root") control of Android's subsystem. It works by exploiting vulnerabilities and placing the **SU binary** in the PATH (e.g. `/system/xbin/su`) with execute permission.
- **Benefits for users:** customization, remove bloatware, root-only apps.
- **Risks:** voids warranty, can **brick** the device, removes sandbox protections, malware exposure.
- **Tools:** KingoRoot, One Click Root, and others.
- **Android security tip:** never root your device.

### Android attack techniques and tools
| Technique / Tool | Concept |
|---|---|
| **drozer** | Framework to find an app's **attack surface** (exported activities, content providers, services) |
| **FRP bypass** | **Factory Reset Protection** is meant to stop use of a lost/stolen phone; tools such as 4uKey and Octoplus can be used to bypass it |
| **zANTI** | Android pentest suite: MITM, MAC spoofing, malicious hotspot, session hijacking, Metasploit payloads |
| **Kali NetHunter** | Android penetration-testing platform: HID keyboard attacks, **BadUSB**, etc. |
| **ADB exploitation** | **Android Debug Bridge** with **TCP debugging on port 5555** left enabled lets an attacker control the device (screen capture, app install, shell) using tools such as PhoneSploit Pro |
| **Man-in-the-Disk (MITD)** | Apps that store/stage code or data in **external (shared) storage** without protection can be tampered with, so a malicious app is installed in place of the normal update |
| **Spearphone** | A no-permission app records **loudspeaker** audio indirectly through the **accelerometer** (motion sensor) |
| **Metasploit** | Payload-based Android compromise (Meterpreter) |
| **Hooking (Frida)** | Dynamic instrumentation to alter an app's runtime behavior; also used to bypass **SSL pinning** |
| **SSL pinning bypass** | Pinning only accepts trusted certificates/keys; attackers bypass it by reverse engineering and hooking (Apktool, Frida, Objection) |
| **Ghost Touch Generator** | Forces unintended touches on the screen |
| **Malicious links / SMS** | Can alter proxy, mail, and message server settings |

### Android malware and hacking tools
- **Mamont** (banking Trojan posing as Chrome), **DogeRAT**, **AndroRAT**, **Ghost Framework**, and similar RATs.
- Capabilities: call/SMS interception, keylogging, camera/mic access, data theft, fake overlay screens.

### Securing Android devices
- Use only the **official app store**; don't sideload APKs; **never root**.
- Keep OS and apps **updated**; install mobile antivirus (Kaspersky, Avira, etc.).
- **Enable encryption**; use screen lock, strong password; lock sensitive apps.
- Turn off **Bluetooth, NFC, and USB debugging** when not needed.
- Use **Google Find My Device**, Find My Phone (anti-theft tracking) and similar tools.
- **Vulnerability scanners / shields:** Quixxi App Shield and others.

### Static analysis of Android APKs
- Examine the code **without executing** the app to find harmful features or compare with malware signatures.
- Tools: **MobSF (Mobile Security Framework)**, Sixo Online APK Analyzer.

---

## 3. Hacking iOS

### iOS architecture (layers)
**Cocoa Touch** (application layer), **Media**, **Core Services**, **Core OS** (kernel, BSD, Mach, drivers, file system, networking).

### Jailbreaking iOS
- Installing modified **kernel patches** so the device can run **unsigned third-party apps**. It gives root access and removes sandbox restrictions.
- **Risks:** malware infection, instability and poor performance, loss of warranty, bricking.
- **Types of jailbreak (by exploit):**
  - **Userland exploit:** uses a loophole in a system application; user-level access, no iBoot-level access.
  - **iBoot exploit:** exploits iBoot (the third bootloader); user-level and iBoot-level access.
  - **Bootrom exploit:** exploits the SecureROM; cannot be patched by firmware updates.
- **Jailbreak techniques (by persistence):**
  - **Untethered:** device boots fully jailbroken after every reboot, with no computer needed.
  - **Semi-untethered:** after a reboot the device starts un-jailbroken; the user re-applies the jailbreak with an app on the device.
  - **Semi-tethered:** after a reboot the device works normally but without the patch; a **computer** is needed to boot into jailbroken mode.
  - **Tethered:** after a reboot the device may not boot (or boots in recovery mode) without a computer.
- Example tool in the module: Hexxa Plus.

### iOS attacks and tools
| Technique / Tool | Concept |
|---|---|
| **Spyzie** | Commercial spyware/monitoring app (location, messages, etc.) |
| **iOS Trustjacking** | Exploits **iTunes Wi-Fi Sync**: a user taps "Trust This Computer" on an attacker-controlled or infected computer, and the attacker can later access the device remotely over Wi-Fi (read messages/emails, capture data) |
| **SeaShell** | Post-exploitation framework for jailbroken iOS devices |
| **Cycript** | JavaScript interpreter that understands Objective-C, used for **runtime manipulation** |
| **Method swizzling (monkey patching)** | Replacing or adding methods at runtime using the Objective-C runtime |
| **Keychain Dumper** | Extracts secrets (passwords, certificates, keys) from the encrypted **keychain** of a jailbroken device |
| **objection** | Runtime mobile exploration toolkit (works with Frida) |
| **Device analysis** | Accessing the device shell, capturing traffic with Wireshark (rvi0 remote virtual interface), listing processes and files |

### iOS malware
- **SpectralBlur**, **GoldPickaxe** (a Trojan that tricks victims into scanning their face; on iOS attackers use TestFlight or a disguised **MDM profile** to configure the device remotely), and other threats distributed by smishing/phishing.

### iOS hacking tools
Elcomsoft Phone Breaker (password and backup recovery), Enzyme, and similar tools.

### Securing iOS devices
- Enable **passcode lock** (Face ID/Touch ID), use a separate passcode for sensitive apps, set a short **auto-lock** timeout.
- Install apps only from the **App Store**; don't jailbreak; keep iOS updated.
- Disable JavaScript and add-ons in the browser where practical; avoid sensitive data in client-side databases.
- Enable **two-factor authentication** for the Apple ID.
- Configure **Find My iPhone** (locate, lock, remote wipe; "Send Last Location").
- Enable jailbreak detection in apps; use iOS security tools (e.g. Malwarebytes Mobile Security).

---

## 4. Mobile Device Management (MDM) and BYOD

### MDM
- Provides **over-the-air or wired distribution** of applications, data, and configuration settings for all kinds of mobile devices.
- Lets administrators **enforce enterprise-wide policies**, deploy apps, monitor, manage, secure, and support devices; reduces support costs, business discontinuity, and security risks.
- Features include: enforce passcodes and encryption, **remote wipe / lock**, app whitelisting/blacklisting, jailbreak/root detection, containerization, VPN/Wi-Fi configuration, inventory and compliance reports.
- **MDM solutions:** ManageEngine Mobile Device Manager Plus, Scalefusion, and others.

### BYOD (Bring Your Own Device)
- Policy that lets employees use **personal devices** to access company resources.
- **Benefits:** employee satisfaction, productivity, lower hardware cost.
- **Risks:**
  - Sharing confidential data on unsecured networks
  - Data leakage and endpoint security issues
  - Improper disposal of devices
  - Mixing personal and corporate data
  - Lost or stolen devices
  - Lack of security awareness
  - Bypassing the organization's network policy rules
- **Five principles of a BYOD policy:**
  1. Define your requirements (segment users by job role, data access, etc.)
  2. Perform a privacy impact assessment / define policy and legal terms
  3. Select the supported devices and technology portfolio
  4. Enforce the policy with MDM and security controls
  5. Educate users and review regularly
- **Administrator guidelines:** enforce strong authentication (MFA), use MDM, encryption, remote wipe, network access control, VPN, regular audits.
- **Employee guidelines:** use a screen lock, keep software updated, avoid unsecured Wi-Fi, report lost devices immediately, install apps only from trusted sources.

---

## 5. Mobile Security Guidelines and Tools

### OWASP Mobile Top 10: solutions (selected)
| Risk | Mitigation |
|---|---|
| **M1 Credentials** | Avoid hardcoded credentials, encrypt credentials in transit, use secure storage (Keystore/Keychain) |
| **M2 Supply chain** | Secure app signing and distribution; use only trusted, validated third-party libraries |
| **M3 Authn/Authz** | Avoid weak authentication patterns; enforce authentication **server-side**; use biometrics and tokens correctly |
| **M4 Input/Output** | Validate and sanitize all input and output; use parameterized queries |
| **M5 Communication** | **TLS**, valid certificates that **fail closed**, certificate pinning |
| **M6 Privacy** | Minimize data collection, user consent, data masking |
| **M7 Binary protections** | Code obfuscation, anti-tampering, integrity checks, root/jailbreak detection |
| **M8 Misconfiguration** | Disable debugging in production builds, disable backups where possible, harden defaults |
| **M9 Data storage** | Encrypt data at rest; don't store sensitive data in plain text or external storage |
| **M10 Cryptography** | Use strong standard algorithms, secure key management, no custom crypto |

### General guidelines for mobile security
- Don't load too many apps; avoid auto-upload of photos to social networks.
- Perform a security assessment of the application architecture.
- Maintain configuration control and management.
- Install apps from **trusted stores**.
- Securely **wipe data** when disposing of the device.
- Disable Wi-Fi/Bluetooth when not in use; never connect to two separate networks simultaneously.
- Report lost or stolen devices to IT (so certificates and access can be revoked).
- Disable notification preview on the lock screen.

### SMS phishing countermeasures
- Never reply to or click links in suspicious SMS; report fraud SMS.
- Use anti-phishing / SMS-filtering software.
- Developers: send **OTPs over secure channels** (encrypted), use short expiry.

### Critical data storage
- **Android KeyStore** and **iOS Keychain**: protect keys using authentication (PIN/pattern/biometric), **hardware-backed** storage, encryption at rest (e.g. 256-bit AES), and access-control lists; follow **least privilege**.

### Reverse engineering mobile apps
- **Reverse engineering** = analyzing an app and extracting its code (possibly rebuilding it with changes).
- **Uses:** read and understand code, find vulnerabilities, analyze malware, scan for embedded secrets, understand communication protocols, start black-box testing.
- **Tools:** **Apktool** (decode/rebuild Android apps), Androguard, jadx-style decompilers, source-code analysis tools (e.g. Syhunt Mobile).
- **App repackaging:** attackers extract a legitimate app, insert malicious code, and republish it. **Repackaging detectors / RASP tools:** Appdome (checksum/integrity validation), freeRASP, and similar.

### Mobile protection and anti-spyware tools
Avast, TotalAV, Malwarebytes, Kaspersky, Avira, and others.

### Mobile pen-testing toolkits
ImmuniWeb MobileSuite and similar platforms; plus zANTI, Kali NetHunter, drozer, MobSF, Frida, objection.

---

## 6. Exam Quick-Recall

- **OWASP Mobile Top 10 (2024):** M1 Improper Credential Usage → M2 Inadequate Supply Chain Security → M3 Insecure Authentication/Authorization → M4 Insufficient Input/Output Validation → M5 Insecure Communication → M6 Inadequate Privacy Controls → M7 Insufficient Binary Protections → M8 Security Misconfiguration → M9 Insecure Data Storage → M10 Insufficient Cryptography.
- **Bluesnarfing = steal data via Bluetooth; Bluebugging = take control via Bluetooth.**
- **SMiShing** = SMS phishing. **Agent Smith** = malicious app replacing legitimate apps and serving ads. **SS7** = no authentication between operators. **Simjacker** = S@T Browser on SIM. **Camfecting** = RAT-based camera hijack.
- **Rooting (Android) vs Jailbreaking (iOS):** both remove vendor restrictions and sandboxing; both raise malware risk.
- **Jailbreak persistence:** untethered (stays), semi-untethered (re-apply with an on-device app), semi-tethered (needs a computer to boot jailbroken), tethered (needs a computer to boot at all).
- **Jailbreak exploit types:** userland, iBoot, bootrom (bootrom can't be patched by firmware update).
- **ADB** over **TCP port 5555** exposure; **MITD** = shared external storage; **Spearphone** = accelerometer eavesdropping on loudspeaker.
- **drozer** = Android attack-surface discovery; **MobSF** = static (and dynamic) analysis; **Frida / objection** = runtime hooking; **Apktool** = reverse engineering; **Keychain Dumper** = iOS secrets; **Cycript / method swizzling** = iOS runtime manipulation.
- **Trustjacking** = iTunes Wi-Fi Sync plus "Trust This Computer".
- **FRP** = Factory Reset Protection.
- **MDM** = central policy enforcement and remote wipe; **BYOD** = personal devices on corporate resources.
- **Best defenses:** official app stores, no rooting/jailbreaking, OS updates, encryption, strong passcode and biometrics, MDM, TLS and certificate pinning, KeyStore/Keychain, code obfuscation and integrity checks.
