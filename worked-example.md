# Worked Example: NIS2 Third-Party Risk Assessment
## VoltGrid Energy GmbH → Nexora Analytics B.V.

---

> **Assessor Note — Portfolio Demonstration**
> This document is a fictional worked example produced to demonstrate how the NIS2 TPRA template is applied in practice. All organisations, individuals, incidents, certificate numbers, and assessment outcomes are invented. This is not a real assessment and does not represent the security posture of any actual company. It is intended to show end-to-end use of the framework: questionnaire responses → scoring → risk rating → remediation schedule.

---

## Scenario Background

**Assessor:** VoltGrid Energy GmbH
A German electricity distribution network operator headquartered in Frankfurt. As an operator of essential infrastructure in the energy sector, VoltGrid is classified as an **NIS2 essential entity** under Germany's NIS2 transposition legislation. VoltGrid is subject to Article 21 security obligations and must demonstrate supplier due diligence to the German Federal Office for Information Security (BSI).

**Vendor being assessed:** Nexora Analytics B.V.
A Dutch SaaS company providing operational analytics and automated reporting to VoltGrid's grid management and trading teams. Nexora's platform ingests near-real-time grid telemetry data via a dedicated API integration and generates daily operational reports consumed by VoltGrid engineers. Nexora processes **operational (non-personal) data** but has API-level network integration into VoltGrid's operational data environment.

**Vendor tier assigned:** Tier 1 — Critical
*(Core operational service + API-level network integration + near-real-time operational data)*

**Assessment trigger:** Annual Tier 1 review, coinciding with Nexora's upcoming contract renewal.

**Assessment method:** Questionnaire + evidence review under NDA. No on-site audit conducted this cycle.

---

## Vendor Questionnaire Responses (Summarised)

The following summarises Nexora's responses to the 50-question NIS2 vendor questionnaire. Full responses and supporting evidence are retained in VoltGrid's GRC system.

### Section 1 — Security Policies & Governance

| Q | Summary of Response | Evidence Provided |
|---|---|---|
| Q1.1 | Information Security Policy maintained, board-approved, last reviewed March 2026. | Policy excerpt shared under NDA |
| Q1.2 | Dedicated ISO (Isabel Hartman) reporting to CTO. Has authority to halt operations on security grounds. | Organisation chart |
| Q1.3 | ISO 27005 methodology. Annual risk assessment completed January 2026. Outputs approved by CTO. | Risk assessment summary |
| Q1.4 | Risk register maintained in Confluence. Reviewed quarterly. Accepted risks require CTO sign-off. | Screenshot of register index |
| Q1.5 | Policies hosted on internal Confluence. Staff complete annual acknowledgement tracked in HR system. Violations trigger disciplinary process. | LMS completion report (Q1 2026) |
| Q1.6 | ISO/IEC 27001:2022 certified. Cert No. NL-27001-2024-4471. Issuer: DNV Netherlands. Scope covers analytics platform. Expiry: November 2026. | Certificate provided |

### Section 2 — Incident Handling

| Q | Summary of Response | Evidence Provided |
|---|---|---|
| Q2.1 | IRP documented and maintained. Last reviewed January 2026. Most recent test: tabletop exercise, November 2024 (18 months prior to assessment). | IRP table of contents + exercise summary |
| Q2.2 | Four-level severity taxonomy (P1–P4). P1 target: 15-min response, 4h containment. | Incident classification policy |
| Q2.3 | Customer notification process documented. P1 incidents: customer notified within 24h. Vendor is aware of NIS2 72h reporting requirement but has not formally mapped its internal process to this timeline. | Notification procedure extract |
| Q2.4 | Centralised logs via Datadog. Retention: 13 months. Logs in a separate AWS account. Access restricted to security team. | Datadog config screenshot |
| Q2.5 | Two incidents in the past 24 months: (1) Targeted phishing campaign, March 2025 — two accounts compromised, contained within 6h, no customer data affected, post-mortem completed. (2) Misconfigured S3 bucket, September 2024 — internal analytics data briefly public, detected via automated scan within 2h, VoltGrid not impacted, affected customers notified. | Post-mortem summaries (redacted) |
| Q2.6 | No dedicated SOC. Security monitored via Datadog SIEM with alert rules. On-call rota covers out-of-hours alerts. Escalation runbooks exist. | On-call schedule and runbook index |

