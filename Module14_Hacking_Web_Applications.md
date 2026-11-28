# CEH Module 14 — Hacking Web Applications

*Study summary of the EC-Council official curriculum (261 slides). The source was image-only and read via OCR, so some details may be imperfect. Verify critical items against the original.*

---

## 1. Web Application Concepts

**Web application:** a dynamic web page that lets users communicate with servers through server-side scripts (search, email, shopping, banking, social media).
**Common web servers:** Microsoft IIS, Apache HTTP Server, LiteSpeed, H2O, Cherokee.

### How a request is processed
1. The user enters a URL in the browser, and the request goes to the web server.
2. The server checks the **file extension**:
   - `.html` / `.htm` → the web server returns the file directly.
   - `.php` / `.asp` / `.jsp` / etc. → the request is passed to the **web application server**.
3. The application server queries the **database** (read or update).
4. The result goes back through the web server to the browser.

### Three-tier architecture
| Layer | Role |
|---|---|
| **Client / presentation layer** | Browsers and devices (laptops, phones) that send requests and show responses |
| **Business logic layer** | Two parts: the *web-server logic layer* (firewall, HTTP request parser, proxy/cache, authentication handler, resource handler) and the *business logic layer* (application code, e.g. .NET, Java) |
| **Database layer** | Stores and retrieves data; the application connects with credentials/connection strings |

### Web services
- Software deployed over the internet that uses standard messaging (e.g. **SOAP**) so different platforms can interoperate.
- Integrates with **SOAP, UDDI, WSDL, REST**.
- Three roles: **service provider**, **service requester**, **service registry**.
- Three operations: **publish, find, bind**.

### Attack surface across the layers
Attackers can target any of the seven levels: business logic (input validation attacks such as XSS), third-party components (e.g. payment gateways), web server, database, client/browser, network, and the supporting infrastructure.

---

## 2. Web Application Threats (OWASP Top 10, 2021)

