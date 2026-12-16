# Contributing to PMO_AIMO_Governance

Thank you for contributing to the **Open-Source Insurance AI Governance Framework & Dual-Rail PMO–AI Governance TOM** (`https://github.com/ryannln0628/PMO_AIMO_Governance`).

We welcome contributions from insurance AI governance leads, actuaries, risk officers, legal/privacy professionals, PMO directors, and internal auditors worldwide.

---

## Core Contribution Principles

1. **Vendor- & Company-Neutral:** Never include proprietary company names, confidential client data, internal financial figures, or vendor marketing claims. Use generic placeholders (e.g., `the Insurer`, `INS-AIS-XX`, `[Insert Market]`).
2. **Date-Stamped Regulatory Accuracy:** Every legal or supervisory addition MUST include:
   * Exact instrument name, section/article, and jurisdiction.
   * Exact status (`In force & applies`, `Applies from [date]`, `Supervisory Guidance`, `Voluntary`, or `Bill / Proposal`).
   * **Never mix bills or proposals into binding compliance rows**—place them strictly in the Regulatory Horizon Log.
3. **Supports, Never Satisfies:** Crosswalk mappings must state that a control *supports* a legal obligation, never that it *certifies* or *guarantees* legal compliance.
4. **Dual-Rail Separation:** Preserve the architectural principle that the **4-Phase Delivery Hub (PMO)** and **7-Phase Governance Hub (AI Governance)** run in parallel without intersection, converging strictly at **Joint Control Gates 1–5**.
5. **Non-Averaged Maturity:** All maturity model updates must preserve 5 side-by-side ratings where the lowest dimension sets the Effective Level (never averaged).

---

## High-Value Contribution Areas

* **New Jurisdiction Overlays:** Local statutory mappings for additional Asia, Africa, Middle East, Latin America, or North America insurance markets.
* **Discipline Playbooks:** Practical operational playbooks for Underwriting, Actuarial Pricing, Claims STP, Agency Distribution, Asset Management, HR, and Procurement.
* **Policy-as-Code & MLOps Guardrails:** Open-source validation scripts, CI/CD gate checks, and prompt-injection test harnesses aligned with Stage 07.
* **Template Enhancements:** Improvements to the 10 `.docx` deliverable templates and Excel crosswalk formulas.

---

## How to Submit a Pull Request

1. Fork the repository at `https://github.com/ryannln0628/PMO_AIMO_Governance`.
2. Create a descriptive feature branch:
   ```bash
   git checkout -b feat/jurisdiction-overlay-japan
   ```
3. Make your changes and verify there are no company-specific leaks or broken Excel formulas.
4. Commit with clear, conventional commit messages:
   ```bash
   git commit -m "docs: add Japan FSC AI supervisory overlay to Jurisdiction Exposure Matrix"
   ```
5. Open a Pull Request describing:
   * What changed and why.
   * Primary legal/standards sources cited (with effective dates).
   * Which files (`docs/`, `toolkit/`, `templates/`, `architecture/`) were updated.

---

## Licensing of Contributions

By submitting a pull request, you agree that your contributions will be licensed under the repository's **CC BY-SA 4.0** license.