### Section 3 — Business Continuity & DR

| Q | Summary of Response | Evidence Provided |
|---|---|---|
| Q3.1 | BCP and DRP both documented. DRP is service-specific to the analytics platform. BCP owner: Head of Operations. DRP owner: CTO. | Document register |
| Q3.2 | RTO: 4 hours. RPO: 1 hour. Defined in SLA and tested in annual DR exercise. | SLA extract |
| Q3.3 | DR test conducted annually. Most recent: October 2025. Full failover to eu-central-1 executed. Failover succeeded; two gaps identified (DB replica lag spike, VPN reconfiguration delay). Gaps tracked in Jira, both closed by December 2025. | Test report executive summary |
| Q3.4 | Daily automated backups. Encrypted (AES-256). Geo-redundant: primary eu-west-1, secondary eu-central-1. Retention: 30 days. Restoration tested quarterly. Last restoration test: February 2026 — successful. | Backup policy + test log |
| Q3.5 | Multi-region active-passive. Primary: eu-west-1. Failover: eu-central-1. Failover trigger is automated via Route 53 health checks with manual override. | Architecture diagram |
| Q3.6 | Runbooks exist for most critical operational procedures. However, two senior engineering roles (Platform Lead, Data Pipeline Lead) have unique operational knowledge not fully documented. Succession planning acknowledged as a gap. | Runbook register |

### Section 4 — Supply Chain Security

| Q | Summary of Response | Evidence Provided |
|---|---|---|
| Q4.1 | Sub-processor list maintained. Key processors: AWS (eu-west-1, eu-central-1), Datadog (EU region), Auth0 (EU region). List reviewed at onboarding and on change. | Sub-processor register |
| Q4.2 | Nexora issues a one-page security questionnaire to suppliers. Responses are not formally scored. Security obligations are not contractually binding in current supplier agreements. | Sample questionnaire |
| Q4.3 | New suppliers reviewed informally — Nexora checks whether the supplier holds ISO 27001 or SOC 2. No structured scoring or ongoing monitoring beyond annual certificate expiry check. | No formal assessment records |
| Q4.4 | Dependabot enabled across all GitHub repos for automated dependency vulnerability alerts. PRs auto-raised for critical CVEs. SBOM not yet published or formally maintained. | GitHub Dependabot config screenshot |
| Q4.5 | No formal country-of-origin or geopolitical risk process in place. Nexora uses AWS EU regions and EU-based sub-processors but has not conducted a structured review of component origins or jurisdiction risks. | None |
| Q4.6 | CI/CD via GitHub Actions. Branch protection enforced on main (required review + passing CI). Secrets managed via AWS Secrets Manager. Commit signing not enforced. Pipeline runs on isolated GitHub-hosted runners. | GitHub branch protection config |

### Section 5 — Network & Information Systems Security

| Q | Summary of Response | Evidence Provided |
|---|---|---|
| Q5.1 | Production, staging, and development environments hosted in separate AWS accounts. VPC peering not enabled between accounts. Egress controlled via NAT gateways. | AWS account architecture diagram |
| Q5.2 | Annual penetration test by Securitas NL B.V. (external firm). Most recent: October 2025. Two high findings and four medium findings; all remediated by December 2025. Report available under NDA. | Executive pentest summary |
| Q5.3 | Datadog SIEM deployed. Log sources: AWS CloudTrail, VPC Flow Logs, application logs, Auth0 events. Detection rules tuned for top MITRE ATT&CK techniques. | Datadog dashboard screenshot |
| Q5.4 | Vulnerability management programme documented. Internal SLAs: Critical ≤72h, High ≤7 days, Medium ≤30 days. Tracking via Jira. Metrics reviewed monthly. | Vulnerability management policy |
| Q5.5 | Remote access via Tailscale VPN with MFA enforced on VPN authentication. SSH access via certificate-based auth (no password auth). Session logs in Datadog. | Tailscale config + SSH policy |
| Q5.6 | AWS Security Hub enabled. CIS AWS Foundations Benchmark v2.0 enforced via AWS Config rules. GuardDuty enabled. SCPs restrict high-risk actions (no public S3, no root account key creation). Config drift triggers PagerDuty alert. | Security Hub compliance report |

### Section 6 — Patch Management & Vulnerability Handling

