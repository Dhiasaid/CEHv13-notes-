# CEH Module 18 — IoT and OT Hacking

*Study summary of the EC-Council CEHv13 official curriculum (258 pages). The source was image-only and read via OCR, so some details may be imperfect. Verify critical items against the original.*

**Module objectives:** IoT concepts, IoT attacks, IoT hacking methodology, IoT countermeasures, OT concepts, OT attacks, OT hacking methodology, OT countermeasures.

---

# PART A — IoT HACKING

## 1. IoT Concepts

### What is IoT?
- **Internet of Things (IoT)**, also called **Internet of Everything (IoE)**: a network of devices with IP addresses that can **sense, collect, and send data** using embedded sensors, communication hardware, and processors.
- A **"thing"** is a device embedded in a natural, human-made, or machine-made object that can communicate over a network.
- **How IoT works:** sensing devices → **IoT gateway** (bridges the internal device network to the external network) → **cloud server / data storage** (analysis) → **remote control** by the user through a mobile app.
- **Application areas:** industrial, healthcare, home, wearables, agriculture, energy, transportation, smart cities.

### IoT architecture (layers, bottom to top)
1. **Edge technology layer:** sensors, devices, machines, intelligent edge nodes
2. **Access gateway layer:** protocol translation and messaging
3. **Internet layer:** connection between endpoints
4. **Middleware layer:** the interface between hardware and application layers; two-way; data management, aggregation, filtering, device information, access control
5. **Application layer:** delivers services to users (buildings, industry, healthcare, automotive, etc.)

### IoT technologies and protocols
| Category | Examples |
|---|---|
| **Short-range wireless** | **BLE**, **Li-Fi**, **NFC**, QR codes/barcodes, **RFID**, Wi-Fi Direct, **Z-Wave**, **Zigbee**, **Thread** (IPv6-based, home automation), LoRaWAN-class short links |
| **Medium-range wireless** | Ha-Low, LTE-Advanced, 6LoWPAN, QUIC |
| **Long-range wireless** | **LPWAN**, **Sigfox**, **NB-IoT**, VSAT, cellular |
| **Wired** | Ethernet, Multimedia over Coax Alliance (MoCA), Power-line |
| **IoT operating systems** | Windows 10 IoT, **Amazon FreeRTOS**, Fuchsia, RIOT, Ubuntu Core, ARM Mbed OS, NuttX |
| **Application protocols** | **MQTT**, **CoAP**, **AMQP**, **XMPP**, **LWM2M** (device management), Physical Web (BLE beacons), Mihini/M3DA, Edge |

### IoT communication models
- **Device-to-device**
- **Device-to-cloud:** the device sends data to a cloud service (e.g. CCTV camera accessed through the cloud).
- **Device-to-gateway:** a gateway translates protocols and relays data.
- **Back-end data-sharing:** extends device-to-cloud so authorized third parties can access and analyze the data.

### Challenges of IoT
Lack of security and privacy, vulnerable web interfaces, legal/regulatory and rights issues, default/weak/hardcoded credentials, clear-text protocols and unnecessary open ports, coding errors (buffer overflow), **scalability**, patching and update difficulties, interoperability, and device-management problems.

### OWASP Top 10 IoT Threats
1. **Weak, Guessable, or Hardcoded Passwords**
2. **Insecure Network Services**
3. **Insecure Ecosystem Interfaces**
4. **Lack of Secure Update Mechanisms** (no firmware validation, no secure delivery, no anti-rollback)
5. **Use of Insecure or Outdated Components**
6. **Insufficient Privacy Protection**
7. **Insecure Data Transfer and Storage**
8. **Lack of Device Management**
9. **Insecure Default Settings**
10. **Lack of Physical Hardening**

### OWASP IoT attack surface areas
Ecosystem (general), device memory, device physical interfaces, device web interface, device firmware, device network services, administrative interface, local data storage, cloud web interface, third-party backend APIs, update mechanism, mobile application, vendor backend APIs, ecosystem communication, network traffic, authentication/authorization, privacy, hardware (sensors).

### IoT vulnerabilities (examples)
Username enumeration, weak passwords, **no account lockout**, no two-factor authentication, unencrypted services, insecure update mechanism, hardcoded secrets, insecure firmware (accessible via **JTAG/UART** debug interfaces), removable storage media, and web/cloud interface flaws.

