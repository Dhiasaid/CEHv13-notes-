# CEH v13 – Module 02: Footprinting and Reconnaissance

> Personal study notes for the Certified Ethical Hacker (CEH) v13 exam.
> Items marked 🔎 are additions or gaps to verify against the book.

## Table of Contents

1. [Footprinting Concepts](#1-footprinting-concepts)
2. [Footprinting Through Search Engines](#2-footprinting-through-search-engines)
3. [Footprinting Through Internet Research Services](#3-footprinting-through-internet-research-services)
4. [Footprinting Through Social Networking Sites](#4-footprinting-through-social-networking-sites)
5. [Whois Footprinting](#5-whois-footprinting)
6. [IP Geolocation](#6-ip-geolocation)
7. [DNS Footprinting](#7-dns-footprinting)
8. [Network Footprinting](#8-network-footprinting)
9. [Email Footprinting](#9-email-footprinting)
10. [Footprinting Through Social Engineering](#10-footprinting-through-social-engineering)
11. [Automating Footprinting with Tools and AI](#11-automating-footprinting-with-tools-and-ai)
12. [Footprinting Countermeasures](#12-footprinting-countermeasures)
13. [Quick Recall Cheat Sheet](#13-quick-recall-cheat-sheet)

---

## 1. Footprinting Concepts

**Footprinting (reconnaissance)** is the **first step** in ethical hacking and in evaluating the security posture of a target organization's IT infrastructure. It is the process of **collecting information about a target network and its environment**.

### Types of footprinting

| Type | Description |
|---|---|
| **Passive** | Gathering information about the target **without direct interaction**. |
| **Active** | The target **may notice** the information gathering, because you **overtly interact** with the target network. |

### Types of information collected

| Category | Examples |
|---|---|
| **Organization info** | Employee details, addresses, phone numbers... |
| **Network info** | Domain names, network blocks, network topology... |
| **System info** | Web server OS, location of web servers, usernames, passwords... |

### Objectives of footprinting

- Provide an **outline of the security posture**
- **Identify loopholes** in the security posture
- Provide **maximal information** about the target organization

### Footprinting threats

- Social engineering
- System and network attacks
- Information leakage
- Privacy loss
- Corporate espionage
- Business loss

### Methodology (flow covered in this module)

Search engines → Internet research services → Social networking sites → Whois → DNS → Network → Email → Social engineering → Automation tools

> 🔎 Your notes had no section on **website footprinting** (web spidering, site mirroring, banner grabbing, Wayback Machine analysis, etc.). Check whether the book covers it and add it here.

---

## 2. Footprinting Through Search Engines

### Google hacking (Google dorking)

Using advanced Google search operators to find sensitive information.

🔎 Common operators to memorize:

| Operator | Purpose |
|---|---|
| `site:` | Restrict results to a domain |
| `inurl:` | Keyword in the URL |
| `intitle:` | Keyword in the page title |
| `filetype:` | Specific file type (pdf, xls, log...) |
| `cache:` | View Google's cached version |
| `related:` | Find similar sites |

**AI angle:** attackers can use AI-powered technologies to enhance and automate footprinting, for example performing **VPN footprinting** effortlessly.

### Shodan

A search engine that lets attackers footprint at various levels. Used to **detect devices and networks with vulnerabilities** (IoT, servers, webcams, etc.).

### Other search techniques

- Google Advanced Search, Advanced Image Search, **Reverse Image Search**
- Video search engines
- Meta search engines
- FTP search engines
- IoT search engines

---

## 3. Footprinting Through Internet Research Services

Internet research services (such as **people search services**) can provide sensitive information about a target.

### Finding a company's TLDs and subdomains

**Tools:** Netcraft · DNSdumpster · Pentest-Tools "Find Subdomains"

- TLDs can also be found with **AI**.

### Web archives

- Finding website information (old versions, removed pages) from **archive.org** (Wayback Machine).

### People search services

- **Spokeo**

### Job sites

- Job postings reveal **technologies, software, and infrastructure** used by the target.

### Dark web footprinting

- Access with the **Tor Browser**.

### Determining the target's operating system

- **Netcraft**
- **Shodan**
- **Censys**

### Competitive intelligence gathering

- **Direct approach**
- **Indirect approach**

### Other sources

- Finding the **geographical location** of the target
- **Financial services** (e.g., Google Finance)
- **Business profile sites**
- **Alerts** to monitor targets (e.g., Google Alerts)
- **Groups, forums, and blogs**
- **Public source code repositories** (e.g., with Recon-ng)

---

## 4. Footprinting Through Social Networking Sites

Social media is a rich source of information about employees, roles, and technologies.

- **LinkedIn:** gather information about employees and company structure.
  - **theHarvester:** harvest emails (and more). It can also be done with AI (e.g., **sgpt**).
- **Analyzing the target's social media presence:** **BuzzSumo**

### Tools

| Tool | Purpose |
|---|---|
| **Sherlock** | Find usernames across social networks |
| **Social Searcher** | Search social media content |
| **BuzzSumo** | Analyze social media presence/content |

Footprinting through social networking sites can also be **assisted with AI**.

---

## 5. Whois Footprinting

**Whois** is a **query and response protocol** used to query databases that store the registered users or assignees of an Internet resource such as a **domain name, IP address block, or autonomous system**.

### Whois data models

- **Thick Whois**
- **Thin Whois**
- **Decentralized Whois**

### What Whois returns

- Domain name details
- Domain **registrar**
- Contact details of the domain owner
- Domain **name servers**
- **NetRange**
- Creation date, expiry records, last updated
- Domain status
- IP address information

### Regional Internet Registries (RIRs)

| RIR | Region |
|---|---|
| **ARIN** | North America |
| **AFRINIC** | Africa |
| **APNIC** | Asia-Pacific |
| **RIPE NCC** | Europe, Middle East, parts of Central Asia |
| **LACNIC** | Latin America and the Caribbean |

### Registrar

The company/organization **accredited to sell, manage, and register domain names** on behalf of website owners.

---

## 6. IP Geolocation

IP geolocation reveals information such as:

- Country, region/state, city
- Latitude and longitude
- ZIP/postal code
- Time zone
- Connection speed
- ISP (hosting company)
- Domain name
- IDD country code, area code
- Weather station code and name
- Mobile carrier
- Elevation

**Tool:** IP2Location

---

## 7. DNS Footprinting

Obtaining information about **DNS servers, DNS records, and the types of servers** used by the target organization.

### DNS interrogation tools

SecurityTrails · Fierce · DNSChecker · zdns · DNSdumpster

- You can use **sgpt** (ShellGPT) for DNS lookups with AI.

### Reverse DNS lookup

- **DNSRecon**
- **MXToolbox** (DNS lookups)

---

## 8. Network Footprinting

- **Locate the network range**
- **Traceroute:** uses **ICMP and TTL** to find the path to the target host through the network.

| Traceroute type | Notes |
|---|---|
| **ICMP traceroute** | Used on **Windows by default** (`tracert`) |
| **TCP traceroute** | Uses TCP packets, useful to get past ICMP-blocking filters |
| **UDP traceroute** | Uses UDP packets (default on Linux) |

- Traceroute can also be done with **AI** assistance.

**Traceroute tools:** NetScanTools Pro · PingPlotter · Traceroute NG · tracert

---

## 9. Email Footprinting

### Tracking email communications

Information you can retrieve:

- Recipient's **system IP address**
- **Geolocation**
- Email **received and read** status
- **Read duration**
- **Proxy detection**
- Links clicked

### Email header analysis

The header contains: **sender details, routing information, addressing scheme, date, subject, and recipient**.

### Email tracking tools

- **eMailTrackerPro**
- **IP2Location's Email Header Tracer**

---

## 10. Footprinting Through Social Engineering

- Collecting information via social engineering on social networking sites
- Collecting information using:
  - **Eavesdropping**
  - **Shoulder surfing**
  - **Dumpster diving**
  - **Impersonation**

---

## 11. Automating Footprinting with Tools and AI

### Footprinting / OSINT tools

| Tool | Notes |
|---|---|
| **Maltego** | Link analysis and visual OSINT |
| **Recon-ng** | Modular web reconnaissance framework |
| **FOCA** | Metadata and document analysis |
| **Subfinder** | Subdomain discovery |
| **OSINT Framework** | Directory of OSINT resources |
| **Recon-Dog** | All-in-one recon tool |
| **BillCipher** | Information gathering tool |

### AI-powered OSINT

**Web scraping** with AI. Benefits: **improved efficiency · greater scope · enhanced visibility**.

#### Taranis AI

- Advanced OSINT capabilities
- AI-enhanced analysis
- Multi-format output
- Seamless publishing

#### OSS Insight

**Key features:** GPT-powered data exploration · technical field analytics · developer analytics · repository analytics · compare projects

**Importance:** comprehensive data analysis · real-time and historical data · AI-powered querying

#### Additional AI OSINT tools

DorkGPT · DorkGenius · Google Word Snooper 🔎 · Cyclect 🔎 · ChatPDF · Bardeen.ai · DarkGPT · Penlink Cobwebs · Explore AI · AnyPicker

> 🔎 Check the exact spelling of "Google Word Snooper" and "Cyclect" in the book.

### Custom automation

- Create and run **custom Python scripts** to automate footprinting tasks with AI, using **sgpt**.

---

## 12. Footprinting Countermeasures

- Restrict employees' access to social networking sites
- Properly configure web servers
- Educate employees about footprinting and social engineering
- Do **not reveal critical information** in press releases
- Limit the amount of information published online
- Use footprinting techniques yourself to **discover and remove sensitive information**
- Prevent search engines from caching web pages
- Develop and enforce **security policies**
- Implement **multi-factor authentication**
- **Separate internal and external DNS**
- **Disable directory listings**

---

## 13. Quick Recall Cheat Sheet

| Concept | Remember |
|---|---|
| Footprinting types | Passive (no direct contact) vs Active (target may notice) |
| Info categories | Organization · Network · System |
| Whois models | Thick · Thin · Decentralized |
| RIRs | ARIN · AFRINIC · APNIC · RIPE NCC · LACNIC |
| Subdomain tools | Netcraft · DNSdumpster · Pentest-Tools · Subfinder |
| OS detection | Netcraft · Shodan · Censys |
| Traceroute | ICMP + TTL; Windows = ICMP, Linux = UDP |
| Email tracking | eMailTrackerPro · IP2Location Email Header Tracer |
| Social tools | Sherlock · Social Searcher · BuzzSumo · theHarvester |
| OSINT frameworks | Maltego · Recon-ng · FOCA · OSINT Framework |
| Social engineering recon | Eavesdropping · Shoulder surfing · Dumpster diving · Impersonation |
