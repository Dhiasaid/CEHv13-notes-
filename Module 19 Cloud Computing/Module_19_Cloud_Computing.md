# CEH Module 19 — Cloud Computing

*Study summary of the EC-Council CEHv13 official curriculum (342 pages). The source was image-only and read via OCR, so some details may be imperfect. Verify critical items against the original.*

**Module objectives:** cloud computing concepts, containers and Kubernetes, serverless, cloud threats and attacks, cloud hacking methodology, AWS / Azure / Google Cloud hacking, container hacking, cloud security controls and tools.

---

## 1. Cloud Computing Concepts

### Definition and characteristics
Cloud computing is **on-demand delivery of IT capabilities** (infrastructure and applications) to subscribers as a **metered service** over a network.
- **On-demand self-service**, **broad network access**
- **Resource pooling** (multi-tenant; resources dynamically assigned)
- **Rapid elasticity** (scale up/down)
- **Measured service** (pay-per-use metering)
- **Virtualization technology**

**Advantages:** scalability, low upfront cost, global accessibility, location/device independence, simplified management, rapid provisioning, up-to-date security tools.
**Disadvantages:** security and privacy risk (third-party providers), latency, **total dependency on the Internet**, vendor lock-in, limited control.

### Types of cloud computing services
| Model | What the provider supplies | Examples |
|---|---|---|
| **IaaS** | Virtualized infrastructure (compute, storage, network) | Amazon EC2, Rackspace |
| **PaaS** | Development and runtime platform | Google App Engine, Salesforce, Microsoft Azure App Service |
| **SaaS** | Complete applications | Microsoft 365/OneDrive, Google Workspace |
| **IDaaS** | Identity and access management as a service | |
| **SECaaS** | Security as a service (managed security) | |
| **CaaS** | Container-as-a-Service | Amazon ECS/EKS |
| **FaaS** | **Serverless** function execution, no infrastructure charged when idle | **AWS Lambda**, Azure Functions, Google Cloud Functions |

### Shared responsibility model
- The **provider** is always responsible for **security of the cloud** (physical, hardware, networking, hypervisor).
- The **subscriber** is responsible for **security in the cloud**.
- The more managed the service, the more the provider handles: **IaaS** (customer manages OS, runtime, middleware, apps, data), **PaaS** (customer manages apps and data), **SaaS** (customer manages mostly data and access).

### Cloud deployment models
| Model | Description |
|---|---|
| **Public cloud** | Provider offers services over the Internet to the public; multi-tenant; lowest cost; least control |
| **Private cloud** | Operated for a **single organization** (internal/corporate cloud); more control, higher cost |
| **Community cloud** | Shared by organizations with common concerns (mission, compliance); on-site or outsourced |
| **Hybrid cloud** | Two or more clouds (private/public/community) bound together; data and application portability |
| **Multi-cloud** | Uses services from **multiple cloud vendors**, often managed via one interface; larger attack surface |
| **Distributed cloud** | Geographically distributed public/private clouds on a single control plane; edge computing capability |
| **Poly cloud** | Picks specific features from different clouds on a single platform |

### NIST cloud reference architecture (actors)
**Cloud consumer, cloud provider, cloud auditor, cloud broker, cloud carrier.**
- **Cloud provider** layers: service orchestration, cloud service management, security, privacy.
- **Cloud broker:** intermediation, aggregation, arbitrage.

### Cloud vs. fog vs. edge vs. grid
| | Description |
|---|---|
| **Cloud computing** | Centralized, client-server model, highly scalable, provider-owned |
| **Fog computing** | Distributed layer **between data sources (IoT devices) and the cloud**; processes at the LAN via gateways; adds complexity and has constrained scalability |
| **Edge computing** | Processing **close to the edge devices** (on the device or edge node), reducing latency; a subset of fog computing |
| **Grid computing** | Distributed architecture; resources used collaboratively; organization owns and manages the grid; less flexible than cloud |

