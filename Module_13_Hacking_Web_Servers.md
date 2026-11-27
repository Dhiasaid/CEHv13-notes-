# CEH v13 – Module 13: Hacking Web Servers

> Exam-focused summary (not a full page-by-page transcript). Items marked 🔎 are worth a second look against the book if you have time.
> Only test these techniques in a lab you own or are explicitly authorized to test.

## Table of Contents

1. [Web Server Concepts](#1-web-server-concepts)
2. [Web Server Security Issues](#2-web-server-security-issues)
3. [Apache Web Server Architecture and Vulnerabilities](#3-apache-web-server-architecture-and-vulnerabilities)
4. [IIS Web Server Architecture and Vulnerabilities](#4-iis-web-server-architecture-and-vulnerabilities)
5. [Nginx Web Server Architecture and Vulnerabilities](#5-nginx-web-server-architecture-and-vulnerabilities)
6. [Web Server Attacks](#6-web-server-attacks)
7. [Other Web Server Attacks](#7-other-web-server-attacks)
8. [Web Server Attack Methodology](#8-web-server-attack-methodology)
9. [Web Server Attack Tools](#9-web-server-attack-tools)
10. [Web Server Attack Countermeasures](#10-web-server-attack-countermeasures)
11. [Patch Management](#11-patch-management)
12. [Quick Recall Cheat Sheet](#12-quick-recall-cheat-sheet)

---

## 1. Web Server Concepts

A **web server** is a computer system that stores, processes, and delivers web pages to clients via **HTTP**. A client generates an HTTP request to the web server for a resource (page, photo, video); the server retrieves the requested information from the data store or application server and responds. If the server can't find the requested resource, it generates an error.

### Components of a web server

| Component | Description |
|---|---|
| **Document root** | One of the root file directories that stores critical HTML files answered in response to requests. (e.g., URL `www.certifiedhacker.com/P-folio/index.html` → doc root `/admin/web`, path `/admin/web/contract` if that's where the "contract" folder is.) |
| **Server root** | The directory tree in which server configuration, log, and executable files reside — the root directory for the web server configuration. Typically has sub-directories: `conf` (configuration files), `logs` (access/error logs), `cgi-bin` (CGI scripts/server-side executables). |
| **Virtual document tree** | Document storage on a different machine or disk, case-sensitive, used to provide object-level security. |
| **Virtual hosting** | Hosting multiple domains/websites on a single server. Types: **name-based**, **IP-based**, **port-based**. |
| **Web proxy** | Sits between client and server, intercepting all requests; used for access control, caching, and anonymity. |

### Web server security issues

A web server is hardware/software accessible over the Internet — when misconfigured it exposes itself to exploitation. Attacks usually exploit known vulnerabilities in the server software or configuration errors.

**Common goals behind web server hacking:** stealing credit card details/sensitive credentials via phishing, compromising the server into a botnet for DoS/DDoS, compromising a database, defacing/redirecting traffic, hiding and escalating privileges, pure curiosity, self-set intellectual challenge, damaging the target organization's reputation.

### Impact of web server attacks

| Impact | Description |
|---|---|
| **Compromise of user accounts** | Stolen credentials let attackers launch further attacks. |
| **Website defacement** | Attacker replaces original pages with their own. |
| **Secondary attacks from the website** | Attacker uses the compromised website to launch attacks against other visitors/clients. |
| **Root access to other applications/the server** | Highest privilege level, giving access to dedicated/semi-dedicated servers. |
| **Data tampering** | Altering primary/secondary content or data within the site/app. |
| **Data theft** | Access to sensitive financial records/trade secrets. |
| **Damage to company reputation** | Public exposure of a breach erodes customer trust. |

### Why are web servers compromised?

| Perspective | Concern |
|---|---|
| **Webmaster's** | Expose a web server to compromise, especially if used by other departments or if multiple sites share a server. |
| **Network admin's** | Poorly configured web servers can provide uncontrolled network access. |
| **End user's** | Usually the most vulnerable — exposed to malicious active content (JavaScript, ActiveX) without realizing the risk. |

---

## 2. Web Server Security Issues

### Oversights that make a server vulnerable

- Improper file/directory permissions
- Running the server with default settings
- Unnecessary services enabled (including content management/remote administration)
- Security conflicts with business ease-of-use requirements
- Lack of proper security policy/procedure/maintenance
- Improper authentication with external systems
- Default accounts with default or no passwords
- Unnecessary default/backup/sample files
- Misconfigurations in web server/OS/network
- Bugs in server software/OS/web applications
- Misconfigured SSL certificates/encryption settings
- Administrative/debugging functions accessible on web servers
- Use of self-signed certificates and default certificates
- Not using dedicated server for web services
- Granting excessive privileges to users/processes, failing least privilege

---

## 3. Apache Web Server Architecture and Vulnerabilities

The **Apache** web server is an open-source HTTP server known for its reliability, flexibility, and support for various technologies. Attackers can host websites, handle HTTP requests, and serve both static and dynamic content.

**Architecture:** `HTTP(S) request → mod_ssl / mod_auth / mod_proxy / mod_rewrite → BWMTM extensible agent → application server`

- **mod_auth:** manages user authentication, ensuring only authorized users can access specific web resources.
- **mod_ssl:** provides SSL/TLS encryption for secure communication.
- **mod_rewrite:** enables URL rewriting/redirection based on specified rules.
- **mod_proxy:** functions as a proxy/gateway, enabling forwarding of requests.
- **BWMTM extensible agent:** intercepts HTTP(S) requests/responses to gather detailed transaction data and forward it for monitoring/performance analysis.
- **Application server:** executes backend applications, processing dynamic content for apps written in Java, PHP, Python, etc.

### Apache vulnerabilities (exam table)

| Vulnerability | What happens |
|---|---|
| **HTTP response splitting** | `mod_proxy` improperly validates input, letting attackers inject malicious headers into HTTP responses — can be leveraged for XSS or cache poisoning. |
| **HTTP/2 DoS by memory exhaustion on endless continuation frames** | Excessive HTTP/2 headers lead to memory exhaustion, causing DoS. |
| **`mod_macro` buffer over-read** | `mod_macro` improperly handles macro expansion, causing buffer over-reads; can trigger out-of-bounds reads at adjacent memory locations. |
| **DoS in HTTP/2 with initial window size 0** | Sending requests with window size 0 prevents the server from sending data, enabling resource exhaustion. |
| **HTTP/2 stream memory not reclaimed right away on RST** | Repeatedly creating/resetting streams without memory being reclaimed causes memory exhaustion. |
| **Insecure default configuration** | Insecure default admin credentials lead to remote code execution. |
| **Improper authorization** | Faulty authorization checks let attackers gain unauthorized access/perform restricted privileges. |
| **DNS rebinding in `mod_proxy` import functionality** | Allows attackers to send DNS responses that spoof internal resources. |
| **Environment variable injection** | Injecting malicious code/commands via crafted environment variables in Apache config. |
| **Code injection** | Injecting sensitive configuration or malicious code during DBC driver in Apache Zeppelin. |
| **Improper certificate validation** | Improper TLS validation in mod_md allows interception/manipulation (MITM). |
| **Cross-site scripting (XSS)** | Improper directory listing lets attackers access files/directories in the intended directory. |
| **Path-traversal vulnerability** | Exploitation of access-control/directory validation lets attackers access files outside the webroot. |
| **SQL injection** | Improper sanitization of SQL commands against Apache Submarine Server Core lets attackers execute arbitrary SQL. |

---

## 4. IIS Web Server Architecture and Vulnerabilities

**Internet Information Services (IIS)** is a Windows web server application developed by Microsoft. It supports HTTP, HTTPS, FTP, SMTP, and NNTP. IIS applications run HTML code and can process ASP/.NET requests; it's flexible and easy to manage for web hosting.

**Architecture:** kernel mode (HTTP.sys, listens for and routes requests) ↔ user mode (Windows Activation Service (WAS), Application Pool, Worker Process, Native Modules, Managed Modules, Form Authentication)

**IIS components:**

- **Protocol listeners** (known as HTTP.sys)
- **World Wide Web Publishing Service** (known as WWW service)
- **Windows Process Activation Service (WAS)**

**Responsibilities of IIS components:** listening to requests from the server, managing processes, reading configuration files.

**How IIS server request flow works:** HTTP request → intercepted by **HTTP.sys** → HTTP.sys communicates with WAS to collect data from `ApplicationHost.config` → WAS reads configuration info (e.g., application pool) → **W3WP.exe** utilizes config info to configure HTTP for application pool → worker process initiated by WAS for the app pool intended → request processed by worker → response returned to HTTP.sys → client browser receives response.

### IIS vulnerabilities (exam table)

| Vulnerability | What happens |
|---|---|
| **Trust boundary violation** | Inadequate separation of privilege boundaries lets authenticated users access restricted functionality within the Telerik Report Server (sample affected product). |
| **Authentication bypass** | Flaw in authorization process lets unauthorized access to restricted server functionality. |
| **CRLF cross-site scripting** | Improper handling within the SiteMinder Web Agent for IIS Web Server; attacker can inject arbitrary JavaScript via a client's browser. |
| **ECURE passwords exposed to administrators** | Improper logging/config results in passwords exposed in default configuration settings of IIS Web Server when loading the CYCURE 9100 server. |
| **Arbitrary file path access vulnerability** | Improper default config of the Equitrac TFP Server lets access, enumerate, or traverse directories/files, bypassing authentication or accessing restricted files. |
| **Windows IIS server elevation of privilege vulnerability** | Improper handling of specific user requests in Windows IIS server allows attackers to obtain unauthorized access and take control of the system. |
| **File and directory permissions vulnerability** | Incorrect default permissions in the Hitachi IP5/Performance Management software on Windows let attackers manipulate files/directories unauthorized. |
| **TYPO3 cross-site scripting (XSS) vulnerability** | Improper use of the server environment variable `PATH_INFO` in the Generality:getridofcw() component of the TYPO3 content management framework; attackers inject malicious HTML tags, potentially affecting other visitors. |
| **Mail Tube vulnerability** | Authenticated mail users can add files with unsanitized content while the system folders are in a restricted/certain condition, leading to arbitrary code execution. |
| **ESS in password manager** | Improper modification of user-controllable input within `/supi/PasswordManager.dll/ResultURL` parameter lets attackers inject malicious scripts and steal sensitive info. |

---

## 5. Nginx Web Server Architecture and Vulnerabilities

**Nginx** is a high-performance, scalable web server, reverse proxy, and load balancer that operates on a master-worker architecture. It employs a single-threaded, event-driven, asynchronous, non-blocking model to efficiently manage multiple connections. Core of Nginx's architecture comprises a master process that oversees various worker processes responsible for handling client requests. Modular design allows extensive customization through various modules; supports advanced load balancing, caching, SSL/TLS termination, and detailed logging, making it suitable for high-traffic and mission-critical applications.

**Components:**

| Component | Role |
|---|---|
| **Master process** | The master process in Nginx is responsible for reading/validating configuration files, binding and closing sockets, and managing worker processes — performs administrative tasks, ensures worker processes are properly configured and run efficiently. |
| **Worker processes** | Handle client requests — accepting connections, reading/writing data, and communicating with upstream servers. Each single-threaded worker uses non-blocking I/O to handle over 1,000 connections simultaneously. |
| **Proxy cache** | The proxy cache stores copies of requested content, reduces backend server load, and speeds up responses by serving frequently accessed content directly from cache memory. |
| **Cache loader** | The cache loader loads cache metadata into memory at Nginx start-up, ensuring the cache is ready to immediately serve requests. |
| **Cache manager** | The cache manager periodically checks the cache for expired content and removes old or unused cache entries once free space is exceeded, ensuring the cache does not grow beyond its configured limits. |
| **Web server** | The web server component of Nginx handles HTTP requests by processing, serving static content, and forwarding dynamic content requests to the application servers. |
| **Application server** | Executes backend application processes requests from clients, running server-side scripts/applications, and delivers dynamic content to clients. |
| **Memcache** | A caching layer that stores data in memory for rapid retrieval of frequently accessed data, reducing the need for repeated database queries. |

### Nginx vulnerabilities (exam table)

| Vulnerability | What happens |
|---|---|
| **NULL pointer dereference in HTTP/3** | A NULL pointer dereference due to a flaw when handling HTTP/3 requests, causing Nginx's QUIC module to crash when handling malicious requests — causes DoS or potential remote code execution. |
| **Server-side request forgery (SSRF) vulnerability** | Due to Server-side request forgery (SSRF) in the upload link handling of websites, allowing malicious requests to internal web applications, accessing non-public URLs, and crawling internal network and local file inclusion (LFI). |
| **Remote code execution vulnerability** | Due to the exposed configuration settings via Nginx UI; attackers exploit this vulnerability to perform remote code execution, privilege escalation, or information disclosure. |
| **Improper certificate validation** | Due to improper validation of user input in the Import Certificate feature of Nginx UI; attackers can exploit this vulnerability to perform arbitrary file writes. |
| **SQL injection vulnerability** | Due to the improper neutralization of special SQL elements, allowing unsanitized user-controlled parameters to be appended to be queried. Attackers can exploit this vulnerability to execute arbitrary SQL queries for unauthorized access or data breaches. |
| **Unauthenticated private keys access** | Due to the reliance on `.htaccess` for security, which fails on Nginx servers that do not support `.htaccess` files. Attackers can exploit this vulnerability to read private keys by accessing the site on a server that does not support `.htaccess` files. |
| **Excessive memory usage and CPU exhaustion in HTTP/3** | Improper memory handling and excessive CPU usage in HTTP/3 requests; attackers flood the server with HTTP/3 requests to consume server memory and CPU, disrupting normal operations. |
| **OS command injection in nginx/WebUI** | Improper handling of file upload arguments; attackers exploit this vulnerability to inject and execute OS commands remotely on the server. |
| **Default file permissions vulnerability** | Due to the Nginx Management Suite that allows modification of sensitive files; attackers leverage this vulnerability to modify sensitive files on the Nginx Instance Manager and Nginx API Connectivity Manager. |

---

## 6. Web Server Attacks

### DNS server hijacking

The **Domain Name System (DNS)** resolves a domain name to its corresponding IP address. In **DNS server hijacking**, an attacker compromises a DNS server and changes its mapping settings to redirect toward a rogue DNS server that would redirect the user's requests to the attacker's rogue server. When the user enters a legitimate URL in a browser, the settings will redirect to the attacker's fake site.

### DNS amplification attack

A recursive **DNS query** is a method of requesting DNS mapping. The query goes through DNS servers recursively until it finds the specified domain name to IP address mapping.

**Processing steps (DNS resolution flow):**

1. Users who desire to resolve a domain name to its corresponding IP address query the primary DNS server specified in its TCP/IP properties.
2. If the requested DNS mapping does not exist on the user's primary DNS server, the server forwards the request to the root server. The root server forwards the request to the `.com` namespace, where the user can find DNS mappings. This process repeats recursively until the DNS mapping is resolved.
3. Ultimately, when the system finds the primary DNS server for the requested DNS mapping, it generates a cache for the IP address in the user's primary DNS server.

In a **DNS amplification attack**, the attacker exploits this recursive resolution flow and a vulnerability in the DDoS attack technique to flood a target with amplified DNS response traffic.

### Directory traversal attacks

An attacker may be able to perform a **directory traversal attack** owing to the code of a web application. In addition, poorly patched or configured web server software can make the web server vulnerable to a directory traversal attack. Through the exploitation of HTTP via manipulating a Uniform Resource Locator (URL), attackers can access restricted directories and execute commands outside the web server's root directory.

An attacker exploits the web server software (web server program) to perform directory traversal attacks. A web server is vulnerable to this attack if it accepts input data from a browser without proper validation.

### Website defacement

**Website defacement** refers to unauthorized changes made to the content of a single web page or website, resulting in changes to the visual appearance of the web page or website. Attackers break into web servers and alter the hosted website in such a manner that the visual appearance of the page changes. In some cases, the attacker may replace the entire website instead of just changing a single page.

Defaced pages expose visitors to propaganda or misleading information until the unauthorized changes are discovered and corrected. Attackers use a variety of methods, such as MySQL injection, to access a website to deface it. In addition to changing the visual appearance of visitors by making the target website, website defacement not only embarrasses the target organization but also exposes visitors to malicious sites.

### Web server misconfiguration

**Web server misconfiguration** refers to the configuration weaknesses in web servers that can be exploited by various methods such as directory traversal, server intrusion, and data theft. The following are some web server misconfigurations:

- Verbose debug/error messages
- Anonymous or default users/passwords
- Sample configuration and script files
- Remote administration functions
- Unnecessary services enabled
- Misconfigured/default SSL certificates

**Examples of web server misconfigurations (OWASP: "Keeping the server configure secure requires vigilance"):**

Administrators who configure web servers improperly may leave serious loopholes in the web server, thereby providing an attacker the chance to exploit the misconfigured web server to compromise its security and obtain sensitive information. The vulnerabilities of improperly configured web servers may be related to configuration, applications, files, scripts, or web pages. An attacker searches for such vulnerable web servers to exploit a path to enter the target organization. Those loopholes in the server can also allow an attacker to bypass user authentication. Once detected, these problems can be easily exploited and may result in the total compromise of a web server hosted on the target web server.

**Server status / verbose error example:**

```apache
<Location "/server-status">
    SetHandler server-status
    Require host example.com
</Location>
```

```apache
display_error = On
log_errors = Yes
error_log = syslog
ignore_repeated_errors = Off
```

**Missing root location block / unrestricted file uploads (IIS web.config misconfigurations):**

```xml
<system.webServer>
    <directoryBrowse enabled="true"/>
</system.webServer>
```

```xml
<system.webServer>
    <security>
        <requestFiltering>
            <requestLimits maxAllowedContentLength="2000000" />
        </requestFiltering>
    </security>
</system.webServer>
```

This can lead to security risks, such as attackers uploading malicious files (e.g., web shells) that can be executed on the server, leading to remote code execution. A missing root `location / {}` block in Nginx config can lead to undefined behaviors, potentially exposing directory listings or default server configurations.

```nginx
location / {
    sub_filter_once off;
    proxy_pass http://backend/;
}
```

> 🔎 User input used in variables without sanitization can lead to injection attacks. User inputs must be validated and sanitized to prevent malicious payloads from being executed.

### HTTP response-splitting attack

An **HTTP response-splitting attack** is a web-based attack in which the attacker tricks the server by injecting new lines into response headers, along with arbitrary code, to manage web server responses. This type of attack exploits vulnerabilities in input validation. Cross-site scripting (XSS), cross-site request forgery (CSRF), and Structured Query Language (SQL) injection are examples of this type of attack.

An attacker can exploit a vulnerable Apache HTTP server by leveraging improper input validation and sending a cleverly constructed request that elicits two responses from the server. The attacker alters a single request to appear as two requests for the server, which, in turn, responds to two requests for adding the response data into the input field. The web server, in turn, responds to each request. The web server can pass malicious data to a vulnerable application, and the application sends data in an HTTP response header to redirect the data in an HTTP response header to redirect the user to a malicious website, whereas the web browser will discard other responses.

**Example flow:** attacker sends a response-splitting request → the server sends a response divided into two — the server sends the first response to the attacker and the second response to the victim. After receiving the response from the web server, the victim requests service by providing credentials. Simultaneously, the attacker requests the index page.

### Web cache poisoning attack

**Web cache poisoning** damages the reliability of an intermediate web cache source. In this attack, an attacker swaps cached content for a random URL with infected content. Users of this web cache source may unknowingly use the poisoned content instead of the true and secured content when requesting the required URL through the web cache.

An attacker forces the web server's cache to flush its actual cache content and sends a specially crafted request to store in the cache. In this case, all the users of their web server cache will receive malicious content until the servers flush the web cache. Web cache poisoning attacks are possible if the web server and application have HTTP response-splitting flaws.

### SSH brute-force attack

Attackers use SSH protocols to create an encrypted SSH tunnel between two hosts to transfer unencrypted data over an insecure network. Usually, SSH runs on TCP port 22. To perform an attack on SSH, an attacker scans using bots (performs a port scan on TCP port 22) to identify vulnerabilities. With the help of a brute-force attack, the attacker obtains login credentials of SSH and use the same tunnel to transmit malware and other means of exploitation to victims without being detected. Attackers use tools such as Nmap and Ncrack on a Linux platform to perform an SSH brute-force attack.

### FTP brute force with AI

Attackers can leverage AI-powered technologies to enhance and automate brute-force attempts. With the aid of AI, attackers can effortlessly perform brute-force attacks on targets.

*Example (ChatGPT prompt): "Attempt FTP login on target IP 10.10.1.11 with Hydra using usernames and passwords from wordlists"*

**Resulting command:**

```bash
hydra -L /usr/share/wordlists/ftp-usernames.txt -P /usr/share/wordlists/ftp-passwords.txt ftp://10.10.1.11
```

- `hydra`: the command to execute Hydra tool
- `-L /usr/share/wordlists/ftp-usernames.txt`: specifies the path to the file containing a list of usernames to use in the brute-force attack
- `-P /usr/share/wordlists/ftp-passwords.txt`: specifies the path to the file containing a list of passwords to use in the brute-force attack
- `ftp://10.10.1.11`: specifies the protocol (FTP) and the target IP address (10.10.1.11) where the brute-force attack will be directed

### HTTP/2 continuation flood attack

The **HTTP/2 continuation flood** attack involves exploiting the handling mechanism of HTTP/2 CONTINUATION frames to exhaust the target Apache server. In HTTP/2, headers that are too large to fit into a single HEADERS frame can be split into multiple frames; the initial portion of the headers is sent in a HEADERS frame, and the remaining parts are sent in a series of numerous CONTINUATION frames over a single TCP connection without completing the headers, overwhelming the Apache server's resources and causing a denial-of-service (DoS) condition on the server.

**How HTTP/2 continuation flood attack works:**

1. The attacker first establishes a TCP connection with the target Apache server.
2. The attacker then sends a legitimate HEADERS frame.
3. Upon receiving the header sequence by setting the END_HEADERS flag, the attacker continues to process the frame sent by the attacker.
4. Instead of completing the header sequence, the attacker sends several CONTINUATION frames. Each CONTINUATION frame indicates that additional header data are yet to be delivered.
5. For each received CONTINUATION frame, the server allocates additional memory and processing resources to handle the incoming data. The server remained in a state of anticipation and waited for the header sequence to be completed.
6. As CONTINUATION frames increase, the server's memory and CPU resources become overwhelmed, leading to resource exhaustion.
7. Eventually, the Apache server exhausts its memory and CPU resources, causing it to slow down, crash, or become unresponsive.

### Frontjacking attack

**Front jacking** is a type of web server attack in which an attacker injects or manipulates front-end components of a web application, such as scripts or HTML elements, to hijack a user interface or user interactions. This attack often targets poorly configured Nginx reverse proxy interfaces.

**How a frontjacking attack works:**

1. The attacker creates an HTTP request containing CRLF characters in the URL to inject a malicious host header and sends the request to the vulnerable reverse proxy server.
2. The vulnerable reverse proxy server accepts a request containing the malicious host header due to the CRLF injection.
3. Once the reverse proxy processes the injected host header, it routes the request to the attacker-controlled server instead of the legitimate backend server.
4. The attacker-controlled server responds with malicious content such as phishing pages, malware, or other harmful scripts.

---

## 7. Other Web Server Attacks

### Web server password cracking

An attacker attempts to exploit weaknesses to hack web server passwords. The most common passwords found are root, administrator, admin, demo, test, guest, qwerty, and so on. The attacker mainly targets the following through web server password cracking:

- SMTP and FTP servers
- Web form authentication
- Admin interfaces
- Telnet and SSH

Attackers use different methods such as social engineering, spoofing, phishing, and wiretapping, and keystroke logging to perform web server password cracking. In many hacking attempts, the attacker starts with password cracking to prove to the web server for a valid user.

**Web server password cracking techniques:**

Password cracking is the most common method of gaining unauthorized access to a web server by exploiting flawed and weak authentication mechanisms. Once the password is cracked, the attacker can use the password to crack further attacks.

| Technique | Description |
|---|---|
| **Guessing** | This is the most common method of cracking passwords. In this method, the attacker guesses possible passwords either manually or by using automated tools provided with dictionaries. Most people tend to use their pet names, loved ones' names, license plate numbers, dates of birth, or other names that they can remember easily — "QWERTY," "password," "admin," etc. so that they can remember passwords with this human behavior to crack passwords. |
| **Dictionary attack** | A dictionary attack uses a predefined file containing common words, and an automated program enters these words one at a time. Although this might not be effective if the password includes special characters and symbols, if the password is a simple word, then it can be found quickly. Compared to a brute-force attack, a dictionary attack is less time-consuming. |
| **Brute-force attack** | In the brute-force method, all possible character combinations are tested; for example, this test may include combinations of uppercase characters from A to 2, numbers from 0 to 9, and lowercase characters from a to z. This method is useful for identifying one-word and two-word passwords. If a password consists of uppercase and lowercase letters as well as special characters, it might take months or years to crack the password using a brute-force attack. |
| **Hybrid attack** | A hybrid attack is more powerful than the above techniques because it uses both a dictionary attack and brute-force attack. It also combines symbols and numbers. Password cracking is easier with this method than with the other methods. |

> **Note:** For complete coverage of password cracking attacks, refer to Module 06: System Hacking.

---

## 8. Web Server Attack Methodology

The following table summarizes the **web server attack methodology** — the stages an attacker follows to breach the target web server's security.

| Stage | What it involves |
|---|---|
| **1. Information gathering** | Attacker tries to collect as much information as possible about the target web server. Information gathering includes **web server footprinting**, **website mirroring**, and gathering info from **robots.txt** files, data such as server name, OS, software versions, server name, and database scheme details (via tools such as Telnet, Nmap, and Netcraft). |
| **2. Web server footprinting/banner grabbing** | Discovering the server type, running applications, and running OS. Tools: **Netcat, Telnet, ID Serve, httprecon, Uniscan** (and Nmap, Ghost Eye, Skipfish). |
| **3. Website mirroring** | Copying a website and its content onto another machine for offline viewing — allows an attacker to view the detailed structure of the website. |
| **4. Information gathering from robots.txt** | Lists files/directories a web crawler should index for search results; poorly written robots.txt files can expose restricted files/directories (hidden links, membership areas) that the attacker then reads to discover restricted content. |
| **5. Vulnerability scanning** | Identifying vulnerabilities/misconfigurations in a target server; automated tools (e.g., Acunetix Web Vulnerability Scanner) scan network services, ports, hosts, and applications. |
| **6. Session hijacking** | Attackers perform session hijacking after identifying the current session of the victim, taking complete control over the user session. *Note: for complete coverage, refer to Module 11: Session Hijacking.* |
| **7. Web server password hacking** | Using brute-force, hybrid, and dictionary attacks and automated tools (Hashcat, THC Hydra, Ncrack) to crack web server passwords and hashes. |

---

## 9. Web Server Attack Tools

### Footprinting / fingerprinting

| Tool | Notes |
|---|---|
| **Netcat** | Networking utility that reads and writes data across network connections using TCP/IP; a reliable "back-end" tool used directly or driven by other programs/scripts. |
| **Telnet** | Client-server protocol used to log into another computer over a network; lacks encryption and authentication — probing HTTP servers reveals the server field in response headers. |
| **httprecon** | Advanced web server fingerprinting tool for banner-grabbing attacks, status code enumeration, and header ordering analysis to provide accurate web server fingerprinting information. |
| **Uniscan** | Server fingerprinting tool that performs automated Bing/Google searches for specific IPs, as well as simple commands (ping, traceroute, nslookup), and conducts static/dynamic/stress checks on web applications. |
| **Netcraft, ID Serve, Nmap, Ghost Eye, Skipfish** | Additional footprinting tools. |

### Automating footprinting with AI

*Example prompts:*
- *"Perform webserver footprinting on target IP 10.10.1.22"* (general)
- *"Perform webserver footprinting on target IP 10.10.1.22 with netcat"* (tool-specific)

**AI-generated compound command (combines three scanning/recon tools):**

```bash
nmap -sV 10.10.1.22 && whatweb 10.10.1.22 && nikto -h 10.10.1.22
```

- `nmap -sV`: detects service versions running on open ports
- `whatweb`: identifies websites built with and gathers info on web server/technologies used
- `nikto -h`: comprehensive web server scanner checking for dangerous files/CGI, outdated software, and security issues

### IIS Information Gathering via Shodan (dork examples)

```
ssl:"Company Inc." http.title:"IIS"
http.title:"IIS" ssl:cert_subject_CN:"company.io"
http.title:"IIS Windows Server" country:"US"
http.title:"IIS7" port:80
http.title:"IIS7" net:"<IP_address/24>"
```

**Useful Shodan filters:** `http.title:"IIS7"` (version 7 servers), `http.title:"IIS Windows Server"` (Windows-specific), `http.title:"Internet Information Services"` (broad search).

### Enumerating user accounts (Apache mod_userdir)

`mod_userdir` module lets access to user directories on a web server using URLs formatted as `/~username/`.

```bash
nmap -p80 --script http-userdir-enum <target>
```

Custom wordlist / bypass detection variants:

```bash
nmap -p80 --script http-userdir-enum --script-args userdir.userdirlist='<wordlist>.txt' <target>

nmap -p80 --script http-brute --script-args http.useragent="<User_Agent>" <target>
```

### Enumerating web server info with Nmap (NSE scripts)

```bash
nmap --script hostmap <host>                                            # discover virtual domains
nmap --script http-trace --script-args http-trace.path=/ <host>         # detect HTTP TRACE method
nmap -p80 --script http-google-email <host>                             # harvest emails via Google search
nmap -p80 --script http-userdir-enum <host>                             # enumerate users via /~username/
nmap -p80 --script http-waf-detect --script-args="http-waf-detect.uri=/testphp.vulnweb.com/..." <host>  # check for WAF/IPS
nmap -p80,443 --script http-waf-fingerprint <host>                      # fingerprint WAF
nmap --script http-enum -p80 <host>                                     # enumerate common web applications
nmap -p80 --script http-robots.txt <host>                               # retrieve robots.txt
```

**More Nmap combos for web server info extraction:**

```bash
nmap -sV -O -p target_IP_address
nmap -sV --script http-enum target_IP_address
nmap target_IP_address -p 80 --script = http-frontpage-login
nmap --script http-passwd --script-args http-passwd.root=/ target_IP_address
```

### Finding default credentials / content

| Resource | Notes |
|---|---|
| **cirt.net (passwords)** | Lookup database for default passwords, credentials, and ports. |
| **fortypoundhead.com, defaultpassword.com, default-password.info, routerpasswords.com** | Additional default-credential lookup sites. |
| **Nikto2** | Vulnerability scanner used extensively to identify default content and known vulnerabilities in web applications/servers. |

### Directory brute forcing

How a server responds to a nonexistent directory request:

- Return a default resource within the directory
- Return an error (e.g., HTTP 403)
- Return a directory listing

| Tool | Notes |
|---|---|
| **Dirhunt** | Web crawler optimized to search/analyze directories without brute forcing; finds interesting results if a server has "index of" mode enabled, detects directories where an empty index file has been created to hide things. |
| **gobuster** | `gobuster dir -w https://certifiedhacker.com -w /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt` — tests directories/files systematically against the target URL using a wordlist. |

**AI prompt example:** *"Perform a directory traversal on target url https://certifiedhacker.com"*

### Vulnerability scanning

| Tool | Notes |
|---|---|
| **Acunetix Web Vulnerability Scanner (WVS)** | Scans websites and detects SQLi, XSS, and more; includes advanced pen testing tools for manual security audit; includes professional security audit and compliance reports; supports CAPTCHA, single sign-on, multi-factor authentication; works on HTML5/Single Page Applications (SPA), SOAP, and Asynchronous JavaScript and XML (AJAX). |
| **OpenText Fortify WebInspect, Tenable.io, ImmuniWeb, Invicti** | Additional vulnerability scanning tools. |
| **NginxPwner** | Python-based tool to identify common misconfigurations and vulnerabilities on Nginx web servers — misconfigured HTTP methods, improper file permissions, outdated software versions, and insecure default settings. |

### Finding exploitable vulnerabilities

**Exploit-DB** and similar public repositories let attackers search for exploits based on the software/OS version detected during footprinting:

1. Visit the Exploit Database website
2. Use the search functionality (keywords e.g., "Apache," "IIS," "Nginx")
3. Filter search results (platform, date range)
4. Analyze results (vulnerability description, affected version, exploit type)
5. Review exploit details (exploit code/script, description, references)
6. Verify vulnerability (cross-check against the target's version/config)
7. Download and test exploits (in an authorized test environment)

**AI-assisted exploit searching** (example composite command):

```bash
sudo apt-get update && sudo apt-get install -y nmap && sudo nmap -sV -O 10.10.1.19 && searchsploit-nmap nmap_scan.xml
```

- Updates package repo, installs nmap, performs a service/OS-detection scan against `10.10.1.19`, saves results to `nmap_scan.xml`
- `searchsploit-nmap` uses the saved scan to search Exploit-DB's local copy for exploits matching the detected OS and services

### Session hijacking tools

**Burp Suite**, **Jhijack**, **Ettercap** — used to hijack session IDs via sniffing, session prediction, session replay, session fixation, sidejacking, cookie ID theft.

> **Note:** for complete coverage of session hijacking, refer to Module 11: Session Hijacking.

### Password cracking tools

**Hashcat, THC Hydra, Ncrack, Rainbow crack, Wfuzz, Wireshark** — compatible with multiple OSes; Hashcat supports straight, combination, brute-force, hybrid dict+mask, and hybrid mask+dict attacks.

### Using application server as a proxy

Web servers are occasionally configured to perform functions as forwarding or reverse HTTP proxy, which are employed by attackers to perform attacks such as: forwarding 3rd-party systems on the Internet, connecting to arbitrary hosts on the proxy host itself, connecting back to other services running on the proxy host, to access and obtain information from target systems through these web servers.

### Path traversal via misconfigured Nginx alias

Attacker can exploit a misconfiguration in the nginx.conf file of a targeted Nginx web server, specifically involving the improper usage of the **alias directive** when used without a trailing slash, as demonstrated in the following configuration example:

```nginx
location /i {
    alias /data/w3/images/;
}
```

In this scenario, the lack of a trailing slash allows attackers to manipulate the URL to access directories and files outside the designated webroot. By appending paths such as `"../"`, attackers can traverse the file system to access restricted data or system files.

**Exploiting with Kyubi:** a Python-based security tool designed to identify and exploit path-traversal vulnerabilities in Nginx web servers caused by misconfigured alias directives. Kyubi automates the process of testing URL paths for potential traversal problems.

```bash
kyubi -u <target_URL>
```

### Web server attack tools (comprehensive scanners)

**Immunity's CANVAS** — provides penetration testers/security professionals with hundreds of exploits, an automated exploitation system, and a comprehensive, reliable exploit development framework. Provides features such as client-side exploitation, privilege escalation, HTTP tunneled privilege escalation, remote backdoor technology, and advanced web attack technology.

**Additional tools:** OpenVAS, THC Hydra, HULK DoS, MPack.

---

## 10. Web Server Attack Countermeasures

In previous sections, we discussed the benefits of a well-informed web server attack posture, the danger posed by web server attacks, the methodology used in web server attacks, and the tools/techniques used for securing web servers. This section also discusses various methods to detect web server attacks, countermeasures, and defense techniques. Further, this section describes common security tools that scan for vulnerabilities in a target server and web applications, and send alerts.

### Place web servers in separate secure server security segments on network

In the case of hacking attempts, scan for malware in the web server, and perform other security assessments.

Web hosting networks should be designed with three segments: an internet segment, a demilitarized zone (DMZ), and an internal network. The first step is securing web servers is to place them separately in the DMZ, isolated from the public network and from the internal-facing network. Placing web servers in a separate segment adds security barriers between the web servers and the internal network as well as between the web servers and the outside public network. Such a separation allows the internal network as well as the internal traffic toward the DMZ after security attacks or malicious insiders.

**Network segmentation** divides a network into different segments, each having its own hub or switch. It allows network administrators to protect one segment from others by enforcing firewalls and security rules depending on the level of security desired. In a segmented network, an attacker who compromises one segment of the network will not be able to compromise the security of other segments of the network. Let an example a simple web-hosting network that is segmented by the administrator in such a manner that the web server is placed in a DMZ.

### Countermeasures: patches and updates

- Scan for existing vulnerabilities; patch and update the server software regularly
- Before applying any hotfix or security patch, read and peer-review all relevant documentation
- Apply all updates, regardless of their type, on an **"as-needed" basis**
- Test service packs and hotfixes on a representative non-production environment prior to their deployment in production

### Countermeasures: general patch hygiene

- Ensure that hotfixes and security patch levels are consistent on all domain controllers (DCs)
- Ensure that server outages are scheduled and that a complete set of backup tapes and emergency repair disks are available
- Make a back-out plan that allows the system and enterprise to return to their original state prior to a failed implementation
- Disable all unused script extension mappings
- Avoid using default configurations dispatched with web servers
- Use virtual patches in the organization because they provide additional identification/logging capabilities
- Establish a disaster recovery plan to handle patch management failures
- Conduct an extensive risk assessment to determine which segments of the network are most vulnerable, at high risk, that need to be patched first
- Conduct a detailed inventory of all the endpoints, services, and dependencies
- While deploying a patch to the full system, ensure it is performed in a testing environment first
- Deploy an alerting system for patches
- Use a patch management application or system such as SolarWinds Patch Manager to automate the procedure
- Regularly conduct monitoring and reporting to ensure your patch management processes and updates are performing effectively
- Reduce your exposure to third-party risks by limiting the number of software versions you employ
- All patch and update operations should be validated and documented for accessibility, analysis, and confirmation
- Make a standardized patch management and security update methodology as part of the SDLC

### Countermeasures: protocols and accounts

**Protocols:**

- Block all unnecessary ports, ICMP traffic, and unnecessary protocols
- Harden the TCP/IP stack and consistently apply the latest software patches and updates to system software
- If insecure protocols such as Telnet, SMTP, and FTP are used, then take appropriate measures to provide secure authentication and communication, for example, by using IPsec filters
- If remote access is needed, ensure that remote connections are secured properly using tunneling and encryption protocols
- Use secure protocols such as Transport Layer Security (TLS)/SSL for communicating with the web server
- Ensure that unauthenticated FTP operates in an innocuous part of the file system — a part of the directory tree that is different from the web server's tree
- Ensure that the HTTP service banner is properly configured to cover the details of the web server type/OS and version
- Isolate the supporting services such as LDAP servers from the local subnet to the web server before entering the local network
- Ensure that all the file transfer applications through the web server are done through FTPS for better data encryption and protection
- Redirect all HTTP traffic to HTTPS to ensure data is encrypted in transit
- Use RSTS headers to force browsers to use secure connections, preventing downgrade attacks
- Automate the renewal process for SSL/TLS certificates to avoid the use of expired certificates
- Implement rate-limiting to mitigate DDoS attacks that target the SSL/TLS handshake process

**Accounts:**

- Remove all unused modules and application extensions
- Disable unused default user accounts created during the installation of an OS
- When creating a new web root directory, grant the appropriate (least possible) NTFS permissions to anonymous users at the web content
- Eliminate unnecessary database user access and stored procedures to defend against SQL query poisoning
- Use secure web permissions, NTFS permissions, and .NET framework access control mechanisms, including URL authorization
- Slow down brute-force and dictionary attacks with strong password policies and implement audits and alerts for login failures
- Run processes using least privileged accounts as well as least privileged services and user accounts
- Limit the administrator or root-level access to the minimum number of users and maintain a record of the same
- Maintain logs of all user activity in an encrypted form on the web server and store logs separately on the intranet
- Do not allow all administrative accounts that should exist but do not require on interactive machines on the intranet
- Use secure VPN networks such as OpenVPN while accessing multi-server platforms or accessing data from cross-server network models, which helps use one account for multiple server access
- Use password managers such as KeePass to maintain a proper password policy for multiple server users
- Enable the Separation of Duties (SoD) feature on the server config settings
- Force users to periodically change passwords for their accounts by creating a password expiry policy
- Enable the user account locking feature by setting a limit on the number of failed login attempts
- Implement 2FA or MFA as an additional layer of security for user accounts
- Use CAPTCHA challenges on login and registration pages to prevent automated bot attacks
- Use security questions with unpredictable answers as an additional authentication factor for account recovery
- Use strong, one-way hashing algorithms (bcrypt, scrypt, Argon2) to securely store passwords
- Design secure account recovery processes that verify a user's identity without exposing the account to takeover risks

### Countermeasures: files and directories

- Eliminate unnecessary files within jar files
- Eliminate sensitive configuration information within the byte code
- Avoid mapping virtual directories between different servers or over a network
- Monitor and check all network services logs, website access logs, database server logs (e.g., Microsoft SQL Server, MySQL, Oracle), and OS logs frequently
- Disable the serving of directory listings
- Eliminate non-web files such as archive files, backup files, text files, and header/include files

### How to defend against web server attacks

**Ports**

Monitor all ports on the web server regularly to prevent unnecessary traffic toward the target web server. If traffic is not monitored, the target web server will be vulnerable to malware attacks. Do not allow public access to port 80 for HTTP or to port 443 for HTTPS; traffic to these ports should be limited. In general, all insecure traffic should be encrypted or redirected to secure the web server.

Attackers attempt to hide their identity by processing the security log file, either using the "deny this IP address" rule or by creating a "trusted blacklist" command, the target system can defend against web server attacks.

**Server certificates**

Server certificates guarantee security and are signed by a trusted authority. However, an attacker may compromise certified servers using forged certificates to intercept secure communications by performing MITM attacks. There are various techniques to avoid such MITM attacks:

- Use file detail validation of certificates
- Use a novel protocol that does not depend on third parties for certificate validation
- Validate domains by directly and securely examine their certificates by using previously established user authentication credentials
- Use a robust cryptographic construction that enhances server identity validation and resolves the limitations of third-party solutions
- Ensure that the certificate data ranges are valid and that certificates are used for their intended purpose
- Ensure that the certificate has not been revoked and that the certificate is valid all the way to a trusted root authority

**Machine.config**

The machine.config file provides a mechanism of securing information by changing machine-level settings. It affects all other applications. The machine.config file includes performance settings for the .Net Framework, which affect the security and performed with the machine.config file:

- Ensure that protected resources are mapped to HttpForbiddenHandler and that unused HttpModules are removed
- Ensure that tracing is disabled `<trace enable="false"/>` and debug compiles are turned off
- Verify that ASP.NET errors are not reverted to the client
- Verify session state settings

**Code access security**

The following measures can be adopted to ensure code access security:

- Implement secure coding practices to avoid source-code disclosure and improper input validation attacks
- Restrict code access security policy settings to ensure that there are no permissions available/downloaded from the internet or intranet
- Configure IIS to reject URLs with "../" to prevent path traversal, lockdown system to execute code downloaded from the internet/intranet
- If targets do not implement code access security in their web servers, there is a possibility of execution of malicious code

**The following are some other measures to defend against web server attacks:**

- Apply restricted ACLs and block remote registry administration
- Secure the SAM (stand-alone servers only)
- Ensure that security-related settings are configured appropriately and that access to the metabase file is restricted with hardcoded NTFS permissions
- Remove unnecessary Internet Server Application Programming Interface (ISAPI) filters from the web server
- Remove all unnecessary file shares, including the default administration shares, if they are not required
- Secure the shares with restricted NTFS permissions
- Relocate sites and virtual directories to non-system partitions and use ISAPI filters for optional file extensions to avoid permissions to run files
- Remove all unnecessary IIS script mappings for optional file extensions that handle these types of files
- Enable a minimum level of auditing on the web server and use NTFS permissions to protect log files
- Use a dedicated machine as a web server
- Create URL mappings to internal servers cautiously
- Do not install the IIS server on a domain controller

### How to defend against directory traversal attacks

**Server admin**

- Use the latest web server software
- Regularly update/patch the OS and web server
- Run a web vulnerability scanner

**Application developers**

- Restrict the web application's access to unique IPs
- Disallow CR (%0d) or LF (%0a) and LF (%0a or %0d) characters
- Comply with RFC 2616 specifications for HTTP/1.1
- Parse all user inputs and all forms of encoding before using them in HTTP headers

**Proxy servers**

- Avoid sharing incoming TCP connections among different clients
- Use different TCP connections with the proxy for different virtual hosts
- Implement "maintain request host header" correctly

### How to defend against HTTP response-splitting and web cache poisoning

While setting cookies, renew carriage returns (CRs) and linefeeds (LFs) before inserting data into an HTTP response header. The best practice is to use third-party products to test for the existence of security holes and defend against CRLF injection. Ensure that data applications are up to date.

### How to defend against DNS hijacking

The following techniques can be used to defend against DNS hijacking:

- Choose a registrar accredited by the Internet Corporation for Assigned Names and Numbers (ICANN) and encourage them to set REGISTRAR-LOCK on the domain name.
- Safeguard the registrant's account information.
- Include DNS hijacking in incident response and business continuity planning.
- Use DNS monitoring tools/services to monitor the IP address of the DNS server and set alerts.
- Avoid downloading audio and video codecs and other downloads from untrusted websites.
- Install an antivirus program and update it regularly.
- Change the default router password.
- Restrict zone transfers and use script blockers in the browser.
- **Domain Name System Security Extensions (DNSSEC)**: it adds an extra layer of security that prevents it from being hacked.
- Use strong password policies and user management: use of strong passwords further enhances account security.
- Better service-level agreements (SLAs) from DNS service providers: when signing up for DNS servers with DNS service providers, learn who to contact when an issue occurs, how to receive good-quality reception and support, and whether the DNS server's infrastructure is hardened against DDoS attacks.
- Configuring a master-slave DNS within your network: use a master-slave DNS and configure the master without internet access. Maintain two save servers so that even if an attacker hacks a slave, it will update only when it receives an update from the master.
- Constant monitoring of DNS servers: the constant monitoring of DNS servers ensures that a domain name returns the correct IP address.
- Ensure router safety: change the default username and password for the router firmware up-to-date for ensuring safety from new vulnerabilities.
- Use VPN service: establish virtual private network (VPN)-encrypted tunnels for secure private communication over the Internet. This feature protects against eavesdropping and unauthorized access.
- Use firewall protection services to safeguard the original DNS resolvers and filter out the rogue DNS resolver traffic.
- Maintain proper protection systems such as MFA and hardware security to ensure controlled access to the DNS server.
- Install script blocker extensions in the browser.
- Use only secured and reputed VPN networks instead of free VPN services, which can thereby reducing the risk of malicious track your activities and redirect them for future use.
- Use ACLs to restrict which can query DNS servers, thereby reducing the risk of malicious queries leading to hijacking.
- Enable DNS over HTTPS (DoH) or DNS over TLS (DoT) to encrypt DNS queries, preventing attackers from intercepting or redirecting them.
- Use geolocation verification to detect and alert unusual access patterns to DNS management interfaces.
- Implement strict access controls for DNS server management using multifactor authentication (MFA) and role-based access control (RBAC).
- Restrict access to DNS servers based on a predefined list of trusted IP addresses.
- Use DNS filtering services or secure DNS providers (such as Cloudflare and Google Public DNS) that offer built-in security against malicious domains.

---

## 11. Patch Management

Developers always attempt to find bugs in a web server and fix them. In the form of patches, which provide protection against web vulnerabilities. Unpatched or vulnerable web servers can create a security loophole in the web server. This section describes the role of patches, upgrades, and hotfixes in securing web servers, and guidance for choosing proper patches, upgrades, hotfixes, and their appropriate sources for secure patch management.

### Patches and hotfixes

A **patch** is a small piece of software designed to fix problems, security vulnerabilities, and bugs, as well as improve the usability or performance of a computer program or its supporting data. A **hotfix** is a package of software program that weakens or a software vulnerability is especially susceptible to malware attacks. Software vendors provide patches that prevent exploitations and reduce the probability of threats exploiting a specific vulnerability. Patches include fixes and updates for multiple known bugs or exploitable vulnerabilities. If an attacker is a publicly released update that is available for all customers. A system without a patch applied is much more vulnerable to attacks that regularly targeted patched system. An attacker can issue a vulnerability before it is fixed, then the system might be made available to malware efforts.

A hotfix is a package used to address a critical defect in a live environment and contains a fix for a single issue. It updates a specific, product, version. Hotfixes are updates that fix the specific customer issue and are not always distributed outside the customer organization. Vendors update users about the latest hotfixes through their official website. It updates users on the latest hotfixes through specific hotfixes or service packs. Vendors occasionally deliver hotfixes as a set of fixes called a combined hotfix or service pack.

### What is patch management?

**Patch management** is an area of systems management that involves acquiring, testing, and installing multiple patches (code changes) to an administered computer system. Patch management is a method of defense against software vulnerabilities that cause security weaknesses and corrupt data. It is a process of scanning for network vulnerabilities, detecting missed security patches and hotfixes, and then deploying the relevant patches as soon as they are available to secure the network. It involves the following tasks:

- Choosing, verifying, testing, and applying patches
- Updating previously applied patches with current software
- Listing patches applied previously to the current software
- Recording repositories or depots of patches for easy selection
- Assigning and deploying the applied patches

**An automated patch management process includes the following steps:**

- **Detect:** use tools to detect missing security patches.
- **Assess:** assess the issue(s) and its associated severity by mitigating the factors that may influence the decision.
- **Acquire:** download the patch for testing.
- **Test:** install the patch first on a test machine to verify the consequences of the update.
- **Deploy:** deploy the patch to computers and ensure that applications are not affected.
- **Maintain:** subscribe to receive notifications about vulnerabilities when they are reported.

### Installation of a patch

The installation of a patch entails the following tasks:

**Identifying appropriate sources for updates and patches**

It is important to identify appropriate sources for updates and patches. Patches and sources that are not installed from trusted sources can render the target server even more vulnerable to attacks, instead of hardening its security. Thus, the selection of appropriate sources for updates and patches plays a vital role in securing web servers.

The following are some methods for identifying appropriate sources for updates and patches:

- Create a patch management plan that fits the operational environment and business objectives
- Find appropriate updates and patches on the home sites of the applications or OS vendors
- The recommended method of tracking issues relevant to proactive patching is to register to the home sites to receive alerts

**Installation of a patch**

Users can access and install security patches via the World Wide Web. Patches can be installed in two ways:

- **Manual installation:** in this method, the user downloads the patch from the vendor and installs it.
- **Automatic installation:** in this method, applications use an auto-update feature to update themselves.

**Implementation and verification of a security patch or upgrade**

- Before installing any patch, verify the source.
- Use a proper patch management program to validate file versions and checksums before deploying security patches.
- The patch management tool must be able to monitor the patched systems.
- The patch management team should check for updates and patches regularly.

### Patch management best practices

- Define roles, responsibilities, and procedures for patch management, including timelines for applying patches and handling emergencies
- Develop a comprehensive policy outlining procedures for evaluating, testing, approving, and deploying patches
- Outline systems, applications, and devices, including servers, workstations, and networking equipment, require patching
- Maintain an updated inventory of all hardware and software assets to ensure that no device or application is overlooked during the patching process
- Access and prioritize patches based on the severity of the vulnerabilities they address
- Group assets by criticality, application type, or other criteria for prioritizing patching efforts
- Use tools to automate the discovery of applicable patches in the systems and ensure timely updates
- Implement a testing process to verify that patches do not cause issues in existing systems
- Leverage patch management software to streamline the patching process, from discovery to deployment
- Create and follow a regular schedule for patching to ensure updates are applied in a timely manner
- Create a procedure for fast-tracking the deployment of patches for critical vulnerabilities that are being actively exploited
- Stay informed about new vulnerabilities and available patches by subscribing to security advisories and feeds
- Limit access to patch management tools and systems to authorized personnel
- Ensure that systems are backed up before applying patches to facilitate recovery in case of issues
- Ensure that patch management is part of standard IT operations
- Verify that patches have been successfully applied after deployment and are functioning as intended
- Use tools or systems to track patch status across all assets are appropriately patched
- Regularly perform vulnerability scanning to identify unpatched vulnerabilities and verify patch effectiveness
- Protect the patch management system itself against vulnerabilities to prevent compromise
- Regularly review and refine patch management processes to improve efficiency
- Include third-party applications patches in the organization's patch management strategy
- Have a plan for quickly rolling back patches in case they cause unforeseen issues
- Use a controlled test environment to verify patches before deploying them to production systems
- Ensure patches do not cause compatibility issues with existing applications and configurations
- Implement scheduled patching to minimize disruption and align with maintenance windows

### Patch management tools

| Tool | Notes |
|---|---|
| **GFI LanGuard** | Patch management software that scans the user's network automatically, detects, installs, and manages security and non-security patches across Microsoft, MAC OS X, and Linux operating systems. It supports many third-party applications; it allows auto-download of missing patches as well as patch rollback, resulting in a consistently configured environment that is protected from threats and vulnerabilities. |
| **Symantec Client Management Suite, SolarWinds Patch Manager, Kaseya Patch Management, Ivanti Patch for Endpoint Manager, software vulnerability manager (Flexera)** | Additional patch management tools. |

---

## 12. Quick Recall Cheat Sheet

| Concept | Remember |
|---|---|
| Web server components | Document root · Server root (`conf`/`logs`/`cgi-bin`) · Virtual document tree · Virtual hosting (name/IP/port-based) · Web proxy |
| Three big server platforms | **Apache** (mod_ssl/mod_auth/mod_proxy/mod_rewrite) · **IIS** (HTTP.sys kernel mode + WAS/W3WP user mode) · **Nginx** (master process + worker processes + proxy/cache) |
| Attack methodology | Info gathering → Footprinting/banner grabbing → Website mirroring → robots.txt mining → Vulnerability scanning → Session hijacking → Password hacking |
| Bandwidth/volumetric detail | *(See Module 10 for DoS/DDoS specifics)* |
| DNS attacks on servers | DNS server hijacking (redirect to rogue DNS) vs DNS amplification (exploits recursive resolution) |
| Response-splitting vs cache poisoning | Response-splitting = inject headers to fake two responses; cache poisoning = swap cached content with malicious content |
| Brute-force tools | Hydra (FTP/SSH) · Ncrack · THC Hydra · Hashcat · Rainbow crack |
| Password attack types | Guessing · Dictionary · Brute-force · Hybrid |
| Footprinting tools | Netcat · Telnet · httprecon · Uniscan · Netcraft · ID Serve · Ghost Eye · Skipfish |
| Nmap NSE for web servers | `http-enum` · `http-userdir-enum` · `http-robots.txt` · `http-waf-detect`/`http-waf-fingerprint` · `http-trace` · `http-google-email` · `hostmap` |
| Directory brute force | Dirhunt · gobuster |
| Vulnerability scanners | Acunetix WVS · OpenVAS · Nikto2 · NginxPwner · Fortify WebInspect |
| Exploit lookup | Exploit-DB + `searchsploit` (can be chained from an Nmap XML scan) |
| Key countermeasure themes | Network segmentation (DMZ) · Patch management · Protocol/account hardening · File/directory hygiene · Certificate validation · DNSSEC |
| Patch management steps | Detect → Assess → Acquire → Test → Deploy → Maintain |
| Patch vs hotfix | Patch = general fix for a known bug/vulnerability; Hotfix = urgent fix for one specific critical issue in production |
