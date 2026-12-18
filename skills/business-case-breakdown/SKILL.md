---
name: business-case-breakdown
description: Use when analyzing a business case competition, corporate strategy brief, or end-to-end consulting assignment from problem deconstruction through verified research, financial modeling, execution roadmap, and judge Q&A preparation.
---

# Business Case Breakdown

Master orchestrator for the **`business-case` Skill Suite**. Correlates with:
- **`business-frameworks`** (`~/.agents/skills/business-frameworks/SKILL.md`) — analytical & strategic lenses (Stages 4–6).
- **`deck-design`** (`~/.agents/skills/deck-design/SKILL.md`) — slide visual craft & `taste.md` QA (Stage 8).

## Smart Scaling Rule

- **Full Case Mode** *(case competition, full strategy deck + dossier)*: Run the **5-Agent Anti-Bias Workflow** in [references/agent-workflow.md](references/agent-workflow.md) with both human checkpoints and the independent Validator gate.
- **Targeted Mode** *(single subtask like link audit, company diagnosis, or model stress-test)*: Execute only the relevant stage(s) directly while keeping all Anti-BS rules active.

## The 8-Stage Pipeline

1. **Case Deconstruction & Mandate Separation** — Extract hard rules (slide limits, rubric, prohibited claims) and the hidden CEO tension. Explicitly tag **Case Mandates** vs. **Strategic Choices**.
2. **Company Identity, Profile, Vision & Mission** — Anchor on *who the company is* first (business model, footprint, group ecosystem, brand DNA, Vision, Mission, non-negotiable values). These become the mandatory **Identity-Fit Guardrails**.
3. **Fact-Base & Live Verification Audit** — Gather financials, margins, capacity, competitors, and only the 1–2 binding legal/macro constraints. Enforce [references/anti-bs-protocol.md](references/anti-bs-protocol.md) (`[CASE]` / `[VERIFIED]` / `[ASSUMPTION]`, live HTTP-200 URL checks, Data Gaps).
4. **Root-Cause Diagnosis & Opportunity Spotting** — Load **`business-frameworks`** for a custom MECE Issue Tree + **5-Lens Opportunity Scan**: *(1) Idle CapEx, (2) Gatekeeper/Payer Pain, (3) Value-Chain/Time Bottlenecks, (4) Profit Pool/Granularity Gaps, (5) Unfair Internal Assets*.
5. **Strategy Architecture, Identity-Fit & Moat Test** — Select **1–2 fit-for-purpose frameworks** from **`business-frameworks`** (*Playing to Win* trade-offs / *"Not Doing"*, *B2B2C*, *Service Blueprint*). Run **Channel Economics Gate**, **7 Powers Copycat Test**, **Vision/Mission Identity-Fit Check**, and **1 mandatory adversarial counter-search**. *(★ Checkpoint 1: align with user before heavy modeling.)*
6. **Bottom-Up Financial & Stress-Test Model** — Build a Python driver tree (`VERIFIED_INPUTS` vs. `ASSUMED_INPUTS`), phased ramp, **Asymmetric Stress Test** (`-30%` sticky fixed Opex / `+30%` step-up Opex / `-10pp` margin), **Break-Even Floor**, and real P&L tie-back.
7. **Execution Roadmap & Risk Governance** — Sequence phases with quantitative **Stage Gates & Kill-Switches** and structural fixes for the top 3 operational failure modes. Bake compliance into product design—never bolt on prose disclaimers.
8. **Storyline Synthesis, 3-Layer Split & Red-Team Q&A** — Write SCQA Action Titles, split content cleanly into **Main Slide(s) · Appendix Proof · Strategy Dossier (`.docx`)**, hand off visual execution to **`deck-design`**, and pass the **Independent Validator** gate + Top 5–7 Hostile Judge Q&As. *(★ Checkpoint 2: final verified delivery + 1-page Audit Receipt.)*

## Mandatory References

- Verification rules: [references/anti-bs-protocol.md](references/anti-bs-protocol.md)
- Multi-agent roles & handoffs: [references/agent-workflow.md](references/agent-workflow.md)
