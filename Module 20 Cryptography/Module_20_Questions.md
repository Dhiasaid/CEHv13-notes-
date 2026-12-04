# CEH v13 - Module 20: Cryptography - Practice Questions

> Exam domain: 9. Cryptography (5%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M20-Q01.** What is the block size of AES?

- A) 64 bits
- B) 56 bits
- C) 256 bits
- D) 128 bits

**M20-Q02.** What is the effective key length of DES?

- A) 64 bits
- B) 128 bits
- C) 168 bits
- D) 56 bits

**M20-Q03.** Which known-plaintext attack explains why double DES is not much stronger than single DES?

- A) Meet-in-the-middle attack
- B) Birthday attack
- C) Rainbow table attack
- D) Side-channel attack

**M20-Q04.** Which hard problem is RSA based on?

- A) Elliptic curve addition
- B) Discrete logarithms
- C) Factoring the product of two large primes
- D) Hash collisions

**M20-Q05.** Which algorithm is used only for digital signatures?

- A) Diffie-Hellman
- B) RSA
- C) DSA
- D) AES

**M20-Q06.** What is Diffie-Hellman used for?

- A) Establishing a shared secret key over an insecure channel
- B) Encrypting files at rest
- C) Signing documents
- D) Hashing passwords

**M20-Q07.** What is the main advantage of ECC over RSA?

- A) Symmetric operation
- B) No need for keys
- C) Equivalent security with much smaller keys
- D) Faster hashing

**M20-Q08.** What is the output size of MD5 and SHA-1?

- A) MD5 160 bits, SHA-1 128 bits
- B) MD5 128 bits, SHA-1 160 bits
- C) Both 256 bits
- D) MD5 64 bits, SHA-1 128 bits

**M20-Q09.** What is HMAC?

- A) A message authentication code built from a hash function and a secret key
- B) A symmetric cipher mode
- C) A certificate format
- D) A public-key signature

**M20-Q10.** To create a digital signature, which key does the sender use?

- A) The receiver's public key
- B) A shared secret key
- C) The receiver's private key
- D) The sender's private key

**M20-Q11.** To send a confidential message using asymmetric encryption, which key encrypts it?

- A) The sender's public key
- B) The receiver's private key
- C) The sender's private key
- D) The receiver's public key

**M20-Q12.** In a PKI, which component verifies the identity of the requester before the CA issues a certificate?

- A) Validation Authority (VA)
- B) Registration Authority (RA)
- C) Certificate Revocation List
- D) Key escrow server

**M20-Q13.** How does PGP encrypt a message?

- A) The sender's private key encrypts the data
- B) A random session key encrypts the data, and the recipient's public key encrypts that session key
- C) A shared password encrypts the data only
- D) A CA encrypts the data

**M20-Q14.** What trust model does PGP use?

- A) Web of trust
- B) Single root of trust
- C) Kerberos realms
- D) Hierarchical CA model only

**M20-Q15.** Why is ECB mode considered weak?

- A) Identical plaintext blocks produce identical ciphertext blocks
- B) It is too slow
- C) It uses a counter
- D) It requires an IV

**M20-Q16.** Which defense best protects stored password hashes against rainbow table attacks?

- A) Shortening passwords
- B) Salting the hashes (and using key stretching such as bcrypt or PBKDF2)
- C) Using MD5 instead of SHA-1
- D) Encrypting with ECB

**M20-Q17.** The DROWN attack decrypts modern TLS sessions by abusing support for which protocol?

- A) IPsec
- B) SSH
- C) SSLv2
- D) TLS 1.3


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M20-Q01 | **D** | AES keys can be 128, 192 or 256 bits. |
| M20-Q02 | **D** | DES uses a 64-bit block and a 56-bit effective key. |
| M20-Q03 | **A** | 📌 It reduces the effort from 2^112 to roughly 2^57; that is why 3DES is used. |
| M20-Q04 | **C** | Diffie-Hellman and DSA rely on discrete logarithms. |
| M20-Q05 | **C** | RSA can also encrypt; Diffie-Hellman is for key exchange. |
| M20-Q06 | **A** | It has no built-in authentication, so it is vulnerable to MITM. |
| M20-Q07 | **C** | It suits mobile and IoT devices. |
| M20-Q08 | **B** | SHA-256 produces 256 bits. |
| M20-Q09 | **A** | It provides integrity and authentication. |
| M20-Q10 | **D** | The receiver verifies it with the sender's public key. |
| M20-Q11 | **D** | Only the receiver's private key can decrypt it. |
| M20-Q12 | **B** | The CA signs and issues the certificate. |
| M20-Q13 | **B** | It combines symmetric speed with asymmetric key exchange. |
| M20-Q14 | **A** | Users sign each other's keys; PKI uses a centralized CA hierarchy. |
| M20-Q15 | **A** | It leaks patterns. |
| M20-Q16 | **B** | A unique salt makes precomputed tables useless. |
| M20-Q17 | **C** | Disable SSLv2 everywhere, including servers that share keys. |
