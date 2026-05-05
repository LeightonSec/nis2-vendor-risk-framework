# NIS2 Vendor Security Questionnaire

**Version:** 1.0  
**Framework reference:** EU NIS2 Directive (2022/2555), Article 21  
**Instructions for vendors:** Please respond to all questions. Where a control is not applicable, state "N/A" and provide a brief explanation. Supporting evidence (policies, certificates, audit reports) should be attached or made available under NDA. Incomplete responses will be scored at the lowest applicable level.

---

## Vendor Information

| Field | Response |
|---|---|
| Legal entity name | |
| Registered address | |
| Primary contact name | |
| Primary contact role | |
| Primary contact email | |
| Website | |
| Services provided to the assessor | |
| Date of response | |

---

## Section 1 — Security Policies & Governance
*NIS2 Article 21(2)(a): Policies on risk analysis and information system security*

**Q1.1** — Do you maintain a documented Information Security Policy approved by senior management?
- If yes: When was it last reviewed and updated?
- Evidence requested: Policy document (redacted acceptable) or executive approval record.

> **Response:**

---

**Q1.2** — Do you have a designated Information Security Officer (ISO), CISO, or equivalent named security lead?
- Describe their reporting line and primary responsibilities.
- Do they have authority to halt operations on security grounds?

> **Response:**

---

**Q1.3** — What methodology do you use to conduct information security risk assessments (e.g., ISO 27005, NIST RMF, OCTAVE)?
- How frequently are formal risk assessments conducted?
- Who reviews and approves risk assessment outputs?

> **Response:**

---

**Q1.4** — Do you maintain a risk register?
- How often is it reviewed and updated?
- How are accepted residual risks formally documented and approved?

> **Response:**

---

**Q1.5** — How are security policies communicated to all employees and contractors?
- How is acknowledgement of policies recorded?
- What happens when a policy violation is identified?

> **Response:**

---

**Q1.6** — Do you hold any independent third-party certification for your Information Security Management System (e.g., ISO/IEC 27001, SOC 2, CSA STAR)?
- If yes: Provide certificate number, issuing body, scope, and expiry date.
- If no: Are there plans to pursue certification? What timeline?

> **Response:**

---

## Section 2 — Incident Handling
*NIS2 Article 21(2)(b): Incident handling*

**Q2.1** — Do you have a documented Incident Response Plan (IRP) or equivalent?
- When was it last reviewed?
- When was it last tested (tabletop exercise or live drill)?

> **Response:**

---

**Q2.2** — How do you classify and prioritise security incidents?
- Provide your incident severity taxonomy (e.g., P1–P4 or equivalent).
- What are the target response and resolution times for each severity level?

> **Response:**

---

**Q2.3** — What is your process for notifying customers when a security incident affects their data or services?
- What are your contractual and regulatory notification timeframes?
- Note: NIS2-covered entities must report significant incidents within 24 hours (early warning) and 72 hours (full notification). Can your process support these timeframes?

> **Response:**

---

**Q2.4** — How long do you retain incident records and security logs?
- Are logs stored in a tamper-evident manner?
- Who has access to incident records?

> **Response:**

---

**Q2.5** — Have you experienced any security incidents (data breaches, ransomware, significant outages) in the past 24 months?
- If yes: Describe the nature and resolution at a high level. Specific technical or customer details are not required.
- If no: Confirm with a signed attestation.
- **Scoring note:** Vague responses ("we had a minor issue, fully resolved") or refusal to disclose without substantive explanation will be scored 0. Transparent disclosure with resolution detail — regardless of whether incidents occurred — is scored on the quality of handling, not the absence of incidents.

> **Response:**

---

**Q2.6** — Do you operate a dedicated Security Operations Centre (SOC) or equivalent 24/7 monitoring capability?
- If yes: Is this in-house or outsourced? To whom?
- If no: Describe your out-of-hours incident detection and escalation process.

> **Response:**

---

## Section 3 — Business Continuity & Disaster Recovery
*NIS2 Article 21(2)(c): Business continuity, backup management, disaster recovery, and crisis management*

**Q3.1** — Do you have documented Business Continuity Plans (BCP) and Disaster Recovery Plans (DRP)?
- Are these plans specific to the systems and services provided to the assessor?
- Who owns these plans and who is responsible for maintaining them?

> **Response:**

---

**Q3.2** — What are the Recovery Time Objective (RTO) and Recovery Point Objective (RPO) for the systems that support services provided to the assessor?
- Are these formally agreed and tested?

> **Response:**

---

**Q3.3** — How frequently are BCP and DRP tests conducted?
- Describe the most recent test: type (tabletop / partial / full failover), date, and outcome summary.
- How are identified gaps tracked to resolution?

> **Response:**

---

**Q3.4** — Describe your backup strategy for systems processing the assessor's data or delivering the assessed service:
- Backup frequency and retention period
- Backup storage location (on-site, off-site, cloud region)
- Encryption of backup data
- Frequency of restoration testing and most recent test outcome

> **Response:**

---

**Q3.5** — Do you maintain redundant or failover infrastructure for critical systems?
- Describe your architecture (active-active, active-passive, single region, multi-region).
- What is the failover trigger and process?

