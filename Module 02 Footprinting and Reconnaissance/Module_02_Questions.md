# CEH v13 - Module 02: Footprinting and Reconnaissance - Practice Questions

> Exam domain: 2. Reconnaissance Techniques (17%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M02-Q01.** Which activity is an example of passive footprinting?

- A) Running a port scan
- B) Reading the target's job postings and press releases
- C) Pinging the web server
- D) Sending a probe email

**M02-Q02.** Which Regional Internet Registry (RIR) serves Africa?

- A) ARIN
- B) APNIC
- C) AFRINIC
- D) LACNIC

**M02-Q03.** In which Whois model does the registry hold the complete registration details of a domain?

- A) Thick
- B) Decentralized
- C) Recursive
- D) Thin

**M02-Q04.** Which Google operator restricts results to a specific domain?

- A) intitle:
- B) inurl:
- C) filetype:
- D) site:

**M02-Q05.** Which pair describes the default traceroute probes?

- A) Both use TCP SYN
- B) Windows uses UDP; Linux uses ICMP echo
- C) Windows uses ICMP echo; Linux uses UDP
- D) Both use ARP

**M02-Q06.** Which DNS record maps an IP address back to a hostname?

- A) PTR
- B) A
- C) MX
- D) CNAME

**M02-Q07.** What is the best countermeasure against DNS zone-transfer footprinting?

- A) Disable DNS caching
- B) Use longer TTL values
- C) Restrict zone transfers to authorized secondary servers
- D) Block TCP port 25

**M02-Q08.** What does Shodan mainly do?

- A) Searches for internet-connected devices and their banners
- B) Captures network packets
- C) Sends phishing emails
- D) Cracks password hashes

**M02-Q09.** Which tool collects emails, subdomains and names from public sources?

- A) Nessus
- B) theHarvester
- C) macof
- D) Hydra

**M02-Q10.** Which tool is used to track whether and where an email was read?

- A) Nikto
- B) eMailTrackerPro
- C) Hping3
- D) Ettercap

**M02-Q11.** Which tool builds graphical link-analysis maps of people, domains and infrastructure for OSINT?

- A) Aircrack-ng
- B) Nmap
- C) Snort
- D) Maltego

**M02-Q12.** What is the Wayback Machine used for in website footprinting?

- A) Scanning ports
- B) Resolving DNS names
- C) Viewing archived older versions of a website
- D) Cracking hashes

**M02-Q13.** Searching a company's discarded documents in its trash is called what?

- A) Dumpster diving
- B) Tailgating
- C) Eavesdropping
- D) Shoulder surfing

**M02-Q14.** Which three categories of information does footprinting collect?

- A) Users, groups, and permissions
- B) Organization, network, and system information
- C) Hardware, software, and firmware
- D) Public, private, and hybrid

**M02-Q15.** Which measure helps reduce what Whois lookups reveal about a domain owner?

- A) Allowing zone transfers
- B) Using default banners
- C) Publishing the org chart
- D) Domain privacy protection


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M02-Q01 | **B** | Passive footprinting gathers information without direct interaction with the target. |
| M02-Q02 | **C** | The five RIRs are ARIN, AFRINIC, APNIC, RIPE NCC, and LACNIC. |
| M02-Q03 | **A** | A thick Whois registry stores full registrant data; a thin one only stores basic data and refers to the registrar. |
| M02-Q04 | **D** | site:example.com limits the search to that domain. |
| M02-Q05 | **C** | Windows tracert sends ICMP echo; Linux traceroute sends UDP by default. Both rely on increasing TTL values. |
| M02-Q06 | **A** | PTR records are used for reverse lookups. |
| M02-Q07 | **C** | AXFR requests should only be allowed from authorized secondaries. |
| M02-Q08 | **A** | Shodan indexes exposed devices, services and banners. |
| M02-Q09 | **B** | theHarvester is an OSINT tool for gathering emails, hosts and names. |
| M02-Q10 | **B** | eMailTrackerPro analyzes headers and tracks email opens and locations. |
| M02-Q11 | **D** | Maltego visualizes relationships between entities. |
| M02-Q12 | **C** | Archived pages can reveal removed information, old contacts, and technologies. |
| M02-Q13 | **A** | Dumpster diving recovers sensitive information from discarded material. |
| M02-Q14 | **B** | Footprinting information is grouped into organization, network and system categories. |
| M02-Q15 | **D** | Privacy protection replaces registrant details with proxy information. |
