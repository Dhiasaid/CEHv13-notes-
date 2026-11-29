# CEH Module 20 — Cryptography

*Study summary of the EC-Council CEHv13 official curriculum (258 pages; the module content is roughly the first 147, the rest is glossary and references). The source was image-only and read via OCR, so some details may be imperfect. Verify critical items against the original.*

**Module objectives:** cryptography concepts and encryption algorithms, applications of cryptography (PKI, email, disk encryption, blockchain), cryptanalysis methods, cryptography attacks, and countermeasures.

---

## 1. Cryptography Concepts

### Basics
- **Cryptography** converts data into scrambled code (ciphertext) so it can be sent safely over private or public networks. It protects email, chat sessions, web transactions, personal and corporate data, and e-commerce.
- **Process:** **plaintext** → *encryption algorithm + key* → **ciphertext** → *decryption* → plaintext.
- **Goals (security properties):** confidentiality, integrity, authentication, non-repudiation.

### Two types of cryptography
| | **Symmetric (secret/shared/private key)** | **Asymmetric (public key)** |
|---|---|---|
| Keys | **Same key** for encryption and decryption | **Two different keys:** public key encrypts, private key decrypts |
| Speed | Fast; good for bulk data | Slower; used for key exchange, signatures |
| Weaknesses | **Key distribution problem**; gives no assurance of origin or authenticity because both sides share the same key; vulnerable to brute force/dictionary attacks | Vulnerable to **man-in-the-middle** if public keys are not authenticated; if the private key is lost, messages cannot be decrypted |
| How it works | Sender and receiver both hold the secret key | Sender uses the receiver's **public key**; only the receiver's **private key** can decrypt. The sender never shares a private key |

### Government Access to Keys (GAK)
A statutory obligation to disclose (or escrow) cryptographic keys to government agencies. Software companies would give copies of keys (or enough of them to crack the rest) to the government.

### Ciphers
- **Classical ciphers:** operate on letters (A–Z), usually by hand or simple devices; easily broken.
  - **Substitution cipher:** replaces units of plaintext with ciphertext by a regular system (examples: **Caesar/Beale, autokey, Gronsfeld, Hill**).
  - **Transposition cipher:** letters are **shifted/rearranged** to form the cryptogram.
- **Modern ciphers:**
  - *By key type:* **private-key (symmetric)** and **public-key (asymmetric)**.
  - *By input data:* **Block cipher** (fixed-size blocks) and **Stream cipher** (continuous stream of data, bit/byte at a time).

---

## 2. Encryption Algorithms

### Symmetric algorithms
| Algorithm | Type | Key size | Block size | Notes |
|---|---|---|---|---|
| **DES** | Block (Feistel) | **56-bit** effective (64-bit with parity) | 64 | Legacy; broken by brute force |
| **3DES** | Block | 112 or 168 | 64 | DES applied three times (**encrypt K1 → decrypt K2 → encrypt K3**); most secure with three independent keys; payment systems |
| **AES** | Block (Rijndael, NIST) | **128, 192, 256** | **128** | Current standard; replaced DES |
| **RC4** | **Stream** | 40–2048 (variable) | n/a | Used in WEP/WPA (TKIP), older SSL; byte-oriented, based on a random permutation |
| **RC5** | Block | up to 2040 | 32/64/128 (variable) | Variable rounds |
| **RC6** | Block | 128/192/256 | 128 | Derived from RC5; AES finalist; integer multiplication |
| **Blowfish** | Block | 32–448 | 64 | Designed to replace DES/IDEA; Feistel; by Bruce Schneier |
| **Twofish** | Block (Feistel) | up to 256 | 128 | AES finalist; designed by Schneier et al. |
| **Serpent** | Block | 128/192/256 | 128 | AES finalist, high security |
| **Camellia** | Block | 128/192/256 | 128 | Japanese standard |
| **CAST-128** | Block | 40–128 | 64 | Used in PGP/GPG |
| **TEA** | Block | 128 | 64 | Tiny Encryption Algorithm; lightweight |
| **GOST** | Block | 256 | 64 | Russian standard |
| **ChaCha20** | Stream | 256 | n/a | Modern, used in TLS |
| **IDEA, Skipjack, Threefish, and others** | | | | |

