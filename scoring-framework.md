# NIS2 TPRA — Scoring Framework & Risk Rating Methodology

**Version:** 1.0  
**Framework reference:** EU NIS2 Directive (2022/2555), Article 21

---

## Overview

This framework translates vendor questionnaire responses into a structured risk rating. It is designed to be:

- **Consistent** — the same response receives the same score regardless of assessor
- **Auditable** — every score maps to a defined criterion
- **Proportionate** — domains more critical to NIS2 compliance carry higher weight
- **Actionable** — the output drives a specific risk decision and remediation requirement

---

## Part 1 — Response Scoring Scale

Every question in the vendor questionnaire is scored on a **0–3 scale**:

| Score | Level | Definition |
|---|---|---|
| **3** | **Managed / Optimised** | Control is fully implemented, documented, consistently applied, regularly tested or reviewed, and supported by independent evidence (audit report, certification, penetration test). Exceeds minimum expectations. |
| **2** | **Defined / Implemented** | Control is documented and consistently applied. Process is in place and operating. Evidence exists (internal policy, logs, records). No independent verification or some gaps in scope. |
| **1** | **Initial / Partial** | Some awareness or effort exists but implementation is incomplete, inconsistent, or not documented. Control cannot be relied upon. In-progress counts as 1. |
| **0** | **Not Implemented** | No evidence of the control. Vendor cannot demonstrate or describe a practice. Control is absent. |

### Handling "Not Applicable" Responses

If a vendor marks a question N/A:
- Assessor must judge whether N/A is genuinely applicable given the vendor's services and environment.
- If accepted: exclude the question from the domain score calculation (adjust the denominator accordingly).
- If rejected: treat as score 0 and note the disagreement.

---

## Part 2 — Domain Weights

Domain weights reflect the relative importance of each Article 21(2) security measure under NIS2, with emphasis on the areas regulators and incident investigations most commonly scrutinise.

| # | Domain | NIS2 Article 21(2) | Weight |
|---|---|---|---|
| 1 | Security Policies & Governance | (a) | 10% |
| 2 | Incident Handling | (b) | 15% |
| 3 | Business Continuity & DR | (c) | 12% |
| 4 | Supply Chain Security | (d) | 13% |
| 5 | Network & Information Systems Security | (e) | 12% |
| 6 | Patch Management & Vulnerability Handling | (e) | 10% |
| 7 | Cryptography | (h) | 8% |
| 8 | Access Control & Asset Management | (i) | 8% |
| 9 | Multi-Factor Authentication | (j) | 7% |
| 10 | Security Training & Awareness | (g) | 5% |
| | **Total** | | **100%** |

**Weight rationale:**
- **Incident Handling (15%)**: NIS2 Art. 23 mandates strict incident reporting timelines (24h / 72h / 30 days). Vendor capability here is a direct NIS2 compliance dependency.
- **Supply Chain Security (13%)**: Art. 21(2)(d) is a new obligation under NIS2 not present in NIS1. Regulators are actively focusing on this area.
- **BC/DR (12%)** and **Network Security (12%)**: Core operational resilience requirements tested during incidents and audits.
- **MFA (7%)**: Explicitly mandated in Art. 21(2)(j) but has a narrow scope — assessed in fewer questions.
- **Training (5%)**: Important but largely hygiene — failure here rarely causes primary incidents without failure in other domains.

---

## Part 3 — Score Calculation

### Step 1 — Score Individual Questions

Score each question 0–3 using the scale in Part 1.

### Step 2 — Calculate Domain Percentage

For each domain:

```
Domain Score (%) = (Sum of question scores in domain) / (Maximum possible score for domain) × 100
```

Where:
- **Maximum possible score** = number of questions in domain × 3
- If any questions are accepted as N/A, reduce the denominator accordingly

**Questions per domain and maximum scores:**

| Domain | Questions | Max Score |
|---|---|---|
| 1 — Governance | 6 | 18 |
| 2 — Incident Handling | 6 | 18 |
| 3 — BC / DR | 6 | 18 |
| 4 — Supply Chain | 6 | 18 |
| 5 — Network Security | 6 | 18 |
| 6 — Patch Management | 5 | 15 |
| 7 — Cryptography | 5 | 15 |
| 8 — Access Control | 6 | 18 |
| 9 — MFA | 5 | 15 |
| 10 — Training | 5 | 15 |
| **Total** | **56** | **168** |