| Q | Summary of Response | Evidence Provided |
|---|---|---|
| Q6.1 | Patch management policy documented. SLAs: Critical ≤72h, High ≤7 days, Medium ≤30 days. Tracked in Jira, monthly reporting to security team. | Patch policy |
| Q6.2 | CVE discovery via: NVD RSS feeds, AWS Security Bulletins, GitHub Dependabot, Datadog threat intel integration. Triage owned by Platform Lead. | Triage SOP |
| Q6.3 | No VDP or bug bounty. No security.txt published. Security contact listed as a generic support email on the public website. | None |
| Q6.4 | EOL software tracked in Confluence CMDB. Current tracked item: Python 3.9 (EOL October 2025) — migration to Python 3.12 in progress, target Q2 2026. No other unmanaged EOL components. | CMDB EOL register |
| Q6.5 | Emergency patching SOP documented. CISO can invoke change freeze override. Target for actively exploited critical CVEs: 24h. | Emergency patch SOP |

### Section 7 — Cryptography

| Q | Summary of Response | Evidence Provided |
|---|---|---|
| Q7.1 | Cryptography policy documented. Data at rest: AES-256. Data in transit: TLS 1.3 (TLS 1.2 permitted with ECDHE + AES-GCM cipher suites only). | Cryptography policy |
| Q7.2 | AWS KMS used for key management. CMKs per service. Key rotation enabled: annual. No HSM. No documented revocation procedure beyond KMS key disabling. | KMS config screenshot |
| Q7.3 | TLS 1.3 default on all external endpoints. TLS 1.0 and 1.1 disabled. Verified via quarterly SSL Labs scans (last scan: March 2026 — all A or A+ ratings). | SSL Labs report |
| Q7.4 | RDS instances encrypted at rest via KMS. S3 buckets: SSE-S3. EBS volumes encrypted. Application-level AES-256-GCM for API keys stored in the database. | AWS config audit |
| Q7.5 | Crypto configuration last reviewed internally in 2024. No formal ENISA or NIST alignment check conducted. Next review planned H2 2026. | Internal review notes (summary only) |

### Section 8 — Access Control & Asset Management

| Q | Summary of Response | Evidence Provided |
|---|---|---|
| Q8.1 | User provisioning via Okta. Deprovisioning SLA: 4h for leavers (HR triggers automated offboarding workflow). Contractors: manual deprovisioning within 8h. Quarterly verification via Okta vs HR records. | Okta config + HR workflow diagram |
| Q8.2 | Principle of least privilege applied. IAM Identity Center (SSO) for AWS. Privileged access via temporary elevated roles (4h session tokens). No standing privileged accounts. All privileged actions logged to CloudTrail. | IAM Identity Center config |
| Q8.3 | Quarterly access reviews. Manager-owned. Okta generates per-team access reports. Excess access removed within 5 days. | Last quarterly review summary (Q1 2026) |
| Q8.4 | CMDB in Confluence covers: AWS resources (via AWS Config inventory), software licences, endpoints. Known gap: shadow IT not systematically detected. No MDM for BYOD devices. | CMDB policy |
| Q8.5 | Customer data access restricted by RBAC in application layer. CloudTrail logs all API access, 13-month retention. Access log extract available within 48h on request. | RBAC policy + CloudTrail retention config |
| Q8.6 | Systems hosted in AWS EU data centres (AWS SOC 2 Type II and ISO 27001 scope covers physical security). Nexora Amsterdam office: badge access, CCTV, visitor log. | AWS compliance reference + office access policy |

### Section 9 — Multi-Factor Authentication

| Q | Summary of Response | Evidence Provided |
|---|---|---|
| Q9.1 | MFA enforced for all users via Okta. AWS console access requires MFA via IAM Identity Center. Database access via IAM authentication — no direct DB credentials. | Okta MFA policy screenshot |
| Q9.2 | Tailscale VPN requires MFA. SSH via certificate auth. All remote access sessions require Okta authentication. Contractors subject to same MFA policy. | Tailscale config + contractor onboarding policy |
| Q9.3 | Standard users: TOTP via Okta Verify. Privileged accounts (admin, DevOps): YubiKey hardware tokens mandatory. FIDO2/WebAuthn under evaluation for broader rollout (Q3 2026). | Okta authenticator report |
| Q9.4 | No standing MFA exceptions. Any exception requires written CISO approval, is time-limited (max 30 days), and requires a compensating control (IP allowlisting). | Exception policy |
| Q9.5 | Failed MFA attempts trigger Datadog alert at ≥3 failures in 5 minutes. Okta ThreatInsight enabled for credential stuffing detection. | Okta ThreatInsight config |

