# CEH Module 15 — SQL Injection

*Study summary of the EC-Council CEHv13 official curriculum (154 pages). The source was image-only and read via OCR, so some details may be imperfect. Verify critical items against the original.*

**Module objectives:** SQL injection concepts, types of SQL injection attacks, methodology, tools, IDS/firewall evasion techniques, countermeasures, and detection tools.

---

## 1. SQL Injection Concepts

### What is SQL injection?
- A technique that takes advantage of **un-sanitized input** to pass SQL commands through a web application to be executed by the backend database.
- It is a flaw in the **web application**, not in the database or the web server.
- SQL is the language used to talk to the database (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, etc.). Injection happens when user input is concatenated into a query so that it changes the query's logic.

### Why it matters (impact)
| Impact | Meaning |
|---|---|
| **Authentication / authorization bypass** | Logging in without valid credentials, or altering authorization data stored in the database |
| **Information disclosure** | Reading sensitive data (credentials, personal and financial records) |
| **Compromised data integrity** | Defacing pages, inserting malicious content, modifying database contents |
| **Compromised data availability** | Deleting data, logs, or audit information |
| **Remote code execution** | Compromising the host operating system |

### How a vulnerable query works
- The application builds a query string by **concatenating** user input (e.g. username and password) into the SQL text.
- Normal input just fills the placeholders. Crafted input changes the **structure** of the query.
- Classic examples:
  - An always-true condition (a **tautology**) makes the login check succeed.
  - The `--` sequence starts a **comment** in SQL and cuts off the rest of the query (such as the password check).
- **Code review / code analysis** is described as the most effective technique for finding these flaws.

### Server-side technologies
ASP.NET, PHP, Java, and similar technologies with database servers (MSSQL, MySQL, Oracle, PostgreSQL, etc.) are all exposed whenever input reaches a query unchecked.

---

## 2. Types of SQL Injection

### A. In-band SQL injection
The attacker uses the **same channel** to launch the attack and receive the results. It is the easiest and most common type.
- **Error-based:** the attacker deliberately causes database errors and reads the error messages for information (database name, table, column names). Also works through **stored procedure** injection when input is not sanitized.
- **UNION-based:** the `UNION` operator joins a forged query to the original so the results of both are returned together. The attacker needs the **same number of columns and compatible data types** as the original query.
- **System-stored-procedure abuse** (e.g. `xp_cmdshell` in MSSQL).

### B. Blind / inferential SQL injection
Used when the application is vulnerable but **no useful error message or data is returned**. The attacker asks a series of **true/false questions** and watches the behavior. It is slow, because one bit or character is recovered at a time.
- **Boolean-based (content-based):** sends two statements (one true, one false) and compares the responses.
- **Time-based:** the query makes the database **delay** its response when a condition is true (e.g. `WAITFOR DELAY` in MSSQL, `SLEEP` / `BENCHMARK` in MySQL).
- **Heavy query:** causes a delay without using delay functions, by running a very expensive query (e.g. multiple joins over system tables).
- **Double-blind:** no direct feedback at all, so the attacker relies on indirect signals such as response time or side effects.
- **Regular-expression-based extraction:** uses pattern matching to narrow down character values.

### C. Out-of-band (OOB) SQL injection
- Uses **DBMS functions** to make the database open a **separate connection** (HTTP or DNS request) to a server the attacker controls, carrying the query results.
- Useful when blind techniques are too slow or the app gives no usable response. Each DBMS has its own functions (e.g. Oracle `UTL_HTTP`).
- **DNS exfiltration** is a form of this: data (such as a password hash) is embedded in a DNS lookup. It works even when the firewall blocks direct outbound connections, because DNS is typically allowed.

### D. Second-order SQL injection
1. The attacker submits crafted input, and the application **stores** it in the database.
2. A **later, different request** uses that stored value in another SQL query without validating it.
3. The injected SQL then executes.
- Hard to find, because the vulnerable query is not the one receiving the input.

### E. NoSQL injection (also mentioned)
- Applies to databases such as **MongoDB**.
- Attackers manipulate query operators (such as "not equal") or inject JavaScript through operations like `$where`, to bypass authentication or read data.

---

## 3. SQL Injection Methodology

The module defines three phases:

1. **Information gathering and SQL injection vulnerability detection**
2. **Launching SQL injection attacks**
3. **Compromising the entire network (advanced SQL injection)**

### Phase 1: Information gathering and detection
- **Identify data entry paths:** analyze GET and POST requests to find all input fields, **hidden fields**, **cookies**, headers, and URL parameters. Tools: **Burp Suite**, **Tamper Dev** (browser extension).
- **Extract information through error messages:**
  - Error messages reveal the **OS, DB type and version, privilege level, and query structure**.
  - **Parameter tampering** triggers errors. **ODBC errors** can reveal the DB engine.
  - Different error types guide which technique to use.