---

## 2. IoT Threats and Attacks

| Attack | Description |
|---|---|
| **DDoS / botnets** | Compromised IoT devices (default credentials) form botnets that flood a target (Mirai-style) |
| **Attack on HVAC systems** | Internet-connected building systems give attackers a gateway into corporate networks (found via **Shodan**) |
| **Rolling code attack** | Attacker **jams** the key-fob signal while capturing the code, then replays a captured code later to unlock vehicles/garage doors (HackRF One, **RFCrack**) |
| **BlueBorne** | A set of Bluetooth vulnerabilities giving full device control **without user interaction or pairing**; spreads malware and lets attackers pivot into networks |
| **Jamming** | Flooding the radio frequency to cause DoS for wireless IoT devices |
| **Remote access using a backdoor** | Phishing delivers a backdoor into the smart grid or industrial network |
| **SDR-based attacks** | **Software Defined Radio** used for replay, cryptanalysis, and reconnaissance attacks on IoT signals |
| **Identifying and accessing local IoT devices** | Malicious ad/page discovers local devices, then **DNS rebinding** (e.g. tool Singularity of Origin) bypasses the same-origin policy to control them |
| **Fault injection attacks** (perturbation) | Inducing faults to break security: **optical, electromagnetic (EMFI), body bias injection**, **power/clock/reset glitching**, **frequency/voltage tampering**, **temperature attacks** |
| **Sybil attack** | Many forged identities create an illusion of congestion and disrupt communication |
| **Exploit kits** | Malicious scripts exploiting unpatched IoT flaws |
| **MITM** | Intercepting communication between sender and receiver |
| **Replay attack** | Re-sending intercepted valid messages to cause DoS or crashes |
| **Forged malicious device** | Replacing authentic devices with malicious ones |
| **Side-channel attack** | Using timing, power consumption, electromagnetic emissions, or sound to extract secrets (e.g. **ChipWhisperer**) |
| **Ransomware, client impersonation, SQL injection** | Data-layer and cloud-side attacks |
| **Network pivoting** | Using a compromised IoT device to reach internal networks |
| **Firmware/rootkit attacks** | Reverse engineering firmware, injecting backdoors |
| **Sinkhole / wormhole / eavesdropping** | Routing and confidentiality attacks on sensor networks |

### IoT malware examples
**Mirai-family botnets**, **KmsdBot / Kmsdx** (SSH and Telnet scanning with default credentials, many CPU architectures), **P2Pinfect**, **NKAbuse**, **1Z1H9** variant; all rely on default credentials and open Telnet/SSH, then persist with hardcoded C2 connections.

---

## 3. IoT Hacking Methodology

### Phase 1: Information gathering
- **Shodan**, **Censys**, **FOFA**, **MultiPing** search for IoT devices (IP, hostname, ISP, location, banner). Shodan filters can search webcams by city or by coordinates.
- **FCC ID search:** every radio device has an **FCC ID** (grantee code + product ID) that reveals specifications, internal photos, frequencies, and test reports.
- **Sniffing:** capture wireless IoT traffic (e.g. Zigbee with Open Sniffer / Cascoda Packet Sniffer / CatSniffer, BLE sniffers, Wireshark).

### Phase 2: Vulnerability scanning
- **IoTSeeker** (finds devices using default credentials), **Genzai** (scans IoT dashboards, routers, cameras, HMIs for default passwords and vulnerabilities), **Nmap**, **beSTORM**, **IoTsploit**, **IoTVAS**, **ONEKEY** (firmware/IoT traffic analysis).
- **Gqrx / GNU Radio** to analyze the radio spectrum.

### Phase 3: Launching attacks
- **Rolling code attack (RFCrack)**, **Zigbee hacking (Open Sniffer)**, **BlueBorne (HackRF One)**, **replay attack (HackRF One)**.
- **SDR-based attacks** using **RTL-SDR** and **GNU Radio**.
- **Side-channel attacks (ChipWhisperer):** needs a capture board and a target board; used to extract cryptographic keys through power analysis and glitching.
- **Identifying communication buses and interfaces** (UART, JTAG, I2C, SPI) with **EXPLIoT framework**'s bus auditor.
- **NAND glitching:** grounding the serial I/O pin of the flash chip during boot to gain root access.
- **Exploiting cameras** (e.g. CamOver) and gaining **remote access via Telnet** (exposed Telnet found with Shodan).