### Section 10 — Security Training & Awareness

| Q | Summary of Response | Evidence Provided |
|---|---|---|
| Q10.1 | Annual security awareness training mandatory for all staff via KnowBe4. Tracked in LMS. Non-completion: 30-day reminder, then HR escalation. | LMS completion report (97% completion, Q1 2026) |
| Q10.2 | Developers: OWASP Top 10 annually, secure code review bi-annually. DevOps team: AWS Security specialty training. | Training records by role |
| Q10.3 | Quarterly phishing simulations via KnowBe4. Click rate: Q1 2025: 12%, Q2: 9%, Q3: 6%, Q4: 5%, Q1 2026: 4%. Clickers receive immediate remedial training. Reporting rate: 61% (Q1 2026). | KnowBe4 campaign reports |
| Q10.4 | Monthly security newsletter distributed to all staff. CISO presents quarterly threat briefing to engineering team. AWS Security Bulletins shared with DevOps team. | Newsletter archive |
| Q10.5 | Completion tracked in LMS. Non-completion escalated to HR after 30 days. Completion rates reported to CTO monthly. Mandatory before annual performance review sign-off. | LMS policy |

---

## Scoring

### Domain 1 — Security Policies & Governance

| Q | Score | Rationale |
|---|---|---|
| Q1.1 | 3 | Current policy, board-approved, reviewed March 2026, evidence provided |
| Q1.2 | 3 | Named ISO with defined remit and escalation authority, org chart provided |
| Q1.3 | 3 | ISO 27005, annual cadence, CTO approval, assessment summary shared |
| Q1.4 | 3 | Live register, quarterly reviews, formal approval for residual risks |
| Q1.5 | 2 | Annual acknowledgement tracked in HR/LMS; hosted on Confluence. Not individually tested for comprehension — scored 2 not 3 |
| Q1.6 | 3 | ISO 27001:2022 in scope covering analytics platform, current, certificate provided |

**Raw: 17/18 | Domain %: 94.4% | Weighted contribution: 9.44**

---

### Domain 2 — Incident Handling

| Q | Score | Rationale |
|---|---|---|
| Q2.1 | 2 | IRP documented and reviewed; tabletop exercise was 18 months ago — not within 12 months required for a score of 3 |
| Q2.2 | 3 | Formal P1–P4 taxonomy with documented response and containment SLAs |
| Q2.3 | 2 | Notification process documented and timely (24h for P1); however, formal mapping to NIS2 Art. 23 timeline (24h early warning / 72h full notification) is absent |
| Q2.4 | 3 | Centralised logging in a separate AWS account, 13-month retention, access restricted to security team |
| Q2.5 | 2 | Two incidents in 24 months; both handled with post-mortems and customer notification where required. Score reflects competent handling, not penalised for disclosure |
| Q2.6 | 1 | No dedicated SOC. SIEM alerting plus on-call rota is reasonable for company size but lacks documented out-of-hours response SLAs |

**Raw: 13/18 | Domain %: 72.2% | Weighted contribution: 10.83**

---

### Domain 3 — Business Continuity & DR

| Q | Score | Rationale |
|---|---|---|
| Q3.1 | 3 | Both BCP and DRP documented, service-specific, named owners |
| Q3.2 | 3 | RTO 4h / RPO 1h, defined in SLA, validated through annual DR test |
| Q3.3 | 2 | Annual full DR test with gaps identified and closed — good practice. Score 2 rather than 3 because gaps were identified in the most recent test, indicating the process is still maturing |
| Q3.4 | 3 | Daily encrypted backups, geo-redundant storage, quarterly restoration testing, recent successful test |
| Q3.5 | 2 | Multi-region active-passive with automated failover. No active-active; RPO/RTO targets depend on replication health which is not continuously validated |
| Q3.6 | 1 | Two critical engineering roles with undocumented operational knowledge acknowledged as a gap with no defined remediation timeline |

**Raw: 14/18 | Domain %: 77.8% | Weighted contribution: 9.33**

---

### Domain 4 — Supply Chain Security

