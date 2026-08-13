# AI System Risk Classification Memo

**Prepared for:** Northbridge Health — AI Governance Committee
**Prepared by:** AI Governance Lead
**Subject:** Risk classification of the AI Clinical Documentation Assistant ("AI Scribe") under the EU AI Act, with supporting NIST AI RMF context
**Date:** [Project Day 1]

---

## 1. System Description

**System name:** AI Scribe (clinical documentation assistant)
**Function:** Third-party LLM API listens to (or receives a transcript of) doctor-patient conversations during appointments and drafts a structured clinical note. The draft is presented to the treating clinician, who reviews, edits, and approves it before it is saved to the patient's record.

**Key architectural fact governing this classification:** The system does **not** make or suggest a diagnosis, does not recommend treatment, and does not autonomously write to the medical record — a licensed clinician reviews and signs off on every note before it becomes part of the patient's chart.

**Data processed:** Audio/transcript of clinical conversations, containing special category health data (Article 9 GDPR) and, incidentally, other identifiable patient information.

**Vendor relationship:** The underlying LLM is provided by a third-party API vendor; Northbridge Health is the "deployer" under the EU AI Act, not the "provider" (the vendor is the provider unless Northbridge substantially modifies the model).

---

## 2. EU AI Act Classification Walkthrough

The Act defines four tiers. Each is evaluated below against the AI Scribe.

### 2.1 Prohibited (Article 5)
Covers practices like social scoring, manipulative/subliminal techniques, real-time biometric identification in public spaces, and emotion inference in workplaces/education.

**Assessment: Does not apply.** The AI Scribe does not fall into any Article 5 prohibited category.

### 2.2 High-Risk (Annex III)
Annex III lists specific high-risk categories, including AI systems intended for use as a safety component of a product already subject to third-party conformity assessment under sectoral law (e.g., a medical device under the EU Medical Device Regulation), and AI used to evaluate eligibility for essential healthcare services.

**Assessment: Does not clearly trigger high-risk status as currently scoped.**
- The AI Scribe is not itself a regulated medical device — it does not diagnose, treat, or make a clinical determination
- It is not used to evaluate eligibility for care or benefits
- Human sign-off occurs before any output enters the medical record, meaning the system's output does not become an unreviewed clinical action

This is a genuinely close call, not an obvious one. If a future version of the tool were extended to *suggest* diagnoses, flag conditions, or trigger automated actions without clinician review, it would very likely cross into Annex III high-risk territory and this classification would need to be revisited immediately.

### 2.3 Limited Risk — Transparency Obligations (Article 50)
Applies to AI systems that generate or manipulate content, including systems intended to interact with natural persons.

**Assessment: Applies.** The AI Scribe generates synthetic text (the draft clinical note) and interacts with patients indirectly by processing their conversation. Article 50 transparency obligations apply:
- Patients must be informed they are being recorded/transcribed by an AI system
- The clinician must be made aware, structurally, that the note is AI-drafted content requiring their independent review (not just a rubber-stamp click)

### 2.4 Minimal Risk
No additional obligations beyond general product safety. **Not the applicable tier** — Article 50 obligations exceed minimal-risk treatment.

---

## 3. Classification Decision

| Question | Answer |
|---|---|
| Formal EU AI Act tier | **Limited Risk** (Article 50 transparency obligations) |
| Voluntary internal treatment | **Treated as if High-Risk** for governance purposes |

**Rationale for voluntary elevation:** While the AI Scribe does not formally trigger Annex III, Northbridge Health's AI Governance Committee elects to apply high-risk-equivalent controls voluntarily because:

1. The system processes special category health data at scale
2. Errors (hallucinated symptoms, omitted details, misattributed statements) could contribute to a clinical documentation error, even with human review as a backstop
3. Regulatory posture is expected to tighten — the Act's Annex III list can be amended, and healthcare-adjacent AI is a likely expansion area
4. It costs little to apply stronger controls now versus retrofitting them under regulatory pressure later

This is a standard and defensible GRC pattern: **formal tier drives legal minimums; risk appetite and impact severity can justify applying a stricter internal control set than the law strictly requires.** This decision — and its rationale — is itself documented here so it survives audit and personnel turnover.

---

## 4. Resulting Obligations (What This Classification Triggers)

**From Article 50 (mandatory):**
- Disclosure to patients that AI transcription is in use
- Clear labeling/workflow signal to clinicians that a note is AI-drafted pending review

**From voluntary high-risk treatment (self-imposed):**
- Formal risk register and ongoing risk monitoring (→ Deliverable 2)
- Documented control set mapped to a recognized standard (→ Deliverable 3, ISO 42001)
- Vendor due diligence proportionate to high-risk treatment (→ Deliverable 4)
- Defined human oversight process with named accountable owner, not just "a clinician looks at it"
- Periodic reassessment of this classification memo (recommended: every 6 months, or immediately upon any material change to system scope)

---

## 5. Next Steps
This classification directly determines the weighting of the Risk Register (Deliverable 2) — risks tied to patient safety and PHI exposure should be scored with the impact severity of a high-risk system, consistent with the voluntary elevation decided above.
