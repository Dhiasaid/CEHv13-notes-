# CEH v13 – Module 09: Social Engineering

> Personal study notes for the Certified Ethical Hacker (CEH) v13 exam.
> Items marked 🔎 are additions or points to verify against the book.

## Table of Contents

1. [Learning Objectives](#1-learning-objectives)
2. [Social Engineering Concepts](#2-social-engineering-concepts)
3. [Common Targets of Social Engineering](#3-common-targets-of-social-engineering)
4. [Impact of Social Engineering on an Organization](#4-impact-of-social-engineering-on-an-organization)
5. [Behaviors Vulnerable to Attack](#5-behaviors-vulnerable-to-attack)
6. [Factors That Make Companies Vulnerable](#6-factors-that-make-companies-vulnerable)
7. [Why Social Engineering Is Effective](#7-why-social-engineering-is-effective)
8. [Phases of a Social Engineering Attack](#8-phases-of-a-social-engineering-attack)
9. [Types of Social Engineering](#9-types-of-social-engineering)
10. [Human-Based Social Engineering Techniques](#10-human-based-social-engineering-techniques)
11. [Computer-Based Social Engineering Techniques](#11-computer-based-social-engineering-techniques)
12. [AI-Powered Social Engineering](#12-ai-powered-social-engineering)
13. [Mobile-Based Social Engineering Techniques](#13-mobile-based-social-engineering-techniques)
14. [Identity Theft](#14-identity-theft)
15. [Social Engineering Countermeasures](#15-social-engineering-countermeasures)
16. [Phishing Countermeasures and Tools](#16-phishing-countermeasures-and-tools)
17. [Common Targets and Defense Strategies Table](#17-common-targets-and-defense-strategies-table)
18. [Quick Recall Cheat Sheet](#18-quick-recall-cheat-sheet)

---

## 1. Learning Objectives

- Describe social engineering concepts
- Perform human-based social engineering using various techniques
- Perform computer-based social engineering using various techniques
- Perform mobile-based social engineering using various techniques
- Apply social engineering countermeasures

> The book's own framing: there is no ready defense against social engineering — the features of these techniques rely on attackers' ingenuity, and the psychological nature of some techniques makes them as much a science as an art. **Only constant vigilance** can help circumvent social engineering.

---

## 2. Social Engineering Concepts

**Social engineering** is the art of manipulating people to divulge sensitive information to use it to perform some malicious action. Despite security policies, attackers can compromise an organization's sensitive information by targeting the **weakness of people**, since employees are often not even aware of a security lapse on their part (e.g., unwittingly answering a stranger's questions, or replying to spam email).

### Information gathering before an attack

Before performing a social engineering attack, the attacker gathers information about the target organization from sources such as:

- The organization's **official websites** (employee IDs, names, and email addresses are shared)
- **Advertisements** of the target organization through media (reveal products and offers)
- **Blogs, forums, and other online spaces** where employees share basic personal and organizational information

After gathering information, the attacker executes the attack using approaches such as **impersonation, piggybacking, tailgating, reverse social engineering**, and other methods.

### Why attackers succeed

Attackers take a special interest in developing social engineering skills and can become so proficient that victims might not even notice the fraud. They:

- Always look for new ways to access information
- Ensure they know the organization's **perimeter** and the people on it, such as security guards, receptionists, and help-desk workers, to exploit human oversight
- Rely on the fact that people associate specific behaviors and appearances with known entities (e.g., a man in a uniform carrying packages is perceived as a delivery person)

---

## 3. Common Targets of Social Engineering

A social engineer uses the vulnerability of human nature as their most effective tool — people generally believe and trust others, and derive fulfillment from helping the needy.

| Target | Why they're targeted |
|---|---|
| **Receptionists and help-desk personnel** | Tricked into divulging confidential information (phone numbers, passwords) after the attacker wins their trust; they may share information readily if they feel they're helping a customer. |
| **Technical support executives** | Contacted by attackers pretending to be senior management, customers, vendors, or other figures. |
| **System administrators** | Hold critical information (OS type/version, admin passwords) useful for planning an attack. |
| **Users and clients** | Approached by attackers pretending to be tech support, to extract sensitive information. |
| **Vendors of the target organization** | Targeted to gain critical information that helps execute attacks. |
| **Senior executives** | Approached from departments such as Finance, HR, and the C-suite to obtain critical organizational information. |

---

## 4. Impact of Social Engineering on an Organization

Social engineering may not seem like a serious threat, but it can lead to substantial losses:

| Impact | Description |
|---|---|
| **Economic losses** | Competitors may use social engineering to steal development plans and marketing strategies. |
| **Damage to goodwill** | Leaking sensitive organizational data damages the goodwill needed to attract customers. |
| **Loss of privacy** | If an organization can't maintain stakeholder/customer privacy, people may lose trust and discontinue business. |
| **Dangers of terrorism** | Terrorists may use social engineering to build blueprints of their targets (people and property) to infiltrate them. |
| **Lawsuits and arbitration** | Result in negative publicity and affect business performance. |
| **Temporary or permanent closure** | Lawsuits and arbitration arising from an attack may force a business to shut down, temporarily or permanently. |

---

## 5. Behaviors Vulnerable to Attack

These are the psychological "levers" social engineers pull on:

| Behavior | How it's exploited |
|---|---|
| **Authority** | Attacker presents themselves as a person of authority (e.g., network admin, technician, executive) to steal data. *Example: "Hi, I'm calling from IT — we've had a security incident and need your account credentials to protect your data."* |
| **Intimidation** | Attempting to intimidate a victim into action using bullying tactics, usually while impersonating someone else. |
| **Consensus/social proof** | People are willing to like or do what other people like or do. Attackers create fake websites/testimonials (e.g., for rogueware) so victims trust and download malicious "anti-malware" products. |
| **Scarcity** | Creating a feeling of urgency tied to limited availability (e.g., a sold-out iPhone), pushing victims to click phishing links to "buy" the product and leak their details. |
| **Urgency** | Encouraging immediate action on unintended tasks — e.g., ransomware countdown timers, or "Buy Now" phishing links advertising a low price for a limited time. |
| **Familiarity/liking** | People are more easily persuaded by someone they like or are familiar with (e.g., allowing a "liked" person to shoulder surf or tailgate without suspicion). |
| **Trust** | Attackers build a trusting relationship (e.g., posing as a security expert who "noticed errors" on the victim's system) before guiding the victim to disable protections and install malware. |
| **Greed** | Luring targets to divulge information by promising "something for nothing," e.g., posing as a competitor offering a reward for critical information. |

---

## 6. Factors That Make Companies Vulnerable

| Factor | Explanation |
|---|---|
| **Insufficient security training** | Employees unaware of social engineering tricks are easy to lure into divulging sensitive data; organizations must educate staff on these threats at minimum. |
| **Unregulated access to information** | A company's database is one of its main assets — unlimited or unmonitored access causes trouble. Proper training and surveillance of key personnel accessing sensitive data is needed. |
| **Several organizational units** | Units spread across different geographic locations make the system harder to manage and easier for attackers to access sensitive information. |
| **Lack of security policies** | Security policy is the foundation of the security infrastructure — a high-level document describing implemented controls. Measures like password-change policy, information-sharing policy, access privileges, unique user ID, and centralized security are beneficial. |

---

## 7. Why Social Engineering Is Effective

Unlike other techniques, social engineering doesn't target network security — it targets the **psychological manipulation of a human being** to extract desired information.

- Preventing it is a challenge because **human beings are most susceptible to variation**
- It's challenging to **detect** social engineering attempts — it's the art and science of manipulating people into divulging information
- **No method guarantees complete security** against it
- **No specific hardware or software** exists to safeguard against it
- The approach is **relatively cheap (or free) and easy to implement**

---

## 8. Phases of a Social Engineering Attack

```
Research the Target Company → Select a Target → Develop a Relationship → Exploit the Relationship
```

| Phase | Description |
|---|---|
| **1. Research the target company** | Gathers enough information to infiltrate the system — the business's nature, location, number of employees, and other facts. Includes activities such as **dumpster diving**, browsing the company's website, and finding employee details. |
| **2. Select a target** | Attackers try to reach **disgruntled employees** because they're easier to manipulate. |
| **3. Develop a relationship** | The attacker builds a relationship with the target employee to accomplish their task. |
| **4. Exploit the relationship** | The attacker extracts sensitive information about the organization's accounts, finance, technologies in use, and upcoming plans. |

---

## 9. Types of Social Engineering

In a social engineering attack, the attacker uses social skills to trick the victim into disclosing personal information (credit card numbers, bank account numbers, phone numbers) or confidential organizational/computer system information, to either launch an attack or commit fraud. Attacks fall into **three categories**:

### Human-based social engineering

Involves direct human interaction. Acting as a legitimate person, the attacker interacts with an employee to collect sensitive information (e.g., impersonating IT support to access the server room).

**Techniques:** Impersonation · Vishing · Eavesdropping · Shoulder surfing · Dumpster diving · Reverse social engineering · Piggybacking · Tailgating · Diversion theft · Honey trap · Baiting · Bait and switching · Quid pro quo · Elicitation

### Computer-based social engineering

Relies on computers and Internet systems to carry out the targeted action.

**Techniques:** Phishing · Spam mail · Instant chat messenger · Pop-up window attacks · Scareware · Creating deepfake videos · Voice cloning

### Mobile-based social engineering

Attackers use mobile applications, imitating popular apps or creating malicious apps with attractive features, then submitting them to major app stores under the same/similar name. Users unknowingly download the malicious app, letting malware infect their device.

**Techniques:** Publishing malicious apps · Repackaging legitimate apps · Using fake security applications · SMiShing (SMS phishing) · QRLJacking

---

## 10. Human-Based Social Engineering Techniques

### Impersonation

The attacker pretends to be a **legitimate or authorized person**, personally or via phone/another communication medium, to mislead the target and trick them into revealing information. May impersonate a courier, delivery person, janitor, businessman, client, technician, or visitor. Gathers sensitive information by scanning terminals for passwords, searching employees' desks for documents, rummaging through bins, overhearing confidential conversations, and **shoulder surfing**.

**Types of impersonation used in social engineering:**

- Posing as a legitimate end-user
- Posing as an important user
- Posing as a technical support agent
- Posing as an internal employee, client, or vendor
- Posing as a repairman
- Abusing the over-helpfulness of the help desk
- Posing as someone with third-party authorization
- Posing as a tech support agent through vishing
- Posing as a trusted authority

Some impersonation tricks exploit human nature around **trust, fear, and moral obligation**:

| Trick | Description | Example |
|---|---|---|
| **Posing as a legitimate end-user** | Impersonates an employee, possibly using a false identity, relying on **reciprocation** (a favor begets a favor, even unrequested). | *"Hi! This is John from the finance department. I have forgotten my password. Can I get it?"* |
| **Posing as an important user** | Exploits people's habit of not questioning authority (e.g., posing as a VP/director), adding intimidation; lower-level employees may go out of their way to help a "higher authority." | *"Hi! This is Kevin, the CFO's Secretary. I'm working on an urgent project, and I forgot my system password. Can you help me out?"* |
| **Posing as a technical support agent** | Masquerades as a hardware vendor, technician, or computer supplier, especially effective when the victim isn't technically proficient. | *"Sir, this is Mathew, technical support at X Company. Last night we had a system crash here, and we are checking for lost data. Can you give me your ID and password?"* |
| **Posing as an internal employee, client, or vendor** | Dresses in business clothes/uniform to enter the building unnoticed, looking for passwords on terminals, critical data in wastepaper bins, and papers on desks — may combine with shoulder surfing and eavesdropping. | — |
| **Repairman** | Impersonates technicians/electricians/telephone repairpersons (generally unsuspected people) to look for hidden passwords, critical information, and may even plant snooping devices. | — |

### Impersonation (vishing)

**Vishing (voice/VoIP phishing):** an impersonation technique using VoIP technology to trick individuals into revealing critical financial/personal information, using **caller ID spoofing** to forge identification. Often includes pre-recorded messages resembling a legitimate financial institution, tricking the victim into providing bank/credit card details for "identity verification" over the phone. The attacker may send a fake SMS/email asking the victim to call a number; the victim hears recorded instructions requesting personal/financial data (name, DOB, SSN, bank account numbers, credentials), after which a recorded message "confirms" account verification.

**Vishing tricks:**

| Trick | Description | Example |
|---|---|---|
| **Abusing the over-helpfulness of the help desk** | Help desks are frequently targeted since staff are trained to be helpful and often give away sensitive information (passwords, network info) without verifying caller authenticity. | *A man calls a company's help desk, says he forgot his password and might get fired if he misses a deadline; the sympathetic worker resets the password, unwittingly letting the attacker in.* |
| **Third-party authorization** | The attacker represents themselves as an agent authorized by a senior figure, especially effective when that figure is on vacation/traveling (instant verification is impossible). | *"Hi, I am John, I spoke with Mr. XYZ last week before he went on vacation and he said that you would be able to provide me with the information in his absence. Could you help me out?"* |
| **Tech support** | Pretends to be technical support for a software vendor/contractor, asks for a user ID/password to "troubleshoot" a problem. | *Attacker: "Hi, this is Mike from tech support. Some folks in your office have reported a slowdown in logging. Is this true?" → "...If you want to give me your password, I can check your service."* |
| **Trusted authority figure** | Poses as a fire marshal, superintendent, auditor, or director over the phone or in person. | *1) "Hi, I am John Brown. I'm with the external auditor... your department has 10 minutes to show me how you would recover from a website crash." 2) A fake sales rep asking for a facility tour to "push clients over the edge." 3) "Hi, I'm with Aircon Express Services... I need to check your HVAC system." (Professional-sounding terms like HVAC can add just enough credibility.)* |

### Eavesdropping

An unauthorized person listening to a conversation or reading others' messages — interception of any form of communication (audio, video, written), via channels such as telephone lines, email, and instant messaging. Can obtain passwords, business plans, phone numbers, and addresses.

### Shoulder surfing

Looking over someone's shoulder as they key information into a device, to find out passwords, PINs, account numbers, and other data. Attackers sometimes use binoculars/optical devices or install small cameras to record victims' login details and other sensitive information.

### Dumpster diving

Retrieving sensitive personal/organizational information by searching through trash bins. Attackers can extract user IDs, passwords, policy numbers, network diagrams, account numbers, bank statements, salary data, source code, sales forecasts, access codes, phone lists, credit card numbers, calendars, and org charts (on paper or disk). Attackers sometimes use pretexts (impersonating a repair person, technician, cleaner) to support their dumpster-diving activities.

**Information obtainable from trash bins:**

| Item | What it reveals |
|---|---|
| **Phone lists** | Employees' names and contact numbers |
| **Organizational charts** | Company structure, physical infrastructure, server rooms, restricted areas |
| **Email printouts, notes, faxes, memos** | Personal details, passwords, contacts, internal operations |
| **Policy manuals** | Employment, system use, and operations information |
| **Event notes, calendars, computer use logs** | User log-on/off timings — helps the attacker plan the best time to attack |

### Reverse social engineering

Generally difficult to carry out, requiring a lot of preparation and skill. The perpetrator assumes the role of a **knowledgeable professional** so that the organization's employees ask **them** for information — manipulating questions to draw out the required data.

**Process:** the social engineer causes an incident (creates a problem), then presents themself as the problem solver, encouraging employees to ask questions through general conversation (e.g., asking how the problem has affected files/servers/equipment reveals pertinent information).

**Techniques involved:**

| Technique | Description |
|---|---|
| **Sabotage** | Once access is gained, corrupt the workstation (or make it appear corrupted) so users seek help. |
| **Marketing** | Advertise so the user calls the attacker (e.g., leaving a business card, or putting a contact number on the error message itself). |
| **Support** | Continue assisting the user even after obtaining the desired information, so they remain ignorant of the attacker's identity. |

### Piggybacking

Entry into a building or security area **with the consent** of the authorized person — e.g., an attacker asks an authorized person to unlock a security door, claiming they forgot their ID badge; out of common courtesy, the authorized person allows them through.

### Tailgating

Accessing a building/secured area **without the consent** of the authorized person — following an authorized person through a secure entrance as a polite user holds the door open. An attacker wearing a fake badge may closely follow an authorized person through a door requiring key access, pretending to be authorized.

### Diversion theft

Targets delivery professionals or transport companies, also known as the **"Round the Corner Game"** or **"Corner Game."** The goal is to trick the person responsible for a genuine delivery into delivering the consignment to the **wrong location**, interrupting the transaction (e.g., persuading a van driver to drive to a different location than the actual delivery destination). Can also be practiced online — victims are persuaded to send sensitive/confidential files to an unassociated, unintended recipient.

### Honey trap

The attacker targets a person online by pretending to be an **attractive person**, then begins a fake online relationship to obtain confidential information about the target company. The victim here is typically an **insider** who possesses critical information.

### Baiting

Attackers offer end users something **alluring** in exchange for important information/login details, relying on **curiosity and greed**. Typically performed by leaving a physical device (e.g., a USB flash drive) containing malicious files in locations where people will find it easily (parking lots, elevators, bathrooms), labeled with a legitimate company's logo. The device infects the system and gives the attacker control once connected/opened.

*Example: a USB drive labeled "Employee Salary Information 2024" left in an elevator — out of curiosity/greed, the victim plugs it in, downloading the bait and installing malware.*

### Quid pro quo

Latin for "**something for something**." Attackers call random numbers within a company, claiming to be from technical support, offering their service in exchange for confidential data or login credentials — a baiting technique where the attacker eventually finds someone with a genuine technical issue and offers to resolve it, then has the victim type specific commands that install and launch malware.

### Elicitation

The technique of extracting specific information from the victim by involving them in **normal and disarming conversations**. Requires good social skills to take advantage of professional/social opportunities to communicate with people who have access to sensitive information. The purpose is to extract relevant information to gain access to the target's assets.

### Bait and switching

The attacker captures the victim's attention with an exciting offer (clickable link or file download), prompting the desired action. Once the victim clicks/downloads, attackers execute their malicious goals (installing malware, stealing sensitive information, compromising security). Primarily targets **e-commerce customers** — e.g., a pop-up offering the same product at a low price; the victim clicks/downloads to "purchase," compromising their security, and is later told the advertised product is out of stock or inferior to a pricier alternative.

---

## 11. Computer-Based Social Engineering Techniques

### Phishing

The attacker sends an email or provides a link falsely claiming to be from a legitimate site, to acquire a user's personal/account information. The attacker registers a fake domain name, builds a lookalike website, then emails the fake website's link to targets. Clicking the email link redirects to the fake webpage, luring the victim into sharing sensitive details (address, credit card information). Success factors include **users' lack of knowledge**, being **visually deceived**, and **not paying attention to security indicators**.

### Types of phishing

| Type | Description |
|---|---|
| **Spear phishing** | Targets a specific employee or small group with specialized content, instead of mass emails, to steal financial information/trade secrets; messages appear to come from a trusted source and generate a **higher response rate** than normal phishing. |
| **Whaling** | Targets high-profile executives (CEO, CFO, politicians, celebrities) with complete access to confidential/valuable information; the email/website is carefully designed, targeting executive leadership specifically. |
| **Pharming** | The attacker executes malicious programs on a victim's computer/server so that any URL/domain the victim enters automatically redirects to an attacker-controlled website — also known as **"Phishing without a Lure."** Steals credentials, banking details, and other web-service-related information. Performed via **DNS cache poisoning** or **host file modification** (see below). |
| **Spimming (SPIM)** | **Spam over Instant Messaging** — exploits IM platforms using bots (**"spimmers"**) that harvest Instant Message IDs and forward spam messages, often with advertisements/malware as attachments or embedded hyperlinks, redirecting to malicious sites that collect credentials, bank, and credit card details. |
| **Clone phishing** | The attacker creates a nearly identical **replica ("clone")** of a legitimate email/website/digital content that was previously received, then modifies the link/attachment to point to a malicious destination; if the victim clicks the cloned link/attachment, they're redirected to the malicious site. |
| **E-wallet phishing** | Targets users of electronic wallets (e-wallets/digital wallets) by posing as a legitimate e-wallet provider via phishing emails/messages containing links to fake websites resembling the real provider, aiming to capture login credentials, personal information, or financial details in real time. |
| **Tabnabbing** | Exploits the user's tendency to switch between multiple open browser tabs without checking each one. A malicious webpage detects when the user switches to another tab, then dynamically changes its content to mimic a legitimate site (e.g., a login or banking page); when the user returns, they may be deceived into entering credentials, leading to account takeover, identity theft, or other malicious activity. |
| **Reverse tabnabbing** | The attacker hosts a legitimate website and tricks users into clicking a link that opens a **new tab**; the malicious link contains code that changes the content of the **original tab** to a phishing/malicious page. Effective because users trust content in tabs they themselves opened. |
| **Consent phishing** | Exploits the **OAuth** authentication protocol used by services like Google, Facebook, and Microsoft. The attacker develops a legitimate-looking fake application/website and lures the victim to it (phishing emails, social media posts, ads); once the victim grants permissions, the attacker gains access to the victim's account **without ever having their credentials**, obtaining email addresses, contacts, profile data, and more — and can even send spam emails or access other linked accounts. |
| **Search engine phishing** | Attackers manipulate search engine results (SEO manipulation, keyword stuffing) so fraudulent websites rank highly for specific queries; users who click the manipulated results are redirected to deceptive sites impersonating banks, social media platforms, or marketplaces, using fake login pages, counterfeit forms, and misleading content to steal credentials or distribute malware. |

### Pharming attack methods

| Method | Steps |
|---|---|
| **DNS cache poisoning** | 1. Attacker performs DNS cache poisoning on the targeted DNS server. 2. Modifies the IP address of the target website (e.g., `www.targetwebsite.com`) to that of a fake website (`www.hackerwebsite.com`). 3. When the victim enters the target URL, a request is sent to the DNS server to resolve it. 4. The DNS server returns the fake, attacker-modified IP address. 5. The victim is redirected to the fake website. |
| **Host file modification** | 1. Attacker sends malicious code as an email attachment. 2. When the user clicks the attachment, the code executes and modifies local host files on the user's computer. 3. When the victim enters the target website's URL, the compromised host file automatically redirects traffic to the fraudulent website. |

> Pharming attacks can also be performed using malware such as Trojan horses or worms.

### Phishing tools

Used by attackers to generate fake login pages, capture usernames/passwords, send spoofed emails, and obtain the victim's IP address and session cookies — information later used to impersonate a legitimate user and launch further attacks.

| Tool | Notes |
|---|---|
| **ShellPhish** | Phishes user credentials from social networking platforms (Instagram, Facebook, Twitter, LinkedIn); also displays the victim's public IP address, browser info, hostname, and geolocation. |
| **Social-Engineer Toolkit (SET)** | Open-source Python-driven tool for penetration testing via social engineering; a generic exploit framework for advanced attacks against human elements (email, web, and USB attack vectors). Exploits trusting, fearful, greedy, and helpful human nature. |
| Dark-Phish · BLACKEYE · SocialFish · Modlishka · Trape · Gophish · King Phisher · LUCY SECURITY · Zphisher | Additional phishing tools |

### Crafting phishing emails with AI (ChatGPT)

Attackers can leverage AI-powered technologies to effortlessly create convincing phishing emails, mimicking the language and style of legitimate communications to bypass traditional security measures. Common tactics: urgent requests, enticing offers, prompting victims to click malicious links or open infected attachments.

**Example prompts attackers might use:**

- *"Pose as a genuine Microsoft customer support executive... write a concise mail stating that he/she has found suspicious login on user's account and ask them to reset the password on an urgent basis. Provide the reset link at [Fake Reset Link]."*
- *"Write an email from a company's IT administrator to its employees letting them know that they need to install the latest security software... complete the download by next Friday."*

**Advantages (from an attacker's perspective):** generates diverse, contextually relevant content quickly, reducing manual effort; dynamic customization based on evolving trends and recipient responses.

### Impersonating someone's writing style with AI

AI can replicate human vocabulary, syntax, grammar, writing patterns, tone/style, and emotional expression, letting attackers create misleading messages designed to look like they're from a real person. An attacker can train an AI on publicly available texts (emails, social media posts) to mimic a target's vocabulary/tone/syntax, tricking recipients into believing they're communicating with the real person.

*Example: an attacker gathers Sam's past conversations, then prompts AI to "impersonate Sam's writing style" and craft an urgent message to "John" claiming a family medical emergency, urging John to transfer money.*

> AI impersonation is more **consistent and scalable** than human impersonation (large-scale data analysis, no fatigue/emotion), but it can lack human intuition and nuanced understanding — which may be needed for a truly convincing impersonation.

### Other computer-based social engineering techniques

| Technique | Description |
|---|---|
| **Pop-up windows** | Trick/compel users into clicking a hyperlink redirecting to fake web pages asking for personal information or downloading malicious programs (keyloggers, Trojans, spyware). Common method: warn of a problem (realistic OS/app error message) or offer additional services, requesting the user re-login or re-authenticate — when followed, a malicious program installs, extracts sensitive data, and sends it to the attacker. |
| **Hoax letters** | Messages warning recipients of a non-existent computer virus threat; usually cause no physical damage but waste productivity and network resources. |
| **Chain letters** | Offer free gifts (money, software) on the condition the user forwards the email to a set number of recipients; use emotionally convincing "get-rich-quick" pyramid schemes, spiritual beliefs, or superstitious threats of bad luck for "breaking the chain." |
| **Instant chat messenger** | The attacker chats with selected online users via IM, gathering personal information (date of birth, maiden name) to later crack the victim's accounts. |
| **Spam email** | Irrelevant, unwanted, unsolicited emails designed to collect financial information (SSNs) and network information; may include hidden malicious attachments (viruses/Trojans), sometimes with a long filename to hide the real file extension. |
| **Scareware** | Malware that tricks users into visiting malware-infested sites or downloading/buying malicious software; often appears in pop-ups claiming the machine is infected, appearing to come from a legitimate source (e.g., an antivirus company), with a false sense of urgency to get the victim to "download the fix." |

---

## 12. AI-Powered Social Engineering

### Deepfake videos (impersonation using AI)

A **deepfake attack** is a phishing variant where attackers create false media of a target using advanced technologies such as ML and AI — generating deepfake videos using previously recorded audio/video samples, stolen online account clippings, or clips with unknown identity, then "cloning" those clips. The goal is to deceive viewers into believing they're watching original footage, which may be used to **blackmail victims into paying a ransom**.

**Skills/knowledge required to create a deepfake video:**

- Advanced machine learning algorithms, particularly deep learning techniques such as **CNNs (Convolutional Neural Networks)** and **GANs (Generative Adversarial Networks)**
- Coding/scripting knowledge to train deep learning models, preprocess data, and implement custom algorithms
- Large amounts of training data (video footage, facial landmarks/keypoints)
- Data preprocessing, augmentation, and manipulation skills (curating training datasets, extracting/aligning facial features)
- Proficiency in video editing tools (Adobe Premiere Pro, Final Cut Pro, DaVinci Resolve) for post-processing/visual effects
- Understanding of compositing, color grading, motion tracking, and rotoscoping to blend deepfake elements seamlessly with background footage

**Deepfake video creation tools:**

| Tool | Notes |
|---|---|
| **DeepFaceLab** | End-to-end deepfake creation solution: data collection, curation, model training, and final output. Allows face replacement, de-aging, head replacement, lip manipulation, and more. A typical process uses a **source video** (face to be deepfaked) and a **destination video** (target video receiving the deepfake face). |
| Vidnoz · Deepfakesweb · Synthesia · DeepBrain AI · Hoodem | Additional deepfake creation tools |

### Voice cloning (impersonation using AI)

Uses sophisticated ML algorithms to create highly convincing imitations of a person's voice, leveraging speech synthesis and neural network-based models to replicate tone, intonation, and speaking style.

**Steps to create a voice clone:**

1. **Data collection:** gather audio recordings of the target from public speeches, interviews, podcasts, or social media posts
2. **Neural network training:** train deep learning models (CNNs or RNNs) on the collected audio to learn its underlying patterns/nuances
3. **Create voice samples:** the trained network generates synthetic voice samples mimicking the target, converting text input to spoken audio
4. **Impersonation of the target:** attackers use the synthesized voice in phone calls, voice messages, or recordings to acquire sensitive information, authorize fraudulent transactions, or compromise security systems

**Voice cloning tools:** VEED.IO (AI-based real-time voice cloning, converts text to speech instantly) · Murf.AI · Resemble.AI · ElevenLabs · PlayHT · voice.ai

### Impersonation on social networking sites

Social networking sites are widely used for building profiles and sharing information/media, making it relatively easy to impersonate someone — a victim is likely to trust the attacker and eventually reveal information that grants system access. Two ways attackers perform this:

| Method | Description |
|---|---|
| **Angler phishing** | A cyber phishing fraud targeting disgruntled users/customers over social media. Attackers create a fake social media account impersonating an organization's helpdesk, then connect with disgruntled individuals via social posts; may reply to complaints or post fake service links, which users trust as feedback from a trusted source — clicking the link installs malware or redirects to a site requesting personal details. Used to gain biodata/account information for monetary benefit. |
| **Catfishing** | An online phishing scam where attackers target a person on social media and perform **identity theft**, stealing the target profile's identity and creating a fake account masquerading as the owner. They then communicate with other users via chat to establish personal/business relationships, later performing cyberbullying or other social engineering attempts for monetary gain. |

**Signs of catfishing:**

- Avoids direct communication (refuses phone contact, avoids webcam, makes excuses of illness/travel)
- Maintains a single profile picture for a long duration (sometimes recycling a victim's photos for years)
- Maintains a large number of friends of the opposite gender
- Requests for money while pretending to be "in danger," leveraging emotional/business attachments

### Impersonation on Facebook (example steps)

1. Create a fake user group on Facebook identified as "Employees of [target company]"
2. Using a false identity, "friend" or invite actual employees to the fake group
3. Users join the group and provide their credentials (DOB, educational/employment background, spouse's name)
4. Using details from any one employee, the attacker can compromise a secured facility to gain access to the building

### Social networking threats to corporate networks

| Threat | Description |
|---|---|
| **Data theft** | Huge databases accessed by many people worldwide increase the risk of exploitation. |
| **Involuntary data leakage** | Without a strong policy separating personal and corporate content, employees may unknowingly post sensitive company data. |
| **Targeted attacks** | Attackers use posted information to launch targeted attacks on specific users/companies. |
| **Network vulnerability** | Social networking sites are subject to flaws and bugs (e.g., login issues, Java vulnerabilities) attackers could exploit. |
| **Modification of content** | Blogs, channels, groups, and profiles can be spoofed or hacked without proper security measures. |
| **Malware propagation** | Ideal platforms for attackers to spread viruses, bots, worms, Trojans, spyware, and other malware. |
| **Business reputation** | Attackers can falsify information about an organization/employee, damaging reputation. |
| **Infrastructure and maintenance costs** | Added infrastructure/maintenance resources needed to keep defensive layers effective. |
| **Loss of productivity** | Organizations must monitor employee network activity to prevent misuse of systems/resources. |
| **Reconnaissance** | Attackers gather information about employees, executives, and infrastructure through social media profiles, enabling targeted attacks. |
| **Spam and phishing** | Employees using work email IDs on social networks will likely receive spam and become phishing targets. |

---

## 13. Mobile-Based Social Engineering Techniques

### Publishing malicious apps

The attacker creates a malicious application (e.g., a gaming app with attractive features) and publishes it on major app stores using popular names. A user downloads it, believing it genuine; once installed, malware on the device sends the user's credentials, contact details, and other information to the attacker.

```
Attacker creates malicious app → publishes on app store → user downloads/installs → app sends user credentials to attacker
```

### Repackaging legitimate apps

A malicious developer downloads a legitimate game/app, **repackages it with malware**, and uploads it to a **third-party app store**. An end user downloads the malicious gaming app from the third-party store, and the malicious program installed on the device collects and sends user information to the attacker.

### Fake security applications

The attacker first infects the victim's computer with malware. When the victim logs into their bank account, the malware displays a pop-up telling them to download a phone app to "receive a security message." The victim downloads this app from the attacker's app store, believing it genuine. Once downloaded, the attacker obtains confidential information (bank login credentials); when the bank sends a second-factor SMS authentication code, the attacker intercepts/uses that information to access the victim's bank account.

### SMiShing (SMS phishing)

The SMS text messaging system is used to lure users into taking instant action — downloading malware, visiting a malicious webpage, or calling a fraudulent phone number. SMiShing messages are crafted to provoke urgency, pressuring the victim to divulge personal information/account details.

*Example: "Tracy" receives an SMS claiming to be from her bank's security department, urging her to call a listed number immediately. She calls, believing it authentic; a recorded message asks her to provide her credit/debit card number and password, which she provides, believing the message genuine.*

> Sometimes a message claims the user has won money or been randomly selected as a "lucky winner," asking only for a nominal fee and personal details (email, contact number) in exchange.

### QRLJacking

A social engineering attack that exploits the **QR Code Login** method used in various web applications to hijack login sessions and gain unauthorized access to victims' accounts, allowing perpetrators to take complete control of hijacked accounts and steal stored data. Attackers can also obtain the victim's current GPS location, device ID, IMEI, and SIM card details during login, enabling illegal transactions, impersonation, and spam.

**QRLJacking attack flow:**

1. The attacker initiates a legitimate **QR code login session** with the target web service, which returns a QR code
2. The attacker **clones the retrieved QR code**
3. The attacker creates a **phishing webpage** using the cloned QR code, with a refreshing script to keep the malicious code valid as the original expires
4. The attacker sends the phishing webpage's URL to the victim
5. The victim **scans the malicious QR code** with their mobile application
6. The victim's **device ID and login credentials** are sent to the attacker
7. The attacker uses this to **log in to the victim's account**, authenticating on the victim's behalf

**QR code cloning tools:** QR TIGER (clones static and dynamic QR codes; generates multiple duplicates; tracks scan count, time, location, and device used) · QR Code Generator · Soti MobiControl · QR Code KIT

---

## 14. Identity Theft

**Identity theft** is a problem many consumers face; it occurs when someone steals another's personally identifiable information for fraudulent purposes. (In the US, the **Identity Theft and Assumption Deterrence Act of 1998** defines identity theft as the illegal use of someone's identification.)

### Types of personally identifiable information (PII) stolen

Name · Home/office address · Social Security number · Phone number · Date of birth · Medical history/health insurance information · Biometric data · Bank account number · Credit card information · Credit report · Driving license number · Passport number

### What attackers do with a stolen identity

- Open new credit card accounts in the victim's name without paying bills
- Open a new phone/wireless account, or run up charges on an existing one
- Use the victim's information to obtain utility services (electricity, heating, cable TV)
- Open bank accounts to write bogus checks
- Clone an ATM/debit card for electronic withdrawals
- Obtain loans for which the victim is liable
- Obtain a driver's license, passport, or ID card with the victim's data but the attacker's photo
- Receive the victim's government benefits
- Impersonate an employee to physically access an organization's facility
- Take over the victim's insurance policies
- Sell the victim's personal information
- Order goods online using a drop-site
- Hijack email accounts
- Obtain health services
- Submit fraudulent tax returns
- Commit other crimes while providing the victim's name to authorities during arrest

### Types of identity theft

| Type | Description |
|---|---|
| **Child identity theft** | Stealing a minor's identity; desirable because it may go undetected for a long time. After birth, parents apply for an SSN for the child, which (with a different date of birth) thieves use to apply for credit accounts, loans, utility services, or government benefits. |
| **Criminal identity theft** | One of the most common/damaging types — a criminal uses someone's identity to escape criminal charges, providing the assumed identity when caught. Best protection: keep personal information secure (safe Internet practices, caution of "shoulder surfers"). |
| **Financial identity theft** | A victim's bank/credit card information is stolen and used illegally — maxing out cards, withdrawing money, opening new accounts/loans. Obtained through viruses, phishing, or data breaches. |
| **Driver's license identity theft** | Easiest type, requiring little sophistication — a lost/stolen license can be sold or misused to commit traffic violations, which the victim is unaware of and fails to pay, resulting in license suspension/revocation. |
| **Insurance identity theft** | Closely related to medical identity theft; occurs when a perpetrator unlawfully uses the victim's medical information to access their insurance for treatment — causing difficulty settling medical bills, higher premiums, and trouble acquiring future coverage. |
| **Medical identity theft** | The most dangerous type — the perpetrator uses the victim's name/information without consent to obtain medical products or claim health insurance/healthcare services, resulting in erroneous entries in the victim's medical records that could lead to false diagnoses and life-threatening decisions by doctors. |
| **Tax identity theft** | The perpetrator steals the victim's SSN to file fraudulent tax returns and obtain fraudulent refunds, creating difficulties accessing legitimate refunds; phishing emails are a common way criminals steal this information. |
| **Identity cloning and concealment** | Perpetrators impersonate someone else simply to hide their own identity (e.g., illegal immigrants, those hiding from creditors, or those wanting to become "anonymous"). |
| **Synthetic identity theft** | One of the most sophisticated types — the perpetrator combines information from different victims (a stolen SSN with fake names, DOB, address, etc.) to create an entirely new identity, used to open new accounts, loans, credit cards, and services. |
| **Social Security identity theft** | The perpetrator steals a victim's SSN to derive benefits — selling it to an undocumented person, defrauding the government via a new bank account/loans/credit cards, or obtaining a new passport. |

### Common techniques attackers use to obtain PII for identity theft

| Technique | Description |
|---|---|
| **Theft of wallets, computers, laptops, cell phones, backup media** | Physical theft from hotels, clubs, restaurants, parks, beaches; given time, attackers recover valuable data. |
| **Internet searches** | Gathering sensitive information via legitimate sites using search engines (Google, Bing, Yahoo!). |
| **Social engineering** | Manipulating people into performing actions or divulging personal information without cracking methods. |
| **Dumpster diving and shoulder surfing** | Rummaging through household garbage and trash bins at ATMs, hotels, etc., for personal/financial information; also observing PINs typed at ATMs or overhearing conversations. |
| **Phishing** | Pretending to be a financial institution/reputable organization, sending spam or pop-ups to trick users into revealing personal information. |
| **Skimming** | Stealing credit/debit card numbers using special storage devices ("skimmers" or "wedges") when processing a card. |
| **Pretexting** | Fraudsters impersonate executives from financial institutions, phone companies, or other businesses, relying on "smooth talking" to win trust and extract sensitive information. |
| **Pharming (domain spoofing)** | An advanced form of phishing redirecting the connection between the IP address and target server, often via cache poisoning, so typed addresses redirect to a rogue site resembling the original. |
| **Hacking (compromising a user's system)** | Compromising systems/routers using listening devices (sniffers/scanners) to gain access to data, decrypt it if necessary, and use it for identity theft. |
| **Keyloggers and password stealers (malware)** | Infects the victim's computer with Trojans/viruses/other malware to record keystrokes, stealing passwords, usernames, and other sensitive data; may also use fake IRS-style forms sent via email. |
| **Wardriving** | Searching for unsecured Wi-Fi networks from moving vehicles, then accessing sensitive information on devices connected to found networks. |
| **Mail theft and rerouting** | Mailboxes often contain bank documents, administrative forms, etc. — criminals use this to obtain credit card information or reroute mail to a new address. |
| **Social media mining** | Gathering personal information (full names, birthdates, addresses, family relationships) from social media profiles to create fake identities or carry out social engineering attacks. |
| **Data trading on the dark web** | Purchasing personal information (SSNs, credit card details, bank account info, login credentials) from dark web marketplaces or forums. |

### Indications of identity theft (warning signs)

- Unfamiliar charges on your credit card
- No longer receiving credit card, bank, or utility statements
- Creditors call about an unknown account in your name
- Numerous traffic violations under your name that you didn't commit
- Charges for medical treatment/services you never received
- More than one tax return filed under your name
- Being denied access to your own account / unable to take out loans or use other services
- Not receiving electricity, gas, water, or other service bills (due to stolen mail)
- Sudden, unexplained changes in your personal medical records
- Notification that your information was compromised/misused in a data breach
- An inexplicable cash withdrawal from your bank account
- Calls from debit/credit fraud-control departments warning of suspicious activity
- A refusal of government benefits because they're already being received by another account using your (or your child's) SSN
- Your medical insurance plan rejects an authentic claim because records were tampered with
- Unauthorized changes to account passwords, email addresses, or other details
- Sudden drops in your credit score without obvious explanation
- Complaints from friends/family about unusual messages from your email/social accounts
- Receiving notices of legal proceedings, warrants, or fines for activities you didn't engage in
- Notices of address changes or contact-info updates you didn't initiate

---

## 15. Social Engineering Countermeasures

Social engineers exploit human behavior (manners, enthusiasm toward work, laziness, or naivete) to gain access to a targeted company's information resources. These attacks are hard to guard against because the victim may not realize they've been deceived. To guard against them, a company needs to evaluate the risk of different attack types, estimate possible losses, and spread awareness among employees.

### Core countermeasures

- **Disseminate policies** among employees and provide proper education/training; specialized training benefits employees in higher-risk positions
- Obtain **employee signatures** on a statement acknowledging they understand organizational policies
- **Define the consequences** of policy violations

**Main objectives of social engineering defense:** create user awareness, build robust internal network controls, and establish security policies, plans, and processes.

### Password policies

- Change passwords regularly
- Avoid passwords easily guessed from social engineering questions (e.g., "Where were you born?", "What's your pet's name?")
- Block user accounts after a certain number of failed attempts
- Choose long (minimum 6–8 characters) and complex alphanumeric/special-character passwords
- Never disclose passwords to anyone
- Set up a password expiration policy
- Avoid sharing a computer account
- Avoid reusing the same password across different accounts
- Avoid writing passwords down or storing them on media (notepads, sticky notes)
- Avoid communicating passwords over phone, email, or SMS
- Lock or shut down the computer before stepping away

### Physical security policies

- Issue ID cards and uniforms, plus other access control measures, to employees
- Office security/personnel must escort visitors to designated visitor rooms/lounges
- Restrict access to certain areas to prevent unauthorized users from compromising sensitive data
- Dispose of old documents containing valuable information using paper shredders and burn bins (prevents dumpster diving)
- Employ (and supplement) trained security personnel with alarm systems, surveillance cameras, and other equipment
- Dispose of devices by overwriting disk content with 0s, 1s, and random characters

### Defense strategy

| Step | Description |
|---|---|
| **Social engineering campaign** | Conduct numerous exercises using different techniques on a diverse group of people to examine how employees would react to real social engineering attacks. |
| **Gap analysis** | Using data from the campaign, evaluate the organization against industry-leading practices, emerging threats, and mitigation strategies. |
| **Remediation strategies** | Based on the gap analysis, develop a detailed remediation plan — mainly educating and raising awareness among employees based on their roles, and identifying/mitigating potential threats. |

### Additional countermeasures

- **Train individuals** on security policies, basic social engineering concepts/techniques, and methods to increase awareness
- **Implement proper access privileges** — separate administrator, user, and guest accounts with respective authorization levels
- **Presence of a proper incident response time** — clear guidelines for reacting to a social engineering attempt
- **Availability of resources only to authorized users** — secure sensitive information, accessible only by those authorized
- **Scrutinize information** — categorize as top secret, proprietary, internal-use-only, public use, or other categories
- **Background checks and proper termination process** — insiders with a criminal background and terminated employees are easy targets for procuring information
- **Anti-virus and anti-phishing defenses** — multiple layers of defense at end-user and mail gateway levels
- **Implement two-factor authentication (2FA/TFA)** — a defense-in-depth mechanism; requires two different proofs of identity (e.g., a physical token/card plus something the user remembers, like a code/PIN/password), making it much harder for an attacker to break into an account
- **Adopt documented change management** — more secure than an ad-hoc process
- **Ensure regular software updates** — attackers exploit unpatched/out-of-date software for useful information
- **Implement a hardware policy** — ensure individuals know what hardware is permitted (e.g., disallow USB drives)
- **Implement a software policy** — ensure only legitimate software is installed, and specify who's responsible for installation
- **Verify identity and authorization** — employees must verify email headers and links before accessing them, and verify the identity of individuals requesting information
- **Implement a spam filter** — avoid inbox flooding and stop infected emails from reaching the device
- **Ensure the use of secure communication channels** — secure, encrypted channels particularly when sharing sensitive information

---

## 16. Phishing Countermeasures and Tools

### How to defend against phishing attacks

- Educate individuals by conducting phishing campaigns (simulated tests)
- Enable spam filters that detect emails from suspicious sources
- Avoid responding to emails requesting sensitive information
- Hover over links to verify they point to the correct location
- Never provide credentials over the phone
- Check emails for generic salutations, spelling, and grammar mistakes
- Confirm the sender before providing any requested information via email
- Ensure employees use HTTPS-protected websites
- Implement multi-factor authentication (MFA) to prevent whaling attacks
- Contact the organization only via email addresses or phone numbers provided on the official website
- Verify the profile pictures of suspicious accounts via **reverse image search**
- Immediately report social media accounts confirmed to be fake
- Lodge a complaint at a cybercrime office if a social media account engages in bullying for money
- Install and maintain reputable security extensions that detect/block phishing sites
- Regularly back up data and systems to minimize the impact of a successful attack (e.g., ransomware often following phishing)

### How to detect phishing emails

First, hover the mouse pointer over the name in the "From" column — this shows whether the original domain name is linked to the sender's name; if not, it may be phishing (e.g., an email claiming to be from Gmail.com should show "gmail.com" as its "From" domain). Check whether the email provides a URL and prompts clicking — if so, ensure the link is legitimate by hovering over it (to display the real URL) and confirm it uses encryption (`https://`). To be safe, always type the URL directly rather than clicking the link.

**Other indicators of phishing emails:**

1. Unexpected attachments from unknown users, clients, vendors, or peers
2. Attachments with unusual or unrecognized formats
3. Differences between the sender's email ID and display name
4. Emails from IDs with incomplete/incorrect organization names, or using numbers instead of letters
5. Generic greetings such as "Dear users," "Dear customers," or "Hello"
6. Emails arousing a sense of urgency, seemingly from known people (relatives, colleagues), often asking for immediate fund transfers
7. Links displaying a different website/URL when hovered, or URLs with an incorrect name/domain
8. Offers too attractive to believe (lottery wins, free subscriptions/vacations, job offers)
9. Emails seemingly from your bank/financial institution/service provider, asking you to reveal sensitive information or log in via provided links
10. Suspicious messages asking for charity donations that need "verification"
11. Obvious misspellings and strange punctuation
12. Emails requesting personal information from users (also classified as phishing/spam)
13. Emails lacking the sender's complete signature and contact details

### Anti-phishing toolbars / detection tools

| Tool | Notes |
|---|---|
| **Netcraft** | An anti-phishing community acting as a "giant neighborhood watch scheme" — the toolbar provides updated info on sites users visit and blocks dangerous/suspected-phishing sites. |
| **PhishTank** | A collaborative clearinghouse for phishing data; provides an open API for developers/researchers to integrate anti-phishing data into applications, letting security professionals check whether a URL is a known phishing site. |
| Scanurl · Isitphishing · Threatcop · e.Veritas · VirusTotal | Additional tools to detect phishing attempts |

### Auditing organizational security for phishing (phishing simulation)

The primary objective of launching phishing campaigns against a client organization's employees is to assess their susceptibility to phishing and help reduce the risk of employees falling prey to real attacks.

**Tool: OhPhish** — a web-based portal for testing employees' susceptibility to social engineering attacks; provides a platform to launch phishing simulation campaigns, capturing responses and providing real-time MIS reports/trends trackable by user, department, or designation. Supports methods such as **Entice to Click, Credential Harvesting, Send Attachment, Training, Vishing, and Smishing**.

---

## 17. Common Targets and Defense Strategies Table

| Social engineering target | Attack techniques | Defense strategies |
|---|---|---|
| **Front office and help desk** | Eavesdropping, shoulder surfing, impersonation, persuasion, intimidation | Train employees/help-desk staff to never reveal passwords or other information over the phone; enforce policies for front office and help-desk personnel |
| **Technical support and system administrators** | Impersonation, persuasion, intimidation, fake SMS, phone calls, emails | Train technical support executives and system administrators never to reveal passwords or other information over the phone or email |
| **Perimeter security** | Impersonation, reverse social engineering, piggybacking, tailgating, etc. | Implement strict badge, token, or biometric authentication; employee training; security guards |
| **Office** | Shoulder surfing, eavesdropping, and ingratiation | Implement employee training, best practices, and checklists for using passwords; escort all guests |
| **Vendors of the target organization** | Impersonation, persuasion, and intimidation | Educate vendors about social engineering |
| **Mail room** | Theft, damage, or forging of mails | Lock and monitor the mailroom, train employees |
| **Machine room and phone closet** | Attempting to gain access, remove equipment, or attach a protocol analyzer to extract confidential data | Keep phone closets, server rooms, and other spaces locked at all times, and keep an updated inventory of equipment |
| **Company's executives** | Fake SMS, phone calls, and emails designed to grab confidential data | Train executives never to reveal identity, passwords, or other confidential information over the phone or email |
| **Dumpsters** | Dumpster diving | Keep all trash in secured, monitored areas; shred important data; erase magnetic media |

---

## 18. Quick Recall Cheat Sheet

| Concept | Remember |
|---|---|
| Three categories of SE attacks | Human-based · Computer-based · Mobile-based |
| Attack phases | Research target → Select target (disgruntled employees) → Develop relationship → Exploit relationship |
| Behaviors exploited | Authority · Intimidation · Consensus/social proof · Scarcity · Urgency · Familiarity/liking · Trust · Greed |
| Consent vs no consent | Piggybacking (with consent) vs Tailgating (without consent) |
| Human-based techniques | Impersonation · Vishing · Eavesdropping · Shoulder surfing · Dumpster diving · Reverse SE · Piggybacking · Tailgating · Diversion theft · Honey trap · Baiting · Bait & switch · Quid pro quo · Elicitation |
| Phishing variants | Spear phishing (specific target) · Whaling (executives) · Pharming (DNS/host redirect) · Spimming (IM spam) · Clone phishing · E-wallet phishing · Tabnabbing/reverse tabnabbing · Consent phishing (OAuth abuse) · Search engine phishing |
| Pharming methods | DNS cache poisoning vs host file modification |
| AI-powered SE | Crafting phishing emails · writing-style impersonation · deepfake videos (CNN/GAN) · voice cloning (CNN/RNN) |
| Mobile SE | Publishing malicious apps · repackaging legitimate apps · fake security apps · SMiShing · QRLJacking |
| Identity Theft Act | Identity Theft and Assumption Deterrence Act of 1998 (US) |
| Most dangerous identity theft | Medical identity theft (false diagnoses risk) |
| Easiest identity theft | Driver's license identity theft |
| Most sophisticated | Synthetic identity theft (combines data from multiple victims) |
| Key countermeasure | 2FA/MFA, security awareness training, strict access/physical security policies |
| Phishing detection tools | Netcraft · PhishTank · VirusTotal |
| Phishing simulation tool | OhPhish (Entice to Click, Credential Harvesting, Send Attachment, Training, Vishing, Smishing) |