### Major cloud providers
**Amazon Web Services (AWS)**, **Microsoft Azure**, **Google Cloud Platform (GCP)**, **IBM Cloud**.

---

## 2. Containers, Docker, Kubernetes, and Serverless

### Containers
- A **container** packages an application with its dependencies (libraries, config files, binaries) so it runs independently of other processes.
- **Container technology architecture (5 tiers):** developer machines, testing and accreditation, **registry**, **orchestrator**, **hosts**.
- **Container lifecycle phases:** image creation/testing/accreditation → storage and retrieval of images → deployment and management of containers.
- **Containers vs. virtual machines:** containers are **lightweight and portable** and share the host OS kernel; VMs are heavyweight and each run an independent OS.

### Docker
- Open-source platform (OS-level virtualization) for building, packaging, and running containers.
- **Architecture:** **Docker client (CLI)**, **Docker daemon** (dockerd), **registry** (Docker Hub), **Docker host**.
- **Docker objects:** **images** (read-only templates), **containers** (runnable instances), **services** (swarm), **networks**, **volumes**, **plugins**.
- **Docker networking drivers:** bridge, host, overlay, macvlan, none.

### Container orchestration and Kubernetes
- **Orchestration** automates deployment, scaling, networking, and lifecycle management of containers.
- **Kubernetes (K8s)**: open-source orchestration platform from Google.
  - **Features:** automatic bin packing, **self-healing**, service discovery and load balancing, automated rollouts/rollbacks, **secret and configuration management**, horizontal scaling.
  - **Control plane (master) components:** **kube-apiserver**, **etcd** (key-value store for all cluster data), **kube-scheduler**, **kube-controller-manager**.
  - **Node components:** **kubelet**, **kube-proxy**, container runtime; **pods** are the smallest deployable units.
- **Container security challenges:** compromised secrets, ephemeral nature (attackers hide), **noisy neighbor** containers (DoS), **container breakout** to the host (containers run as root), insufficient logging and monitoring, vulnerable images.

### Serverless computing (FaaS)
- Cloud vendor runs the infrastructure; developers deploy only functions. **No server management, pay-per-use, event-driven, auto-scaling.**
- Examples: AWS Lambda, Azure Functions, Google Cloud Functions.
- Serverless apps are still vulnerable to **traditional web-app attacks**, plus risks from many event sources (storage events, streams, database changes, notifications).

---

## 3. Cloud Computing Threats

### OWASP Top 10 cloud, Kubernetes, and serverless risks
| OWASP Cloud (R) | OWASP Kubernetes (K) | OWASP Serverless (A) |
|---|---|---|
| R1 Accountability and Data Ownership | K01 Insecure Workload Configurations | A1 Injection |
| R2 User Identity Federation | K02 Supply Chain Vulnerabilities | A2 Broken Authentication |
| R3 Regulatory Compliance | K03 Overly Permissive RBAC | A3 Sensitive Data Exposure |
| R4 Business Continuity and Resiliency | K04 Lack of Centralized Policy Enforcement | A4 XML External Entities (XXE) |
| R5 User Privacy and Secondary Usage | K05 Inadequate Logging and Monitoring | A5 Broken Access Control |
| R6 Service and Data Integration | K06 Broken Authentication Mechanisms | A6 Security Misconfiguration |
| R7 Multi-Tenancy and Physical Security | K07 Missing Network Segmentation Controls | A7 Cross-Site Scripting (XSS) |
| R8 Incidence Analysis and Forensic Support | K08 Secrets Management Failures | A8 Insecure Deserialization |
| R9 Infrastructure Security | K09 Misconfigured Cluster Components | A9 Using Components with Known Vulnerabilities |
| R10 Non-production Environment Exposure | K10 Outdated and Vulnerable Kubernetes Components | A10 Insufficient Logging and Monitoring |

*(The lists are the standard OWASP ones; the OCR of these slides was partial, so confirm exact wording in the original.)*