| Q | Score | Rationale |
|---|---|---|
| Q4.1 | 3 | Sub-processor register maintained, complete, available on request, reviewed on change events |
| Q4.2 | 1 | Questionnaire issued to suppliers but not formally scored. Security obligations not contractually binding — minimal practical assurance |
| Q4.3 | 1 | Cert-check only at onboarding, no structured scoring, no ongoing monitoring beyond annual certificate expiry. Not a risk-managed process |
| Q4.4 | 2 | Dependabot provides automated SCA across all repos. No SBOM published — limits downstream assessment transparency |
| Q4.5 | 0 | No country-of-origin or geopolitical risk process. Vendor uses EU infrastructure but has not conducted any structured review. See scoring note in scoring-framework.md |
| Q4.6 | 2 | Branch protection enforced, secrets in AWS Secrets Manager, isolated pipeline runners. Commit signing not enforced — gap in build pipeline integrity |

**Raw: 9/18 | Domain %: 50.0% | Weighted contribution: 6.50**

---

### Domain 5 — Network & Information Systems Security

| Q | Score | Rationale |
|---|---|---|
| Q5.1 | 3 | Separate AWS accounts for prod/staging/dev, no VPC peering between accounts, controlled egress |
| Q5.2 | 3 | Annual external pentest by named firm, October 2025, high findings remediated, executive report available |
| Q5.3 | 2 | Datadog SIEM with MITRE-aligned detection rules. Alert review relies on on-call rota without documented SLA for after-hours response — not scored 3 |
| Q5.4 | 3 | Documented programme, defined SLAs (Critical ≤72h), Jira tracking, monthly metrics reporting |
| Q5.5 | 3 | Tailscale VPN with MFA, certificate-based SSH, session logging in Datadog |
| Q5.6 | 2 | Security Hub, CIS Benchmarks v2.0 enforced via Config, GuardDuty, SCPs. No evidence of regular baseline review against updated CIS benchmark versions |

**Raw: 16/18 | Domain %: 88.9% | Weighted contribution: 10.67**

---

### Domain 6 — Patch Management & Vulnerability Handling

| Q | Score | Rationale |
|---|---|---|
| Q6.1 | 3 | Documented policy, SLAs defined (Critical ≤72h), Jira tracking, monthly reporting |
| Q6.2 | 3 | Multi-source discovery: NVD feeds, AWS bulletins, Dependabot, Datadog threat intel. Named triage owner |
| Q6.3 | 0 | No VDP, no bug bounty, no security.txt. No formal route for responsible disclosure |
| Q6.4 | 2 | EOL register maintained, Python 3.9 migration in progress with defined timeline, no other unmanaged EOL |
| Q6.5 | 3 | Emergency SOP with CISO override authority and a 24h target for actively exploited CVEs |

**Raw: 11/15 | Domain %: 73.3% | Weighted contribution: 7.33**

---

### Domain 7 — Cryptography

| Q | Score | Rationale |
|---|---|---|
| Q7.1 | 3 | Documented policy, AES-256 at rest, TLS 1.3 in transit with TLS 1.2 fallback on strong ciphers only |
| Q7.2 | 2 | AWS KMS with per-service CMKs, annual rotation. No HSM; revocation procedure not formally documented |
| Q7.3 | 3 | TLS 1.3 default, deprecated protocols disabled, quarterly SSL Labs verification (A+) |
| Q7.4 | 3 | RDS, S3, EBS all encrypted at rest; application-level encryption for API keys |
| Q7.5 | 2 | Last internal review 2024; no formal ENISA/NIST alignment check; next review planned H2 2026 |

**Raw: 13/15 | Domain %: 86.7% | Weighted contribution: 6.93**

---

### Domain 8 — Access Control & Asset Management

| Q | Score | Rationale |
|---|---|---|
| Q8.1 | 3 | Okta-automated offboarding, 4h SLA for employees, HR-triggered, quarterly verification against HR records |
| Q8.2 | 3 | IAM Identity Center SSO, just-in-time 4h elevated sessions, no standing privileged accounts, CloudTrail audit |
| Q8.3 | 3 | Quarterly reviews, manager-owned, automated per-team reporting, excess access removed within 5 days |
| Q8.4 | 2 | AWS Config inventory + Confluence CMDB covers most assets. Shadow IT not systematically detected; no MDM for BYOD |
| Q8.5 | 2 | RBAC applied, CloudTrail 13-month retention, access extracts available on request. No evidence of regular customer-data access log reviews |
| Q8.6 | 2 | AWS physical security under SOC 2 / ISO 27001. Own office has badge access and CCTV — reasonable but not independently certified |