| # | Category | Key idea / related attacks |
|---|---|---|
| **A01** | **Broken Access Control** | Users act outside their permissions: parameter tampering, **forced browsing**, privilege escalation, **IDOR** (changing a unique ID to reach another user's data), editing JWTs or cookies, missing access controls on PUT/POST/DELETE, CORS misconfiguration |
| **A02** | **Cryptographic Failures / Sensitive Data Exposure** | Weak or missing encryption or hashing of passwords, card numbers, SSNs |
| **A03** | **Injection** | Untrusted data sent to an interpreter: **SQL, command, LDAP, XPath, SMTP, NoSQL injection**, **XSS** |
| **A04** | **Insecure Design** | Design flaws: business logic bypass, web-based **timing attacks** |
| **A05** | **Security Misconfiguration** | Default settings, verbose errors, unneeded services, directory listing |
| **A06** | **Vulnerable and Outdated Components** | Unpatched libraries, frameworks, and servers; unknown component versions; no regular vulnerability scanning |
| **A07** | **Identification and Authentication Failures** | Brute force, credential stuffing, password spraying, weak session management, exposed session IDs |
| **A08** | **Software and Data Integrity Failures** | **Insecure deserialization**, unverified updates and CI/CD pipelines, supply-chain issues |
| **A09** | **Security Logging and Monitoring Failures** | Insufficient logs and alerts, local-only log storage, weak alerting on failed logins |
| **A10** | **Server-Side Request Forgery (SSRF)** | The server fetches a user-supplied URL without validation, which can reach internal systems even behind a firewall |

---

## 3. Web Application Attacks (Concepts)

### Input / injection-type attacks
- **SQL injection** — malicious SQL reaches the database through unvalidated input.
- **Command injection** — the application passes unvalidated input to an OS shell.
- **LDAP / XPath / SMTP injection** — the same idea against other interpreters.
- **File injection** — **LFI** (Local File Inclusion) and **RFI** (Remote File Inclusion): the app includes a local or remote file chosen by the attacker.
- **Server-side template injection (SSTI)**, **Log injection**, **CRLF injection** (null bytes and newline characters used to forge log entries or split HTTP responses).
- **HTML embedding** — injecting HTML into a page, used for defacement.
- **Directory traversal** (`../` sequences) — escape the web root to read arbitrary files.
- **Buffer overflow** — oversized input overruns memory.

### Cross-Site Scripting (XSS)
- **Reflected** (non-persistent): the payload comes in a crafted link and is bounced back in the response.
- **Stored** (persistent): the payload is saved on the server (e.g. a blog comment) and runs for every visitor.
- **DOM-based**: the vulnerability is in client-side JavaScript.
- **Filter evasion**: encoding characters and manipulating tags to get past XSS filters.
- Typical impact: cookie theft and session hijacking.

### Request and session attacks
- **Cross-Site Request Forgery (CSRF)** — a logged-in victim's browser is tricked into sending an unintended authenticated request. It abuses the site's trust in the user's browser. Related: **clickjacking** (overlay on a transparent page).
- **Cookie / session attacks** — cookie poisoning, **session fixation**, session hijacking (sniffing or guessing a session ID), **pass-the-cookie** (reusing a stolen session cookie to skip authentication), and same-site attacks via forgotten or misconfigured subdomains.
- **Parameter / form tampering** — changing values exchanged between client and server (prices, quantities, permissions) that sit in cookies, hidden fields, or query strings.
- **Hidden field manipulation** — editing hidden form fields that the developer treated as secure.
- **Unvalidated redirects and forwards** — the app redirects users to attacker-chosen URLs (used for phishing).
- **Improper error handling** — verbose errors leak stack traces and internal details.
- **Same-site / DNS rebinding / H2C smuggling** — abuse of trust relationships and network boundaries.
- **Magecart attacks** — skimming code injected into e-commerce checkout pages.
- **JavaScript hijacking (JSON hijacking)** — stealing JSON data from a victim's session.
- **Web-based timing attacks** — inferring secrets from response times.
- **Business logic bypass** — abusing the intended workflow rather than a technical bug.

### Other
- **Insecure deserialization** — untrusted serialized objects are processed by the application.
- **Web service attacks** — **SOAP injection**, XML injection, **WSDL probing** (WSDL files reveal ports and operations), and DoS by flooding the service.
- **DoS / DDoS** against the application layer.

---

## 4. Web Application Hacking Methodology

The module presents a step-by-step approach used by attackers (and by ethical hackers assessing their own organization):

### Step 1: Footprint the web infrastructure
- **Server discovery**: Whois lookup, DNS records (`dig`, `host`), port scanning (Nmap, NetScanTools Pro).
- **Service discovery**: identify the services running on the open ports.
- **Server identification / banner grabbing**: find the server make and version.
- **Hidden content discovery**: web spidering, user-directed spidering (Burp Suite, WebScarab), and directory brute-forcing (**Gobuster**, wfuzz).
- **WAF detection**: **WAFW00F**, WhatWaf, and similar tools.
- **Load balancer detection**: `dig`, `lbd`, and identifying the real IPs behind the load balancer.
- **Technology identification**: BuiltWith, HTTP headers, `httprint` and similar fingerprinting tools.
- **Website mirroring**: **HTTrack**, wget (copy the site for offline analysis).
- **Wordlist gathering**: collect words from the target site (**CeWL**) for later password attacks.
- **Monitoring pages for changes** and extracting contact information.
- **SSL/TLS certificate examination**.
- Several slides show how AI-assisted tools can automate footprinting and scanning.

### Step 2: Analyze the web application
- Identify entry points: URL structure, query strings, POST data, HTTP headers, cookies.
- Identify server-side technologies from file extensions (`.php`, `.asp`, `.jsp`), session tokens, and error messages.
- Map the application's functionality and attack surface.

### Step 3: Bypass client-side controls
- Controls such as **hidden form fields, client-side validation, and browser extensions** can be manipulated because they run in the user's browser.
- Related attacks: XSS, CSRF, parameter tampering, and local/session storage manipulation.
- Attacking browser extensions.

### Step 4: Attack authentication mechanisms
- **Username enumeration**: verbose failure messages ("account not found" vs. "incorrect password") and predictable username patterns.
- **Password attacks**: dictionary, brute-force, and password spraying (Burp Suite, Hydra).
- **Password reset attacks**: reset-poisoning, weak recovery questions.
- **Cookie exploitation** and "Remember me" abuse.
- **Weak implementation**: weak encryption of stored credentials, poor design of authentication flow.
- **SAML** attacks (e.g. SAML Raider) and **session attacks**: token prediction and session hijacking.

### Step 5: Attack authorization and access controls
- Parameter-based, **Referer-based**, and HTTP-header-based access control.
- Privilege escalation and weak encoding of session or role data.
- Insecure access control methods.

### Step 6: Attack session management
- Session token prediction, token tampering, token sniffing, and fixation.
- **Weak encoding** of token data (e.g. hex-encoded values are not encryption).

### Step 7: Attack the data layer, input handling, and logic
- **Injection / input validation attacks**, **SQL injection**, **LFI**.
- **Application logic flaws**.
- **Database connectivity attacks**: connection-string attacks, connection-pool DoS.

### Step 8: Attack web services and clients
- Web service probing and SOAP injection.
- Client-side attacks on the user's browser.

### Step 9: Automate attacks
- Custom Bash and Python scripts for footprinting and vulnerability scanning.

---

## 5. Web API and Webhooks

### Basics
- **Web API:** an interface providing online services to client applications.
- **Webhooks:** event-driven HTTP callbacks ("reverse APIs"): a server pushes data to a URL when an event occurs.
- **API types:** **REST** (JSON/XML, uses HTTP methods GET/POST/PUT/DELETE) and **SOAP** (XML).
- **REST architectural constraints:** client-server, stateless, cacheable, uniform interface, layered system, code on demand.

### Common API vulnerabilities
- Weak or missing authentication and authorization
- Excessive data exposure and information disclosure
- **Broken Object Level Authorization (BOLA)** — changing object IDs to access other users' data
- Mass assignment
- Lack of resource and rate limiting
- Improper asset management (old versions still exposed)
- Injection and security misconfiguration
- Poor logging and monitoring
- Unpatched third-party and open-source components

### API attack process (conceptual)
1. Identify the target API and its security controls.
2. **Identify the attack surface**: endpoints, messages, parameters, metadata, **Swagger/OpenAPI definitions**.
3. Analyze requests and responses (Postman, ReqBin).
4. **Fuzz** parameters (Fuzzapi).
5. Test for broken authorization (ID/parameter changes), injection, and DoS.
6. Test **OAuth** flows: authorization-code and implicit grants, redirect-URI manipulation, scope escalation, and fake login links (phishing).

### API attack types
- **Reconnaissance** of API endpoints and documentation
- **Injection** (SQL, XML, command)
- **Parameter tampering**
- **DoS / DDoS** (flooding the API, often with bots)
- **Authorization attacks** (token theft, scope abuse)
- **Webhook attacks** (spoofed or tampered callbacks)

### REST API vulnerability scanning tools
Fuzzapi, Astra, Apigee-style testers, and similar.

### API and webhook security best practices
- Strong authentication and authorization (OAuth 2.0, tokens, API keys)
- **TLS** for all API traffic
- Rate limiting and throttling; limit resource usage (memory, CPU)
- Input validation and parameterized queries
- **Webhook signing** (verify the sender)
- Logging, monitoring, and packet-sniffer-based detection of information disclosure
- Keep an inventory of API versions and retire old ones

---

## 6. Countermeasures and Web Application Security Testing

### Security testing approaches
| Type | Description |
|---|---|
| **SAST** (Static) | Analyzes source code without running it. Finds flaws early in development (AI-powered SAST tools are mentioned) |
| **DAST** (Dynamic) | Tests the running application in a black-box way. Uses **fuzzing**. Tools: Invicti, Acunetix, HCL AppScan, OpenText Fortify WebInspect, StackHawk |
| **IAST** (Interactive) | Combines the two using instrumentation inside the running app |
| **Fuzz testing** | Throws large amounts of random or unexpected input at the app to expose errors and loopholes (tools such as wfuzz) |
| **WAFs** | Filter and monitor HTTP traffic in front of the app |

### Countermeasures by threat
- **Injection (SQL / command / LDAP / XPath):**
  - Use **parameterized queries / prepared statements**.
  - Use typesafe variables and stored procedures where appropriate.
  - Apply **least privilege** to database accounts and OS command execution.
  - Avoid calling OS commands from the application where possible.
  - Configure LDAP with bind authentication.
  - Use input validation with **whitelisting** (allow-lists over block-lists).
  - Move extended stored procedures to an isolated server.
- **XSS:**
  - **Output encoding** (HTML encoding, hex encoding, URL encoding).
  - **Content Security Policy (CSP)** headers.
  - Limit input field sizes.
  - Use template engines that auto-escape input.
- **CSRF:** anti-CSRF tokens, re-authentication for sensitive actions, SameSite cookies.
- **SSRF:** URL **whitelisting** (allow only approved destinations), validate and sanitize user-supplied URLs, block access to internal addresses.
- **Log injection:** use structured formats such as JSON or XML for logging, and sanitize CR/LF and null characters.
- **Template / HTML injection:** use template engines that escape input automatically; use predefined payloads and built-in template expressions when testing.
- **Broken access control:**
  - Perform access checks server-side before redirecting or serving content.
  - Avoid predictable IDs.
  - Provide session timeouts and invalidate tokens on the server at logout.
  - Limit file permissions and review roles regularly.
  - Enforce least privilege.
  - Avoid client-side caching of sensitive data.
- **Cryptographic failures:**
  - Never use weak algorithms.
  - Generate keys offline and store them securely.
  - Hash passwords with strong one-way algorithms such as **bcrypt, scrypt, or Argon2**.
  - Encrypt sensitive data in transit and at rest.
- **Authentication and session:** MFA, account lockout and rate limiting, generic error messages (no username enumeration), secure password-reset flows, session regeneration after login.
- **Outdated components:** inventory components, patch promptly, and run regular vulnerability scans.
- **Logging and monitoring:** centralize logs, alert on suspicious activity, test the incident response process.

---

## 7. Exam Quick-Recall

- **OWASP Top 10 (2021) order:** Broken Access Control, Cryptographic Failures, Injection, Insecure Design, Security Misconfiguration, Vulnerable/Outdated Components, Identification and Authentication Failures, Software/Data Integrity Failures, Logging/Monitoring Failures, SSRF.
- **Three-tier architecture:** presentation, logic, database.
- **Web service roles:** provider, requester, registry; operations: publish, find, bind.
- **XSS types:** reflected, stored, DOM-based. **CSRF** = abuses the trust a site has in the browser; **XSS** = abuses the trust a user has in the site.
- **Pass-the-cookie** skips authentication by reusing a session cookie.
- **LFI vs RFI:** local file vs. remote file inclusion. **Directory traversal** uses `../`.
- **Footprinting tools:** Nmap (ports), WAFW00F (WAF), HTTrack/wget (mirroring), Gobuster/wfuzz (directories), CeWL (wordlists), Burp Suite/WebScarab (spidering and proxy), Whois and `dig` (DNS/ownership).
- **Parameter tampering tools:** WebScarab, WebSploit.
- **Best defense against SQLi:** parameterized queries. **Against XSS:** output encoding and CSP. **Against SSRF:** URL whitelisting.
- **Password hashing:** bcrypt, scrypt, Argon2.
- **API risks:** BOLA, excessive data exposure, no rate limiting. **Webhooks:** sign and verify.
- **DAST** tests a running app (black-box, fuzzing); **SAST** analyzes source code.