### Asymmetric algorithms
| Algorithm | Use | Notes |
|---|---|---|
| **RSA** | Encryption, digital signatures, key exchange | Rivest–Shamir–Adleman; based on factoring the product of **two large primes**; public key = (n, e), private key = d; also works for **signing** (sign with private, verify with public) |
| **DSA** (Digital Signature Algorithm) | **Digital signatures only** | Part of **DSS** (NIST); private key signs, public key verifies; based on discrete logarithms |
| **Diffie-Hellman (DH)** | **Key exchange** over an insecure channel | Parameters p (prime) and g (generator); published 1976; **no authentication**, so it is vulnerable to MITM |
| **ECC** (Elliptic Curve Cryptography) | Encryption, signatures, key exchange | Equivalent security with **much smaller keys** (e.g. ~160–223-bit ECC ≈ 1024-bit RSA; 384–511-bit ECC ≈ 7680-bit RSA); good for mobile and IoT |
| **ElGamal** | Encryption, key exchange | Discrete log based |
| **YAK** | Authenticated key exchange (AKE) | Public-key based; requires PKI |

### Message digest (one-way hash) functions
- A hash function produces a **fixed-size** digest from any input; it **cannot be reversed**; a 1-bit change in input changes about **50%** of output bits; it should be computationally infeasible to find **two inputs with the same digest** (collision resistance).
- Used for **integrity checking**, digital signatures, password storage.

| Hash | Digest size | Status |
|---|---|---|
| **MD2 / MD4** | 128-bit | Obsolete; MD4 collisions in a minute on a PC |
| **MD5** | **128-bit** (16 bytes) | Broken (collisions); still used for checksums |
| **SHA-0** | 160-bit | Obsolete |
| **SHA-1** | **160-bit** | Deprecated (collisions demonstrated) |
| **SHA-2** | 224, **256**, 384, **512** | Current standard |
| **SHA-3** (Keccak) | 224–512 | Newest NIST standard; sponge construction |
| **RIPEMD-160**, **Tiger**, **BLAKE2/BLAKE3**, **Whirlpool** | various | Alternatives |

- **HMAC (Hash-based Message Authentication Code):** a MAC that uses a **cryptographic key together with a hash function** (e.g. HMAC-SHA-256). It provides **integrity and authentication**; strength depends on the hash, key size, and output size. Two stages: an inner hash (inner key + message) and an outer hash (outer key + inner result).
- **Hash calculators:** HashMyFiles, QuickHash-GUI, and multilayer hashing tools such as **CyberChef**.

### Other encryption techniques
- **Hardware-based encryption:**
  - **TPM (Trusted Platform Module):** a crypto-processor chip on the motherboard that securely stores keys and performs cryptographic operations (used by BitLocker).
  - **HSM (Hardware Security Module):** external (network-attached) device for crypto-processing and key management (Thales Luna, nShield, Utimaco).
  - **USB/ hard-drive encryption**.
- **Quantum cryptography:** based on quantum mechanics; **Quantum Key Distribution (QKD)** sends keys as photons; any eavesdropping disturbs the photons and can be detected.
- **Homomorphic encryption:** allows computation on data **while it stays encrypted** (e.g. outsourcing to cloud services).
- **Lightweight cryptography:** low-power algorithms for RFID, sensors, and IoT.
- **Post-quantum cryptography:** algorithms designed to resist quantum computers.

### Block cipher modes of operation
| Mode | Notes |
|---|---|
| **ECB** (Electronic Codebook) | Each block encrypted independently; identical plaintext blocks give identical ciphertext blocks; **leaks patterns, not recommended** |
| **CBC** (Cipher Block Chaining) | Uses an **initialization vector (IV)**; each plaintext block is XORed with the previous ciphertext block before encryption; fixes ECB's pattern issue |
| **CFB** (Cipher Feedback) | Turns a block cipher into a stream-like cipher |
| **OFB** (Output Feedback) | Stream-like, keystream independent of data |
| **CTR** (Counter) | Encrypts a **counter** value and XORs with plaintext; parallelizable |
| **GCM/CCM** | Authenticated encryption |

### Authenticated encryption (AE)
Provides **confidentiality and integrity**; protects against chosen-ciphertext attacks by combining ciphertext with a **MAC**.
- **Encrypt-and-MAC (E&M):** MAC of plaintext, encrypt plaintext, send both.
- **MAC-then-Encrypt (MtE):** MAC the plaintext, attach it, encrypt both.
- **Encrypt-then-MAC (EtM):** encrypt first, then MAC the ciphertext (considered the safest).
- **AEAD (Authenticated Encryption with Associated Data):** protects integrity of both encrypted and unencrypted (header) data (e.g. AES-GCM).

### Cryptography tools
**BCTextEncoder** (text encryption), and others such as AxCrypt and similar utilities.