> Note: The questionnaire contains 56 discrete scored questions across the 10 domains (six domains have 6 questions, four have 5), for a maximum raw score of 168. If any questions are accepted as N/A, reduce the relevant domain's denominator accordingly.

### Step 3 — Apply Domain Weights

```
Overall Score (%) = Σ (Domain Score % × Domain Weight)
```

Example for a single domain contributing to the overall:
- Incident Handling domain score: 72.2%
- Incident Handling weight: 15%
- Weighted contribution: 72.2% × 0.15 = **10.83 points**

Sum all ten weighted contributions for the final Overall Score.

### Step 4 — Assign Risk Rating

| Risk Rating | Overall Score | Meaning |
|---|---|---|
| **Low** | 85–100% | Vendor demonstrates strong, evidenced security posture across all NIS2 domains. Approve with standard monitoring. |
| **Medium** | 70–84% | Vendor demonstrates adequate security with identifiable gaps. Approve conditionally — require a time-bound remediation plan. |
| **High** | 50–69% | Vendor has material control weaknesses in one or more critical domains. Escalate to CISO. Do not renew contracts without remediation. |
| **Critical** | < 50% | Vendor lacks foundational security controls. Risk is unacceptable. Do not engage or suspend engagement. Immediate executive escalation. |

---

## Part 4 — Domain-Level Risk Flags

Even if the overall score is Medium or Low, certain **domain-level results** should trigger escalation regardless of the aggregate:

| Condition | Automatic Escalation |
|---|---|
| Any domain score < 33% (i.e., average score < 1 per question) | Escalate to High, regardless of overall |
| Incident Handling domain < 50% | Escalate to High — vendor cannot support NIS2 Art. 23 reporting obligations |
| Supply Chain domain < 40% | Escalate to High — vendor cannot demonstrate Art. 21(2)(d) compliance |
| MFA domain < 40% | Flag as High-priority remediation item; escalate if combined with other flags |
| Score of 0 on Q2.3 (customer incident notification) | Flag explicitly — this is a direct NIS2 compliance gap |

---

## Part 5 — Per-Question Scoring Guidance

The following guidance assists assessors in scoring responses consistently. These are minimum evidential thresholds.

### Domain 1 — Security Policies & Governance

| Question | Score 3 | Score 2 | Score 1 | Score 0 |
|---|---|---|---|---|
| Q1.1 — Security Policy | Current policy, board-approved, reviewed within 12 months, shared | Documented policy, reviewed within 24 months | Draft or undated policy | No policy |
| Q1.2 — Security Lead | Named CISO/ISO with board reporting line, clear authority | Named lead with defined responsibilities | Ad hoc responsibility, no dedicated role | No named owner |
| Q1.3 — Risk Assessment | Named methodology (ISO 27005/NIST), annual cadence, outputs approved | Structured process, not formally named, conducted annually | Informal risk reviews, irregular | No formal process |
| Q1.4 — Risk Register | Live register, reviewed quarterly, accepted risks formally approved | Register exists, reviewed annually | Register exists but not maintained | No register |
| Q1.5 — Policy Comms | Annual acknowledgement tracked in HR/LMS, violations investigated | Policies on intranet, completion not individually tracked | Policies shared informally | No formal comms process |
| Q1.6 — Certification | ISO 27001 or SOC 2 Type II in scope, current cert provided | Cert in progress / CSA STAR Level 1 | Self-assessment only | No certification, no plan |

### Domain 2 — Incident Handling

