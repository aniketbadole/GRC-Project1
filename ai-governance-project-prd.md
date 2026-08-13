# Project Scope Document: AI Governance Assessment Program
### (NIST AI RMF + ISO/IEC 42001 + EU AI Act Risk Classification)

**Status:** Draft v1
**Owner:** Aniket
**Category:** GRC / AI Governance Portfolio Project
**Companion project:** ScriptSentry (client-side supply-chain tripwire) — this project provides the governance layer that a real organization would use to make risk decisions about tools like ScriptSentry's output

---

## 1. Purpose

Most GRC portfolios in 2026 still only show ISO 27001 or SOC 2 work. AI governance is the fastest-growing compliance discipline right now, and almost no junior-to-mid candidates have a documented AI risk assessment in their portfolio. This project produces a complete, audit-style AI governance package for a fictional company deploying an AI feature — demonstrating that you can operate at the intersection of security engineering and AI risk/compliance, not just one or the other.

**Positioning for your portfolio:** "I built the technical tool that detects supply-chain risk (ScriptSentry); here's the governance framework an organization would use to classify and manage risk from AI systems it adopts."

---

## 2. Scope Definition

### 2.1 Fictional Organization
Define one company to anchor the entire exercise (keep it consistent across all deliverables):

- **Company:** "Northbridge Health" — a mid-size healthcare SaaS company (60 employees) that has just integrated an LLM-based clinical documentation assistant ("AI scribe") into its patient portal
- **Why healthcare/AI-scribe:** highest-stakes, most regulator-relevant use case (HIPAA + EU AI Act "high-risk" territory), gives you the richest control set to demonstrate, and pairs naturally with the EU AI Act/GDPR mapping work from your CS552H essay
- **AI system in scope:** third-party LLM API (e.g., modeled on a real vendor's public documentation) used to draft clinical notes from doctor-patient conversations, with human sign-off before the note enters the record

### 2.2 Boundaries
- In scope: the AI scribe feature only (not the entire company's IT estate)
- In scope: vendor's AI model as a third-party dependency (ties to vendor risk assessment methodology)
- Out of scope: full HIPAA Security Rule audit (reference it, don't fully implement it)

---

## 3. Framework Selection & Justification

| Framework | Role in this project |
|---|---|
| **NIST AI RMF** | Primary risk methodology — flexible, functions-based (Govern/Map/Measure/Manage), used to structure the entire assessment |
| **ISO/IEC 42001** | Management-system structure — used to show how the org would formalize what NIST RMF surfaces into policy, ownership, and audit-ready documentation |
| **EU AI Act** | Legal risk classification — used to tier the AI system (high-risk, given it's healthcare-adjacent) and derive binding obligations |

**Why all three together:** This is exactly what real organizations do in 2026 — NIST provides the methodology, ISO 42001 adds certifiable structure, EU AI Act adds jurisdiction-specific legal obligations. Showing you understand how they layer (rather than picking just one) is itself a differentiator.

---

## 4. Deliverables

1. **AI System Risk Classification Memo** (1–2 pages) — EU AI Act tier determination with reasoning
2. **AI Risk Register** — spreadsheet, NIST RMF-aligned (Govern/Map/Measure/Manage columns), 12–15 identified risks with likelihood/impact scoring and a heat map
3. **Control Matrix mapped to ISO 42001 clauses** — 15–20 controls, each with status (Implemented/Partial/Missing), owner, and evidence description
4. **AI Vendor Risk Questionnaire** — adapted from standard vendor assessment practice, but AI-specific (training data provenance, bias testing, explainability, human oversight mechanisms, model update/versioning process)
5. **Gap Analysis & Remediation Roadmap** — 2-page summary of top gaps with prioritized remediation steps and target owners
6. **Executive Summary / Board Memo** — 1 page written for a non-technical audience, summarizing risk posture and recommended next steps

---

## 5. Work Breakdown (by NIST AI RMF Function)

### Phase 1 — GOVERN
- Define AI governance roles for Northbridge Health (AI governance lead, cross-functional review committee — document as an org chart or RACI)
- Draft a one-page AI Use Policy (what AI can/can't be used for, approval process for new AI tools)
- Establish documentation standards (what gets recorded, where, retention period)

### Phase 2 — MAP
- Document the AI system's context: data flows (patient conversation → LLM API → draft note → clinician review), stakeholders, and intended use
- Classify under EU AI Act four-tier model → produce the Risk Classification Memo (Deliverable 1)
- Identify all third-party dependencies (the LLM vendor) → feeds into Deliverable 4

### Phase 3 — MEASURE
- Build the Risk Register (Deliverable 2): identify risks such as hallucinated clinical content, PHI leakage to the model provider, bias in transcription accuracy across accents/dialects, model drift after vendor updates, inadequate human-in-the-loop review
- Score each risk (Likelihood × Impact, 1–5 scale), build the heat map
- Cross-walk each risk to a corresponding control (feeds Deliverable 3)

### Phase 4 — MANAGE
- Complete the Control Matrix against ISO 42001 clauses (Deliverable 3)
- Run the Vendor Risk Questionnaire against a real vendor's public security/AI documentation (Deliverable 4) — pick a real LLM API provider and use their published trust/security pages as source material
- Write the Gap Analysis & Remediation Roadmap (Deliverable 5)
- Write the Executive Summary (Deliverable 6)

---

## 6. Control Matrix Template (structure to build in Excel/Notion)

| Control ID | ISO 42001 Clause | NIST RMF Function | Requirement | Status | Evidence | Owner | Remediation |
|---|---|---|---|---|---|---|---|

---

## 7. Risk Register Template (structure to build in Excel/Sheets)

| Risk ID | Risk Description | RMF Function | Likelihood (1–5) | Impact (1–5) | Risk Score | Existing Control | Residual Risk | Owner |
|---|---|---|---|---|---|---|---|---|

---

## 8. Suggested Timeline

| Milestone | Target |
|---|---|
| Scope + org definition finalized | Day 1 |
| Risk Classification Memo + Risk Register drafted | Days 2–4 |
| Control Matrix (ISO 42001 mapping) complete | Days 5–7 |
| Vendor Risk Questionnaire completed against real vendor docs | Days 8–9 |
| Gap Analysis, Remediation Roadmap, Executive Summary | Days 10–11 |
| Portfolio write-up + publish | Day 12 |

---

## 9. Portfolio Packaging

- Repo/folder structure: `/ai-governance-northbridge/` containing all six deliverables plus a top-level `README.md` explaining the scenario, methodology, and what it demonstrates
- Blog article angle (fits your existing blog cadence): "What I learned mapping an AI feature to NIST AI RMF, ISO 42001, and the EU AI Act" — write-up of the process, not just the output
- Cross-link from your ScriptSentry write-up: position the two projects as "detection layer" + "governance layer"

---

## 10. Reference Sources
- NIST AI Risk Management Framework (Govern, Map, Measure, Manage functions)
- ISO/IEC 42001 — AI Management System standard (formal clause structure, PDCA cycle)
- EU AI Act — four-tier risk classification (prohibited / high-risk / limited / minimal)
- NIST's official AI RMF ↔ ISO 42001 crosswalk (subcategories mapped to ISO clauses) — worth pulling directly when building the Control Matrix