- **Test for SQL injection:** send special characters (single quote, double quote, comment characters, semicolons) and always-true / always-false conditions. Look for errors, behavior changes, or differences in output.
- **Additional detection methods:**
  - **Function testing:** database-specific functions to fingerprint the DBMS.
  - **Fuzz testing:** sends massive amounts of random or unexpected input and watches the output (tools: BeSTORM, Burp Suite, AppScan, Defensics, SnapFuzz).
  - **Black-box pen testing:** no knowledge of the system. Send single quotes, double quotes, and `]` to check for unsanitized input; long strings to find buffer overruns and truncation.
  - **Source code review** (white box): **static** analysis (no execution) and **dynamic** analysis (at runtime). Tools: Veracode, SonarQube, PVS-Studio, Coverity Scan, Parasoft Jtest, CAST AIP, Klocwork.

### Phase 2: Launching attacks
- **Error-based extraction** of database names, table names, and columns, one at a time.
- **Stored-procedure injection** (error-based via procedures).
- **UNION-based extraction** (after finding the right number of columns).
- **Blind extraction** (Boolean, time-based) of the DB user, database name, tables, columns, and field values, character by character.
- **Regular-expression-based extraction**, **double-blind**, **out-of-band**, and **second-order** attacks.
- **Bypassing firewalls / WAFs** (see Section 4).

### Phase 3: Advanced SQL injection (network compromise)
- **Enumerate** databases, tables, and columns; identify the **privilege level** of the current user.
  - Default admin accounts: `sa`, `system`, `sys`, `dba`, `admin`, `root`.
  - **`dbo`** has implied permissions to perform all activities in the database; objects created by sysadmin members belong to `dbo`.
  - System catalogs differ per DBMS (e.g. `sysobjects` / `syscolumns` in MSSQL, `all_tab_columns` in Oracle, `information_schema` in MySQL).
- **Advanced enumeration:** list all databases on the server, their file locations, tables and columns in one query.
- **Grab credentials:** user-defined tables; **SQL Server password hashes** (e.g. from `sys.syslogins`), then crack them offline.
- **Transfer the database** to the attacker's machine (linking the SQL server back to the attacker).
- **Interact with the operating system:**
  - Run commands: MSSQL **`xp_cmdshell`**; MySQL user-defined functions (e.g. `sys_exec`, `sys_eval`).
  - Read and write files: MySQL **`LOAD_FILE()`** (read) and **`INTO OUTFILE`** (write). Writing a web-accessible file can create a **web shell**.
- **Network reconnaissance using SQL injection:** check connectivity, reverse DNS lookups, port scanning from the DB server, and finding admin pages and login pages through Google dorks (`inurl:` operators).
- **PL/SQL exploitation:** Oracle PL/SQL is vulnerable like other stored procedures. Related techniques: **exploitation by truncation** and **in-line comments** to cut off parts of the statement.
- **Creating backdoors:**
  - **OS shell** (writing a web shell through the DB).
  - **Database backdoor** using **triggers** (e.g. a trigger that changes data automatically).
- **Using HTTP headers** (e.g. `X-Forwarded-For`, `User-Agent`, `Host`) as injection points when the application logs or uses them in queries.

---

## 4. SQL Injection Tools

| Tool | Notes |
|---|---|
| **sqlmap** | Open-source; automates detection and exploitation. Supports many DBMSs and all main techniques (boolean, error, time-based, UNION, stacked, out-of-band). Can enumerate users, hashes, privileges, roles, databases, tables, columns |
| **Mole** | Exploitation tool that works from just a vulnerable URL and a valid string. Supports MySQL, PostgreSQL, SQL Server, Oracle |
| **jSQL Injection** | Java-based |
| **NoSQLMap** | For NoSQL databases |
| **Havij** | Automated GUI tool |
| **blind_sql_bitshifting** | Blind extraction helper |
| **Burp Suite** | Intercepting proxy for finding and testing |

- The module also shows **AI-assisted** use of sqlmap to discover vulnerabilities and test **Boolean-, error-, time-, and UNION-based** injection.

---

## 5. Evasion Techniques (against IDS/WAF)

**Why they work:** firewalls and IDS rely on **signatures** (patterns or regular expressions that describe known attack strings). Evasion obscures the input so the signature does not match while the database still interprets it correctly.

| Technique | Idea |
|---|---|
| **In-line comments** | Comment sequences break up keywords so the filter does not match |
| **Char encoding** | Use `CHAR()` functions to build strings without quotes |
| **String concatenation / obfuscated code** | Split strings and rebuild them in the database |
| **Manipulating white spaces** | Replace spaces with tabs, comments, newlines, or other characters |
| **Hex encoding** | Represent keywords and strings as hexadecimal values |
| **URL encoding** | Encode characters as `%xx` |
| **Sophisticated matches** | Use alternative expressions and variables to avoid common patterns |
| **Null byte** | Insert null characters to terminate filter processing |
| **Case variation** | Mixed upper- and lowercase letters to defeat case-sensitive rules |
| **Declare variables** | Build the command in a variable and execute it |
| **IP fragmentation** | Split the payload across packets so signature matching fails |
| **Variations** | Equivalent always-true expressions that are not in the signature list |