### Cloud computing threats (groups)
| Group | Threats |
|---|---|
| **Data security** | Data breach/loss, **loss of encryption keys**, malicious insiders, illegal access to cloud systems, **loss of operational and security logs**, data remanence |
| **Operational security** | Insufficient due diligence, shared technology issues, unknown risk profile, **unsynchronized system clocks**, inadequate infrastructure design, conflicts between client hardening procedures and cloud environment |
| **Network security** | Modifying network traffic, **management interface compromise**, authentication attacks, **VM-level attacks** (hypervisor), account/service hijacking |
| **Governance and legal** | **Vendor lock-in**, loss of governance, subpoena and e-discovery, compliance risks, supply chain failure, **EDoS** (economic denial of sustainability) |
| **Physical** | Theft of computer equipment, natural disasters |

### Selected countermeasures
- **Data breach / loss:** encryption, regular backups, **DLP**, key management, separation of duties.
- **Physical theft:** CCTV, biometric entry, guards, intrusion alarms.
- **Insider threats:** HR vetting, contractual requirements, separation of duties, transparency from the CSP.
- **Management interface compromise:** VPNs, separate hypervisor management traffic on a **VLAN**, block unneeded ports, MFA.
- **EDoS:** on-demand in-cloud **scrubber service** and rate controls.
- **Shared technology / VM attacks:** harden hypervisors, **IDS/IPS**, virtual firewalls, **High Assurance Platform (HAP)**, isolate memory/storage/network, no co-tenancy with untrusted users.
- **Lock-in:** standardized cloud APIs, **multi-cloud or hybrid** strategy, portable and loosely coupled applications.
- **Limited visibility:** continuous monitoring, logging, CASB.

### Container and Kubernetes vulnerabilities
- **Containers:** images exposing secrets (passwords, SSH keys), vulnerable base images, running as **root/privileged**, no resource limits, insecure registries, open Docker remote API.
- **Kubernetes:** insecure API server, **weak/permissive RBAC**, exposed **etcd**, insecure kubelet, secrets in environment variables, missing network policies, **no pod security** standards, outdated components.

---

## 4. Cloud Attacks (Concepts)

| Attack | Description |
|---|---|
| **Service hijacking (social engineering)** | Phishing leads users to a fake cloud login page to steal credentials |
| **Service hijacking (network sniffing)** | Intercepting credentials/cookies over an unencrypted network |
| **Side-channel / cross-guest VM breach** | Attacker places a **co-resident VM** on the same host and abuses shared resources (**processor cache**) to steal data such as cryptographic keys. Defenses: virtual firewall, randomized VM placement, anti-affinity |
| **Wrapping attack** | Duplicates the **SOAP message body** (XML signature wrapping) so the server executes the attacker's modified body while validating the original signed one |
| **Man-in-the-Cloud (MITC)** | Advanced MITM that abuses **cloud file-sync services** (Google Drive, Dropbox): malware swaps the victim's **synchronization token** with the attacker's, enabling data theft and C&C |
| **Cloud Hopper** | Spear-phishing against **managed service providers (MSPs)** to reach their customers' cloud environments |
| **Cloud cryptojacking** | Unauthorized use of cloud resources to **mine cryptocurrency** (via misconfigurations, compromised services) |
| **Cloudborne** | Vulnerability in **bare-metal cloud servers**: a malicious backdoor implanted in firmware persists and affects the **next customer** assigned to the server |
| **Instance Metadata Service (IMDS) attack** | Exploits an application flaw (e.g. SSRF) or a reverse proxy to reach the **metadata endpoint** and steal instance role credentials |
| **CPDoS / CDN cache poisoning** | Malformed or oversized HTTP requests cause the origin to return an **error page that the CDN caches**, so legitimate users receive the error |
| **Cloud Snooper** | Abuses **AWS security group** rules (only ports 80/443) by installing a **rootkit** that tunnels C2 traffic disguised as legitimate web traffic |
| **Golden SAML** | Compromise of the identity provider (e.g. **ADFS**): the attacker steals the **token-signing certificate/key** and forges SAML assertions to access any federated service |
| **Living Off the Cloud (LotC)** | Abuse of victim's legitimate cloud tools and services (native tools like PowerShell, CMD, Certutil) to stay hidden |
| **Multi-cloud attack** | Move laterally across CSPs through misconfigurations, weak access controls, or stolen credentials |
| **Privilege escalation by abusing elevation control (JIT access)** | Abusing temporary/just-in-time role assignment and impersonation |
| **DNS cache poisoning, session riding/CSRF, XSS, SQL injection, and DoS/DDoS** | Standard web and network attacks applied to cloud apps |