---

## 3. Applications of Cryptography

### Public Key Infrastructure (PKI)
- A set of **hardware, software, people, policies, and procedures** used to **create, manage, distribute, use, store, and revoke digital certificates**.
- **Components:**
  - **Certificate Authority (CA):** issues and verifies digital certificates.
  - **Registration Authority (RA):** acts as the verifier for the CA before a certificate is issued.
  - **Validation Authority (VA):** validates certificates (e.g. via OCSP).
  - **Certificate Management System:** generates, distributes, stores, and verifies certificates.
  - **Digital certificates:** establish credentials in online transactions.
- **Digital certificate contents:** subject name, **serial number**, **expiration dates**, a copy of the holder's **public key**, and the **CA's digital signature** (X.509 standard).
- **Signed (CA) certificate vs. self-signed certificate:** a **CA-signed** certificate is verified through a trusted CA; a **self-signed** certificate is created by the user with tools such as Java keytool or Adobe/Apple Keychain, and the receiver must verify it directly with the user (no third-party trust).
- **Tools:** DigiCert CertCentral, Comodo, GoDaddy certificate services.

### Digital signature
- Uses **asymmetric cryptography** to provide the properties of a handwritten signature digitally: **authentication, integrity, non-repudiation**.
- **Process:** hash the message → **encrypt the hash with the sender's private key** (this is the signature) → attach to the message → the receiver **decrypts the signature with the sender's public key** and compares it with a freshly computed hash of the message. Match = accept.
- Signed email can additionally be encrypted for **confidentiality**.

### SSL (Secure Sockets Layer)
- Application-layer protocol developed by **Netscape** to secure message transmission on the Internet. Uses **RSA** public-key encryption to establish sessions.
- **Handshake (summary):**
  1. **Client Hello** (SSL version, random data, cipher suites, session ID, compression methods).
  2. **Server Hello** with chosen parameters; server sends its **certificate** (and possibly a server key exchange).
  3. Client verifies the certificate, sends the **pre-master secret** encrypted with the server's public key.
  4. Both derive **session keys**; **Change Cipher Spec** and **Finished** messages are exchanged.
  5. Application data is encrypted with the **symmetric session key**.
- Session resumption reuses a previous session ID.

### TLS (Transport Layer Security)
- The successor to SSL; ensures **privacy and integrity** between client and server applications.
- **Two layers:**
  - **TLS Handshake Protocol:** authenticates client and server, selects the encryption algorithm, and exchanges a symmetric key.
  - **TLS Record Protocol:** provides secure connections with encryption (fragments data, compresses, adds MAC, encrypts).
- **OpenSSL:** open-source toolkit implementing SSL v2/v3 and TLS v1.x; includes a command-line tool.

### PGP, GPG, and Web of Trust
- **PGP (Pretty Good Privacy):** protects email, files, and directories; combines **symmetric and public-key** cryptography.
  - **Encryption:** compresses data first (removes patterns) → generates a **random one-time session key** → encrypts the data with that key → encrypts the session key with the **recipient's public key** → sends both.
  - **Decryption:** the recipient decrypts the session key with their **private key**, then the data with the session key.
- **GPG (GNU Privacy Guard):** free implementation of OpenPGP; signs with the sender's private key and encrypts with the receiver's public key.
- **Web of Trust (WoT):** the **decentralized trust model** of PGP/OpenPGP/GnuPG. Everyone acts as a CA and **signs other users' keys**; trust is built through chains of introductions (direct trust, friend, outsider). In contrast, **PKI** is a **centralized** hierarchy of CAs.

### Email encryption
- Encrypting email in **Outlook** (S/MIME certificates, "Encrypt contents and attachments") and in **Gmail**; tools such as **RMail**.

### Disk encryption
- Encrypts every bit on a disk or volume so data is protected **even when the OS is not active** and if the device is lost or stolen.
- **Tools:** **VeraCrypt**, Rohos Disk Encryption, **BitLocker** (Windows), **FileVault** (macOS), **cryptsetup / LUKS** (Linux).

### Blockchain
- A **distributed ledger technology (DLT)**: transactions are recorded in **blocks**, each containing the **hash of the previous block**, linked into a chain. Tampering invalidates later blocks.
- **Types:** **public** (Bitcoin, Ethereum), **private**, **hybrid/consortium**.
- Security comes from hashing, **proof of work** (or other consensus), and decentralization.

---

## 4. Cryptanalysis and Cryptography Attacks