### Bypassing WAFs and firewalls
- **Normalization method:** exploit differences between how the WAF and the application interpret input.
- **HTTP Parameter Pollution (HPP):** send the same parameter multiple times, or split the payload across parameters, so the application concatenates what the WAF inspects separately.
- **HPF (HTTP Parameter Fragmentation):** fragment the query across parameters, often along with HPP and `UNION`.
- **Blind SQL injection technique:** replace signature keywords with synonym functions.
- **Buffer overflow method:** crash or overload the firewall (many are written in C/C++) so it fails open. A 500 error suggests the WAF can be bypassed.
- **CRLF** injection.
- **JSON-based SQL injection:** hide the injection in JSON input, using JSON operators instead of the special characters the WAF looks for.

---

## 6. Countermeasures

### Secure development
- **Parameterized queries / prepared statements:** user input is treated strictly as **data**, never as executable code. This is the primary defense.
- **Type-safe SQL parameters** and **parameter collections:** enforce **type and length** checks.
- **Stored procedures** (used safely, without dynamic string concatenation inside them).
- **Never build SQL by concatenating user input.**
- **ORM frameworks** (Hibernate, Spring Data JPA) with built-in parameterization.
- **Input validation:**
  - **Whitelist (positive) validation:** accept only approved data types, ranges, sizes, and values. This is the preferred approach.
  - **Blacklist validation:** reject known-bad input. It is weaker and easy to evade.
  - Validate **server-side**, including data from untrusted sources.
  - Reject binary data, escape sequences, and comment characters.
- **Output encoding / escaping** (e.g. encode the single quote).
- **Avoid verbose error messages:** show generic errors to users and log the details server-side.
- **Do not store sensitive data in config files** such as `web.config` in plain text.

### Database and infrastructure
- **Least privilege:** the application's database account must not be an admin (`sa`, `dbo`, `root`); never run the DBMS as a privileged OS account.
- **Remove default accounts**; disable unneeded features such as **shell access** and `xp_cmdshell`.
- Use **views** to restrict access to base tables.
- Isolate the web server, patch regularly.
- Use **WAFs**, and **network, host, and application IDS/IPS**.
- Monitor SQL statements from database-connected applications.
- **PL/SQL (Oracle) defenses:** minimize user input in dynamic SQL, validate input, use **`DBMS_ASSERT`**, and use **bind parameters**.

### Testing
- Automated black-box injection testing, static source code analysis, and manual penetration tests.

---

## 7. Detecting SQL Injection Attacks

- **Signature-based detection:** IDS/IPS rules (e.g. **Snort**) that look for SQL meta-characters in requests, including their **hex equivalents**.
- **Regular expressions** for SQL meta-characters:
  - Single quote `'` and its hex form `%27`
  - Double dash `--`
  - Hash `#` as `%23`
  - Equals `=` as `%3D`
  - Semicolon `;` as `%3B`
  - Looking for these in combination with SQL keywords (`union`, `select`, `or`, etc.)
- Rules can be restricted to **established TCP connections** and specific **URI content** types.
- **Web server logs:** review `access.log` for suspicious requests (unusual characters, encoded strings, errors).
- **Detection tools:** **OWASP ZAP**, **Damn Small SQLi Scanner (DSSS)**, Ghauri, Burp Suite, HCL AppScan, Invicti, SQL Invader, Arachni, Qualys WAS, Fortify WebInspect, BeSECURE, SolarWinds Security Event Manager, sqlifinder, dotDefender, Wapiti, InsightAppSec, Acunetix, Detectify.

---

## 8. Exam Quick-Recall

- **SQL injection** is a flaw in the **web application**, not the DB or web server.
- **Three main types:** in-band, blind/inferential, out-of-band. In-band = error-based and UNION-based.
- **Blind:** boolean, time-based (`WAITFOR DELAY`, `SLEEP`, `BENCHMARK`), heavy query, double-blind.
- **UNION** needs the same column count and compatible data types.
- **Second-order** = stored first, executed later.
- **Out-of-band / DNS exfiltration** works when responses cannot be seen directly or outbound traffic is restricted.
- **`--`** is the SQL comment; **`xp_cmdshell`** runs OS commands in MSSQL; **`LOAD_FILE()`** and **`INTO OUTFILE`** read and write files in MySQL.
- **`dbo`** = database owner with full permissions; default admin accounts: `sa`, `sys`, `system`, `dba`, `admin`, `root`.
- **Methodology order:** information gathering and detection, launching attacks, advanced (network compromise).
- **Best defense:** parameterized queries / prepared statements, plus whitelist validation, least privilege, and generic errors.
- **Evasion:** encoding (hex, URL, char), comments, whitespace, case variation, null bytes, string concatenation, IP fragmentation, HPP, JSON-based, buffer overflow of the WAF.
- **Tools:** sqlmap (main), Mole, jSQL, NoSQLMap, Havij, Burp Suite, OWASP ZAP, DSSS.
