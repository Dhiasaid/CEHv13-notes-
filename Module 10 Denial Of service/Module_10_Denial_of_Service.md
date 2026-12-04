# CEH v13 – Module 10: Denial-of-Service

> Personal study notes for the Certified Ethical Hacker (CEH) v13 exam.
> Items marked 🔎 are additions or points to verify against the book.
> Only test DoS/DDoS techniques in a lab you own or are explicitly authorized to test — even a "small" flood attack against a system you don't own is illegal.

## Table of Contents

1. [Learning Objectives](#1-learning-objectives)
2. [DoS/DDoS Concepts](#2-dosddos-concepts)
3. [Botnets](#3-botnets)
4. [Scanning and Propagation Methods](#4-scanning-and-propagation-methods)
5. [DDoS Case Study](#5-ddos-case-study)
6. [DoS/DDoS Attack Vectors](#6-dosddos-attack-vectors)
7. [DoS/DDoS Attack Techniques](#7-dosddos-attack-techniques)
8. [Multi-Vector, Peer-to-Peer, and Permanent DoS](#8-multi-vector-peer-to-peer-and-permanent-dos)
9. [TCP SACK Panic and Distributed Reflection DoS](#9-tcp-sack-panic-and-distributed-reflection-dos)
10. [DDoS Extortion (RDDoS)](#10-ddos-extortion-rddos)
11. [DoS/DDoS Attack Toolkits](#11-dosddos-attack-toolkits)
12. [DoS/DDoS Attack Countermeasures](#12-dosddos-attack-countermeasures)
13. [Detection Techniques](#13-detection-techniques)
14. [DoS/DDoS Countermeasure Strategies](#14-dosddos-countermeasure-strategies)
15. [DDoS Attack Countermeasures](#15-ddos-attack-countermeasures)
16. [Techniques to Defend Against Botnets](#16-techniques-to-defend-against-botnets)
17. [Advanced DoS/DDoS Protection](#17-advanced-dosddos-protection)
18. [DoS/DDoS Protection Tools and Services](#18-dosddos-protection-tools-and-services)
19. [Quick Recall Cheat Sheet](#19-quick-recall-cheat-sheet)

---

## 1. Learning Objectives

Denial of Service (DoS) and Distributed Denial-of-Service (DDoS) attacks are a major threat to computer networks. These attacks attempt to make a network resource unavailable to its intended users. Usually, DoS/DDoS attacks exploit vulnerabilities in the implementation of the Transmission Control Protocol (TCP)/Internet Protocol (IP) model or bugs in a specific operating system (OS).

At the end of this module, you will be able to:

- Describe DoS/DDoS concepts
- Describe botnets
- Understand various DoS/DDoS attack techniques
- Explain different DoS/DDoS attack tools
- Illustrate DoS/DDoS case study
- Apply best practices to mitigate DoS/DDoS attacks
- Apply various DoS/DDoS protection tools

---

## 2. DoS/DDoS Concepts

### What is a DoS attack?

A **DoS attack** is an attack on a computer or network resource that **reduces, restricts, or prevents** access to system resources for legitimate users. In a DoS attack, attackers flood a victim's system with nonlegitimate service requests or traffic to overload its resources and bring down the system, leading to the unavailability of the victim's website or at least significantly reducing the system or network performance. The goal of a DoS attack is to keep legitimate users from using the system, rather than through unauthorized access to a system or to corrupt data.

**Examples of types of DoS attacks:**

- Flooding the victim's system with more traffic than it can handle
- Flooding a service (e.g., Internet Relay Chat (IRC)) with more events than it can handle
- Crashing a TCP/IP stack by sending corrupt packets
- Crashing a service by interacting with it in an unexpected manner
- Hanging a system by causing it to go into an infinite loop

### What is a DDoS attack?

**Source:** *https://www.techtarget.com*

A **DDoS attack** is a large-scale, coordinated attack on the availability of services on a victim's system or network resources, launched indirectly through many compromised computers (**botnets**) on the Internet.

As defined by the World Wide Web Security FAQ: *"A distributed denial-of-service (DDoS) attack uses many computers to launch a coordinated DoS attack against one or more targets. Using client/server technology, the perpetrator is able to multiply the effectiveness of the denial of service significantly by harnessing the resources of multiple unwitting accomplice computers, which serve as attack platforms."*

The flood of incoming messages to the target system essentially forces it to shut down, thereby denying service to legitimate users.

The services under attack belong to the **"primary victim,"** whereas the compromised systems used to launch the attack are called **"secondary victims."** The use of secondary victims while performing a DDoS attack provides the attacker the ability to launch a large and disruptive attack while making it difficult to track down the original attacker.

The primary objective of a DDoS attack is to first gain administrative access on as many systems as possible. In general, attackers use a customized attack script to identify potentially vulnerable systems. After gaining access to the target systems, the attacker uploads and runs DDoS software on them from these systems at the time chosen to launch the attack.

DDoS attacks have become popular because of the easy accessibility of exploit plans and the negligible amount of brainpower required to execute them. These attacks are very dangerous because they can quickly consume the largest hosts on the Internet, rendering them useless.

### How do DDoS attacks work?

In a DDoS attack, many applications bombard a target browser or network with fake exterior requests that make the system, network, browser, or site slow, useless, and disabled or unavailable.

The attacker initiates the DDoS attack by sending a command to zombie agents, which are Internet-connected computers compromised by an attacker through malware programs to perform various malicious activities through a command and control (C&C) server. These zombie agents send a connection request to a large number of reflector systems with the spoofed IP address of the victim, which causes the reflector systems to presume that these requests originate from the victim's machine instead of the zombie agents. Hence, the reflector systems send the requested information (response to the connection request) to the victim. Consequently, the victim's machine is flooded with unsolicited responses from several reflector computers simultaneously, which may either reduce the performance or cause the victim's machine to shut down completely.

### DoS attacks have various forms and target various services

The attacks may cause the following:

- Consumption of resources
- Consumption of bandwidth, disk space, CPU time, or data structures
- Actual physical destruction or alteration of network components
- Destruction of programming and files in a computer system

In general, DoS attacks target network bandwidth or connectivity. Bandwidth attacks overflow the network with a high volume of traffic by using existing network resources, thereby depriving legitimate users of these resources. Connectivity attacks overflow a system with a large number of connection requests, consuming all available OS resources to prevent the system from processing legitimate user requests.

*Consider a food catering company that conducts much of its business over the phone. If an attacker wants to disrupt this business, they need to find a way to block the company's phone lines, which would make it impossible for the company to do business. A DoS attack works along the same lines — the attacker uses up all the ways to connect to the victim's system, making legitimate business impossible.*

DoS attacks are a kind of security breach that does not generally result in the theft of information. However, these attacks can harm the target in terms of time and resources. Furthermore, security failure might cause the loss of a service such as email. In the worst-case scenario, a DoS attack can cause the accidental destruction of the files and programs of millions of people who were connected to the victim's system at the time of the attack. The impact of DoS attacks includes loss of goodwill, network outages, financial losses, and operational disruptions.

---

## 3. Botnets

### What is a botnet?

The term **"bot"** is a contraction of "robot" and refers to software applications that run automated tasks over the Internet. Attackers use bots to infect a large number of computers that form a network, or **"botnet,"** allowing them to launch DDoS attacks, generate spam, and commit other types of crime.

### Organized Cyber Crime: Organizational Chart

This section deals with organized cyber-crime syndicates, organizational charts, botnets, and botnet propagation techniques; botnet ecosystems; scanning methods for finding vulnerable machines; and the propagation of malicious code.

#### Organized Crime Syndicates

While cyber criminals worked independently in the past, they now tend to operate in organized groups. They are increasingly associated with organized crime syndicates and take advantage of the sophisticated techniques of these syndicates to engage in illegal activity, usually for monetary benefit. There are organized groups of cyber criminals who work in a hierarchical set-up with a predefined revenue-sharing model, which is a kind of major corporation that offers criminal services. Organized groups create and rent botnets and offer various services ranging from the development of malware and hacking of bank accounts to the deployment of massive DoS attacks against any target for a price.

*For example, an organized crime syndicate might perform a DDoS attack against a bank to divert the attention of the bank's security team while they clean out bank accounts with stolen account credentials. The growing involvement of organized criminal syndicates in politically motivated cyber warfare and hacktivism is a matter of concern for national security agencies.*

Cybercrime involves a complicated range of players, and cyber criminals are paid according to the task they perform or the position they hold. The head of the cybercrime organization (i.e., the boss) acts as a business entrepreneur. The boss does not commit any crimes directly. Immediately below the boss in the hierarchical organization of attacks and crimeware toolkit database for running the implementation of attacks and spreading Trojans. Below the boss are various "campaign managers" with their own botnet or crimeware networks for implementing attacks and stealing data. Finally, resellers sell the stolen affiliate networks for implementing attacks and stealing data.

**Hierarchical setup of a cybercrime organization:**

```
Boss (Business Entrepreneur)
  ↓
Underboss / Front-Proxies and Manager of Illegal Command and Control
  ↓
Campaign Managers (each with their own Affiliate Network)
  ↓
Stolen Data Resellers
```

### Botnets

Bots are used for benign data collection or data mining activities, such as "web spidering," as well as to coordinate DoS attacks. The main purpose of a bot is to collect data. There are different types of bots, such as Internet bots, IRC bots, and chatter bots. Examples of IRC bots are Cardbot, Eggbot, Eggdrop, and EnergyMech.

A **botnet** (a contraction of "roBOT NETwork") is a group of computers "infected" by bots; as a hacking tool, a bot is used for both positive and negative purposes. As a hacking tool, a relatively small botnet of 1,000 bots has a combined bandwidth larger than the bandwidth of most corporate systems.

The advent of botnets led to an enormous increase in the cybercriminal activity that links and unites various parts of the cybercriminal world. Botnets form the core of the cybercriminal activity in cybercrime. Cybercriminal service suppliers are part of a cybercrime network. They offer various services such as malicious code development, bulletproof hosting, the creation of browser exploits, and encryption and packing.

### Malicious Code and Botnets

Malicious code is the primary tool used by criminal organizations to commit cybercrimes. Botnet owners order both bots and other malicious programs such as Trojans, viruses, worms, keyloggers, and specially crafted applications to attack remote computers via networks.

Developers offer malware services on public sites or closed Internet forums.

Botnets are agents that an intruder can send to a server system to perform an illegal activity. Botnets run hidden programs that allow the identification of system vulnerabilities. Attackers can use botnets to perform the tedious tasks involved in probing a system for known vulnerabilities.

### Attackers can use botnets to perform the following:

- **DDoS attacks:** Botnets can generate DDoS attacks, which consume the bandwidth of the victim's computers, waste valuable host system resources, and destroy network connectivity.
- **Spamming:** Attackers use a SOCKS proxy for spamming. They harvest email addresses from web pages or other sources.
- **Sniffing traffic:** A packet sniffer observes the data traffic entering a compromised machine. It allows an attacker to collect sensitive information such as credit card numbers and passwords. The sniffer also allows an attacker to steal information from one botnet and use it against another botnet. In other words, botnets can rob one another.
- **Keylogging:** Keylogging is a method of recording the keys typed on a keyboard, and it provides sensitive information such as system passwords. Attackers use keylogging to harvest account login information for services such as PayPal.
- **Spreading new malware:** Botnets can be used to spread new bots.
- **Installing advertisement add-ons:** Some companies permit showing Google AdSense ads on their websites for economic benefits. Attackers allow an intruder to automate clicks on an ad, producing a percentage increase in the click queue.
- **Google AdSense abuse:** Some companies permit showing Google AdSense ads on their websites for economic benefits.
- **Attacks on IRC chat networks:** Also called clone attacks, these attacks are similar to a DDoS attack. A master agent instructs each bot to link to thousands of clones within an IRC network, which can flood the network.
- **Manipulating online polls and games:** Every botnet has a unique address, enabling it to manipulate online polls and games.
- **Mass identity theft:** Botnets can send a large number of emails while impersonating a reputable organization such as eBay. This technique allows attackers to steal information for identity theft.
- **Credential stuffing:** With access to a large number of computers (bots), attackers can perform automated login attempts using stolen credentials with a wide variety of websites, a tactic known as credential stuffing.
- **Cryptocurrency mining:** Attackers can install cryptocurrency mining software on compromised machines within a botnet, using their processing power to mine cryptocurrency without the knowledge or consent of the owners.

### A typical botnet-based DoS attack

The figure illustrates how an attacker launches a botnet-based DoS attack on a target server. The attacker sets up a bot C&C center, following which they infect a machine (bot) and compromise it. Later, they use this bot to infect and compromise other machines available in the network, resulting in a botnet. The bots (also known as zombies) connect to the C&C center and await instructions. Subsequently, the attacker sends its malicious instructions to the bots through the C&C center. Finally, as per the attacker's instructions, the bots launch a DoS attack on a target server, making its services unavailable to legitimate users on the network.

```
Attacker → sets up Bot C&C Center → infects/compromises machines → Botnet (zombies)
Botnet connects to C&C → awaits instructions → C&C sends attack instructions → DoS attack on Target Server
```

### A Typical Botnet Setup

A typical botnet setup shows a more complete hierarchy involving affiliate networks, campaign managers, compromised PCs (zombies), and the target organization's servers, through which an attacker launches a simple DDoS attack using tools and ransom notes/emails.

### Botnet Ecosystem

The botnet ecosystem diagram shows the relationship between the botnet, malicious software, the various actors (botnet owner, campaign managers, affiliates), spam, malicious URLs, DDoS attacks, click fraud, and key logging/data theft, all orbiting the central C&C infrastructure.

### Scanning Methods for Finding Vulnerable Machines

Discussed below are scanning methods used by an attacker to find vulnerable machines in a network:

| Scanning method | Description |
|---|---|
| **Random scanning** | The infected machine (attacker's machine or a zombie) probes IP addresses randomly in the target network's IP range and checks their vulnerability. On finding a vulnerable machine, it attempts to install the same malicious code installed on it. This technique generates significant traffic because many compromised machines probe and check the same IP addresses. Malware propagates quickly in the initial stage, and the speed of propagation reduces as the number of new IP addresses available decreases with time. |
| **Hit-list scanning** | Through scanning, an attacker first collects a list of potentially vulnerable machines and then creates a zombie army. Subsequently, the attacker scans the list to find a vulnerable machine. On finding one, the attacker installs malicious code on it and divides the list in half. The attacker continues to scan one half, whereas the other half is scanned by the newly compromised machine. This process keeps repeating, causing the number of compromised machines to increase exponentially. This technique ensures the installation of malicious code on all the potentially vulnerable machines in the hit list within a short time. |
| **Topological scanning** | This technique uses the information obtained from an infected machine to find new vulnerable machines. An infected machine checks for URLs in the hard drive of a machine to identify vulnerable machines. Subsequently, it shortlists URLs and targets, and it checks for their vulnerability. This technique returns accurate results, and its performance is similar to that of the hit-list scanning technique. |
| **Local subnet scanning** | In this technique, an infected machine searches for new vulnerable machines in its local network, behind a firewall, by using the information hidden in the local addresses. Attackers use this technique in combination with other scanning mechanisms. |
| **Permutation scanning** | In this technique, attackers share a common pseudorandom permutation list of IP addresses of all machines. The list is created using a block cipher of 32 bits and a preselected key. If a compromised host is infected during either hit-list scanning or local subnet scanning, the list is scanned from immediately after the point of the compromised host to identify new targets. If a compromised host is infected during permutation scanning, scanning restarts from a random point. If an already infected machine is encountered, scanning restarts from a new random start point. The process of scanning stops when the compromised host consecutively encounters a predefined number of already infected machines and fails to find new targets. Thereafter, a new permutation key is generated to initiate a new scanning phase.<br><br>Permutation scanning has the following advantages:<br>— The reinfection of a target is avoided.<br>— New targets are scanned at random, thereby ensuring a high scanning speed. |

### How Does Malicious Code Propagate?

Discussed below are three techniques used by an attacker to propagate malicious code and build attack networks:

| Propagation technique | Description |
|---|---|
| **Central source propagation** | In this technique, the attacker places an attack toolkit on a central source, and a copy of the attack toolkit is transferred to a newly discovered vulnerable system. Once the attacker finds a vulnerable machine, the attacker instructs the central source to transfer a copy of the attack toolkit to the newly compromised machine, on which attack tools are automatically installed under management by a scripting mechanism. This initiates a new attack cycle, in which the newly infected machine searches for other vulnerable machines and repeats the process to install the attack toolkit. In general, this technique uses HTTP, FTP, and RPC protocols. |
| **Back-chaining propagation** | In this technique, the attacker places an attack toolkit on their own system, and a copy of the attack toolkit is transferred to a newly discovered vulnerable system. The attack tools installed on the attacking system are used to transfer a file to the compromised system and new special methods to create a connection from the compromised system and the transfer file containing the attack tools to it. Simple joint listeners transfer a copy of this file or self-intruder propagation web servers, both of which use the Trivial File Transfer Protocol (TFTP), support this back-channel file copy. |
| **Autonomous propagation** | Unlike the previously discussed mechanisms, in which an external file source transfers the attack toolkit, in autonomous propagation, the attacking host itself transfers the attack toolkit to a newly discovered vulnerable system, exactly at the time it breaks into that system. |

---

## 4. Scanning and Propagation Methods

*(See section 3 above — scanning methods and propagation techniques are covered together with the botnet ecosystem in the book.)*

---

## 5. DDoS Case Study

DDoS attacks are sophisticated and complex attacks based on DoS and multiple distributed attack sources. In a DDoS attack, a large number of compromised computers (zombies or bots) usually infected with Trojans are used to perform a DoS attack to intercept or suspend network services. This section presents a case study of a DDoS attack.

### DDoS attack scenario

As shown in the figure, an anonymous hacker hosts a High Orbit Ion Cannon (HOIC) DDoS attack tool on a web server they own or on a compromised web server. The hacker then advertises the HOIC DDoS attack tool by using social networking sites or search engines such as Twitter, Facebook, and Google with a malicious download link.

Users who desire to perform the DDoS attack may download the HOIC DDoS attack tool by clicking on the malicious download link provided by the hacker. These users are termed **"volunteers."** All the volunteers connect via an IRC channel to the anonymous hacker and await instructions further. The hacker instructs the volunteers to flood the target web server (e.g., PayPal, MasterCard, and PAYBACK) with multiple requests. On receiving instructions, the volunteers act accordingly. Consequently, the target server becomes overwhelmed with requests and stops responding to requests from the legitimate user.

### Hackers Advertise Links for Downloading Botnets

Hackers advertise botnets on various blogs, search engines, social networking sites, and so on with download links. Hackers also use fake updates and security alerts to trick the victim into downloading the malware. The intention in doing so is to spread the botnet and increase the size of the attack network. This method of attack is very quick and effective.

### Use of Mobile Devices as Botnets for Launching DDoS Attacks

Android devices are passively vulnerable to various malware such as Trojans, bots, Remote Access Trojans (RATs), and so on, which are often found in third-party application stores. These unsecured android devices are becoming the primary targets for attackers to enlarge their botnet network because they are highly vulnerable to malware. Malicious android applications found in the Google Play Store and as drive-by downloads are examples for infection methods. The attacker sends a malicious server to the android application package (APK) file, encrypts it, and removes unwanted features and permissions before distributing the malicious app to third-party app stores such as Google Play Store. Once the victims are tricked into downloading and installing such applications, the victim's device is taken over by the attacker and integrated into the attacker's mobile botnet to perform malicious attacks such as DDoS attacks and web injections.

### DDoS Case Study: HTTP/2 "Rapid Reset" Attack on Google Cloud

**Source:** *https://cloud.google.com*

The DDoS response team at Google has warned that distributed denial-of-service (DDoS) attacks are rapidly increasing in size. In September 2023, Google's DDoS response team claimed that it had successfully thwarted a devastating 398 million requests per second (rps) DDoS attack, which was 7.3 times larger than the previous attack (46 rps). This attack employed novel HTTP/2 "Rapid Reset" techniques aimed at disrupting websites, Internet services, and Internet infrastructure companies.

**Attack timeline:**

The DDoS attack was recorded in late August and continued until the end of September 2023. This HTTP/2 "Rapid Reset" DDoS attack tried to impact major infrastructure providers including Google Cloud infrastructure, and their customers for 2–3 minutes where it peaked. Although the attack was short-lived, the targeted services experienced an unexpected surge of TCP packets with the RST (Reset) flags that aimed to flood and reset the target server.

> Figure 10.12 shows DDoS attack where it peaked at 398 million requests per second.

However, Google's DDoS mitigation infrastructure played a vital role in sustaining the operation of their services. Google, with its clients, industry peers along with the broader online community took the initiative to spearhead a collaborative endeavor to block the attack.

**Attack mechanism**

The attack was initiated using a novel "Rapid Reset" technique that leverages stream multiplexing, a feature of the widely adopted HTTP/2 protocol. The ability of HTTP/2 to utilize multiplexing for managing up to 100 live streams through a sole TCP connection posed a significant vulnerability. This vulnerability was exploited by attackers to initiate a consecutive series of stream requests, all of which were reset streams, thereby causing significant disruption.

**Google's response**

The Google response team claims that they successfully countered the attack on the perimeter of Google's network by utilizing their substantial infrastructure in edge capacity. This ensured that both their services and those of their customers remained largely unaffected. As the response team gained deeper insights into the attack methods employed, they devised a series of countermeasures and upgraded their proxies and defense systems to effectively neutralize this threat. The same robust hardware and software infrastructure that Google uses for its own Internet-facing services was readily available to the cloud customers who utilize Google Cloud's Application Load Balancer and Cloud Armor.

Soon after identifying the earliest instances of this attack, Google promptly implemented additional mitigation strategies and initiated a collaborative response with other cloud providers and software maintainers utilizing the HTTP/2 protocol stack. Real-time threat intelligence and its mitigation methods were shared immediately to prevent significant disruption.

This collaborative effort across industries resulted in the development of patches and other mitigation techniques adopted by numerous major infrastructure providers. It also facilitated coordinated responsible disclosure of the new attack methodologies and their potential impact on various widely used open source and commercial software, such as application servers, and load balancers.

The collective vulnerability to this attack was assigned **CVE-2023-44487** and classified as a high severity vulnerability with a CVSS score of **7.5 out of 10**.

---

## 6. DoS/DDoS Attack Vectors

Attackers implement various techniques to launch denial-of-service (DoS)/distributed denial-of-service (DDoS) attacks on target computers or networks. This section discusses the basic categories of DoS/DDoS attack vectors, various attack techniques, and various DoS/DDoS attack tools used to take over a single or multiple systems to exhaust their computing resources or render them unavailable to their intended users.

### Basic Categories of DoS/DDoS Attack Vectors

DoS attacks mainly aim to diminish the network bandwidth by exhausting network, application, or service resources, thereby restricting legitimate users from accessing system or network resources. In general, DoS/DDoS attack vectors are categorized as follows:

#### Volumetric attacks

These attacks exhaust the bandwidth either within the target network/service or application, between the target network/service and the rest of the Internet to cause traffic blockage, thereby preventing access to legitimate users. The attack magnitude is measured in **bits per second (bps)**.

Volumetric DDoS attacks generally target protocols such as the Network Time Protocol (NTP), Domain Name System (DNS), and Simple Service Discovery Protocol (SSDP), which are stateless and do not have built-in congestion avoidance features. The generation of a large number of packets can cause the consumption of the entire bandwidth on the network. A single machine cannot make enough requests to overwhelm the network. However, in some DoS attacks, the attacker can control all the machines and instruct them to direct traffic to the target system. DDoS attacks flood a network with a significant statistical change in network traffic that overwhelms the processing power of switches and routers, geographically distributed machines to generate huge traffic directed at the victim, which is why such an attack is called a DDoS attack.

There are two types of bandwidth depletion attacks:

- In a **flood attack**, zombies send large volumes of traffic to the victim's systems to exhaust their bandwidth.
- In an **amplification attack**, the attacker or zombies transfer messages to a broadcast IP address. This method amplifies malicious traffic that consumes the bandwidth of the victim's systems.

Attackers use botnets and perform DDoS attacks by flooding the network. The entire bandwidth is used up by attackers, and no bandwidth remains for legitimate use. The following are examples for volumetric attack techniques:

- User Datagram Protocol (UDP) flood attack
- Internet Control Message Protocol (ICMP) flood attack
- Ping of Death (PoD) attack
- Smurf attack
- Pulse wave attack
- Zero-day attack
- Malformed IP packet flood attack
- Spoofed IP packet flood attack
- NTP amplification attack

#### Protocol attacks

Attackers also prevent access to a target by consuming types of resources other than bandwidth, such as connection state tables. Protocol DoS attacks exhaust resources available on the target or on a specific device between the target and the Internet. These attacks consume the connection state tables present in network infrastructure devices such as load balancers, firewalls, and application servers. Consequently, no new connections will be allowed, because the device will be waiting for existing connections to close or expire. In this case, the attack magnitude is measured in **packets per second (pps)** or connections per second (cps). These attacks can even take over the state of millions of connections maintained by high-capacity devices.

The following are examples for protocol attack techniques:

- Synchronize (SYN) flood attack
- Fragmentation attack
- Spoofed session flood attack
- Acknowledgement (ACK) flood attack
- SYN-ACK flood attack
- ACK and PUSH ACK flood attack
- TCP connection flood attack
- TCP state exhaustion attack
- RST attack
- TCP SACK panic attack

#### Application layer attacks

In these attacks, the attacker attempts to exploit vulnerabilities in the application itself to prevent legitimate users from accessing the application. Attacks on unpatched, vulnerable systems do not require as much bandwidth as protocol or volumetric DDoS attacks for succeeding. In application-layer DDoS attacks, the application layer or application resources are consumed by the user. These attacks destroy a specific aspect of an application or service and can be effective with one or a few attacking machines that produce a low traffic rate. Furthermore, these attacks are very difficult to detect and mitigate. The magnitude of attack is measured in **requests per second (rps)**.

Application-level flood attacks result in the loss of services of a particular network, such as emails, and network resources, or the temporary malfunction of applications and services through this attack, attackers exploit weaknesses in programming source code to prevent the application from processing legitimate requests.

Several kinds of DoS attacks rely on software-related exploits such as buffer overflows. A buffer overflow attack sends excessive data to an application that either shuts down the application or forces the data sent to the application to run on the host system. The attack crashes a vulnerable system by sending excessive traffic to an application.

Occasionally, attackers can also execute arbitrary code on the remote system via a buffer overflow. Setting too much data to an application overwrites the data that controls the program, enabling the hacker to run their code instead.

Using application-level flood attacks, attackers attempt to do the following:

- Flood web applications with legitimate user traffic
- Disrupt service to a specific person or by, for example, blocking a user's access through repeated invalid login attempts
- Jam the application database connection by crafting malicious Structured Query Language (SQL) queries

Application-level flood attacks can result in a substantial loss of money, service, and reputation for organizations. These attacks occur after the establishment of a connection with the target, exhausting the target with excessive traffic. However, if the victim identifies the attack, they can take steps to block further attacks from their source. It is difficult to detect these attacks, because the application appears to be legitimate, but they can stop it and trace it back to its source with the help of other types of DDoS attacks.

The following are examples for application layer flood attack techniques:

- Hypertext Transfer Protocol (HTTP) flood attack
- Slowloris attack
- UDP application layer flood attack
- DDoS extortion attack

---

## 7. DoS/DDoS Attack Techniques

Next, the following DoS/DDoS attack techniques will be discussed:

- UDP flood attack
- ICMP flood attack
- Ping of Death attack
- Smurf attack
- Pulse wave attack
- Zero-day attack
- NTP amplification attack
- SYN flood attack
- Fragmentation attack
- ACK flood attack
- Peer-to-peer attack
- Permanent DoS (PDoS) attack
- Distributed reflection DoS (DRDoS) attack
- TCP SACK panic attack
- DDoS extortion attack

### UDP flood attack

In a UDP flood attack, an attacker sends spoofed UDP packets at a very high packet rate to a remote host using a random source IP and a large number of source ports. The flooding of UDP packets causes the server to check for nonexistent applications at the ports. Consequently, legitimate applications become inaccessible from the system, and attempts to access them return an error reply with an ICMP "Destination Unreachable" packet. This attack consumes network resources and available bandwidth, exhausting the network until it goes offline.

### ICMP flood attack

Network administrators use ICMP primarily for IP operations, troubleshooting, and error messaging for undeliverable packets. In this attack, attackers send large volumes of ICMP echo request packets to a victim's system directly or through reflection networks. These packets signal the victim's system to reply, and the large traffic saturates the bandwidth of the victim's network connection, causing it to be overwhelmed and subsequently stop responding to legitimate TCP/IP requests.

To protect against ICMP flood attack protection feature can be exceeded. When the ICMP threshold is exceeded (by default, this threshold value is 1000 packets/s), the router rejects further ICMP echo requests from all addresses in the same security zone for the remainder of the current second as well as the next second.

### Ping of Death attack

In a **Ping of Death (PoD)** attack, an attacker attempts to crash, destabilize, or freeze the target system or service by sending malformed or oversized packets using a simple ping command. Suppose an attacker sends a packet with a size of 65,538 bytes to the target web server. The packet size exceeds the size limit prescribed by RFC 791 IP, which is 65,535 bytes. The reassembly process performed by the receiving system might cause the system to crash. In such attacks, the attacker's identity can be easily spoofed, and the attacker might not need detailed knowledge of the target machine, except its IP address.

### Smurf attack

In a **Smurf attack**, the attacker spoofs the source IP address with the victim's IP address and sends a large number of ICMP ECHO request packets to an IP broadcast network. These hosts on the broadcast network respond to the received ICMP ECHO requests. These responses are sent to the victim's machine because the IP address was spoofed by the attacker, causing a significant traffic to the victim's machine and ultimately making it crash.

### Pulse wave DDoS attack

**Pulse wave DDoS attacks** are the latest type of DDoS attacks employed by threat actors to disrupt the standard operations of targets. Generally, DDoS attack patterns are continuous during incoming traffic flows. However, in pulse wave DDoS attacks, the attack starts and is huge, consuming the entire bandwidth of the target system every 10 min, and the attack session repeatedly strains a pulse of traffic to the target system every 10 min, and the attack session lasts for approximately an hour or some days. A single pulse (100 Gbps or more) is more than enough to crowd a network target. Recovery from such attacks is very difficult and occasionally impossible.

### Zero-day DDoS attack

**Zero-day DDoS attacks** are attacks in which DDoS vulnerabilities do not have patches or effective defensive mechanisms. Until the victim identifies the threat actor's attack strategy and deploys a patch for the exploited DDoS vulnerability, the attacker actively blocks all of the victim's resources and attacks the victim's data. These attacks can cause severe damage to the victim's network infrastructure and assets. Currently, there is no versatile approach to protect networks from this type of attack.

### NTP amplification attack

The Network Time Protocol (NTP) synchronizes time across networks, including host machines, processes, and devices associated with the network. It also ensures precision in timekeeping, which is mandatory for a multitude of network activities, protocols, and logs. In an NTP amplification attack, the attacker uses a botnet to send large UDP packets through a spoofed IP address (that mimics the victim's own IP address) to the NTP server. This attack is often initiated through an NTP server that has its monlist command enabled. Each UDP packet sent through the request to the NTP server via the monlist command, the attacker's real IP address is spoofed. As a result, the victim's IP address is flooded with large responses, causing the surrounding network infrastructure to be inundated with unwanted traffic. Consequently, this leads to a denial-of-service scenario, causing network congestion, service disruption, and the exhaustion of network resources such as bandwidth, excessive memory, and power usage.

**Countermeasures for NTP amplification attack:**

- Secure and harden NTP server configurations to prevent monlist exploitation
- Limit flow control in the NTP server
- Frequently monitor network for abnormal behavior
- Implement zero-trust network
- Use firewalls to filter NTP server requests

**Steps to retrieve monlist from an NTP server:**

Run the following command to retrieve the monlist:

```bash
nmap -sU -pU:123 -Pn -n --script=ntp-monlist <target>
```

After executing the above command, Nmap provides a list of public and private clients that have communicated with the NTP server.

### SYN flood attack

In a SYN attack, the attacker sends a large number of SYN requests to the target server with fake source IP addresses. The attack creates incomplete TCP connections that use up network resources. Normally, when a client wants to begin a TCP connection to a server, the client and server exchange a series of messages:

1. A TCP SYN request packet is sent to a server.
2. The server sends a SYN/ACK (acknowledgement) in response to the request.
3. The client sends a response to ACK the SYN to complete the session setup.

This method is a "three-way handshake."

In a SYN attack, the attacker exploits the three-way handshake method. First, the attacker sends a fake TCP SYN request to the target server. After the server sends a SYN/ACK in response to the attacker, the attacker sends an ACK response. This leaves the server waiting for the client to complete the connection.

SYN flooding takes advantage of the flawed manner in which most hosts implement the TCP three-way handshake. This attack occurs when the flawed sender sends unlimited SYN requests (requests) to the host system. The process of transmitting such packets is satisfied with the TCP three-way handshake, as the system can handle. The host keeps track of partially open connections while waiting for response ACK packets in a listening queue.

As shown in the figure, when Host B receives a SYN request from Host A, it must keep track of the partially opened connection in a "listen queue" for at least 75 s.

A malicious host can exploit another host, managing many partial connections by sending many SYN requests to the target host simultaneously. When the queue is full, the system cannot open new connections until it drops some existing connections, in which case all unsuccessful connection attempts for 75 s can be cumulatively exploited in a DoS attack. The attack uses fake IP addresses, making it difficult to trace the source. An attacker can fill a table of connections even without spoofing the source IP address.

In addition to SYN flood attacks, attackers can also employ SYN-ACK and ACK/PUSH ACK flood attacks to disrupt target machines. All these attacks are similar in functionality with minor variations.

#### SYN-ACK flood attack

This type of attack is similar to the SYN flood attack, except that in this type of flood attack, the attacker exploits the second stage of a three-way handshake by sending a large number of SYN-ACK packets to the target machine to exhaust its resources.

#### ACK and PUSH ACK flood attack

During an active TCP session, ACK and PUSH ACK are the flags used to transfer information to and from the server and client machines till the session ends. In an ACK and PUSH ACK flood attack, attackers send a large amount of spoofed ACK or PUSH ACK packets to the target machine, making it non-functional.

#### Countermeasures for SYN flood attacks

Proper packet filtering is a viable solution to SYN flood attacks. An administrator can also disable the impact of SYN packets while allowing legitimate client traffic.

Some SYN attacks do not attempt to upset servers, instead, they attempt to consume the entire bandwidth of the Internet connection. Two tools to counter this attack are TCP cookies and SynAttackProtect.

To stand against an attacker attempting to consume the bandwidth of an Internet connection, instead, they attempt to consume the entire bandwidth of a Server, a server administrator can implement some additional safety measures; for example, the server administrator can decrease the time-out period in which a pending connection is maintained in the "SYN RECEIVED" state in the queue. If a client sends an ACK packet after the retransmit threshold is reached, the vulnerability can be removed by decreasing the number of packet retransmissions, or turning off packet retransmissions entirely.

### Fragmentation attack

These attacks destroy a victim's ability to reassemble packets by flooding it with excessive TCP or UDP fragments, resulting in reduced performance. In fragmentation attacks, the attacker sends a large number of fragmented (1500+ byte) packets to a target web server with a relatively small packet rate. Since the protocol allows fragmentation, these packets are usually unsuspected as they pass through firewalls, network equipment such as routers, Intrusion detection system (IDS)/Intrusion prevention system (IPS). The reassembly and inspection of these large, fragmented packets consume excessive resources. Moreover, the content in the packet fragments is randomized by the attacker, which makes the system crash.

```
Original Packet: [IP Header][Data segment 1][Data segment 2][Data segment 3][Data segment 4]
                        ↓          ↓               ↓                ↓              ↓
                   Fragment 1  Fragment 2      Fragment 3       Fragment 4
```

### Spoofed session flood attack

In this type of attack, attackers create fake or spoofed TCP sessions by carrying multiple SYN, ACK, and RST or FIN packets. Attackers employ this attack to bypass firewalls and perform DDoS attacks against target networks, exhausting their network resources.

#### Multiple SYN-ACK Spoofed Session Flood Attack

In this type of flood attack, attackers create a fake session with multiple SYN and multiple ACK packets, along with one or more RST or FIN packets.

#### Multiple ACK Spoofed Session Flood Attack

In this type of flood attack, attackers create a fake session by completely skipping SYN packets and using multiple ACK packets along with one or more RST or FIN packets and mostly evade SYN packet filters for these types of attacks. Because SYN packets are not employed and firewalls mostly use SYN packet filters to detect abnormal rate of attacks, the DDoS detection rate of this attack is very low for these types of attacks.

### HTTP GET/POST attack

HTTP attacks are layer-7 attacks. HTTP clients, such as web browsers, connect to a web server through HTTP to send and receive requests, which can be either HTTP GET or HTTP POST. Attackers exploit these requests to perform DoS attacks.

In an HTTP GET attack, the attacker uses a time-delayed HTTP header to hold on to an HTTP connection and exhaust web server resources. The attacker never sends the full request completely, and the server retains the HTTP connection open and waits, making it inaccessible for legitimate users while the service remains healthy.

In an HTTP POST attack, the attacker sends HTTP requests with complete headers but an incomplete message body to the target web server or application. Because the message body is incomplete, the server waits for the rest of the body, making the web server or web application unavailable to legitimate users.

An HTTP GET/POST attack is a sophisticated layer-7 attack that does not use excessive bandwidth techniques. This type of attack requires less bandwidth than other attacks, spoofing, or reflection techniques. This attack aims to compel the server to allocate as many resources as possible to serve the attack, thereby denying legitimate user access to the server's resources.

```
HTTP GET Attack:  Attacker → Request with time-delayed HTTP header → [X] Target server waiting for complete header
HTTP POST Attack: Attacker → Request with incomplete message body → [X] Target server waiting for message body
```

### UDP application layer flood attack

Though UDP flood attacks are known for their volumetric attack nature, some application layer protocols that attackers can employ for flooding target networks also rely on UDP that can be employed by attackers to perform flood attacks on target networks:

- Character Generator Protocol (CHARGEN)
- Simple Network Management Protocol Version 2 (SNMPv2)
- Quote of the Day (QOTD)
- Remote procedure call (RPC)
- SSDP
- Connection-less Lightweight Directory Access Protocol (CLDAP)
- Trivial File Transfer Protocol (TFTP)
- Network Basic Input/Output System (NetBIOS)
- NTP
- Quake Network Protocol
- Steam Protocol
- Voice over Internet Protocol (VoIP)

### Multi-vector attack

In multi-vector DDoS attacks, the attacker uses combinations of volumetric, protocol, and application layer attacks to take down the target system or service. The attacker quickly changes from one form of DDoS attack (e.g., 1% packets) to another or through multiple vectors are either launched through one at a time or through multiple vectors in parallel to confuse their focus.

> 🔎 This layer-stacking is illustrated in the book as "Multi-vector attack in parallel," showing Volumetric Attack, Protocol Attack, and Application Layer Attack all converging on the victim at once.

---

## 8. Multi-Vector, Peer-to-Peer, and Permanent DoS

### Peer-to-peer attack

A **peer-to-peer attack** is a form of DDoS attack in which the attacker exploits a number of bugs in peer-to-peer servers to initiate a DDoS attack. Attackers exploit flaws found in instant-messaging clients, use the Direct Connect (DC++) protocol, which allows the exchange of files between instant-messaging clients. Unlike a botnet-based attack, this kind of attack does not require the attacker to communicate with the clients they subvert. Instead, the attacker instructs clients of large peer-to-peer file sharing hubs to disconnect from their peer-to-peer network and connect instead to the victim's website. Consequently, several thousand computers may aggressively attempt to connect to a target website, causing a drop in the performance of the target website. It is easy to identify peer-to-peer attacks to compromise on signatures. By using this method, attackers launch massive DoS attacks to compromise on websites.

Peer-to-peer DDoS attacks can be minimized by specifying ports for peer-to-peer communication. For example, specifying port 80 to disallow peer-to-peer communication minimizes the possibility of attacks on websites.

### Permanent Denial-of-Service Attack

**Permanent DoS (PDoS)** attacks, also known as phlashing, purely target hardware and cause irreversible damage to the hardware. Unlike other types of DoS attacks, it sabotages the system without the possibility to replace or reinstall the hardware. The PDoS attack exploits security flaws in a device to allow remote administration on the management interfaces of the victim's hardware, such as printers, routers, and other networking devices.

This type of attack is quicker and more destructive than conventional DoS attacks, unlike a DDoS attack, in which attackers unleash a set amount of resources to attack a target. Here, Linux works as a method known as **"bricking a system."** In this method, the attacker sends fraudulent hardware updates to the victim. The hardware updates and are modified and corrupted with vulnerabilities or defective firmware. When the victim installs this fraudulent content with the hardware update, the victim installs the victim's system. Consequently, the attacker attains complete control over the victim's system.

```
Attacker → sends IRC chats, tweets, posts, videos with fraudulent content for hardware updates → Victim's computer → Victim gets access to attacker's content (Malicious code is executed)
```

---

## 9. TCP SACK Panic and Distributed Reflection DoS

### TCP SACK Panic Attack

**TCP Selective Acknowledgement (SACK) panic attack** is a remote attack vector that involves an attempt to crash the target Linux machine by sending SACK packets with malformed segment size (MSS). This attack exploits an integer overflow vulnerability in Linux Socket Buffer (SKB) data structure that can lead to kernel panic. Generally, Linux systems use the TCP SACK method, where the sender is informed about the packets that are not successfully acknowledged by the receiver. Here, the sender can retransmit only those packets that are linked-list data structure called the linked-list data structure to store the data until it is acknowledged or sent. The socket buffer can store a maximum of 17 segments, then, the acknowledged packets are instantly deleted from the linked-list of 17 segments, it can cause kernel panic.

The TCP SACK panic attack leverages this vulnerability of the socket buffer. To achieve this, attackers send specially designed SACK packets in sequence to the target server by setting the MSS to the lowest value (48 bytes). This selective value increases the number of TCP segments that need to be retransmitted. This selective retransmission causes the socket buffer to exceed the limit of 17 segments. Thus, the socket buffer exceeds the limit and triggers kernel panic that leads to DoS. As the vulnerability lies in the kernel stack, attackers can also perform DoS attacks against containers and virtual machines.

**Countermeasures:**

- Implement vulnerability patching
- Implement a firewall rule to block requesting packets with the lowest MSS

### Distributed Reflection Denial-of-Service (DRDoS) Attack

This attack involves an **intermediary attack machine**, intermediary victim systems that contribute to a DDoS attack against a target machine or application. A DRDoS attack exploits the TCP three-way handshake vulnerability.

This attack involves an attack machine, intermediary victim systems (zombies), secondary victims (reflectors), and a target machine. The attacker commands the intermediary (reflectors), which in turn sends the spoofed packets to the target to the victim.

The process of a DRDoS attack is as follows. First, the attacker commands and sends a stream of packets (TCP SYN) with the primary victim's IP address as the source IP address to other (intermediary) secondary victims (reflectors). These secondary victims (reflectors) launch the attack by sending requests to establish a connection with the primary victim. The reflectors send a huge volume of traffic (SYN/ACK) to establish a connection with the primary victim. Consequently, the primary victim is flooded with SYN/ACK packets received from the reflectors because they did not send the SYN packet. Meanwhile, the victim will wait for the ACK response from the primary victim. Against this process, the packet was lost, so the ACK response reaches the target too. In this manner, the target machine is flooded with a heavy volume of traffic from the intermediary machines overwhelms the target machine.

A DRDoS attack is an intelligent attack because it is very difficult or even impossible to trace the attacker. Instead of the actual attacker, the secondary victims (reflectors) seem to attack the primary victim directly. This attack is more effective than a typical DDoS attack because multiple intermediary and secondary victims generate huge attack bandwidth.

**Countermeasures:**

- Turn off the Character Generator Protocol (CHARGEN) service to stop this attack
- Download the latest updates and patches for servers

---

## 10. DDoS Extortion (RDDoS)

### DDoS Detection/Ransom DDoS (RDDoS) Attack

The DDoS extortion attack is also referred to as ransom DDoS (RDDoS). Herein, attackers threaten the target organizations with a DDoS attack and insist them to pay a specified ransom amount. The attacker either sends a ransom note via email or initiates a simple DDoS attack using a botnet on specific resources of the organizations to make them believe that the attack is real. Consequently, an email with a ransom or extortion note with the payment option, deadline, etc., is delivered to the victim and warns that if the ransom amount is not paid on specific resources or in a series of messages threatening the victim with vulnerabilities, exposed assets, and followed by instructions for ransom payment through digital currency. Generally, attackers fake these attacks claiming they have high-capacity DDoS capability tools that can cause potential damage to the organization's business.

**Countermeasures:**

- Implement effective DDoS defense tools
- Immediately report to the law enforcement agencies and security teams after receiving a ransom note
- Frequently evaluate assets for risk tolerance
- Implement mitigation strategies such as BGP/ DNS swing and always-on protection service

---

## 11. DoS/DDoS Attack Toolkits

### DoS/DDoS Attack Toolkits in the Wild

#### HOIC (High Orbit Ion Cannon)

🔎 (Named earlier in the DDoS case study, section 5.)

#### LOIC (Low Orbit Ion Cannon)

🔎 Referenced as an additional tool below.

#### High Orbit Ion Cannon (HOIC), Low Orbit Ion Cannon (LOIC), and others

| Tool | Notes |
|---|---|
| **HULK** | DoS attack tool (listed as an additional tool) |
| **Slowloris** | Application-layer flood tool |
| **UFONet** | DoS/DDoS attack tool |
| **Packet Flooder Tool** | Generic flood tool |

### ISR (DoS/DDoS toolkit example)

**Source:** *https://sourceforge.net*

Attackers can use ISR (I'm so retro) benefit software utility for launching DDoS on the target network. The tool helps attackers to perform HTTP, UDP, TCP and ICMP flood attacks on the target network. The tool also provides one-click access to some of the most commonly used network commands, such as WHOIS, netstat, traceroute, or ping, which helps attackers to discover the target.

### UltraDDOS-v2

**Source:** *https://sourceforge.net*

UltraDDoS-v2 is a DDoS tool that helps attackers perform DDoS attacks on target websites or servers. The tool provides a simple GUI interface where attackers can enter the target IP address, port number and number of packets that they desire to transmit.

### Additional DoS/DDoS attack tools

- High Orbit Ion Cannon (HOIC) (*https://sourceforge.net*)
- Low Orbit Ion Cannon (LOIC) (*https://github.com*)
- HULK (*https://github.com*)
- Slowloris (*https://github.com*)
- UFONet (*https://uf0net.33dr3.net*)
- Packet Flooder Tool (*https://www.netscantools.com*)

---

## 12. DoS/DDoS Attack Countermeasures

DoS/DDoS is one of the foremost security threats on the Internet; thus, there is a great necessity for solutions to mitigate these attacks. This section discusses detection methods, various preventive measures, responses to DoS/DDoS attacks, and hardware/software DoS/DDoS protection tools that are effective in safeguarding networks from DoS/DDoS attacks.

---

## 13. Detection Techniques

Early detection techniques help prevent DoS/DDoS attacks. Detecting a DoS/DDoS attack traffic pattern detector needs to distinguish between a genuine and bogus data packet, which is not always possible. Therefore, the techniques employed for this purpose are not perfect. There is always a chance of confusion between traffic generated by legitimate network user and traffic generated by a DoS/DDoS attack. Detection techniques are based on the identification and discrimination of illegitimate traffic increase and flash events that go beyond mere packet traffic.

One program in filtering bogus traffic from legitimate users is the volume of traffic. It is impossible to scan each data packet to ensure security from a DoS/DDoS attack.

As the detection techniques used today define an attack as an abnormal and noticeable deviation in network traffic statistics and characteristics. These techniques involve the statistical analysis of deviations to categorize malicious and genuine traffic.

The following are the three types of detection techniques:

### Activity profiling

Activity profiling is performed based on the average packet rate for network flow, which consists of consecutive packets with similar packet header information. The average flow activity profile includes the IP addresses of the destination and sender, ports, and transport protocols used. An attack is indicated by:

- An increase in activity levels among the network flow clusters
- An increase in the overall number of distinct clusters (DDoS attack)

For a higher packet rate or activity level of a flow, the time between consecutive matching patterns is lower. Randomness in the average packet rate causes the activity level randomness in activity levels. The entropy calculation method measures activity levels increases.

One of the major hurdles in the activity profiling method is the huge volume of traffic. This problem can be overcome by clustering packet flows with similar characteristics. Because DoS attacks generate a large number of data packets that are very similar, an increase in the average packet rate or an increase in the diversity of packets could indicate a DoS attack.

### Sequential change-point detection

In the sequential change-point detection technique, network traffic is filtered by IP addresses, targeted port numbers, and communication protocols used, and the traffic flow data are stored in a graph that shows the traffic flow rate versus time. Change-point detection algorithms isolate changes in network statistics and traffic flow caused by attacks. If there is a drastic change in traffic flow rate, a DoS attack may be occurring.

This technique uses the cumulative sum (CUSUM) algorithm to identify and locate DoS attacks. The algorithm calculates deviations in the actual versus expected local average in the traffic time series. The sequential change-point detection technique identifies the typical scanning activities of network worms.

### Wavelet-based signal analysis

Wavelet analysis technique analyzes network traffic in terms of spectral components. It divides incoming signals into various frequencies and analyzes different frequency components separately. Analyzing each spectral window's energy reveals the presence of anomalies. The presence of the clearer, higher-amplitude and short-duration time and provide a description of these components. The presence of a specific time and provide a description of these components. The presence of unfamiliar signals indicates suspicious network activity.

A network signal consists of a time-localized data point for signal and background noise. Wavelet-based signal analysis filters out the input signal of generally low-frequency traffic flow from background noise. Normal network traffic is generally low-frequency traffic flow from background noise. During an attack, the high-frequency components of a signal increase.

---

## 14. DoS/DDoS Countermeasure Strategies

In this strategy, various solutions have been proposed for mitigating the effects of a DDoS attack. However, no single complete solution exists that can protect all known forms of DoS/DDoS attacks. Moreover, attackers continually devise new methods to perform DoS attacks to bypass the security solutions employed.

The following are examples for DDoS attack countermeasures:

- Protect secondary victims
- Detect and neutralize handlers
- Prevent potential attacks
- Deflect attacks
- Mitigate attacks
- Post-attack forensics

### Protect Secondary Victims

#### Individual Users

The best method to prevent DDoS attacks is for secondary victims to protect themselves from being used as agents in the attack. This demands intensified security awareness and prevention techniques. Users must monitor their security regularly to remain sheltered from DDoS agent software that is installed; it must be ensured that the system does not install any DDoS agent program; further, DDoS attack tools must be transformed and tracked over the network.

Antivirus and anti-Trojan software must be installed and updated regularly, as well as awareness of security issues and prevention techniques must be increased among all Internet users. It is important to disable unnecessary services, uninstall unused applications, and scan all files received from external sources. These basic steps may appear daunting to the average user when it comes to uncovering the core hardware and software of computing systems come with integrated mechanisms that defend against malicious code insertion. Therefore, the built-in security measures must properly configured and regularly updated to avoid DDoS attacks. Employing the above countermeasures will leave attackers with no DDoS attack network through which they can launch DDoS attacks.

#### Network Service Providers

Service providers and network administrators can adopt dynamic pricing for their network usage to charge potential secondary victims for accessing the Internet and thereby encourage them to become more active in preventing themselves from becoming a part of a DDoS attack.

### Detect and Neutralize Handlers

An important method used to stop DDoS attacks is to detect and neutralize handlers. One method that can be achieved by network traffic analysis, neutralizing botnet handlers, and identifying spoofed source addresses. In the agent-handler DDoS attack model, analyzing communication protocols and traffic patterns between handlers and clients or handlers and agents can reveal the existence of handlers and agents can reveal the network nodes that are deployed in the network. Discovering the handlers in the network and disabling them can be a quick method of disrupting DDoS attack traffic. Because the number of DDoS handlers deployed is relatively much less than the number of agents, the discovery and neutralization of some could possibly render multiple agents useless, thereby thwarting DDoS attacks.

Furthermore, there is a reasonable probability that the spoofed source address of DDoS attack packets will not represent a valid source address of the definite sub-network. Identifying spoofed source addresses will prevent DDoS attacks through thorough comprehension of communication protocols and traffic among handlers, clients, and agents.

### Prevent Potential Attacks

#### Egress Filtering

Egress filtering scans the headers of IP packets leaving a network. If the packets meet certain specifications, they can be routed out of the sub-network from which they originated. On the other hand, the packets do not reach the targeted address if they fail to meet the necessary specifications. Egress filtering ensures that unauthorized or malicious traffic never leaves the internal network.

#### Ingress Filtering

Ingress filtering is a packet filtering technique used by many Internet Service Providers (ISPs) to prevent the source address spoofing of Internet traffic. Thus, ingress filtering can help eliminate packets with spoofed addresses from entering the network.

If a web server is vulnerable to a zero-day attack even after the vulnerability of the attacker. However, if the user enables egress filtering, a server can be vulnerable to establishing a connection back to the attacker. This would allow the integrity of the network community, denying limiting the attacker's ability to send outbound exposure of many compromised systems that can exploit controls to other systems and gain access to tools that can enable further access into the network.

#### TCP Intercept

TCP intercept is a traffic-filtering feature in routers to protect TCP servers from a TCP SYN-flooding attack, which is a kind of DoS attack. When a SYN-flooding attack occurs, the attacker sends a huge volume of requests to connect with unreachable return addresses. As a result, the addresses are not reachable, the connections cannot be established and remain unresolved. This huge volume of unresolved open connections overwhelms the server and may cause it to deny service were requests, access email, use an FTP service, and so on.

In the TCP intercept mode, a router intercepts the SYN packets sent by clients to a server and when the intercept mode detects an extended access list. If a match is obtained, the intercept software establishes a connection on behalf of the destination server, and if the intercept software completes the connection on behalf of the client, the destination server completes the connection on behalf of the client. Similarly, the intercept software also establishes a connection on behalf of the client. The intercept software performs transparently from reaching the server by acting as a mediator between the server and client throughout the connection.

#### Rate Limiting

Rate limiting is a technique used to control the rate of outbound or inbound traffic of a network interface controller. This technique effectively reduces the high volume of inbound traffic that causes a DDoS attack. It is especially important to employ this technique in hardware appliances, in which the technique is configured to limit the rate of requests on layers 4 and 5 of the Open Systems Interconnection (OSI) model.

#### Deflect Attacks

Systems set up with limited security, also known as honeypots, act as enticement for an attacker. Recent research reveals that a honeypot can imitate all aspects of a network, including its web servers, mail servers, and clients. Honeypots are intentionally set up with low security to gain information regarding the attack techniques, attackers, and gains access to tools used for gaining information about attackers, attack techniques, and gains access to logs the attacker's activities before diverting them from the real system. It can keep a record of the handler and/or agent activity. Users can employ a defense-in-depth approach with Internet Protocol Security (IPsec) to several honeypots at different points to divert suspicious DoS traffic to several honeypots.

There are two different types of honeypots:

- Low-interaction honeypots
- High-interaction honeypots

An example for high-interaction honeypots is a honeynet. Honeynets form the security infrastructure; in other words, they simulate the complete layout of a network of computers but are originally intended for "capturing" attacks. The goal is to develop a network wherein all activities are controlled and tracked. This network contains running real applications.

##### Blumira Honeypot Software

**Source:** *https://www.blumira.com*

Blumira honeypot software is a type of deception technology that helps security professionals detect unauthorized access attempts and the attackers' lateral movement (if a breach has already occurred) across an organization's network. It also aids in enhancing the organization's security maturity and in detecting attacks early—all with low maintenance and overhead. Once Blumira detects a honeypot security event, it immediately blocks the source IP at the switch or firewall level.

**Additional examples for DoS/DDoS countermeasure (honeypot) tools:**

- KFSensor (*https://www.kfsensor.net*)
- Valhala Honeypot (*https://sourceforge.net*)
- Cowrie (*https://github.com*)
- Honeynet TPD (*https://github.com*)
- StingBox (*https://stingbox.net*)

#### Mitigate Attacks

##### Load Balancing

Bandwidth providers can increase bandwidth on critical connections in case of a DDoS attack to prevent their servers from shutting down. Using a replicated server model also provides additional failsafe protection. Replicated servers help in better load management by distributing loads on each server in a multiple-server architecture; they also increase normal network performance and mitigate the effect of a DDoS attack.

##### Throttling

Throttling entails the setting up of routers for server access with a logic to throttle incoming traffic levels that are safe for the server. "Min-max fair server-centric router" throttles (minimum and maximum throughput controls) help users prevent their systems from shutting down. Throttling helps in preventing damage to servers by controlling the DoS traffic. This method helps routers manage heavy incoming traffic so that the server can treat legitimate traffic as a priority.

A major limitation of this method is that it may trigger false alarms. Occasionally, it may be extended to throttle DDoS attack traffic while allowing legitimate user traffic to pass through while dropping some legitimate traffic.

##### Drop Requests

Another method is to drop packets when the load increases. Usually, the server performs this task. However, before continuing with a request, the system induces the requester to drop the request to make them solve a difficult puzzle that requires a lot of memory or computing power. Consequently, users of similar systems depict a performance degradation and could possibly be dissuaded from taking part in transferring DDoS attack traffic.

#### Post-Attack Forensics

##### Traffic Pattern Analysis

During a DDoS attack, the traffic pattern tool stores post-attack data, which users can analyze to identify the characteristics unique to the attacking traffic. These data are helpful in updating load balancing and throttling countermeasures to enhance their efficiency and protection ability. DDoS attack traffic patterns can help network administrators develop new filtering techniques to prevent DDoS attack traffic from entering or leaving their networks. Analyzing DDoS traffic patterns can also help network administrators ensure that an attacker cannot use their servers as a DDoS platform to break into other sites.

##### Packet Traceback

Packet traceback refers to tracing back attack traffic. It is similar to reverse engineering. In this method, the targeted victim works backward by tracing the packet to its source. Once the victim identifies the true source, they can take steps to block further attacks from that source by developing the necessary preventive techniques. In addition, packet traceback can assist in gaining knowledge of the various tools and techniques that an attacker uses to break into them.

##### Event Log Analysis

DDoS event logs assist in forensic investigation and the enforcement of laws, which are helpful when an attacker causes severe financial damage. Providers can use honeypots and other network security mechanisms such as firewalls, packet sniffers, and server logs to store all the events that occurred during the setup and execution of the attack. This allows network administrators to recognize the type of attack and IDS logs can be analyzed to identify the combination of attacks used. Routers, firewalls, and IDS logs can be analyzed to identify the source of the DoS traffic with the help of law enforcement agencies.

---

## 15. DDoS Attack Countermeasures

### Additional DoS/DDoS Countermeasures

Implementing defensive mechanisms at proper places by following proper measures allows the heightening of organizational network security. The following is a list of countermeasures for combating DoS/DDoS attacks:

- Use strong encryption mechanisms such as WPA2/WPA3 and AES 256 for broadband networks to defend against eavesdropping
- Ensure that the software and protocols are up-to-date and scan the machines thoroughly to detect any anomalous behavior
- Update the kernel to the latest release and disable unused and insecure services
- Block all inbound packets originating from the service ports to block traffic from reflection servers
- Enable TCP SYN cookie protection
- Prevent the transmission of fraudulently addressed packets at the ISP level
- Implement cognitive radios in the physical layer to handle jamming and scrambling attacks
- Configure the firewall to deny external Internet Control Message Protocol (ICMP) traffic access
- Secure remote administration and connectivity testing
- Perform thorough input validation
- Prevent the use of unnecessary functions such as gets and strcpy
- Use advanced network-level surveillance technologies to monitor the network perimeter
- Ensure that semi-accessible server connections are enabled with assertive backup service functions
- Implement distributed server model and colocation services as a backup service model to reduce server overloading during DDoS attacks
- Ensure that the servers are free of bottlenecks and failure points
- Use third-party protection services to accommodate enhanced security from many major DDoS attacks
- Use multi-cloud deployment models for major applications to ensure proper backup during DDoS attacks on a cloud platform
- Perform extensive simulations of DoS/DDoS attacks to avoid sudden surges and maintain a proper counteraction strategy
- Share information with industry peers and leverage threat intelligence feeds to stay updated on DDoS attack trends
- Use ML and anomaly detection systems to automatically identify and flag deviations from typical traffic behavior
- Limit the network broadcasting
- Disable services such as echo and chargen

### DoS/DDoS Protection at ISP Level

One of the best ways to defend against DoS attacks is to block them at the gateway. This task is performed by the contracted ISP. ISPs offer a "clean pipes" service-level agreement that provides an assured bandwidth of genuine traffic, rather than the total bandwidth of all traffic. Most ISPs simply block all requests during a DDoS attack, denying even legitimate traffic from accessing the service. If an ISP does not provide clean-pipe services, subscription services provided by many cloud service providers can be used. The destination network traffic is filtered destined for the network, filter it, and then pass on only the clean legitimate traffic to the client's network. Vendors such as Imperva and VeriSign offer services for cloud protection against DoS attacks.

ISPs offer in-the-cloud DDoS protection for Internet links to avoid saturation due to an attack. One of the best ways to defend against DoS attacks is to block distributed DoS attack traffic at the ISP during an attack. Administrators can request ISPs to redirect the original affected IP and move their site to another IP after performing DNS propagation.

### Enabling TCP Intercept on Cisco IOS Software

**Source:** *https://www.cisco.com*

TCP intercept can be enabled by executing the commands given in the below table in the global configuration mode.

| Step | Command | Purpose |
|---|---|---|
| 1 | `access-list access-list-number {deny \| permit} tcp any destination destination-wildcard` | Defines an IP extended access list |
| 2 | `ip tcp intercept list access-list-number` | Enables TCP intercept |

An access list achieves three purposes:

1. Interception of all requests
2. Interception of only requests originating from specific networks or servers
3. Interception of only requests destined for specific servers

Typically, an access list defines the source as any source and the destination as specific networks or servers. As it is important to know who to intercept packets from, the source addresses are not filtered. Rather, the destination server or network to be protected is identified. TCP intercept can operate in either the active intercept mode or passive watch mode. The default is the intercept mode.

In the active intercept mode, the Cisco IOS software actively intercepts all inbound connection requests (SYN) and replies with a SYN-ACK on behalf of the server, following which it waits for an acknowledge (ACK) from the client. On receiving the ACK from the client, the server establishes the connection and the completed connection is forwarded to the original SYN, and the software makes a three-way handshake with the server. Once the real handshake is complete, the two half-connections are linked.

In the passive watch mode, the user sends connection requests that pass through the server, but they need to wait until the connection is established. If connection requests fail to establish within 30 s, the software sends a reset request to the server to clear its state.

Below table presents the command to set the TCP intercept mode in the global configuration mode.

| Command | Purpose |
|---|---|
| `ip tcp intercept mode {intercept \| watch}` | Set the TCP intercept mode |

---

## 16. Techniques to Defend Against Botnets

There are four techniques to defend against botnets:

### RFC 3704 Filtering

RFC 3704 is a basic access-control list (ACL) filter, which limits the impact of DDoS attacks by blocking traffic with spoofed addresses. This filter requires ISPs to filter bogus traffic and ensure that traffic is traceable to its correct source network. Egress/ingress filtering of all unused or reserved IP addresses should not come from the Internet. If a packet is sourced from any of IP addresses on the IANA bogon list, then it will either need to come from the undesignated or reserved IP address allocation. System administrators should check the IP addresses from RFC 3704 filtering in the cloud before performance degradation of traffic. The IP addresses in the cloud before performance degradation regularly, as the IP does not perform ACL rules or switch to another ISP.

### Cisco IPS Source IP Reputation Filtering

Reputation services help in determining whether an IP or service is a source of threat. Using Cisco Global Correlation, a new security capability of Cisco IPS 7.0, uses immense security intelligence. The Cisco SensorBase Network contains information about all known threats on the Internet, such as botnets, malware outbreaks, dark nets, and botnet harvesters. The Cisco IPS makes use of this network to filter DoS traffic effectively. To detect and prevent malicious activity earlier, it incorporates global data into this network.

### Black Hole Filtering

Black-hole filtering is a common technique to defend against botnets and, thus, to prevent DoS attacks. Black holes refer to network nodes where incoming traffic is discarded or dropped without informing the source that the data did not reach the intended recipient. Undesirable traffic can be dropped before it enters a protected network with a remotely triggered black hole (RTBH) filtering. As this is a remotely triggered process, this filtering must be performed in conjunction with the ISP. Users can use Border Gateway Protocol (BGP) host routes to route traffic to the victim's servers to a "null0" next hop.

### DDoS Prevention Offerings from ISP or DDoS Service

This method is effective in preventing IP spoofing at the ISP level. Here, the ISP scrubs/cleans traffic before allowing it to enter a user's Internet link. Because this service runs in the cloud, DDoS attacks do not saturate the Internet links. In addition, some third parties offer other cloud DDoS prevention services.

IP Source Guard (in CISCO) or similar features can be enabled in other routers to filter traffic based on the DHCP snooping binding database or IP source bindings, which prevent bots from sending spoofed packets.

---

## 17. Advanced DoS/DDoS Protection

### Advanced DDoS Protection Appliances

The following are examples of appliances that provide advanced protection against DDoS attacks:

#### FortiDDoS 200F, 1500E, 1500E-DC, 1500F, 2000E, 2000E-DC, and VM04/08/16

**Source:** *https://www.fortinet.com*

FortiDDoS is massively parallel machine-learning architecture that delivers the most advanced and lowest-latency DDoS attack mitigation without the performance compromises normally associated with CPU-based systems. The source IP addresses and inbound and outbound Layer 3, 4, and 7 packets to the smallest sizes, resulting in the fastest and most accurate detection and mitigation.

#### Quantum DDoS Protector

**Source:** *https://www.checkpoint.com*

Check Point's Quantum DDoS Protector blocks DDoS attacks with multi-layered protection. Its advantages are listed as follows:

- Blocks a wide range of attacks with customized multi-layered protection
  - Behavioral protection baselining multiple elements and blocking abnormal traffic
  - Automatically generated and predefined signatures
  - Use of advanced challenge/response techniques
- Fast response time to protect against attacks within seconds
  - Automatically defends against network flood and application layer attacks
  - Customized protection optimized to meet the security needs of a specific network environment
  - Quickly filters traffic before it reaches the firewall to protect networks and servers as well as block exploits
- Flexible deployment options to protect any business
- Integrated with Check Point Security Management

#### Huawei AntiDDoS1000 DDoS protection system

**Source:** *https://e.huawei.com*

The Huawei AntiDDoS1000 DDoS protection system utilizes Big Data analytics technology and supports modeling for 60+ types of network traffic to offer second-level attack response and comprehensive defense against 100+ types of attacks. The AntiDDoS1000 can be deployed on a user network using in-line mode to defend against volumetric and application attacks in real time. When attack traffic exceeds the bandwidth capability of a local scrubbing device, the AntiDDoS1000 associates with the upstream carrier or ISP to defend against flood attacks and guarantee service continuity.

#### A10 Thunder TPS

**Source:** *https://a10networks.optics.com*

A10 Thunder Threat Protection System (TPS) ensures reliable access to key network services by detecting and blocking external threats such as DDoS and other cyber-attacks before they escalate into costly service outages. Its features are listed as follows:

- Maintain service availability
- Defeat growing attacks
- Scalable protection
- Reduce security OpEx

---

## 18. DoS/DDoS Protection Tools and Services

### DoS/DDoS Protection Tools

#### Anti DDoS Guardian

**Source:** *https://bentlink.com*

Anti-DDoS Guardian is a DDoS attack protection tool. It protects IIS servers, Apache servers, game servers, Comflig servers, mail servers, FTP servers, VOIP PBX, SIP servers, and other similar systems. Anti-DDoS Guardian monitors each incoming and outgoing network packet in real time. It displays the local address, remote address, and other information for each network flow. Anti-DDoS Guardian limits network flow number, client bandwidth, client UDP connection number, and TCP connection rate. It also limits the UDP bandwidth, UDP connection rate, and UDP packet rate.

**The following are examples for other DDoS protection tools:**

- DDoS-GUARD (*https://ddos-guard.net*)
- DOSarrest's DDoS protection service (*https://www.dosarrest.com*)
- Radware DefensePro X (*https://www.radware.com*)
- Gatekeeper (*https://github.com*)
- F5 DDoS Attack Protection (*https://www.f5.com*)

### DoS/DDoS Protection Services

#### Cloudflare

**Source:** *https://www.cloudflare.com*

Cloudflare's DDoS protection service helps organizations defend against distributed denial-of-service attacks and secure their networks by leveraging a 100 Tbps network that blocks an average of 87 billion threats daily. The service provides rapid mitigation within three seconds, using advanced techniques such as BGP-based protection and integration with L3 services, ensuring comprehensive security and reduced operational costs.

#### Akamai DDoS Protection

**Source:** *https://www.akamai.com*

Akamai DDoS Protection leverages dedicated infrastructure to safeguard Internet-facing applications and systems while ensuring fast, secure, and always-available DNS services. It stops DDoS attacks and malicious traffic in the cloud before they reach the applications, data centers, and infrastructure, eliminating the requirement for multiple firewalls.

**The following are examples of other DDoS protection services:**

- StormWall PRO (*https://stormwall.network*)
- Imperva DDoS Protection (*https://www.imperva.com*)
- Neustar DDoS (*https://www.neustarguard.com*)
- BlockDoS (*https://www.blockdos.net*)

---

## 19. Quick Recall Cheat Sheet

| Concept | Remember |
|---|---|
| DoS vs DDoS | DoS = single attacker/source; DDoS = many compromised computers (botnet) via "primary victim" + "secondary victims" |
| DDoS flow | Attacker → zombie agents → spoofed requests to reflector systems → reflectors flood the real (spoofed) victim |
| Bot/botnet | "Bot" = robot software; "botnet" = network of infected machines (roBOT NETwork) |
| Botnet uses | DDoS · spamming · sniffing · keylogging · spreading malware · ad-click fraud · IRC clone attacks · poll/game manipulation · identity theft · credential stuffing · crypto-mining |
| Scanning methods | Random · Hit-list · Topological · Local subnet · Permutation |
| Propagation methods | Central source · Back-chaining · Autonomous |
| Attack vector categories | Volumetric (bps) · Protocol (pps/cps) · Application layer (rps) |
| Volumetric attack types | UDP flood · ICMP flood · PoD · Smurf · Pulse wave · Zero-day · NTP amplification |
| Protocol attack types | SYN flood · Fragmentation · Spoofed session flood · ACK/PUSH ACK flood · RST · TCP SACK panic |
| Application layer types | HTTP GET/POST · Slowloris · UDP app-layer flood · DDoS extortion |
| SYN flood fix | SYN cookies, SynAttackProtect, shorten SYN-RECEIVED timeout |
| TCP SACK panic | Exploits SKB integer overflow via malformed MSS → kernel panic; patch + firewall low-MSS packets |
| DRDoS | Spoofed SYN to many reflectors → reflectors flood victim with SYN/ACK; very hard to trace |
| PDoS (phlashing) | Permanently damages hardware via malicious firmware/updates — "bricking" |
| Botnet defenses | RFC 3704 filtering · Cisco IPS reputation filtering · Black hole filtering · ISP-level DDoS prevention |
| Honeypot types | Low-interaction vs High-interaction (honeynet) |
| Mitigation techniques | Load balancing · Throttling · Drop requests |
| Forensics | Traffic pattern analysis · Packet traceback · Event log analysis |
| TCP Intercept modes | Intercept mode (active) vs Watch mode (passive) |
| Key vulnerability example | HTTP/2 "Rapid Reset" — CVE-2023-44487, CVSS 7.5, exploited stream multiplexing |