### Cryptanalysis methods
- **Linear cryptanalysis:** a **known-plaintext** attack using a **linear approximation** of the cipher's behavior; commonly used on block ciphers (Matsui). With enough plaintext/ciphertext pairs, bits of information about the key can be obtained.
- **Differential cryptanalysis:** studies how **differences in input** affect **differences in output**; applies to symmetric-key algorithms; originally needed chosen plaintext.
- **Integral cryptanalysis:** a variation of differential cryptanalysis, applied to block ciphers using sets of plaintexts.

### Cryptography attack types (by what the attacker has)
| Attack | Attacker has |
|---|---|
| **Ciphertext-only** | Only ciphertext; goal is to recover plaintext or key (most likely scenario, hardest) |
| **Known-plaintext** | Some plaintext blocks and their ciphertext; used to deduce the key (linear cryptanalysis) |
| **Chosen-plaintext** | Attacker feeds chosen plaintext into the cipher and analyzes the ciphertext |
| **Adaptive chosen-plaintext** | A series of interactive chosen-plaintext queries, each chosen based on previous results |
| **Chosen-ciphertext** | Attacker chooses ciphertext and obtains the corresponding plaintext |
| **Related-key** | Ciphertexts encrypted under two different (related) keys |
| **Man-in-the-middle (MITM)** | Intercepts and negotiates parameters between client and server, typically during key exchange in public-key systems |

### Code-breaking methodologies
- **Brute force:** try every possible key. The cost grows with key length (e.g. a 40-bit key falls in minutes for an individual; a **128-bit key is infeasible**). Success depends on key length, time, and lockout mechanisms.
- **Frequency analysis:** study the frequency of letters/groups in ciphertext (breaks simple substitution ciphers).
- **Trickery and deceit:** social engineering to extract keys.
- **One-time pad:** a pad of truly random, non-repeating key material used once; **theoretically unbreakable** if used correctly.