| Question | Score 3 | Score 2 | Score 1 | Score 0 |
|---|---|---|---|---|
| Q2.1 — IRP | Documented, tested (live drill) within 12 months | Documented, tabletop within 24 months | IRP exists but untested | No IRP |
| Q2.2 — Classification | Formal severity taxonomy, published SLAs | Taxonomy exists, SLAs informal | Ad hoc classification | No classification scheme |
| Q2.3 — Customer notification | Process documented, can meet NIS2 24h/72h timelines | Process exists, timeline may not meet NIS2 | Informal, reactive only | No notification process |
| Q2.4 — Log retention | Tamper-evident storage, 12+ months retention, access controlled | Centralised logs, retention ≥ 6 months | Some logging, inconsistent | Minimal or no logging |
| Q2.5 — Past incidents | Incidents occurred and were handled with documented post-mortems | Incidents occurred, resolved, limited documentation | Incidents occurred, poor handling | Significant unresolved incidents — also score 0 for vague or evasive responses that provide no substantive detail; non-disclosure without justification scores 0 |
| Q2.6 — 24/7 monitoring | Dedicated SOC (in-house or contracted), documented escalation | SIEM with alerting, on-call rota | Alert-based only, no on-call process | No monitoring |

### Domain 3 — Business Continuity & DR

| Question | Score 3 | Score 2 | Score 1 | Score 0 |
|---|---|---|---|---|
| Q3.1 — BCP/DRP existence | Both documented, service-specific, named owner | Both exist but generic | One exists, the other is draft | Neither exists |
| Q3.2 — RTO/RPO | Defined, tested, and contractually committed | Defined and tested informally | Defined but not tested | Not defined |
| Q3.3 — Testing | Annual full DR test, gaps tracked to closure | Annual tabletop or partial test | Tested more than 2 years ago | Never tested |
| Q3.4 — Backups | Encrypted, geo-redundant, restoration tested quarterly | Encrypted, off-site, tested annually | Off-site backups, untested | On-site only or unencrypted |
| Q3.5 — Redundancy | Multi-region active-active or tested active-passive | Multi-region active-passive, failover not recently tested | Single-region with cold standby | No redundancy |
| Q3.6 — Key person | All critical procedures documented, succession plans in place | Most procedures documented, some key person risk | Documentation exists for some roles | Undocumented, high key person dependency |

### Domain 4 — Supply Chain Security

| Question | Score 3 | Score 2 | Score 1 | Score 0 |
|---|---|---|---|---|
| Q4.1 — Sub-processor inventory | Complete, maintained, available on request with review date | Maintained, not always current | Partial inventory | No inventory |
| Q4.2 — Supplier requirements | Contractually binding security clauses, right-to-audit | Security requirements communicated, not contractually binding | Informal expectations only | No requirements imposed |
| Q4.3 — Supplier assessment | Structured assessment process with scoring, ongoing monitoring | Cert review at onboarding, no ongoing monitoring | Informal checks only | No assessment process |
| Q4.4 — SCA / SBOM | SCA tooling in pipeline, SBOM published or available on request | SCA tooling in place, no SBOM | Manual dependency review | No SCA, no SBOM |
| Q4.5 — Country-of-origin risk | Formal process, flagged components tracked | Some consideration, not formalised | Aware but no process | No consideration |
| Q4.6 — CI/CD security | Signed commits, branch protection, secrets in vault, pipeline isolated | Branch protection, secrets management, no signing | Some controls, inconsistently applied | No pipeline security controls |

### Domain 5 — Network & Systems Security

| Question | Score 3 | Score 2 | Score 1 | Score 0 |
|---|---|---|---|---|
| Q5.1 — Segmentation | Separate accounts/VPCs for prod/dev/test, micro-segmentation | Prod isolated from dev/test, limited micro-segmentation | Some segmentation, gaps exist | Flat network |
| Q5.2 — Pen testing | Annual external test by named firm, report available | Annual internal test or biennial external | Ad hoc or more than 2 years ago | Never tested |
| Q5.3 — Monitoring | SIEM with near-real-time alerting, tuned use cases | SIEM deployed, not fully tuned | Log aggregation only, no alerting | No centralised monitoring |
| Q5.4 — Vulnerability mgmt | Documented programme, tracked SLAs, metrics reported | Programme exists, SLAs informal | Ad hoc scanning | No vulnerability management |
| Q5.5 — Remote access | VPN/ZTNA with MFA, sessions logged | VPN with MFA, limited session logging | VPN without MFA or equivalent | No controlled remote access |
| Q5.6 — Cloud security | Security baseline enforced (CIS/vendor framework), automated drift detection | Baseline defined, partially enforced | Some cloud controls, no baseline | No cloud security controls |