### Phase 4: Gaining and maintaining access
- **Firmware exploitation:** explore the file system, use **Firmware Mod Kit** to rebuild modified firmware with malicious code, and clear logs to stay undetected.
- **Firmware analysis and reverse engineering:** extract firmware, inspect with hexdump, **Binwalk**, strings, emulate with **QEMU** (user-mode and system-mode emulation).
- **IoT hacking tools:** CatSniffer, Firmware Mod Kit, Binwalk, Firmwalker, and similar.

---

## 4. IoT Countermeasures

### How to defend against IoT hacking
- Disable **guest/demo accounts**; use **account lockout**.
- Implement **strong authentication** (and MFA); change default credentials.
- Place control systems behind **firewalls** and **isolate** them from the business network.
- Deploy **IPS/IDS**; allow only **trusted IPs** to reach devices from the internet.
- **Disable Telnet (port 23)** and other unneeded services/ports.
- **End-to-end encryption** with **PKI**; use SSL/TLS.
- **Physical tamper protection**; **patch** and update firmware regularly (secure OTA).
- Verify node positions, filter private IPs from DNS replies (**dnswall**) against DNS rebinding.

### Preventing SDR-based attacks
- Secure signals with standard **encryption**.
- Use a **rolling window / rolling code** so a command cannot be reused (stops replay).
- Authenticate commands and use frequency hopping where possible.

### OWASP IoT: solutions (selected)
| Issue | Fix |
|---|---|
| Weak passwords | Automated password management, strong complex passwords, no hardcoded passwords |
| Insecure network services | Close unnecessary ports, encrypt data before TLS |
| Insecure ecosystem interfaces | Authentication, account lockout, input validation |
| Update mechanism | Verify source and integrity of updates (signed firmware, anti-rollback) |
| Outdated components | Inventory and patch third-party software |
| Privacy | Minimize data collection, anonymize data, give users control |
| Data transfer/storage | Encrypt communication, maintain proper SSL/TLS |
| Device management | Asset inventory, secure device management |
| Insecure defaults | Force password change, secure-by-default configuration |
| Physical hardening | Tamper protection, disable debug ports |

### IoT hardware security best practices
Limit entry points, hardware **tamper protection**, monitor **secure boot**, apply security patches, manage interfaces, avoid open access to hardware, secure authentication keys, log events, anti-malware, protect access credentials, isolate devices from regular supply units, implement a **root of trust** (TPM/HMAC-based secure communication).

### Secure development, device management, and tools
- **Secure OTA updates**, secure coding, threat modeling in design.
- **IoT device management** solutions and **IoT security tools**: ByteSweep, Entrust IoT Security, IoT Inspector/ONEKEY, and similar.

---

# PART B — OT HACKING

## 5. OT Concepts

### What is OT?
- **Operational Technology (OT)** is hardware and software that **detects or causes changes** in industrial operations through direct monitoring and control of physical devices and processes.
- OT consists of **Industrial Control Systems (ICS)**: **SCADA, RTU, PLC, DCS**, etc.
- Used in **utilities** (electric grid, water, gas), transportation, manufacturing, oil and gas, chemical, pharmaceutical, and more.
- **Industrial network vs business network:** OT systems form the industrial network; the business network is the IT infrastructure. Businesses often connect the two.
- OT protocols: **proprietary** (S7, CDA, SRTP) and **non-proprietary** (Modbus, OPC, DNP3, CIP).
- **Control loops:** **closed loop** (output affects input, automatic control) and **manual loop** (human control).

