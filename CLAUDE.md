# CLAUDE.md — NIS2 Third-Party Risk Assessment Framework

A vendor risk assessment framework aligned to EU NIS2 Directive (EU 2022/2555).
Covers supply-chain due diligence obligations under Article 21(2)(d).

This is a documentation-only repository. No code, no API keys, no servers.

---

## SOC Toolkit Position

- **Layer:** GRC (Layer 4)
- **Audience:** IT managers, compliance leads, CISOs at NIS2-covered entities
- **Gap it fills:** Structured, auditable third-party risk assessment for NIS2 supervisory inspections

---

## Repository Structure

| File | Purpose |
|------|---------|
| `vendor-questionnaire.md` | 56-question questionnaire sent to vendors |
| `scoring-framework.md` | Scoring rubric, domain weights, risk rating methodology |
| `assessment-report-template.md` | Blank fillable report produced per vendor assessment |
| `worked-example.md` | Complete fictional end-to-end assessment (Nexora Analytics / VoltGrid Energy) |

---

## NIS2 Article 21 Domain Coverage

| # | Domain | Article 21(2) |
|---|--------|--------------|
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

## Risk Rating Scale

| Rating | Score | Action |
|--------|-------|--------|
| Low | 85–100% | Approve. Standard annual review. |
| Medium | 70–84% | Conditional approval. Remediation plan within 90 days. |
| High | 50–69% | Escalate to CISO. Remediation required before contract renewal. |
| Critical | <50% | Do not engage / suspend engagement. Immediate executive escalation. |

---

## Current Status

✅ Complete — LeightonSec/nis2-vendor-risk-framework
✅ 56-question vendor questionnaire across 10 NIS2 domains
✅ Scoring rubric with domain weights (0–3 per question)
✅ Blank assessment report template
✅ Full worked example — Nexora Analytics B.V. / VoltGrid Energy GmbH
✅ Vendor tiering model (Tier 1/2/3)
✅ Evidence hierarchy documented
✅ Aligned to EU 2022/2555, May 2026

---

## Next Steps

- v2 questionnaire — DORA alignment for financial sector entities
- Excel/CSV scoring calculator to accompany scoring-framework.md
- Gap analysis template for self-assessment (not just vendor assessment)
- ISO 27001 cross-reference mapping

---

## Claude Code Rules

**Always:**
- Maintain alignment to EU 2022/2555 — cite the correct Article when adding new domains
- Keep the worked example consistent with any changes to questionnaire or scoring
- Preserve the evidence hierarchy — independent audits outweigh self-attestation
- Flag if any change affects the legal disclaimer scope

**Never:**
- Add specific legal advice — the disclaimer is intentional, maintain it
- Change risk rating thresholds without updating both scoring-framework.md and the README
- Add code or tooling to this repo — it belongs in a separate repo
- Remove the NIS2 Article references — they are the audit trail

---

## Conventions

- All scores on 0–3 scale per question
- Risk ratings always: `Low`, `Medium`, `High`, `Critical`
- Domain references always cite the Article 21(2) subsection letter
- Template version and alignment date in README footer — update on any substantive change
- Worked example uses fictional entities only — never use real company names