---

## 5. Cloud Hacking Methodology

Phases: **Information gathering → Vulnerability assessment → Exploitation → Post-exploitation (privilege escalation, persistence, lateral movement) → Cleanup and maintaining stealth.**

### Information gathering and discovery
- **Identify the target cloud environment:** **Shodan / Censys** filters (e.g. `ssl.cert.issuer.cn: Amazon`, `org:`, `cloud.region:`, `product:` for Kubernetes, etc.).
- **Open ports and services:** **Masscan**, Nmap.

### Vulnerability assessment
- **Prowler** (AWS/Azure/GCP security best-practice checks and compliance reports).
- **CloudSploit** (misconfigurations: permissive IAM policies, exposed buckets, insecure databases, open security groups; compliance mapping to **HIPAA, PCI, CIS**).
- **Scout Suite** (multi-cloud auditing tool).

### Cleanup and stealth
Delete or modify logs, disable logging services, use legitimate tools and credentials, blend in, and implement persistence that looks normal.

---

## 6. AWS Hacking

### Enumeration (reconnaissance)
| Target | Notes |
|---|---|
| **S3 buckets** | Simple Storage Service; find open/public buckets with **S3Scanner, CloudBrute, Bucket Flaws, BucketLoot**, brute-forcing bucket name permutations, or URLs in page source |
| **EC2 instances** | Instances, volumes, snapshots (look for public snapshots) |
| **RDS instances** | Databases, backups, **public DB snapshots** |
| **Account IDs and IAM roles** | Account IDs leaked in public resources; **failed role-assumption messages** reveal whether roles exist; tools such as **Principal Mapper** |
| **Weak IAM policies** | **Cloudsplaining** analyzes overly permissive IAM policies |
| **Cognito** | User pools and identity pools |
| **DNS records / Route 53** | |
| **Serverless (Lambda)** | Functions and event sources |
| **Attack paths** | **Cartography** (graph of assets), **CloudFox** (identifies exploitable attack paths) |
| **Security groups** exposed to the Internet | Open ports to `0.0.0.0/0` |
| **Threat emulation** | **Stratus Red Team** |

### Exploitation and privilege escalation
- **IMDS attack:** the metadata service at **`169.254.169.254`** returns temporary IAM role credentials (IMDSv1 is vulnerable to SSRF; **IMDSv2** requires a session token).
- **Exploiting misconfigured S3 buckets** (public read/write, ACLs).
- **Compromising IAM credentials:** keys leaked in **GitHub repositories**, environment files, user data scripts; **DumpsterDiver** searches for secrets and AWS keys in files.
- **Hijacking misconfigured IAM roles** (tools such as **Pacu**).
- **Exploiting Docker containers on AWS** (**CCAT**, Cloud Container Attack Tool; ECR repositories, backdoor images).
- **Shadow admins:** accounts with powerful but non-obvious permissions that allow privilege escalation.
- **SSRF** to retrieve credentials and access S3.
- **Attacks on AWS Lambda:** black-box and white-box abuse, environment variable credentials, event injection.
- **IAM privilege escalation techniques:** e.g. **create a new policy version**, **attach a policy** to a user/group/role, **create/update login profile**, passing roles, and similar permissions abuse.

