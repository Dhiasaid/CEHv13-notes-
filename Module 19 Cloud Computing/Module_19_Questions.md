# CEH v13 - Module 19: Cloud Computing - Practice Questions

> Exam domain: 8. Cloud Computing (5%)
> Try the questions first, then check the answer key at the bottom of the file.
> 📌 marks a topic that is **not yet in your notes** (add it).

---

**M19-Q01.** In which service model does the customer manage the operating system, middleware and applications?

- A) SaaS
- B) IaaS
- C) FaaS
- D) PaaS

**M19-Q02.** Which service model is Microsoft 365 an example of?

- A) SaaS
- B) IaaS
- C) CaaS
- D) PaaS

**M19-Q03.** Which cloud model is also called serverless?

- A) IaaS
- B) Community cloud
- C) Function-as-a-Service (FaaS)
- D) Private cloud

**M19-Q04.** In the shared responsibility model, what is the provider always responsible for?

- A) Customer IAM policies
- B) Customer data classification
- C) Customer application code
- D) Security of the cloud infrastructure

**M19-Q05.** Which deployment model combines two or more clouds that stay separate but are bound together?

- A) Public cloud
- B) Hybrid cloud
- C) Private cloud
- D) Community cloud

**M19-Q06.** Where does fog computing sit?

- A) Between data sources (IoT devices) and the cloud
- B) On the ISP backbone only
- C) Only inside the data center
- D) Inside the user's browser

**M19-Q07.** Which statement about containers vs. VMs is correct?

- A) Containers share the host kernel and are lighter than VMs
- B) Containers each run a full guest OS
- C) Containers are slower to start than VMs
- D) VMs share the host kernel

**M19-Q08.** Which Kubernetes component stores all cluster data, including secrets?

- A) kube-proxy
- B) kube-scheduler
- C) etcd
- D) kubelet

**M19-Q09.** Which address serves cloud instance metadata, and what attack targets it?

- A) 127.0.0.1 (loopback attacks)
- B) 224.0.0.1 (multicast attacks)
- C) 10.0.0.1 (DHCP attacks)
- D) 169.254.169.254 (IMDS attacks)

**M19-Q10.** Which AWS service logs API activity, and is therefore a target for attackers covering their tracks?

- A) Cognito
- B) CloudTrail
- C) Lambda
- D) S3

**M19-Q11.** Which attack forges SAML responses using a stolen token-signing key from the identity provider?

- A) Cloudborne
- B) Golden SAML
- C) Wrapping attack
- D) Cloud Hopper

**M19-Q12.** Cloud Hopper attacks target which type of organization?

- A) ISPs' DNS only
- B) Smart TV vendors
- C) Managed service providers (MSPs)
- D) Mobile carriers

**M19-Q13.** Which attack duplicates the SOAP body so the server runs the attacker's message while validating the signed one?

- A) Side-channel attack
- B) Cache poisoned DoS
- C) Wrapping attack
- D) Cryptojacking

**M19-Q14.** What does a Cloud Access Security Broker (CASB) do?

- A) Enforces security and compliance policies between cloud users and providers
- B) Replaces the firewall
- C) Hosts virtual machines
- D) Issues SSL certificates

**M19-Q15.** Which tools audit cloud configurations for misconfigurations?

- A) Binwalk and QEMU
- B) Hydra and Medusa
- C) Ettercap and macof
- D) Prowler and Scout Suite


---

## Answer Key

| Q | Answer | Explanation |
|---|---|---|
| M19-Q01 | **B** | The provider supplies virtualized infrastructure only. |
| M19-Q02 | **A** | The customer mostly manages data and access. |
| M19-Q03 | **C** | Examples: AWS Lambda and Azure Functions. |
| M19-Q04 | **D** | The customer is responsible for security in the cloud. |
| M19-Q05 | **B** | Multi-cloud uses several providers but not necessarily integrated. |
| M19-Q06 | **A** | Edge computing processes data at or near the device. |
| M19-Q07 | **A** | That also explains container breakout risks. |
| M19-Q08 | **C** | Protect etcd with authentication and encryption. |
| M19-Q09 | **D** | IMDSv2 reduces SSRF-based credential theft. |
| M19-Q10 | **B** | Attackers may pause or delete logging. |
| M19-Q11 | **B** | It often targets ADFS. |
| M19-Q12 | **C** | Attackers move from the MSP to its customers' cloud environments. |
| M19-Q13 | **C** | It is an XML signature wrapping attack. |
| M19-Q14 | **A** | Features include DLP, authentication, and visibility. |
| M19-Q15 | **D** | CloudSploit is another example. |