### Essential OT components
| Component | Description |
|---|---|
| **ICS** | Collection of control systems and associated equipment that operate and automate industrial processes |
| **DCS** (Distributed Control System) | Controls production systems **within one location**; redundancy at every level; large, complex continuous processes |
| **SCADA** | Collects data from field devices (PLCs, RTUs) and sends it to a central system (**HMI**) for real-time monitoring and control over a wide geographic area |
| **PLC** (Programmable Logic Controller) | Small solid-state control computer that runs custom logic, timing, counting, and I/O control; replaced relays and timers |
| **RTU** (Remote Terminal Unit) | Field device that sends telemetry to SCADA |
| **HMI** | Human-machine interface: operator's graphical view and control |
| **IED** | Intelligent electronic device |
| **BPCS** (Basic Process Control System) | Responds to input signals to run the process per the control strategy |
| **SIS** (Safety Instrumented System) | Independent system with a logic solver, sensors, and final elements that moves a process to a safe state |
| **VFD** | Variable frequency drive for motor speed |

### IT/OT convergence (IIoT)
- Integration of IT computing systems with OT monitoring systems; enables **smart manufacturing / Industry 4.0** and the **Industrial IoT (IIoT)**.
- Benefits: efficiency, visibility, faster business output. Risk: exposes legacy OT to IT threats.

### The Purdue Model
Derived from the **Purdue Enterprise Reference Architecture (PERA)**. Three zones separated by an **Industrial DMZ (IDMZ)**.
| Zone | Level | Description |
|---|---|---|
| **Enterprise zone (IT)** | **Level 5** | Enterprise network (corporate services, internet) |
| | **Level 4** | Business logistics systems (ERP, SAP, scheduling) |
| **Industrial DMZ** | **Level 3.5** | Boundary between IT and OT |
| **Manufacturing zone (OT)** | **Level 3** | Operation systems / site operations |
| | **Level 2** | Control systems / area supervisory control (HMI, SCADA) |
| | **Level 1** | Basic controls / intelligent devices (PLCs, RTUs) |
| | **Level 0** | Physical process (sensors, actuators), "Equipment Under Control" |

### OT technologies and protocols (by level)
- **Level 4/5:** DCOM, FTP/SFTP, GE-SRTP, IPv4/IPv6, OPC UA, TCP/IP, Wi-Fi, SMTP, HTTP/HTTPS.
- **Levels 3-0:** **Modbus**, **DNP3**, **IEC 60870-5-101/104**, IEC 61850, **Profinet**, Profibus, **BACnet**, EtherCAT, ControlNet, DeviceNet, CC-Link, **S7**, **Omron FINS**, HART-IP, OPC, NTP, Zigbee, Niagara Fox, Crimson v3, MELSEC-Q, Sercos II, and **ISA/IEC 62443** (the security standards framework for industrial automation).

### OT vulnerabilities (challenges)
Lack of visibility, **plain-text passwords**, network complexity, **legacy technology and outdated systems**, no antivirus, shortage of skilled staff, **unpatched** systems, haphazard modernization, insecure connections, rogue devices, IT convergence, **remote management protocols (RDP, VNC, Telnet)**, insufficient segmentation, weak physical security, vendor dependencies, resource constraints, **no encryption**, **insecure protocols with no authentication** (e.g. Modbus), publicly accessible OT systems, default credentials, flat/unsegmented networks.

### MITRE ATT&CK for ICS (tactics)
**Initial Access** (drive-by compromise, exploiting public-facing apps), **Execution** (API, GUI, modify controller tasking, user execution), **Persistence** (modify program, rootkits), **Privilege Escalation**, **Evasion** (rootkits, change operator mode, spoofed reporting messages), **Discovery**, **Lateral Movement**, **Collection**, **Command and Control**, **Inhibit Response Function** (activate firmware update mode, block command messages, block reporting messages), **Impair Process Control**, **Impact** (damage to property, loss of availability, denial of control, loss of safety).

---

## 6. OT Threats and Attacks

### OT threats (list)
Maintenance and administrative threats, data leakage, **protocol abuse**, **potential destruction of ICS resources**, reconnaissance attacks, **DoS**, **HMI-based attacks**, exploiting enterprise-specific systems, **spear phishing**, **malware attacks**, exploiting unpatched vulnerabilities, **side-channel attacks**, buffer overflow, **exploiting RF remote controllers**.

