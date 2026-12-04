# CEH v13 - Module 15: SQL Injection - Practice Questions

> Exam domain: 5. Web Application Hacking (14%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M15-Q01.** Where does the SQL injection vulnerability reside?

- A) In the web server software
- B) In the operating system
- C) In the web application that builds queries from unvalidated input
- D) In the database engine

**M15-Q02.** A UNION-based injection requires which condition?

- A) The site must use HTTPS
- B) The web server must be IIS
- C) The database must be Oracle
- D) The injected query must return the same number of columns with compatible types

**M15-Q03.** What does error-based SQL injection rely on?

- A) DNS requests
- B) Time delays
- C) Database error messages that reveal information
- D) Stored data being reused

**M15-Q04.** In Boolean-based blind SQL injection, what does the attacker observe?

- A) Database error text
- B) Differences between true and false responses
- C) File uploads
- D) DNS lookups

**M15-Q05.** Which function is used for time-based blind injection in Microsoft SQL Server?

- A) UTL_HTTP
- B) LOAD_FILE
- C) INTO OUTFILE
- D) WAITFOR DELAY

**M15-Q06.** Which injection type makes the database send results to a server the attacker controls over DNS or HTTP?

- A) Boolean blind
- B) Error-based
- C) Out-of-band
- D) In-band

**M15-Q07.** What is second-order SQL injection?

- A) Injecting twice in a row
- B) Malicious input is stored first and executed later by another query
- C) Injecting into HTTP headers only
- D) Injecting through DNS

**M15-Q08.** Which open-source tool automates SQL injection detection and exploitation?

- A) sqlmap
- B) Hydra
- C) Nikto
- D) Aircrack-ng

**M15-Q09.** What does the -- sequence do in SQL?

- A) Concatenates strings
- B) Ends the session
- C) Starts a subquery
- D) Starts a comment so the rest of the query is ignored

**M15-Q10.** Which MSSQL extended stored procedure lets attackers run operating system commands?

- A) sp_help
- B) xp_cmdshell
- C) sp_who
- D) xp_msver only

**M15-Q11.** What is the best primary defense against SQL injection?

- A) Parameterized queries (prepared statements)
- B) Using a longer table name
- C) Blacklisting the single quote
- D) Hiding error messages only

**M15-Q12.** Which validation approach is preferred for input?

- A) Whitelist (allow only known-good values)
- B) Blacklist known-bad values
- C) Client-side validation only
- D) No validation

**M15-Q13.** Which principle limits the damage if an injection succeeds?

- A) Sharing one admin account
- B) Enabling xp_cmdshell
- C) Least privilege for the application's database account
- D) Using sa or root

**M15-Q14.** Which MySQL functions read and write files on the server?

- A) UTL_HTTP and DBMS_ASSERT
- B) LOAD_FILE() and INTO OUTFILE
- C) CHAR() and CONCAT()
- D) WAITFOR and xp_cmdshell

**M15-Q15.** Which WAF evasion splits a payload across duplicate parameters?

- A) HTTP Parameter Pollution (HPP)
- B) ARP poisoning
- C) MAC flooding
- D) DHCP starvation


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M15-Q01 | **C** | The flaw is insecure query construction. |
| M15-Q02 | **D** | Attackers find the column count first. |
| M15-Q03 | **C** | Generic error pages are a key defense. |
| M15-Q04 | **B** | Data is extracted one bit or character at a time. |
| M15-Q05 | **D** | MySQL uses SLEEP or BENCHMARK. |
| M15-Q06 | **C** | It is useful when responses cannot be seen directly. |
| M15-Q07 | **B** | The vulnerable query is not the one that receives the input. |
| M15-Q08 | **A** | sqlmap supports many DBMSs and injection techniques. |
| M15-Q09 | **D** | Attackers use it to cut off the remainder of a query, such as a password check. |
| M15-Q10 | **B** | It should be disabled. |
| M15-Q11 | **A** | Input is treated as data, never as code. |
| M15-Q12 | **A** | Blacklists are easy to evade. |
| M15-Q13 | **C** | The account should have only the permissions it needs. |
| M15-Q14 | **B** | Writing a file into the web root can create a web shell. |
| M15-Q15 | **A** | The application concatenates what the WAF inspected separately. |