> **Response:**

---

**Q3.6** — How do you manage key person dependencies?
- Are critical operational procedures documented independently of specific individuals?
- What succession provisions exist for roles that are critical to your service delivery?

> **Response:**

---

## Section 4 — Supply Chain Security
*NIS2 Article 21(2)(d): Security in the supply chain including security aspects concerning relationships between each entity and its direct suppliers or service providers*

**Q4.1** — Do you maintain an inventory of sub-processors, critical suppliers, and key technology dependencies used to deliver the service assessed?
- Is this list available for review?
- How is it kept up to date?

> **Response:**

---

**Q4.2** — What minimum security requirements do you impose on your own suppliers and sub-contractors?
- Are these requirements contractually binding?
- Provide an example of security obligations included in your supplier contracts.

> **Response:**

---

**Q4.3** — How do you assess the security posture of new suppliers before engagement?
- Do you conduct security questionnaires, review certifications, or conduct audits?
- How are ongoing supplier risks monitored?

> **Response:**

---

**Q4.4** — How do you manage software dependencies (open-source and commercial)?
- Do you use Software Composition Analysis (SCA) tools to detect vulnerable dependencies?
- Do you maintain or publish a Software Bill of Materials (SBOM) for your software?

> **Response:**

---

**Q4.5** — Do you assess country-of-origin or geopolitical risks for critical technology components, services, or sub-processors?
- Are there any components in your supply chain sourced from jurisdictions that may present regulatory or security concerns?
- **Assessor guidance:** If you are uncertain how to score this question, refer to the scoring guidance in `scoring-framework.md` Part 5, Domain 4. Score 0 if no process exists. Score 1 if the vendor uses EU/allied-nation infrastructure by default but has not conducted a documented review. Score 2 or 3 only where a formal, repeatable review process exists with documented outputs.

> **Response:**

---

**Q4.6** — How is the security of your software build and release pipeline managed?
- Are build pipelines isolated from production environments?
- Do you enforce signed commits, branch protection, and separation of duties for production deployments?
- How are pipeline credentials and secrets managed?

> **Response:**

---

## Section 5 — Network & Information Systems Security
*NIS2 Article 21(2)(e): Security in network and information systems acquisition, development and maintenance*

**Q5.1** — Describe your network segmentation approach.
- Are production environments isolated from development and test environments?
- How is lateral movement between network segments restricted?

> **Response:**

---

**Q5.2** — Do you conduct regular penetration testing of systems relevant to the assessed service?
- Who conducts these tests (internal team / named external firm)?
- How frequently are tests conducted?
- When was the most recent test completed? Was a report produced?

> **Response:**

---

**Q5.3** — How do you monitor your network and systems for anomalous or malicious activity?
- Do you operate a SIEM or equivalent capability?
- Are alerts reviewed in near-real-time?

> **Response:**

---

**Q5.4** — Describe your vulnerability management programme:
- How are new vulnerabilities identified (CVE feeds, vendor advisories, SIEM alerts)?
- What are your internal SLAs for remediation by severity?
- How is progress tracked?

> **Response:**

---

**Q5.5** — How is remote access to your systems controlled and secured?
- What technologies are used (VPN, zero-trust, bastion hosts)?
- Are remote access sessions logged and reviewed?

> **Response:**

---

**Q5.6** — What security controls are applied to cloud environments used to deliver the assessed service?
- Do you enforce a cloud security baseline (e.g., CIS Benchmarks, AWS Security Hub, Azure Security Centre)?
- How are cloud misconfigurations detected and remediated?

> **Response:**

---

## Section 6 — Patch Management & Vulnerability Handling
*NIS2 Article 21(2)(e): Vulnerability handling and disclosure*

**Q6.1** — Do you have a documented patch management policy?
- What are your target SLAs for applying patches by severity (e.g., critical, high, medium)?
- How is patch compliance tracked and reported?

> **Response:**

---

**Q6.2** — How do you discover vulnerabilities in your systems?
- What combination of CVE monitoring, vendor advisories, internal scanning, and third-party intelligence do you use?
- Who is responsible for triaging vulnerability alerts?

> **Response:**

---

**Q6.3** — Do you operate a Vulnerability Disclosure Programme (VDP) or bug bounty programme?
- If yes: Provide the disclosure policy URL.
- If no: How can external researchers responsibly report vulnerabilities to you?

> **Response:**

---

**Q6.4** — How do you manage end-of-life (EOL) software, operating systems, and components in your environment?
- Do you maintain an EOL inventory?
- What is your process when a critical dependency reaches EOL?

> **Response:**

---

**Q6.5** — Do you have an emergency patching process for critical vulnerabilities under active exploitation (zero-days)?
- Can you override standard change management processes when necessary?
- What is your target time-to-patch for actively exploited vulnerabilities?

> **Response:**

---

## Section 7 — Cryptography
*NIS2 Article 21(2)(h): Policies and procedures regarding the use of cryptography and, where appropriate, encryption*