### OT attacks
| Attack | Concept |
|---|---|
| **HMI-based attacks** | The HMI is the hub of control; attackers exploit memory-corruption flaws (out-of-bounds, buffer overflows), hard-coded or clear-text credentials, insecure defaults, and lack of authentication |
| **Side-channel attacks** | **Timing analysis** and **power analysis** (oscilloscope or measuring device) to recover passwords or keys |
| **PLC rootkit attack** | Gain access to the PLC, then manipulate control flow, load a rootkit, and manipulate PLC operations (also **pin control** operations and payload sabotage) |
| **Evil PLC attack** | A vulnerable internet-exposed PLC is turned into an "evil PLC" by changing its logic; when engineers connect and **download/upload** programs, their workstations are compromised |
| **RF remote controller attacks** | **Replay** of captured commands, **command injection**, and malicious reprogramming of industrial RF remotes (cranes, machinery) |
| **OT supply chain attacks** | Malicious code in trusted software updates, tampered hardware/firmware, compromised service providers |
| **OT malware** | **Industroyer / Industroyer.V2** (power grid, IEC-104), **Fuxnet** (destructive: modifies data, blocks sensor gateways, damages sensors), **COSMICENERGY** (OT malware that interacts with **IEC 60870-5-104** RTUs to disrupt power; uses components such as LIGHTWORK/PIEHOP; stages: reconnaissance, initial access, execution, lateral movement and clearing tracks), **Stuxnet**-style attacks |
| **Spear phishing, ransomware, DoS, buffer overflow** | Standard IT attacks applied to OT |

**Why attackers target OT:** take control or damage systems, shut down plants, reprogram assembly processes, injure staff, disrupt critical infrastructure, install ransomware.

---

## 7. OT Hacking Methodology

Phases: **Information gathering → Vulnerability scanning → Launching OT attacks → Gaining remote access → Maintaining access.**

### Information gathering
- **Shodan:** find **SCADA/ICS** systems (Modbus-enabled, by PLC name such as Schneider Electric, by geolocation).
- **Default password databases** and **Kamerka-GUI** (ICS/IoT device mapping on a map), Censys, and similar.
- **Scanning ICS/SCADA with Nmap scripts** by protocol and **default port**:
| Protocol | Port | Notes |
|---|---|---|
| **Siemens S7** | **TCP 102** | `s7-info` script |
| **Modbus** | **TCP 502** | `modbus-discover` script |
| **BACnet** | **UDP 47808** | `bacnet-info` script |
| **Omron FINS** | **UDP/TCP 9600** | `omron-info` script |
| **DNP3** | **TCP/UDP 20000** | |
| **IEC 60870-5-104** | **TCP 2404** | |
- **Analyzing Modbus/TCP traffic with Wireshark:** Modbus has **no built-in encryption or authentication**, so captured packets reveal commands and register values.
- **Discovering ICS/SCADA** with **Shodan**, **Censys**, and PLC fingerprinting.

### Vulnerability scanning
- **Nessus** (with SCADA plugins), **Skybox** (vulnerability prioritization), **Microsoft Defender for IoT** (alerts such as unauthorized Siemens S7 Plus block access), and **fuzzing ICS protocols** (**Fuzzowski** for Modbus, BACnet, IPP).

### Attacking and accessing
- **Hacking ICS hardware:** tools and techniques similar to IoT firmware analysis (**Binwalk**, bus/interface analysis).
- **Hacking Modbus slaves** (e.g. Metasploit auxiliary scanner modules for unit IDs), **hacking PLCs with modbus-cli** (read registers and manipulate coil values after identifying devices through Shodan, such as Schneider TM221).
- **Gaining remote access using DNP3:** industrial devices exposed to the internet with default or weak credentials; Shodan reveals the open DNP3 port, and tools such as **mbtget** interact with the devices.

---

## 8. OT Countermeasures

### How to defend against OT hacking
- Use **purpose-built sensors** to discover vulnerabilities; **asset register** for outdated systems; patch regularly.
- **Segment** IT and OT: **DMZ / IDMZ**, firewalls, secure gateway between networks; restrict access on a business-need basis.
- **Strong passwords**, change factory defaults, **MFA**, and **VPN with MFA** for remote access.
- **Harden systems:** disable unused services; use secure configurations and coding practices.
- **OT-aware IDPS** and flow-monitoring systems; endpoint protection on OT devices.
- **Secure industrial protocols** (encryption, authentication, integrity for Modbus, DNP3, OPC); **PKI** between servers, PLCs, and engineering workstations.
- **Incident response and business continuity plans**; regular testing.
- Only use tested and trusted third-party components; supply chain security.

