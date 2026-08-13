# AI Governance Assessment — Northbridge Health AI Scribe

A complete, self-contained AI governance program built for a fictional healthcare organization deploying a third-party LLM-based clinical documentation assistant. Produced as a GRC portfolio project, structured the way a real AI Governance Committee would run this assessment — not as six disconnected templates, but as one risk picture maintained across six cross-referenced documents.

**Companion project:** [ScriptSentry](../scriptsentry) — a client-side supply-chain tripwire browser extension. Read together, the two projects cover both halves of third-party AI/software risk: *detecting* it technically, and *governing* it organizationally.

---

## The Scenario

**Organization:** Northbridge Health — a 60-person healthcare SaaS company
**System in scope:** A third-party LLM API integrated as an "AI Scribe" — it drafts clinical notes from doctor-patient conversations. A licensed clinician reviews and edits every note before it enters the patient's chart; the system does not diagnose, treat, or write to the record autonomously.
**Vendor assessed:** Microsoft Azure OpenAI Service, evaluated against its real, publicly available security and compliance documentation.

This scenario was chosen deliberately: healthcare + AI pushes the system into genuinely contested EU AI Act territory (see Deliverable 1), gives the richest possible control surface to demonstrate, and ties directly into prior coursework mapping GDPR and the EU AI Act.

---

## Frameworks Used

| Framework | Role |
|---|---|
| **NIST AI RMF** | Primary methodology — structures the assessment around Govern / Map / Measure / Manage |
| **ISO/IEC 42001** | Management-system structure — Annex A (A.2–A.10) used for the Control Matrix |
| **EU AI Act** | Legal risk classification — four-tier model used to classify the AI Scribe |

---

## Deliverables

| # | Deliverable | Format | What It Shows |
|---|---|---|---|
| 1 | [AI Risk Classification Memo](./01-ai-risk-classification-memo.md) | Markdown | EU AI Act tiering, worked through Article 5 / Annex III / Article 50 rather than asserted — lands on Limited Risk, then argues for voluntary High-Risk treatment given health-data sensitivity |
| 2 | [AI Risk Register](./02-ai-risk-register.xlsx) | Excel | 14 risks, Likelihood × Impact scoring (inherent + residual), live formulas, auto-calculating heat map |
| 3 | [AI Control Matrix](./03-ai-control-matrix.xlsx) | Excel | 19 controls mapped to real ISO 42001 Annex A clauses, cross-referenced to NIST RMF functions and specific risks; auto-calculating maturity summary (47% Implemented / 32% Partial / 21% Missing) |
| 4 | [AI Vendor Risk Questionnaire](./04-ai-vendor-risk-questionnaire.docx) | Word | 25-question due-diligence questionnaire, actually applied against Azure OpenAI Service's real public documentation — every answer cited to a source, scored 84% (Low Risk) |
| 5 | [Gap Analysis & Remediation Roadmap](./05-gap-analysis-remediation-roadmap.docx) | Word | Every gap from Deliverables 2–4 consolidated into one prioritized, owned, dated action list |
| 6 | [Executive Summary](./06-executive-summary.docx) | Word | One page, written for a board/non-technical audience |

---

## How the Documents Connect

This is the part of the project that's worth walking through in an interview: the six deliverables aren't independent. A risk in the Register (e.g. `AI-03`, model accuracy bias) points to the control that should mitigate it (`C-09`, `C-12` in the Control Matrix), which points to the vendor question that verifies whether the vendor helps close that gap (`Q16` in the Questionnaire), which — if still open — lands as a single line in the Remediation Roadmap (`GAP-01`) with one owner and one deadline. Nothing has to be reconciled by hand across documents; the IDs do it.

```
Risk Register (AI-03) → Control Matrix (C-09, C-12) → Vendor Questionnaire (Q16) → Remediation Roadmap (GAP-01)
```

---

## Methodology Notes

- **Classification wasn't assumed.** The EU AI Act tier is a genuinely close call for this system (see Deliverable 1) — the memo shows the reasoning through Annex III rather than skipping to a convenient answer, then explains why stricter internal treatment was chosen anyway.
- **The vendor assessment used real evidence.** Rather than inventing plausible-sounding answers, every questionnaire response is backed by a specific, cited source pulled from Microsoft's actual public documentation, current as of the assessment date.
- **Gaps were tracked, not hidden.** Every deliverable calls out what's missing as clearly as what's implemented — a 100%-green assessment would be a less credible artifact than one showing a realistic maturity curve with an honest remediation plan.

---

## Status

All six deliverables complete. See the Gap Analysis for the current path to go-live (4 High-severity items, all targeted within 30 days).