**Q7.1** — Do you have a documented cryptography policy?
- What encryption standards do you use for data at rest?
- What encryption standards do you use for data in transit?

> **Response:**

---

**Q7.2** — How are cryptographic keys managed throughout their lifecycle (generation, storage, rotation, revocation)?
- Do you use a Key Management System (KMS) or Hardware Security Module (HSM)?
- What are your key rotation schedules for data-at-rest encryption keys?

> **Response:**

---

**Q7.3** — What TLS versions are supported for external-facing services?
- Have deprecated protocols (SSLv2, SSLv3, TLS 1.0, TLS 1.1) been disabled?
- How is this verified (e.g., automated scanning, periodic manual checks)?

> **Response:**

---

**Q7.4** — How is sensitive data encrypted within your databases, object storage, and backup systems?
- Is encryption applied at the field level for particularly sensitive data (e.g., credentials, keys)?

> **Response:**

---

**Q7.5** — Are your cryptographic implementations reviewed against current standards?
- Do you reference ENISA, NIST, or equivalent guidance when selecting algorithms and key lengths?
- When was your last cryptographic configuration review?

> **Response:**

---

## Section 8 — Access Control & Asset Management
*NIS2 Article 21(2)(i): Human resources security, access control policies and asset management*

**Q8.1** — How do you manage user account provisioning, modification, and deprovisioning for employees and contractors?
- What is your target timescale for revoking access when a user leaves?
- How is timely deprovisioning verified?

> **Response:**

---

**Q8.2** — Do you apply the principle of least privilege to access rights?
- How is privileged access managed (e.g., PAM solution, just-in-time access)?
- Are privileged actions logged and auditable?

> **Response:**

---

**Q8.3** — How frequently are user access rights reviewed?
- Who is responsible for conducting access reviews?
- What is the process when excessive or unnecessary access is identified?

> **Response:**

---

**Q8.4** — Do you maintain a complete asset inventory covering hardware, software, and data assets?
- Does this inventory include cloud resources and shadow IT?
- How is the inventory kept current?

> **Response:**

---

**Q8.5** — How is access to sensitive customer data controlled and audited?
- Are access logs retained? For how long?
- Can you produce an access log for a specific customer dataset on request?

> **Response:**

---

**Q8.6** — What physical security controls govern access to facilities housing systems that process the assessor's data?
- If systems are hosted in third-party data centres: provide the data centre's physical security certifications.

> **Response:**

---

## Section 9 — Multi-Factor Authentication
*NIS2 Article 21(2)(j): Use of multi-factor authentication or continuous authentication solutions*

**Q9.1** — Is MFA enforced for all administrative and privileged access to systems that process or store the assessor's data?
- Does this include cloud management consoles, server administration, and database access?

> **Response:**

---

**Q9.2** — Is MFA enforced for all remote access to your internal systems (VPN, RDP, SSH, remote desktop)?
- Does this apply to contractors and third parties with remote access, not just employees?

> **Response:**

---

**Q9.3** — What MFA methods are supported and deployed?
- e.g., TOTP (authenticator app), SMS OTP, hardware tokens (YubiKey), FIDO2/WebAuthn, certificate-based
- Are phishing-resistant methods (FIDO2/WebAuthn, hardware tokens) required for high-privilege accounts?

> **Response:**

---

**Q9.4** — Are there any exceptions to MFA requirements within your organisation?
- If yes: What compensating controls are in place for exempted accounts?
- Who approves and reviews MFA exceptions?

> **Response:**

---

**Q9.5** — How is MFA enforcement monitored?
- Are failed MFA attempts logged and alerted?
- How are MFA bypass attempts detected?

> **Response:**

---

## Section 10 — Security Training & Awareness
*NIS2 Article 21(2)(g): Basic cyber hygiene practices and cybersecurity training*

**Q10.1** — Do all employees receive security awareness training upon joining and at least annually thereafter?
- Is training completion tracked and enforced?
- What platform or programme do you use?

> **Response:**

---

**Q10.2** — Do staff in security-sensitive roles (developers, sysadmins, security team) receive role-specific technical training?
- Examples: secure coding practices, cloud security, incident response.
- How are training needs assessed for specific roles?

> **Response:**

---

**Q10.3** — Do you conduct phishing simulation exercises?
- How frequently are simulations conducted?
- What metrics do you track (click rate, reporting rate)?
- Describe the trend over the past 12 months.

> **Response:**

---

**Q10.4** — How do you keep staff informed of emerging threats relevant to their roles?
- e.g., threat intelligence briefings, internal security newsletters, vendor advisories.

> **Response:**

---

**Q10.5** — What are the consequences for staff who do not complete mandatory security training?
- Is there an escalation process?
- Are completion rates reported to senior management?

> **Response:**

---

## Declaration

I confirm that the responses provided in this questionnaire are accurate and complete to the best of my knowledge. I understand that materially inaccurate responses may constitute grounds for contract termination.

| Field | Details |
|---|---|
| Signatory name | |
| Title | |
| Date signed | |
| Organisation | |

---

*Questionnaire version: 1.0 | Framework: EU NIS2 Article 21(2) | 50 questions across 10 domains*