**Raw: 15/18 | Domain %: 83.3% | Weighted contribution: 6.67**

---

### Domain 9 — Multi-Factor Authentication

| Q | Score | Rationale |
|---|---|---|
| Q9.1 | 3 | Okta enforces MFA for all users; AWS console via IAM Identity Center; DB via IAM auth — no direct credentials |
| Q9.2 | 3 | VPN MFA enforced, SSH certificate auth, contractor policy consistent with employee policy |
| Q9.3 | 2 | YubiKey hardware tokens for privileged accounts — good. Standard users on TOTP only. FIDO2 not yet deployed broadly |
| Q9.4 | 3 | No standing exceptions. Written CISO approval required, time-limited to 30 days, compensating control mandatory |
| Q9.5 | 3 | Okta MFA event logging, automated alerting on ≥3 failures in 5 minutes, ThreatInsight for credential stuffing |

**Raw: 14/15 | Domain %: 93.3% | Weighted contribution: 6.53**

---

### Domain 10 — Security Training & Awareness

| Q | Score | Rationale |
|---|---|---|
| Q10.1 | 3 | Annual mandatory training via KnowBe4, tracked in LMS, 97% completion, HR escalation for non-completion |
| Q10.2 | 3 | Role-specific training for developers (OWASP Top 10) and DevOps (AWS Security), tracked by role |
| Q10.3 | 3 | Quarterly phishing simulations, click rate 12% → 4% over 12 months, 61% reporting rate, remedial training for clickers |
| Q10.4 | 2 | Monthly newsletter + quarterly CISO briefings. No evidence of targeted threat intelligence by business function |
| Q10.5 | 3 | LMS tracked, HR escalation after 30 days, linked to annual performance review sign-off, CTO reporting |

**Raw: 14/15 | Domain %: 93.3% | Weighted contribution: 4.67**

---

## Score Summary

| # | Domain | Raw | Max | Domain % | Weight | Weighted |
|---|---|---|---|---|---|---|
| 1 | Security Policies & Governance | 17 | 18 | 94.4% | 10% | 9.44 |
| 2 | Incident Handling | 13 | 18 | 72.2% | 15% | 10.83 |
| 3 | Business Continuity & DR | 14 | 18 | 77.8% | 12% | 9.33 |
| 4 | Supply Chain Security | 9 | 18 | 50.0% | 13% | 6.50 |
| 5 | Network & Systems Security | 16 | 18 | 88.9% | 12% | 10.67 |
| 6 | Patch Management | 11 | 15 | 73.3% | 10% | 7.33 |
| 7 | Cryptography | 13 | 15 | 86.7% | 8% | 6.93 |
| 8 | Access Control & Asset Management | 15 | 18 | 83.3% | 8% | 6.67 |
| 9 | MFA | 14 | 15 | 93.3% | 7% | 6.53 |
| 10 | Training & Awareness | 14 | 15 | 93.3% | 5% | 4.67 |
| | **Overall** | | | | | **78.90%** |

---

## Overall Risk Rating

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   OVERALL SCORE:    78.9%                                   │
│                                                             │
│   RISK RATING:      MEDIUM                                  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Thresholds:** Low ≥85% | Medium 70–84% | High 50–69% | Critical <50%

---

## Domain Escalation Flags

| Condition | Result |
|---|---|
| Any domain score < 33% | No |
| Incident Handling < 50% | No (72.2%) — see Finding F2 |
| Supply Chain Security < 40% | No (50.0%) — see Finding F1 |
| MFA domain < 40% | No (93.3%) |
| Q2.3 scored 0 (no notification process) | No — scored 2, but NIS2 Art. 23 mapping is absent |

**No automatic escalation triggers fired. Overall rating stands at Medium.**

---

## Key Findings

### Strengths

- **ISO 27001:2022 certified** in scope for the analytics platform — strong independent assurance across the ISMS baseline.
- **Exceptional MFA posture** (93.3%): hardware tokens for privileged users, no standing exceptions, automated credential stuffing detection.
- **Strong security training programme**: quarterly phishing simulations with a measurable click rate improvement (12% → 4%), role-specific technical training.
- **Robust network security**: isolated AWS accounts, annual external penetration testing, multi-source vulnerability discovery.
- **Well-managed access control**: just-in-time privileged access via temporary session tokens, automated offboarding, quarterly access reviews.

