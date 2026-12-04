# CEH v13 - Module 04: Enumeration - Practice Questions

> Exam domain: 2. Reconnaissance Techniques (17%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M04-Q01.** Which protocol and port does SNMP use for queries?

- A) TCP 25
- B) UDP 161
- C) UDP 123
- D) TCP 389

**M04-Q02.** Which port range does NetBIOS use?

- A) 137 to 139
- B) 20 to 21
- C) 161 to 162
- D) 389 to 636

**M04-Q03.** Which Windows command displays NetBIOS name tables?

- A) tracert
- B) nslookup
- C) netstat -an
- D) nbtstat

**M04-Q04.** What are the default SNMP community strings?

- A) snmp and default
- B) public (read) and private (read/write)
- C) admin and root
- D) read and write

**M04-Q05.** What is the best SNMP enumeration countermeasure?

- A) Use the string 'public'
- B) Use SNMPv1 with default strings
- C) Use SNMPv3 and change community strings
- D) Open UDP 161 to the internet

**M04-Q06.** Which port does LDAP use (and LDAPS)?

- A) 110 (995 for POP3S)
- B) 25 (465 for SMTPS)
- C) 389 (636 for LDAPS)
- D) 53 (853 for DoT)

**M04-Q07.** Which SMTP command is used to check whether a user exists?

- A) QUIT
- B) HELO
- C) DATA
- D) VRFY

**M04-Q08.** Which port does NTP use?

- A) TCP 22
- B) UDP 123
- C) TCP 443
- D) UDP 69

**M04-Q09.** Which command lists the exported file systems of an NFS server?

- A) showmount -e
- B) nbtstat -A
- C) snmpwalk
- D) dig axfr

**M04-Q10.** Which DNS operation, over TCP port 53, copies an entire zone to the requester?

- A) Reverse lookup
- B) Dynamic update
- C) AXFR zone transfer
- D) Recursive query

**M04-Q11.** Which port does SMB use over TCP?

- A) 139
- B) 137
- C) 161
- D) 445

**M04-Q12.** Which tool and port are associated with IKE/IPsec VPN enumeration?

- A) showmount on TCP 2049
- B) ike-scan on UDP 500
- C) svmap on UDP 5060
- D) snmpwalk on UDP 161

**M04-Q13.** Which port is used by the Microsoft RPC endpoint mapper?

- A) 135
- B) 443
- C) 514
- D) 111 (UDP)

**M04-Q14.** Which tool walks the SNMP MIB tree to extract device information?

- A) ntpq
- B) smtp-user-enum
- C) snmpwalk
- D) ldapsearch

**M04-Q15.** Which measure helps prevent LDAP enumeration?

- A) Disable anonymous bind and use SSL/TLS
- B) Publish the base DN
- C) Allow null sessions
- D) Use clear-text binds


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M04-Q01 | **B** | SNMP agents listen on UDP 161; traps use UDP 162. |
| M04-Q02 | **A** | NetBIOS name service 137, datagram 138, session 139. |
| M04-Q03 | **D** | nbtstat -a and -A show the NetBIOS name table of a remote host. |
| M04-Q04 | **B** | Attackers try default community strings during SNMP enumeration. |
| M04-Q05 | **C** | SNMPv3 adds authentication and encryption. |
| M04-Q06 | **C** | LDAP uses TCP/UDP 389; LDAP over SSL uses 636. |
| M04-Q07 | **D** | VRFY, EXPN and RCPT TO can be abused for user enumeration. |
| M04-Q08 | **B** | NTP uses UDP 123; ntpdate, ntptrace, ntpdc and ntpq are related tools. |
| M04-Q09 | **A** | NFS uses port 2049; showmount -e reveals exports. |
| M04-Q10 | **C** | Zone transfers should be limited to authorized secondary servers. |
| M04-Q11 | **D** | SMB over TCP uses 445 (NetBIOS session 139 is the older transport). |
| M04-Q12 | **B** | IKE runs on UDP 500; ike-scan fingerprints VPN gateways. |
| M04-Q13 | **A** | TCP 135 is the Windows RPC endpoint mapper; Linux portmapper uses 111. |
| M04-Q14 | **C** | snmpwalk queries a series of OIDs from an SNMP agent. |
| M04-Q15 | **A** | Restricting anonymous access and encrypting LDAP limits enumeration. |
