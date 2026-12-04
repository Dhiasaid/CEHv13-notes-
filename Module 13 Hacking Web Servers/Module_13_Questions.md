# CEH v13 - Module 13: Hacking Web Servers - Practice Questions

> Exam domain: 5. Web Application Hacking (14%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M13-Q01.** Which web server uses HTTP.sys in kernel mode with worker processes in user mode?

- A) Apache
- B) Nginx
- C) Tomcat
- D) IIS

**M13-Q02.** How does Nginx process requests?

- A) One thread per connection
- B) A single process with no workers
- C) A master process manages multiple worker processes
- D) A kernel-mode driver only

**M13-Q03.** What does a directory traversal attack use?

- A) ../ sequences to escape the web root
- B) Spoofed MAC addresses
- C) Fragmented packets
- D) Oversized HTTP headers

**M13-Q04.** HTTP response splitting works by injecting which characters?

- A) Angle brackets only
- B) CR and LF (CRLF) into response headers
- C) Null bytes only
- D) Single quotes

**M13-Q05.** What is web cache poisoning?

- A) Causing a cache to store and serve malicious content to other users
- B) Encrypting the cache
- C) Spoofing ARP replies
- D) Deleting server logs

**M13-Q06.** What does DNS server hijacking do?

- A) Blocks port 53
- B) Redirects a server's DNS settings to a rogue DNS server
- C) Encrypts DNS
- D) Deletes DNS records

**M13-Q07.** Why do attackers read robots.txt?

- A) It lists installed patches
- B) It may list directories the owner wants hidden from search engines
- C) It contains passwords
- D) It stores session IDs

**M13-Q08.** Which tool is a web server scanner that checks for dangerous files and outdated software?

- A) Nikto
- B) Hping3
- C) John the Ripper
- D) Ettercap

**M13-Q09.** Which tools are used for directory brute forcing?

- A) Gobuster and Dirhunt
- B) Snort and Suricata
- C) Hashcat and John
- D) Ettercap and Bettercap

**M13-Q10.** Which tool is commonly used to brute force FTP and SSH logins?

- A) Netcraft
- B) Hydra
- C) Nikto
- D) Wireshark

**M13-Q11.** What is the difference between a patch and a hotfix?

- A) A patch is only for hardware
- B) A hotfix is only for Linux
- C) A hotfix is an urgent fix for a specific critical issue; a patch is a general fix
- D) They are identical

**M13-Q12.** What is the correct order of the patch management steps?

- A) Deploy, test, acquire, assess, detect, maintain
- B) Acquire, deploy, detect, test, assess, maintain
- C) Assess, deploy, detect, acquire, maintain, test
- D) Detect, assess, acquire, test, deploy, maintain

**M13-Q13.** Where should web servers be placed to limit the damage of a compromise?

- A) On the same segment as the database
- B) On the same segment as workstations
- C) Directly on the internet with no firewall
- D) In a separate DMZ or secure segment

**M13-Q14.** Which Nmap NSE script enumerates common web directories and applications?

- A) smb-enum-shares
- B) ssh-hostkey
- C) http-enum
- D) dns-brute

**M13-Q15.** Which countermeasure defends against DNS hijacking?

- A) Using default passwords
- B) Disabling patches
- C) DNSSEC and restricting who can change DNS settings
- D) Allowing zone transfers


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M13-Q01 | **D** | HTTP.sys listens for requests; WAS and W3WP handle processing. |
| M13-Q02 | **C** | Nginx is event-driven with worker processes. |
| M13-Q03 | **A** | It lets attackers read files outside the document root. |
| M13-Q04 | **B** | Injected CRLF creates what looks like two responses. |
| M13-Q05 | **A** | Victims receive the poisoned object. |
| M13-Q06 | **B** | Users are then sent to attacker-controlled sites. |
| M13-Q07 | **B** | Disallowed paths often point at interesting content. |
| M13-Q08 | **A** | Nikto2 is a widely used open-source scanner. |
| M13-Q09 | **A** | They guess hidden directories and files from a wordlist. |
| M13-Q10 | **B** | Ncrack is similar. |
| M13-Q11 | **C** | Hotfixes are often released out of cycle. |
| M13-Q12 | **D** | Testing before deployment avoids breaking production. |
| M13-Q13 | **D** | Segmentation limits lateral movement. |
| M13-Q14 | **C** | http-enum probes for known application paths. |
| M13-Q15 | **C** | DNSSEC authenticates DNS data. |