### Other attacks
| Attack | Description |
|---|---|
| **Brute-forcing encrypted volumes** (e.g. VeraCrypt) | Password guessing against a container/volume |
| **Birthday attack** | Exploits the **birthday paradox** to find **hash collisions** with far fewer attempts than expected |
| **Meet-in-the-middle** | Encrypt from one end and decrypt from the other until the results **meet in the middle**; defeats multiple-encryption schemes (why **2DES** is not much stronger than DES and why **3DES** is used) |
| **Side-channel attack** | **Physical** attack on the cryptosystem implementation, monitoring **power consumption, electromagnetic emissions, timing, sound, light**. Countermeasures: hardware designed against side channels, noise, constant-time implementations |
| **Hash collision attack** | Finding two different inputs with the same hash (e.g. SHA-1/MD5) so a signature on one message validates another |
| **DUHK (Don't Use Hard-coded Keys)** | Affects devices using the **ANSI X9.31 RNG** with a **hard-coded seed key**; lets attackers recover keys protecting VPNs and web sessions |
| **DROWN** | **Decrypting RSA with Obsolete and Weakened eNcryption**: a cross-protocol attack that uses **SSLv2** support on a server (or one sharing the same key) to decrypt modern TLS connections |
| **Rainbow table attack** | Uses **precomputed hash tables** (time-memory trade-off) to reverse password hashes quickly. **Defeated by salting** |
| **Dictionary / toggle-case attacks** | Wordlists with all case combinations |

### Blockchain attacks
- **51% attack (majority attack):** an attacker controlling more than **50% of the hash/staking power** can double-spend, reverse transactions, or block confirmations.
- **Eclipse attack:** isolates a node by surrounding it with malicious peers (filling its peer table), controlling its view of the blockchain.
- **DeFi sandwich attack:** front-runs and back-runs a victim's large transaction on a decentralized exchange to profit from price manipulation.
- **Finney attack:** a form of double-spending using a pre-mined block.
- Others: Sybil, routing/partition, selfish mining.

### Quantum computing attacks
- **Quantum cryptanalysis** (Shor's algorithm threatens RSA/ECC/DH; Grover's algorithm weakens symmetric keys).
- **Harvest-now, decrypt-later:** adversaries archive encrypted data today to decrypt with quantum computers later.
- Others: quantum side-channel, quantum Trojan horse, quantum DoS, quantum data eavesdropping, quantum replay, supply-chain and fault-injection attacks on quantum hardware, and classical-to-quantum transition attacks.

### Cryptanalysis tools
**CrypTool** (classic and modern cipher analysis), and online hash-lookup sites (e.g. Cmd5, Hashes.com) that match hashes against huge databases.

---

## 5. Countermeasures

### Defending against cryptographic attacks
- Give key access only to the application/user that needs it; protect keys with **passphrases** if stored on disk; use **HSMs**.
- Use **message authentication** (MAC/HMAC) with symmetric-key protocols.
- Use key sizes of **at least 2048 bits** for asymmetric algorithms (RSA/DH) and **hash lengths of 256 bits or higher** for secure applications.
- Deploy an **IDS** to monitor key exchange and access.
- Design protocols that **avoid simple key relationships**: derive keys with a **key derivation function (KDF)**; use strong key schedules against related-key attacks.
- Do **not** use one key for multiple purposes; **rotate keys** regularly; use redundant cryptosystems.
- **Sign** important data with digital signatures; upgrade to current standards; retire MD5, SHA-1, DES, RC4, SSLv2/v3.
- Use **salted** hashes and **key stretching** against rainbow tables.

### Key stretching
Strengthens a weak key/password by making it **longer or slower to compute** so brute force becomes impractical.
- **PBKDF2 (Password-Based Key Derivation Function 2):** part of **PKCS #5 v2.01**; applies a function (hash or HMAC) to the password/passphrase **with a salt** many times.
- **bcrypt:** based on the **Blowfish** algorithm; hashes passwords with a **salt** and an adjustable work factor.
- (Also **scrypt** and **Argon2** as memory-hard alternatives.)

### Defending against blockchain attacks
- Use **decentralized identifiers (DIDs)**; store keys in **HSMs**; use **multi-signature wallets**.
- **Wait for multiple confirmations** before accepting transactions.
- Out-of-band verification, **trusted bootstrapping nodes**, mining-pool surveillance, and avoid storing keys on unsecured devices.

### Defending against quantum attacks
- Use **larger symmetric keys** (e.g. AES-256).
- Adopt **post-quantum (quantum-resistant) algorithms** for key exchange and signatures; quantum-resistant digital signatures in blockchain protocols.
- Use HSMs/trusted modules that support quantum-resistant algorithms; crypto-agility (frameworks that can switch algorithms); fragment and distribute data.

---

## 6. Exam Quick-Recall

- **Symmetric** = one key (fast, key-distribution problem); **asymmetric** = key pair (slower, solves distribution).
- **DES** = 56-bit key, 64-bit block. **3DES** = three DES operations (EDE). **AES** = 128-bit block, 128/192/256-bit keys. **RC4** = stream cipher. **Blowfish** = 64-bit block, up to 448-bit key. **Twofish** = 128-bit block.
- **RSA** = factoring large primes; **DSA** = signatures only; **Diffie-Hellman** = key exchange only; **ECC** = smaller keys for equal strength.
- **MD5 = 128-bit; SHA-1 = 160-bit; SHA-2 = 224/256/384/512; SHA-3 = newest.** HMAC = hash + secret key.
- **Digital signature:** sign with the **sender's private key**, verify with the **sender's public key**. **Encryption:** encrypt with the **receiver's public key**, decrypt with the **receiver's private key**.
- **PKI components:** CA, RA, VA, certificate management system, digital certificates. A certificate holds the public key, serial number, validity dates, and the CA signature.
- **Web of Trust = decentralized (PGP/GPG); PKI = centralized (CAs).**
- **SSL/TLS handshake** negotiates algorithms, authenticates with a certificate, exchanges a secret, then uses **symmetric session keys**. **TLS = handshake + record protocol.**
- **PGP** encrypts data with a random session key, then encrypts that key with the recipient's public key.
- **ECB** leaks patterns; **CBC** uses an IV; **CTR** uses a counter; **AEAD/GCM** gives confidentiality + integrity.
- **TPM** = chip on the motherboard; **HSM** = external key-management device.
- **Attack matching:** *linear cryptanalysis* = known plaintext; *differential* = input/output differences; *meet-in-the-middle* = multiple encryption; *birthday* = hash collisions; *rainbow table* = precomputed hashes (defeat with **salt**); *DROWN* = SSLv2; *DUHK* = hard-coded seed in ANSI X9.31 RNG; *side-channel* = power/timing/EM; *51%* = majority hash power; *eclipse* = isolating a node; *harvest-now-decrypt-later* = quantum.
- **Key stretching:** PBKDF2 (PKCS #5), bcrypt (Blowfish-based), scrypt, Argon2.
- **Defense basics:** RSA/DH **≥ 2048 bits**, hashes **≥ 256 bits**, rotate keys, use HSMs, salt hashes, disable SSLv2/v3, use post-quantum algorithms.