### Domain 6 — Patch Management & Vulnerability Handling

| Question | Score 3 | Score 2 | Score 1 | Score 0 |
|---|---|---|---|---|
| Q6.1 — Patch policy | Documented SLAs: Critical ≤72h, High ≤7d, tracked and reported | Documented SLAs, tracking informal | Patching occurs but no defined SLAs | No patch policy |

> **Note on critical patch SLAs:** The ≤72h threshold for critical patches is a reasonable baseline for most environments. CISA's Known Exploited Vulnerabilities (KEV) catalogue and some sector-specific guidance (e.g., NIS2 Art. 21 implementing acts under discussion) push toward **24h for vulnerabilities under active exploitation**. If the vendor's emergency patching process (Q6.5) targets 24h for actively exploited CVEs, the combined posture may justify a score of 3 for Q6.1 even where the standard critical SLA is 72h. Document your reasoning. |
| Q6.2 — Vuln discovery | Multiple sources: NVD feeds, vendor advisories, SCA, SIEM | Two or more sources | Single source (e.g. vendor advisories only) | No systematic discovery |
| Q6.3 — VDP / bug bounty | Published VDP with security.txt, named contact, defined process | Security contact published, no formal process | No public disclosure channel | No process |
| Q6.4 — EOL management | EOL inventory maintained, formal migration plans, no unmanaged EOL | EOL tracked, migrations in progress | Some EOL awareness, ad hoc | EOL components in production, unmanaged |
| Q6.5 — Emergency patching | Documented emergency process, change freeze override authority | Emergency patching possible, process informal | Emergency patching possible but slow | No emergency process |

### Domain 7 — Cryptography

| Question | Score 3 | Score 2 | Score 1 | Score 0 |
|---|---|---|---|---|
| Q7.1 — Crypto policy | Documented policy, AES-256 at rest, TLS 1.3 in transit | Policy exists, strong standards, not formally reviewed | Policy exists, mixed standards | No crypto policy |
| Q7.2 — Key management | KMS or HSM, documented rotation schedules, revocation process | KMS deployed, rotation enabled, no HSM | Keys managed manually | Keys unmanaged or stored in plaintext |
| Q7.3 — TLS versions | TLS 1.3 preferred, TLS 1.2 allowed with strong ciphers, deprecated disabled, verified by scan | TLS 1.2 minimum enforced | TLS 1.0/1.1 present but being deprecated | Deprecated protocols enabled |
| Q7.4 — Data encryption | All sensitive data encrypted at rest including DB fields, verified | DB-level encryption, field-level for most sensitive data | Some databases encrypted | Unencrypted sensitive data |
| Q7.5 — Crypto review | Annual review against ENISA/NIST guidance, findings tracked | Last reviewed within 2 years | Ad hoc review | No review conducted |

### Domain 8 — Access Control & Asset Management

| Question | Score 3 | Score 2 | Score 1 | Score 0 |
|---|---|---|---|---|
| Q8.1 — Provisioning | Formal IAM process, ≤4h deprovisioning SLA, HR-triggered, verified | Documented process, timely in practice | Process exists, delays common | No formal process |
| Q8.2 — Least privilege | PAM solution, just-in-time access, privileged actions logged | PoLP applied, privileged accounts separated, no PAM | Some privilege separation | No privilege separation |
| Q8.3 — Access reviews | Quarterly reviews, manager-owned, exceptions tracked | Semi-annual reviews, manager-owned | Annual review | Access rarely reviewed |
| Q8.4 — Asset inventory | CMDB covering hardware, software, cloud, and data; updated continuously | CMDB exists, updated periodically | Partial inventory | No inventory |
| Q8.5 — Customer data access | Role-based, audit logs retained 12+ months, logs available on request | RBAC applied, audit logs retained <12 months | Access controlled but not logged | No access control or auditing |
| Q8.6 — Physical security | Third-party DC with ISO 27001 / SOC 2 physical scope; own offices with access control | DC certified, own offices have basic controls | DC certified only | No physical security controls described |

