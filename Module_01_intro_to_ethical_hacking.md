# CEH v13 – Module 01: Introduction to Ethical Hacking

> Personal study notes for the Certified Ethical Hacker (CEH) v13 exam.

## Table of Contents

1. [Elements of Information Security](#1-elements-of-information-security)
2. [Information Security Attacks](#2-information-security-attacks-motives-goals-and-objectives)
3. [Classification of Attacks](#3-classification-of-attacks)
4. [Information Warfare](#4-information-warfare-infowar)
5. [Hacking Concepts](#5-hacking-concepts)
6. [Ethical Hacking Concepts](#6-ethical-hacking-concepts)
7. [AI-Driven Ethical Hacking](#7-ai-driven-ethical-hacking)
8. [Hacking Methodologies and Frameworks](#8-hacking-methodologies-and-frameworks)
9. [Tactics, Techniques, Procedures (TTPs)](#9-tactics-techniques-procedures-ttps)
10. [Adversary Behavioral Identification](#10-adversary-behavioral-identification)
11. [Indicators of Compromise (IoCs)](#11-indicators-of-compromise-iocs)
12. [MITRE ATT&CK Framework](#12-mitre-attck-framework)
13. [Diamond Model of Intrusion Analysis](#13-diamond-model-of-intrusion-analysis)
14. [Information Security Controls](#14-information-security-controls)
15. [Risk and Risk Management](#15-risk-and-risk-management)
16. [Cyber Threat Intelligence](#16-cyber-threat-intelligence)
17. [Threat Modeling](#17-threat-modeling)
18. [Incident Management](#18-incident-management)
19. [Incident Handling and Response](#19-incident-handling-and-response)
20. [Role of AI and ML in Cybersecurity](#20-role-of-ai-and-ml-in-cybersecurity)
21. [Information Security Laws and Standards](#21-information-security-laws-and-standards)
22. [Quick Recall Cheat Sheet](#22-quick-recall-cheat-sheet)

---

## 1. Elements of Information Security

Also known as the **CIA triad + authenticity + non-repudiation**.

| Element | Definition |
|---|---|
| **Confidentiality** | Assurance that information is accessible **only to authorized** people. |
| **Integrity** | Trustworthiness of data/resources; prevention of **improper or unauthorized changes**. |
| **Availability** | Assurance that the systems that deliver, store, and process information are **accessible when needed** by authorized users. |
| **Authenticity** | Quality of communication, documents, or data being **genuine and uncorrupted**. |
| **Non-repudiation** | Guarantee that the **sender cannot deny sending** a message and the **recipient cannot deny receiving** it. |

---

## 2. Information Security Attacks: Motives, Goals, and Objectives

```
Attack = Motive (Goal) + Method (TTPs) + Vulnerability
```

- **Motive (goal):** originates from the notion that a target system stores or processes something **valuable**, which leads to the threat of an attack.
- **TTPs:** patterns of activities and methods associated with specific threat actors or groups.
  - **Tactics:** the strategy an attacker follows from beginning to end of the attack.
  - **Techniques:** the technical methods used to achieve intermediate results during the attack.
  - **Procedures:** the systematic approach threat actors follow to launch an attack.
- **Vulnerability:** a weakness in the design or implementation of a system that can be exploited to compromise its security.

### Common reasons for vulnerabilities

- Hardware or software misconfiguration
- Insecure or poor design of network and applications
- Inherent technology weaknesses
- End-user carelessness
- Intentional end-user acts

---

## 3. Classification of Attacks

| Type | Description |
|---|---|
| **Passive** | **Intercepting and monitoring** traffic/data flow on the target network **without tampering** with the data. |
| **Active** | **Tampering** with data in transit or **disrupting** communication/services to bypass or break into secured systems. |
| **Close-in** | Performed when the attacker is in **close physical proximity** to the target system or network. |
| **Insider** | Performed by **trusted persons** with physical access to critical assets, **violating rules using trusted privileges**. |
| **Distribution** | Attackers **tamper with hardware or software prior to installation** (supply chain / at the vendor). |

---

## 4. Information Warfare (InfoWar)

The use of **information and communication technologies (ICT)** to gain a competitive advantage over an opponent.

**Categories:**

- Command and Control (C2) warfare
- Intelligence-based warfare
- Electronic warfare
- Psychological warfare
- Hacker warfare
- Economic warfare
- Cyberwarfare

Each form has both **offensive** strategies (attacks) and **defensive** strategies (alerts, prevention).

---

## 5. Hacking Concepts

- **Hacking:** exploiting system vulnerabilities and compromising security controls to gain **unauthorized or inappropriate access** to system resources.
- **Hacker:** a person who breaks into a system or network without authorization to destroy, steal sensitive data, or perform malicious attacks.

### Hacker classes and motives

| Class | Description |
|---|---|
| **Script kiddies** | Inexperienced (often young) individuals using pre-made scripts/tools **without understanding them**. |
| **White hats** | Cybersecurity professionals who use their skills **defensively**. |
| **Black hats** | Individuals with extraordinary computer skills who use them for **malicious/destructive** activities. |
| **Gray hats** | Skilled hackers operating **between ethical and unethical** lines. |
| **Hacktivists** | **Politically or socially motivated** individuals or groups. |
| **State-sponsored hackers** | Highly trained professionals **working for government agencies**. |
| **Cyber terrorists** | Extremists using cyber attacks to promote **political or religious** beliefs. |
| **Corporate spies** | Hired by companies to gather **intelligence on competitors**. |
| **Blue hats** | Security professionals hired **temporarily to test systems before product release**. |
| **Red hats** | **Vigilantes** targeting black hats using aggressive methods. |
| **Green hats** | **Newcomers** eager to learn hacking, active in online forums and communities. |
| **Suicide hackers** | Aim to bring down critical infrastructure for a "cause" and **don't care about jail or punishment**. |
| **Hacker teams** | A consortium of skilled hackers with their **own resources and funding**. |
| **Insiders** | Any employee (trusted person) with access to the organization's critical assets. |
| **Criminal syndicates** | Groups involved in **organized, planned, and prolonged** criminal activities. |
| **Organized hackers** | A group of hackers **working together** in criminal activities. |

---

## 6. Ethical Hacking Concepts

**Ethical hacking:** using computer and network skills to help organizations **test their network security** for loopholes and vulnerabilities.

- Ethical hackers **report all vulnerabilities** to the system/network owner for remediation.
- A company needs someone who can **think like a cracker**.
- They use the **same tools and techniques** as hackers, with the key exception that they **do not damage** the system.

### Why do we need ethical hackers?

Technology grows fast, and so do its risks. To beat a hacker, you have to **think like one**.

- Prevent hackers from gaining access to the organization's space
- Uncover vulnerabilities in systems
- Analyze and strengthen the organization's security posture
- Provide adequate countermeasures
- Help safeguard structured data

### Questions an ethical hacker asks when evaluating a client's security

1. What can an attacker **see** on the target system?
2. What can an intruder **do** with that information?
3. Are the attackers' attempts **being noticed** on the target systems?

### Scope and limitations

- The **scope** of the assessment depends on the client's security concerns.
- A **tiger team** works together to perform a full-scale test covering all aspects of the network, plus **physical and system intrusion**.

An ethical hacker must:

- Gain **authorization** from the client
- Sign an **NDA** (Non-Disclosure Agreement)
- Perform the test **up to but not beyond** the agreed-upon limits

### Steps of a security audit

1. Talk to the client and discuss the needs to be addressed during testing
2. Prepare and sign NDA documents with the client
3. Organize an ethical hacking team and prepare the testing schedule
4. Conduct the test
5. Analyze the results and prepare a report
6. Present the report findings to the client

### Skills of an ethical hacker

**Technical skills**

- In-depth knowledge of operating systems (Windows, Linux, macOS)
- In-depth knowledge of networking concepts
- Expertise across technical domains
- Knowledge of security areas
- Knowledge of how sophisticated attacks are launched

**Non-technical skills**

- Ability to learn quickly
- Strong work ethic
- Commitment to the organization's security policies
- Awareness of local standards and laws

---

## 7. AI-Driven Ethical Hacking

Use of AI technologies (AI algorithms, machine learning models, automation frameworks) to **facilitate and automate** ethical hacking efforts.

**Benefits:** efficiency · accuracy · scalability · cost-effectiveness

**Applications:** network security · application security · cloud security · IoT security · threat intelligence

### How AI helps ethical hackers

- Automation of repetitive tasks
- Predictive analysis
- Advanced threat detection
- Enhanced decision making
- Adaptive learning
- Enhanced reporting
- Simulation and testing
- Scalability
- Continuous monitoring
- Adaptive defense mechanisms

### Myth: "AI will replace ethical hackers"

AI tools make hacking faster and easier, but they are imperfect. Humans must **oversee them, verify they work correctly, and interpret results**. Ethical hacking sometimes requires hard decisions where strict rules don't apply, which is where **human judgment** is crucial. Together, AI and humans improve an organization's cybersecurity.

### ChatGPT-powered AI tools

**Features**

- Data collection and configuration
- Real-time assistance and task automation
- Integration with threat intelligence databases

**Examples:** ShellGPT, AutoGPT, WormGPT, ChatGPT with DAN prompt, FreedomGPT, FraudGPT, ChaosGPT

> Note: WormGPT, FraudGPT, and ChaosGPT are known for malicious use. Know which are defensive and which are offensive/abusive.

**Benefits:** enhanced security posture · operational efficiency · improved decision making

---

## 8. Hacking Methodologies and Frameworks

### Hacking phases

1. **Reconnaissance**
   - Footprinting and reconnaissance, including **scanning** (e.g., Nmap) and **enumeration** (making active connections to a target or subjecting it to direct queries), plus intrusive probing.
2. **Scanning / Vulnerability analysis**
   - Examination of a system or application's ability to withstand attack, including its current security procedures and controls. Attackers use it to **identify loopholes** in the target network.
3. **Gaining access**
   - Where the real hacking happens: **password cracking** and **exploitation of vulnerabilities** (e.g., buffer overflows) to access the target system.
   - Followed by **privilege escalation**: raising privileges from user-level to administrator level.
4. **Maintaining access**
   - The attacker tries to **retain ownership** of the system. With admin/root-level privileges the attacker "owns" the system.
5. **Clearing tracks**
   - Don't forget to **cover tracks** (clear logs and traces of activity).

### Cyber Kill Chain

Part of **intelligence-driven defense** for identifying and preventing malicious intrusion activities.

| # | Stage | Description |
|---|---|---|
| 1 | **Reconnaissance** | Collect as much information as possible about the target to probe for weak points before attacking. |
| 2 | **Weaponization** | Create a tailored malicious payload (remote-access malware) using an **exploit + backdoor**. |
| 3 | **Delivery** | Payload is sent to the victim via **email attachment, malicious link, vulnerable web app, USB drive**, etc. |
| 4 | **Exploitation** | The malicious code executes. Threats: authentication/authorization attacks, arbitrary code execution, physical security threats, security misconfiguration. |
| 5 | **Installation** | Adversary installs more malware to **maintain access** for an extended period. |
| 6 | **Command & Control (C2)** | Two-way communication channel between the victim's system and the adversary's server. |
| 7 | **Actions on Objectives** | Adversary controls the victim remotely and **achieves their intended goals**. |

---

## 9. Tactics, Techniques, Procedures (TTPs)

- **Tactics:** how the threat actor operates during the different phases of an attack.
- **Techniques:** methods used during execution: initial exploitation, setting up and maintaining C2 channels, accessing the target infrastructure, covering tracks of data exfiltration.
- **Procedures:** the sequence of actions performed by threat actors to execute different steps of the attack life cycle.

---

## 10. Adversary Behavioral Identification

Identifying the **common methods/techniques** adversaries use to penetrate an organization's network.

- Internal reconnaissance
- Use of PowerShell
- Unspecified proxy activities
- Use of command-line interface (CLI)
- HTTP user agent
- Command and control server
- Use of DNS tunneling
- Use of web shells
- Data staging

---

## 11. Indicators of Compromise (IoCs)

**IoCs** are clues, artifacts, and forensic data found on a network or OS that indicate a **potential intrusion or malicious activity**.

- They serve as data points in the intelligence process.
- Organizations such as **STIX** and **TAXII** developed standardized formats to share condensed attack data and support incident response.

**Categories of IoCs**

- Email indicators
- Network indicators
- Host-based indicators
- Behavioral indicators

---

## 12. MITRE ATT&CK Framework

A globally accessible **knowledge base of adversary tactics and techniques** based on **real-world observations**.

Three matrices:

- **Enterprise**
- **Mobile**
- **PRE-ATT&CK**

---

## 13. Diamond Model of Intrusion Analysis

A framework and set of procedures for **intrusion analysis**, used to recognize clusters of correlated events across an organization's systems.

**Core features (the four vertices of the diamond)**

| Feature | Meaning |
|---|---|
| **Adversary** | The opponent/hacker responsible for the attack event. |
| **Victim** | The target that was exploited, or the environment where the attack occurred. |
| **Capability** | All strategies, methods, and procedures associated with the attack. |
| **Infrastructure** | Hardware/software used in the network that has a connection with the adversary. |

**Additional event meta-features** (extra info such as time and source of the event):

`Timestamp` · `Phase` · `Result` · `Direction` · `Methodology` · `Resources`

---

## 14. Information Security Controls

Controls **prevent unwanted events** and **reduce risk** to the organization's information assets.

### Information Assurance (IA)

Assurance of the **integrity, availability, confidentiality, and authenticity** of information and systems during usage, processing, storage, and transmission.

### Continual / Adaptive Security Strategy

1. **Protection**
2. **Detection**
3. **Response**
4. **Prediction**

### Defense-in-Depth

A strategy using **several layers of protection** throughout an information system.

```
Data → Application → Host → Internal Network → Perimeter → Physical → Policies, Procedures & Awareness
```

---

## 15. Risk and Risk Management

### Risk

The degree of uncertainty or expectation of potential damage that an adverse event may cause to the system or its resources, under specified conditions.

```
RISK = Threats × Vulnerabilities × Impact
```

### Risk level

An assessment of the resulting impact on the network, based on risk frequency and severity.

```
Level of Risk = Consequence × Likelihood
```

**Levels:** Extreme/High · Medium · Low

### Risk matrix

A graphical representation of **likelihood vs. consequence**, showing risk severity and how far controls can mitigate it.

### Risk management

The process of **identifying, assessing, responding to, and implementing** activities that control how the organization manages the potential effects of risk.

**Objectives**

- Identify potential risks
- Identify the impact of risks and help develop better risk management strategies
- Prioritize risk
- Understand and analyze risk
- Control risk
- Create awareness among security staff

**Phases**

1. Risk identification
2. Risk assessment
3. Risk treatment
4. Risk tracking and review

---

## 16. Cyber Threat Intelligence

- **Threat:** the possibility of a malicious attempt to damage or disrupt a computer network or system.
- **Cyber Threat Intelligence (CTI):** collection and analysis of information about threats and adversaries, and drawing patterns that enable **knowledgeable decisions** for preparedness, prevention, and response against cyberattacks.

### Types of threat intelligence

| Type | Focus |
|---|---|
| **Strategic** | **High-level** info: cybersecurity posture, threats, financial impact of cyber activities, attack trends, impact of business decisions. |
| **Tactical** | **TTPs** used by threat actors. Plays a major role in protecting organizational resources. |
| **Operational** | Info about **specific threats** against the organization; context on security events and incidents; insight into attacker methodologies. |
| **Technical** | Info about the **resources an attacker uses** to perform an attack (e.g., IPs, domains, hashes). |

### Threat Intelligence Lifecycle

1. Planning and direction
2. Collection
3. Processing and exploitation
4. Analysis and production
5. Dissemination and integration

---

## 17. Threat Modeling

A **risk assessment approach** for analyzing the security of an application by capturing, organizing, and analyzing all the information that affects it.

**Three building blocks**

1. Adversary's perspective
2. Characterizing the security of a system
3. Determining threats

**Tips for the administrator**

- Don't be rigid about specific steps or implementations
- Use scenarios to scope the modeling activity
- Use existing design documents
- Start with whiteboards before capturing info in documents or getting lost in details
- Use an iterative approach
- Gather as much information about the host as possible

### Steps of threat modeling

1. **Identify security objectives**
2. **Application overview**
   - Identify roles
   - Identify key usage scenarios
   - Identify technologies
   - Identify application security mechanisms
3. **Decompose the application**
   - Identify trust boundaries
   - Identify data flows
   - Identify entry points
   - Identify exit points
4. **Identify threats**: relevant to the control scenario and context, using the info from the previous steps.
5. **Identify vulnerabilities**: find weaknesses related to the identified threats using vulnerability categories, and fix them beforehand.

---

## 18. Incident Management

A set of defined processes to **identify, analyze, prioritize, and resolve** security incidents, restoring normal service as soon as possible and **preventing recurrence**.

**Includes**

- Vulnerability analysis
- Artifact analysis
- Security awareness training
- Intrusion detection
- Public or technology monitoring

**Designed to**

- Improve service quality
- Resolve problems proactively
- Reduce the impact of incidents on the organization/business
- Meet service quality requirements
- Increase staff efficiency and productivity
- Improve user and customer satisfaction
- Assist in handling future events

**Who performs incident management activities?**

- Human resources
- Legal counsel
- Firewall manager
- Outsourced service provider

> Incident **response** is one of the functions within incident **handling**.

---

## 19. Incident Handling and Response

The process of taking **organized and careful steps** when reacting to a security incident or cyberattack.

1. Preparation
2. Incident recording and assignment
3. Incident triage
4. Notification
5. Containment
6. Evidence gathering and forensic analysis
7. Eradication
8. Recovery
9. Post-incident activities

---

## 20. Role of AI and ML in Cybersecurity

AI and ML help identify **new exploits and weaknesses**, ease the pressure on security professionals, and alert them when action is needed. AI can defend against attacks that traditional antivirus scans cannot detect.

**Machine Learning (ML):** a branch of AI that lets systems **self-learn without explicit programming**.

### Two ML classification techniques

| Technique | Description |
|---|---|
| **Supervised learning** | Algorithms learn from **labeled** training data to learn the differences between labels. |
| **Unsupervised learning** | Algorithms learn from **unlabeled** training data and deduce categories **without guidance**. |

### How AI/ML reduce cyber attacks

- **Password protection & authentication:** improved biometric validation and face recognition.
- **Phishing detection & prevention:** scan and identify phishing emails and malicious websites much faster than humans.
- **Threat detection:** continuous logical data analysis that alerts admins to imminent threats.
- **Vulnerability management:** forecast how and when a vulnerability might be exploited.
- **Behavioral analytics:** build user patterns from regular usage and alert on deviations.
- **Network security:** traffic analysis and automatically proposed security policies.
- **AI-based antivirus**
- **Fraud detection**
- **Botnet detection**
- **AI to combat all threats**

---

## 21. Information Security Laws and Standards

### PCI-DSS

Proprietary information security standard for organizations that handle **cardholder information** for major debit, credit, prepaid, e-purse, ATM, and POS cards.

### ISO/IEC Standards

| Standard | Focus |
|---|---|
| **ISO/IEC 27001:2022** | International standard for an **ISMS** (Information Security Management System); assures the CIA triad. |
| **ISO/IEC 27701:2019** | Extends 27001 with **privacy management**, focused on protecting **PII**. |
| **ISO/IEC 27002:2022** | Best practices and control objectives (access control, cryptography, security personnel...). |
| **ISO/IEC 27005:2022** | Guidelines for **information security risk management**; supports 27001 ISMS requirements. |
| **ISO/IEC 27018:2019** | Code of practice for **PII in public cloud** environments. |
| **ISO/IEC 27032:2023** | Relationship between the Internet, web, network security, and cybersecurity; identifies key stakeholders and roles. |
| **ISO/IEC 27033-7:2023** | Guidelines for **network virtualization security**. |
| **ISO/IEC 27036-3:2023** | Guidelines for securing **hardware, software, and services supply chains**. |
| **ISO/IEC 27040:2024** | Technical requirements and guidance for **data storage security**. |

**Purposes of ISO/IEC 27001**

- Identify and manage information security risks
- Comply with regulatory, legal, and contractual obligations
- Strengthen information security posture
- Continuously enhance security practices
- Build trust with partners, customers, and stakeholders

### HIPAA (Health Insurance Portability and Accountability Act)

The **Privacy Rule** provides federal protections for individually identifiable health information held by **covered entities and their business associates**, and gives patients rights over that information.

### Sarbanes-Oxley Act (SOX)

Protects the public and investors by increasing the **accuracy and reliability of corporate disclosures**.

| Title | Subject |
|---|---|
| I | Public Company Accounting Oversight Board (PCAOB) |
| II | Auditor Independence |
| III | Corporate Responsibility |
| IV | Enhanced Financial Disclosures |
| V | Analyst Conflicts of Interest |
| VI | Commission Resources and Authority |
| VII | Studies and Reports |
| VIII | Corporate and Criminal Fraud Accountability |
| IX | White-Collar-Crime Penalty Enhancement |
| X | Corporate Tax Returns |
| XI | Corporate Fraud Accountability |

### Digital Millennium Copyright Act (DMCA)

US copyright law implementing two **1996 WIPO treaties** (WIPO Copyright Treaty and WIPO Performances and Phonograms Treaty).

| Title | Subject |
|---|---|
| I | WIPO Treaty Implementation |
| II | Online Copyright Infringement Liability Limitation |
| III | Computer Maintenance or Repair |
| IV | Miscellaneous Provisions |
| V | Protection of Certain Original Designs |

### FISMA (Federal Information Security Management Act)

Enacted in **2002** to produce key security standards and guidelines required by Congressional legislation.

### GDPR (General Data Protection Regulation)

One of the most stringent privacy and security laws globally. Drafted by the **EU**, but applies to **any organization** that targets or collects data related to people in the EU.

### Data Protection Act 2018 (DPA)

Sets out the framework for **data protection law in the UK**.

### Cyber Law in Different Countries

Cyberlaw (Internet law) covers laws that protect the Internet and other online communication technologies.

---

## 22. Quick Recall Cheat Sheet

| Concept | Remember |
|---|---|
| Attack formula | Motive + Method (TTPs) + Vulnerability |
| Risk formula | Threats × Vulnerabilities × Impact |
| Risk level | Consequence × Likelihood |
| Attack classes | Passive · Active · Close-in · Insider · Distribution |
| Hacking phases | Recon → Scanning → Gaining access → Maintaining access → Clearing tracks |
| Kill chain | Recon → Weaponization → Delivery → Exploitation → Installation → C2 → Actions on objectives |
| Diamond model | Adversary · Victim · Capability · Infrastructure |
| Adaptive security | Protection · Detection · Response · Prediction |
| CTI types | Strategic · Tactical · Operational · Technical |
| Risk management phases | Identification → Assessment → Treatment → Tracking & review |
| Incident handling | Preparation → Recording → Triage → Notification → Containment → Forensics → Eradication → Recovery → Post-incident |
| ATT&CK matrices | Enterprise · Mobile · PRE-ATT&CK |