### OT vulnerabilities and solutions (selected)
| Vulnerability | Solution |
|---|---|
| Publicly accessible OT systems | Enterprise-grade firewall/remote access, MFA, DMZ for connections |
| Insecure remote connections | VPN/jump boxes with MFA, session encryption |
| Missing security updates | Patch management, virtual patching |
| Weak password policies/default credentials | Strong and unique credentials, MFA |
| Insecure firewall configuration | Secure rule sets, deny by default |
| OT placed within corporate IT network | Segregate IT and OT |
| Insufficient security for IT network from OT | Restrict access on the IT-OT network, secure gateway |

### Securing an IT/OT environment (Purdue-based controls)
| Zone / level | Risks | Controls |
|---|---|---|
| **Enterprise (Level 4-5)** | Spear phishing, ransomware, abuse of infrastructure | Firewalls, IPS, anti-bot, URL filtering, sandboxing |
| **Industrial DMZ (3.5)** | Malware injections, DoS | Anti-DoS, IPS, anti-bot, segmentation |
| **Manufacturing (Levels 0-3)** | Ransomware, bot infection, unpatched systems, industrial spying | Anti-bot, IPS, sandboxing, application control, traffic encryption |

### Zero trust for ICS/SCADA
Steps: **define the network** (surface, assets, flows) → **map traffic flows** → **architect the network** (microsegmentation, zones) → **create zero-trust policies** → **monitor and maintain**. Provides access management for legacy systems and validation of all users, devices, and applications.

### International OT security organizations
**OTCC** (Operational Technology Cybersecurity Coalition), **OT-ISAC**, **NERC**, **ISA** (International Society of Automation), and related consortia that publish best practices.

### Emerging protection technologies and tools
- **Firewalls / NGFWs** (e.g. FortiGate Rugged) between OT and IT, DMZ for critical assets.
- **Decoys / honeypots** (deception): **Attivo Networks ThreatDefend**, **Conpot**, **GasPot**.
- **Network monitoring:** Flowmon and similar; Forescout, FortiGuard, and other OT security tools.

---

## 9. Exam Quick-Recall

**IoT**
- **IoT architecture (5 layers):** edge technology → access gateway → internet → middleware → application.
- **Communication models:** device-to-device, device-to-cloud, device-to-gateway, back-end data-sharing.
- **OWASP IoT #1** = weak, guessable, or hardcoded passwords; **#4** = lack of secure update mechanism.
- **Shodan / Censys / FOFA** = device search engines; **FCC ID** = grantee ID + product ID.
- **Rolling code attack:** jam + capture + replay (HackRF One, RFCrack). **BlueBorne:** no pairing needed. **Sybil:** many fake identities. **DNS rebinding:** reach local IoT devices from a web page.
- **Fault injection types:** optical/EM, power/clock glitching, frequency/voltage, temperature, body bias injection.
- **Side channel:** timing, power, EM; tool **ChipWhisperer**. **NAND glitching:** root access at boot.
- **Firmware tools:** Binwalk, Firmware Mod Kit, QEMU; **EXPLIoT** for UART/JTAG/I2C scanning.
- **Defenses:** disable Telnet, change defaults, account lockout, encrypt, patch, tamper protection, rolling codes.

**OT**
- **OT = ICS (SCADA, PLC, RTU, DCS, HMI)**.
- **Purdue Model:** Level 5/4 enterprise (IT), **3.5 IDMZ**, 3/2/1/0 manufacturing (OT); **Level 0** = physical process.
- **Ports:** S7 = 102, Modbus = 502, BACnet = UDP 47808, Omron FINS = 9600, DNP3 = 20000, IEC-104 = 2404.
- **Modbus** has no authentication or encryption.
- **Evil PLC** targets engineering workstations; **PLC rootkit** manipulates control flow.
- **OT malware:** Industroyer, Fuxnet, COSMICENERGY (IEC-104).
- **MITRE ATT&CK for ICS** tactics include Inhibit Response Function and Impair Process Control.
- **ISA/IEC 62443** = industrial security standard.
- **Defenses:** IT/OT segmentation (IDMZ), OT-aware IDPS, MFA VPN for remote access, patching, zero trust, decoys (Conpot, GasPot).
