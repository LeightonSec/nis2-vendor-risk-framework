# NIS2 Third-Party Risk Assessment (TPRA) Template

> A vendor risk assessment framework aligned to the EU NIS2 Directive (EU 2022/2555), suitable for organisations subject to NIS2 obligations or those demonstrating supply-chain due diligence as best practice.

---

## What Is NIS2?

The **Network and Information Security Directive 2 (NIS2 / EU 2022/2555)** is the EU's primary cybersecurity legislation for critical and important entities. It entered into force January 2023 and required EU Member State transposition by **17 October 2024**.

NIS2 introduces **binding supply-chain security obligations** under **Article 21(2)(d)**, requiring covered entities to assess and manage cybersecurity risks posed by their suppliers and service providers. Supervisory authorities can inspect evidence of this due diligence. Fines reach **€10M or 2% of global turnover** for essential entities.

### Who Is Covered?

NIS2 applies to **essential** and **important** entities across 18 sectors:

| Essential Entities | Important Entities |
|---|---|
| Energy, Transport, Banking | Postal & Courier Services |
| Financial Market Infrastructure | Waste Management |
| Health, Drinking Water | Chemicals, Food |
| Digital Infrastructure (IXPs, DNS, TLD) | Manufacturing |
| ICT Service Management | Digital Providers |
| Public Administration | Research |
| Space | |

**Thresholds (general):** 250+ employees or €50M+ turnover (essential); 50+ employees or €10M+ turnover (important). Member States may expand scope.

---

## NIS2 Article 21 Security Domains — Template Mapping

| # | Domain | Article 21(2) Reference |
|---|---|---|
| 1 | Security Policies & Governance | (a) |
| 2 | Incident Handling | (b) |
| 3 | Business Continuity & Disaster Recovery | (c) |
| 4 | Supply Chain Security | (d) |
| 5 | Network & Information Systems Security | (e) |
| 6 | Patch Management & Vulnerability Handling | (e) |
| 7 | Cryptography | (h) |
| 8 | Access Control & Asset Management | (i) |
| 9 | Multi-Factor Authentication | (j) |
| 10 | Security Training & Awareness | (g) |

---

## Repository Structure

```
nis2-tpra/
├── README.md                        ← You are here
├── vendor-questionnaire.md          ← Questionnaire sent to vendors (56 questions)
├── scoring-framework.md             ← Scoring rubric, domain weights, risk rating methodology
├── assessment-report-template.md   ← Blank fillable report produced per vendor
└── worked-example.md               ← Fictional end-to-end assessment (Nexora Analytics)
```

---

## How to Use This Template

### Step 1 — Tier Your Vendors

Not every supplier warrants the same depth of assessment. Prioritise by:

- **Criticality**: Does this vendor underpin a service you deliver under NIS2?
- **Data access**: Do they process personal data, operational data, or classified information?
- **Integration depth**: Do they have network access, code deployment rights, or admin credentials?
- **Regulatory status**: Are they a managed service provider in scope of NIS2 Art. 28, or otherwise subject to the Art. 21 security measures as an essential or important entity?

| Tier | Criteria | Assessment Frequency |
|---|---|---|
| **Tier 1 — Critical** | Core service, sensitive data, network-level access | Annual full assessment |
| **Tier 2 — High** | Important service, limited data access | Annual questionnaire |
| **Tier 3 — Standard** | Non-critical, no sensitive data | Biennial or on-change |

### Step 2 — Send the Questionnaire

Distribute [`vendor-questionnaire.md`](vendor-questionnaire.md) to the vendor's security or compliance contact. Request responses within **15–20 business days**. Always request supporting evidence — policies, certificates, and audit reports should accompany responses.

### Step 3 — Score the Responses

Apply the rubric in [`scoring-framework.md`](scoring-framework.md). Each response is scored 0–3. Domain scores are weighted and combined into an overall percentage.

| Risk Rating | Overall Score | Recommended Action |
|---|---|---|
| **Low** | 85–100% | Approve. Standard annual review. |
| **Medium** | 70–84% | Conditional approval. Require remediation plan within 90 days. |
| **High** | 50–69% | Escalate to CISO. Remediation required before contract renewal. |
| **Critical** | < 50% | Do not engage / suspend engagement. Immediate executive escalation. |

### Step 4 — Complete the Assessment Report

Record all findings in [`assessment-report-template.md`](assessment-report-template.md). This is your auditable record of third-party due diligence, presentable to regulators during NIS2 supervisory inspections.

### Step 5 — Track Remediation

For Medium/High/Critical vendors, issue a remediation schedule with named actions and deadlines. Re-assess after the deadline.

---

## Evidence Hierarchy

When scoring vendor responses, weight supporting evidence as follows:

| Rank | Evidence Type | Notes |
|---|---|---|
| 1 | Independent audit reports | ISO 27001 cert, SOC 2 Type II, CSA STAR Level 2 |
| 2 | Penetration test summaries | Must be within 12 months, from named external firm |
| 3 | Regulatory certifications | PCI-DSS, DORA attestations, Cyber Essentials Plus |
| 4 | Documented policies | Shared under NDA; verify version dates |
| 5 | Vendor self-attestation | Lowest weight — corroborate where possible |

---

## See It In Practice

[`worked-example.md`](worked-example.md) walks through a complete assessment of **Nexora Analytics B.V.**, a fictional SaaS analytics vendor, assessed by **VoltGrid Energy GmbH**, a fictional German electricity distribution operator subject to NIS2 as an essential entity.

The example includes vendor responses, applied scoring, domain breakdowns, an overall risk rating, and a remediation schedule — demonstrating how the template is used end-to-end.

---

## Disclaimer

This template is a practical starting point and does not constitute legal advice. NIS2 obligations are defined by each Member State's transposition legislation, which may vary. Consult qualified legal counsel for compliance determinations in your jurisdiction.

---

*Template version: 1.0 | Aligned to: EU 2022/2555 (NIS2) | Date: May 2026*