### Domain 9 — Multi-Factor Authentication

| Question | Score 3 | Score 2 | Score 1 | Score 0 |
|---|---|---|---|---|
| Q9.1 — Admin MFA | MFA enforced for all admin access including cloud consoles and DBs | MFA for most admin access, minor gaps | MFA for some admin access | No MFA for admin access |
| Q9.2 — Remote access MFA | MFA for all remote access including contractors | MFA for employees, gaps for contractors | MFA for VPN only | No MFA for remote access |
| Q9.3 — MFA methods | FIDO2/hardware tokens for privileged users, TOTP for standard users | Hardware tokens available, TOTP standard | TOTP only | SMS OTP only or no MFA |
| Q9.4 — MFA exceptions | No exceptions; any exception requires CISO approval and is time-limited | Exceptions exist, documented and reviewed | Exceptions exist, informally managed | Widespread MFA exceptions |
| Q9.5 — MFA monitoring | Failed attempts logged, alerted, bypass attempts detected | MFA failures logged, no automated alerting | Basic logging | No monitoring |

### Domain 10 — Security Training & Awareness

| Question | Score 3 | Score 2 | Score 1 | Score 0 |
|---|---|---|---|---|
| Q10.1 — Mandatory training | Annual, completion tracked in LMS, non-completion escalated to HR | Annual, tracked, no HR escalation | Training provided, completion not tracked | No mandatory training |
| Q10.2 — Role-specific training | Defined training per role (developer, admin, executive), tracked | Some role-specific content | Generic training only | No training |
| Q10.3 — Phishing simulations | Quarterly simulations, click rate declining, non-clickers reported | Bi-annual simulations | Annual simulation | No phishing simulations |
| Q10.4 — Threat intelligence | Regular briefings to relevant staff, threat intel integrated into training | Monthly newsletter or similar | Occasional ad hoc comms | No threat comms |
| Q10.5 — Enforcement | Non-completion escalates to HR within 30 days, exec reporting | Tracked, follow-up by security team | Tracked, minimal enforcement | Not tracked |

---

## Part 6 — Scoring Worksheet

Use the following table to record scores during assessment:

| Domain | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 | Raw Score | Max | Domain % | Weight | Weighted |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 — Governance | | | | | | | /18 | 18 | % | 10% | |
| 2 — Incident Handling | | | | | | | /18 | 18 | % | 15% | |
| 3 — BC / DR | | | | | | | /18 | 18 | % | 12% | |
| 4 — Supply Chain | | | | | | | /18 | 18 | % | 13% | |
| 5 — Network Security | | | | | | | /18 | 18 | % | 12% | |
| 6 — Patch Mgmt | | | | | | — | /15 | 15 | % | 10% | |
| 7 — Cryptography | | | | | | — | /15 | 15 | % | 8% | |
| 8 — Access Control | | | | | | | /18 | 18 | % | 8% | |
| 9 — MFA | | | | | | — | /15 | 15 | % | 7% | |
| 10 — Training | | | | | | — | /15 | 15 | % | 5% | |
| | | | | | | | | | | **Overall** | **%** |

---

## Part 7 — Risk Rating Thresholds and Required Actions

| Rating | Score | Contract Action | Required Next Steps |
|---|---|---|---|
| **Low** | 85–100% | Approve | Annual re-assessment. No remediation required. |
| **Medium** | 70–84% | Conditional approval | Issue remediation schedule within 14 days. Require vendor response plan within 30 days. Verify closure within 90 days. |
| **High** | 50–69% | Hold pending escalation | Escalate to CISO and Legal within 5 business days. Do not renew or expand contract until critical gaps are remediated. |
| **Critical** | < 50% | Do not engage / suspend | Immediate executive escalation. Legal to review contract termination rights. Risk-accept only with board sign-off. If the vendor relationship creates a NIS2 compliance gap that cannot be remediated (e.g., a critical ICT service provider with no incident notification capability), consider whether the gap itself constitutes a significant incident or risk that must be notified to the competent NIS2 supervisory authority. |

---

*Scoring framework version: 1.0 | Aligned to: EU 2022/2555 (NIS2) Article 21 | May 2026*