### Persistence and covering tracks
- **Backdoor accounts** (rogue IAM users, cross-account roles) with **Endgame** and **Pacu**.
- **CloudTrail manipulation:** pause or disable logging before attacking, then re-enable it afterward.
- **Backdoor in Lambda** functions; **EC2 persistence** by modifying **startup scripts**.
- **Lateral movement** between AWS accounts by assuming roles.
- **AWSGoat:** deliberately vulnerable AWS infrastructure for practice (SQL injection, SSRF, ECS breakout, metadata abuse).

---

## 7. Microsoft Azure Hacking

- **Reconnaissance:** **AADInternals** (PowerShell module for Azure AD / Office 365: tenant domains, login information, registered users), **MicroBurst** (identifying Azure services and resources).
- **Enumerating Azure AD accounts:** **AzureGraph**; **password spraying** with **Spray365**.
- **Attack surface mapping:** **Stormspotter** (graph of Azure resources), **AzureHound** (collect AzureAD and AzureRM data for BloodHound).
- **Publicly exposed blob storage:** **Goblob** enumerates open Azure Blob containers.
- **Network security groups (NSGs):** find open NSGs.
- **Managed identities and Azure Functions:** an attacker with code execution can request **access tokens** from the metadata endpoint and authenticate to other services.
- **Privilege escalation:** misconfigured user roles, abusing `elevateAccess` and `roleDefinitions/write` permissions (shadow admins).
- **Persistent backdoors:** create service principals or assign roles (e.g. Owner).
- **VNet peering** abuse for lateral movement.
- **AzureGoat:** vulnerable-by-design Azure environment.

---

## 8. Google Cloud (GCP) Hacking

- **Enumeration** with the **gcloud CLI** and **gsutil**: organizations, projects, IAM roles and permissions for service accounts, Compute Engine instances, and **Cloud Storage buckets**.
- **Google Cloud Storage buckets:** discover and test permissions (e.g. **GCPBucketBrute**), find public buckets.
- **GCP Privilege Escalation Scanner:** enumerate member permissions and check for privilege-escalation paths.
- **Escalating privileges** of storage buckets and service accounts.
- **Maintaining access:** create **new IAM roles**, assign roles to service accounts, create backdoor service accounts.
- **GCPGoat:** vulnerable-by-design GCP environment (SSRF, SSH keys).

---

## 9. Container Hacking

- **Information gathering with kubectl:** list pods, services, service accounts, secrets, nodes.
- **Enumerating registries** (Docker Registry, ECR/ACR/GCR).
- **Vulnerability scanning:** **Trivy**, **Sysdig**, Anchore, Clair.
- **Exploiting the Docker remote API** (unauthenticated daemon on port 2375): pull images, create containers that mount the host file system, inspect environment variables, and scan the internal network.
- **Hacking container volumes:** weak volumes (NFS, iSCSI) enable privilege escalation and lateral movement.
- **LXD/LXC group privilege escalation:** membership in the `lxd` group can be abused to gain root on the host.
- **Post-enumeration on Kubernetes etcd:** etcd stores all cluster data, including **secrets**; if reachable with weak authentication, attackers can read them.

---

## 10. Cloud Security

### Layers of cloud security
- **Management layer:** GRC (governance, risk, compliance), IAM, vulnerability assessment/management, patch and configuration management, monitoring.
- **Network layer:** policies and controls to prevent illegal access, misuse, modification.
- **Compute/application layer** and **physical layer.**

### Security considerations
Multi-tenancy isolation, symmetric and asymmetric encryption, fast and reliable operations, strong identity and key management, SLAs for patching and remediation, vendor audits (e.g. **AICPA SSAE 18 Type II**).

### Best practices (cloud, AWS, Azure)
- **General:** data protection, backup and retention; strong authentication/authorization (**MFA**); strong key management; monitor client traffic for malicious activity; check your cloud IPs against public blacklists; use SSL/TLS for sensitive data; enforce legal contracts.
- **AWS:** accessible security policies, segregate assets, use **AWS Security Hub**, IAM least privilege, **CloudTrail** enabled in all regions, **IMDSv2**, block public S3 access.
- **Azure:** **Azure Disk Encryption and Key Vault**, resource visibility across projects, strict RBAC, enable monitoring and logging.