### Gaps & Weaknesses

| Ref | Domain | Finding | Score | Risk Impact |
|---|---|---|---|---|
| F1 | Supply Chain | No structured supplier assessment process. Security requirements not contractually binding on Nexora's sub-processors. No SBOM published. | Q4.2: 1, Q4.3: 1 | Nexora cannot demonstrate Art. 21(2)(d) compliance in its own supply chain — creates indirect risk for VoltGrid's NIS2 position |
| F2 | Supply Chain | No country-of-origin or geopolitical risk assessment. | Q4.5: 0 | Potential exposure to jurisdictional risks that cannot currently be quantified |
| F3 | Incident Handling | IRP last tested via tabletop 18 months ago. No documented out-of-hours alert response SLA. | Q2.1: 2, Q2.6: 1 | Response capability cannot be fully assured; may not support VoltGrid's NIS2 notification obligations if Nexora is the incident source |
| F4 | Incident Handling | NIS2 Art. 23 notification timeline (24h early warning / 72h full notification) not formally mapped to Nexora's internal incident process. | Q2.3: 2 | VoltGrid's own NIS2 reporting could be delayed by Nexora's undefined downstream notification sequence |
| F5 | Patch Management | No Vulnerability Disclosure Programme. No security.txt published. | Q6.3: 0 | No formal route for responsible external disclosure — increases risk of uncoordinated or public disclosure |
| F6 | Business Continuity | Two critical engineering roles with undocumented operational knowledge. No succession plan. | Q3.6: 1 | Key person risk could extend actual recovery time beyond the stated 4h RTO in specific failure scenarios |
| F7 | Supply Chain / CI-CD | Commit signing not enforced in the CI/CD pipeline. | Q4.6: 2 | A compromised developer account could introduce unsigned changes to the production build without a verifiable audit trail |

---

## Remediation Schedule

| # | Finding | Remediation Required | Deadline | Verification |
|---|---|---|---|---|
| R1 | F1 | Develop a structured supplier security assessment process with a formal scoring rubric. Add binding security clauses to all critical sub-processor contracts. | 90 days | Updated supplier policy + sample contract clause |
| R2 | F3 | Conduct an IRP tabletop or live exercise. Update the IRP. Document out-of-hours response SLAs in the on-call runbook. | 60 days | Exercise summary report |
| R3 | F4 | Formally map Nexora's internal incident notification process to NIS2 Art. 23 timelines. Provide VoltGrid with the mapped procedure. | 60 days | Updated notification procedure document |
| R4 | F5 | Publish a VDP with a security.txt file on the public domain and a named security disclosure contact. | 60 days | Public URL confirmed |
| R5 | F6 | Document operational runbooks for Platform Lead and Data Pipeline Lead roles. Define succession for both. | 90 days | Updated runbook register |
| R6 | F7 | Enforce commit signing on the main branch in all production CI/CD pipelines. | 90 days | GitHub branch protection config showing required signed commits |
| R7 | F2 | Conduct an initial country-of-origin risk review covering all critical technology components and sub-processors. | 120 days | Risk review output document |

---

## Risk Decision

**Decision:** Conditional approval — **contract renewal approved subject to completion of remediation schedule.**

**Rationale:** Nexora demonstrates a strong security baseline evidenced by ISO 27001 certification, robust access controls, and high MFA and training scores. The supply chain gaps (F1, F2) and incomplete NIS2 incident notification mapping (F4) are material for VoltGrid's own compliance position under Art. 21(2)(d) and Art. 23, but are remediable within 60–120 days and do not justify service suspension given the strong controls in all other domains.

**Conditions:**
1. Nexora to provide written acknowledgement of this remediation schedule within 14 days.
2. R2 (IRP exercise) and R3 (NIS2 notification mapping) to be completed before the next joint incident response exercise.
3. Failure to close R1, R2, R3, and R4 within stated deadlines will trigger reassessment at High risk and initiation of contract review.

**Next review date:** May 2027 (annual) or on material change to Nexora's infrastructure, sub-processors, or service scope.

---

*Worked example version: 1.0 | All entities, incidents, and findings are fictional | Portfolio demonstration only*
