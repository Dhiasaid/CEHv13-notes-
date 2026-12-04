# CEH v13 - Module 14: Hacking Web Applications - Practice Questions

> Exam domain: 5. Web Application Hacking (14%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M14-Q01.** What are the three tiers of a typical web application architecture?

- A) Front end, firewall and storage
- B) Presentation, business logic and database
- C) Network, transport and application
- D) Client, proxy and CDN

**M14-Q02.** Which risk is ranked A01 in the OWASP Top 10 (2021)?

- A) Injection
- B) Insecure design
- C) Broken access control
- D) Cryptographic failures

**M14-Q03.** Which OWASP category includes SQL, command and LDAP injection?

- A) A03 Injection
- B) A01 Broken access control
- C) A10 SSRF
- D) A05 Security misconfiguration

**M14-Q04.** Which XSS type stores the payload on the server and affects every visitor?

- A) Stored XSS
- B) Reflected XSS
- C) DOM-based XSS
- D) Self XSS

**M14-Q05.** What does CSRF abuse?

- A) Open ports
- B) The user's trust in the site
- C) Weak TLS ciphers
- D) The site's trust in the authenticated user's browser

**M14-Q06.** What does SSRF let an attacker do?

- A) Overwrite the stack
- B) Make the server send requests to internal or arbitrary URLs
- C) Inject SQL commands
- D) Steal the user's cookies directly

**M14-Q07.** Changing an object ID in a URL to view another user's record is called what?

- A) Clickjacking
- B) Insecure direct object reference (IDOR)
- C) Session fixation
- D) Pharming

**M14-Q08.** What is pass-the-cookie?

- A) Reusing a stolen session cookie to bypass authentication
- B) Cracking a password hash
- C) Brute-forcing a PIN
- D) Poisoning DNS

**M14-Q09.** What is Remote File Inclusion (RFI)?

- A) The app includes and executes a file from a remote URL chosen by the attacker
- B) Uploading a file over FTP
- C) Reading a local file with ../
- D) Injecting SQL

**M14-Q10.** Which attack overlays a transparent page so users click something unintended?

- A) Pharming
- B) Tabnabbing
- C) Clickjacking
- D) Cache poisoning

**M14-Q11.** Modifying values such as price in a hidden form field is called what?

- A) Pharming
- B) Session riding
- C) SQL injection
- D) Hidden field manipulation (parameter tampering)

**M14-Q12.** Which tool detects and fingerprints web application firewalls?

- A) Gobuster
- B) HTTrack
- C) WAFW00F
- D) CeWL

**M14-Q13.** Which tool mirrors a website for offline analysis?

- A) wafw00f
- B) HTTrack
- C) Hydra
- D) macof

**M14-Q14.** Which tool builds a custom wordlist by spidering a target site?

- A) Shodan
- B) WAFW00F
- C) HTTrack
- D) CeWL

**M14-Q15.** Which defense best prevents stored and reflected XSS?

- A) Using HTTP only
- B) Disabling ICMP
- C) Output encoding and a Content Security Policy
- D) Longer passwords


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M14-Q01 | **B** | Each tier has its own attack surface. |
| M14-Q02 | **C** | Injection moved to A03. |
| M14-Q03 | **A** | Cross-site scripting is also grouped under injection in 2021. |
| M14-Q04 | **A** | Reflected XSS needs a crafted link. |
| M14-Q05 | **D** | XSS abuses the user's trust in the site; CSRF abuses the site's trust in the browser. |
| M14-Q06 | **B** | It can reach internal services and cloud metadata endpoints. |
| M14-Q07 | **B** | It is an access control failure. |
| M14-Q08 | **A** | It can even bypass MFA because the session is already authenticated. |
| M14-Q09 | **A** | LFI includes files from the local server. |
| M14-Q10 | **C** | X-Frame-Options and CSP frame-ancestors help prevent it. |
| M14-Q11 | **D** | Never trust client-side values. |
| M14-Q12 | **C** | It identifies which WAF is protecting a site. |
| M14-Q13 | **B** | wget can do the same. |
| M14-Q14 | **D** | The wordlist can later be used for password attacks. |
| M14-Q15 | **C** | Encode data for the context where it is displayed. |