### VPC and network controls
- **VPC** (virtual private cloud) isolation: a client cannot see other clients' traffic; **transit gateway**, security groups and network ACLs, **high availability across zones**, **cloud integration** controls.

### Zero trust
- **"Trust no one; verify everything."** Every user and connection is untrusted by default and must be authenticated and authorized; combine with encryption, **MFA**, microsegmentation, least privilege, and continuous monitoring.

### Securing containers, Docker, Kubernetes, and serverless
- **Containers:** update host OS and kernel, scan images, use minimal/trusted base images, **don't run as root**, set resource limits, use read-only file systems, secure the registry, runtime monitoring.
- **Docker:** limit daemon exposure, TLS for the remote API, set log level, restrict capabilities, use content trust.
- **Kubernetes:** **RBAC** with least privilege, **network policies**, protect **etcd** and the API server, certificate revocation checks, Pod Security Standards, secrets management, **OPA** for centralized policy enforcement, audit logging.
- **Serverless:** least-privilege function roles, input validation, **API gateway** filtering and throttling, monitor third-party libraries, avoid secrets in environment variables.

### Cloud security tools
- **Assessment:** **Scout Suite**, Prowler, CloudSploit, Qualys Cloud Platform.
- **Container/Kubernetes security:** Trivy, Sysdig, Prisma Cloud, CloudGuard, Dashbird.
- **CASB (Cloud Access Security Broker):** sits between cloud consumers and providers to enforce security, compliance, and governance policies (firewall, authentication, WAF, **DLP**, visibility into cloud app usage). Examples: Forcepoint ONE CASB, Microsoft Defender for Cloud Apps.
- **NG SWG (Next-Generation Secure Web Gateway):** cloud-based protection from web threats and data theft; TLS decryption and CASB operations.
- **CSA (Cloud Security Alliance)** resources and a CSP **readiness checklist**.

---

## 11. Exam Quick-Recall

- **Service models:** IaaS < PaaS < SaaS (provider responsibility increases); **FaaS = serverless**.
- **Shared responsibility:** provider = security **of** the cloud; customer = security **in** the cloud.
- **Deployment models:** public, private, community, hybrid, multi-cloud, distributed, poly.
- **NIST actors:** consumer, provider, auditor, broker, carrier.
- **Fog = between devices and cloud; Edge = at/near the device.**
- **Docker:** images (read-only) → containers; **Kubernetes** components: kube-apiserver, **etcd**, scheduler, controller-manager, kubelet, kube-proxy.
- **Attack names to recognize:** Wrapping (SOAP), MITC (sync token), Cloud Hopper (MSPs), Cloudborne (bare-metal), Cloud Snooper (security groups + rootkit), Golden SAML (ADFS signing key), CPDoS (CDN cache), LotC, cryptojacking, IMDS, side-channel (co-resident VM).
- **IMDS address:** `169.254.169.254`; **IMDSv2** mitigates SSRF-based credential theft.
- **Recon tools:** Shodan, Censys, Masscan. **Assessment tools:** Prowler, CloudSploit, Scout Suite. **S3 tools:** S3Scanner, CloudBrute, BucketLoot. **AWS attack frameworks:** Pacu, Endgame. **IAM analysis:** Cloudsplaining, Principal Mapper. **Azure tools:** AADInternals, MicroBurst, Spray365, Stormspotter, AzureHound, Goblob. **GCP:** gcloud/gsutil, GCPBucketBrute. **Container tools:** kubectl, Trivy, Sysdig, CCAT. **Practice environments:** AWSGoat, AzureGoat, GCPGoat.
- **CloudTrail** = AWS logging service (attackers disable it to cover tracks).
- **Defenses:** least privilege IAM, MFA, encryption and key management, logging/monitoring, **CASB**, zero trust, patching, **don't run containers as root**, protect etcd and the Docker API, secure serverless inputs.
