# Multi-Agent Anti-Bias Workflow (5 Roles + 2 Checkpoints)

Separates **Makers** from an **Independent Adversarial Validator** using isolated subagents (fresh context) and structured handoff files so no single agent both invents and approves its own claims.

---

## Pipeline Flow

```text
[Case Brief / PDF]
        │
        ▼
  1. SCOUT (Read-Only + URL Script) ─────────► 01_fact_base.md
        │
        ▼
  2. STRATEGIST (Read-Only + Frameworks) ────► 02_strategy_brief.md
        │
        ▼
  ★ CHECKPOINT 1 (User — 2 min): Confirm core wedge, Vision/Mission fit & trade-offs
        │
        ▼
  3. DATA & FINANCIAL MODELER (Python) ──────► 03_financial_model.py + 03_model_output.json
        │
        ▼
  4. DECK & DOSSIER BUILDER (deck-design) ───► Live Figma Slides + .docx Dossier
        │
        ▼
  5. INDEPENDENT VALIDATOR (Fresh Context) ──► 04_validation_report.md (PASS / FAIL)
        │
        ├─ FAIL ─► Bounce exact defect list back to Scout / Modeler / Builder to fix
        └─ PASS ─► ★ CHECKPOINT 2 (User): Final verified deliverables + 1-page Audit Receipt
```

---

## Role Specifications & Anti-Bias Firewalls

### 1. Scout Agent
- **Subagent mode:** Read-only research + live HTTP-200 URL verification script (use `browser` subagent only for view-only Drive/PDF docs).
- **Skills loaded:** `business-case-breakdown` (Stages 1–3 + Anti-BS Protocol).
- **Owns:** Case Deconstruction (Mandates vs. Choices), **Company Identity, Profile, Vision & Mission**, verified financials, competitor baseline, 1–2 binding laws, live URL checks (auto-replacing dead 403/404/410 links), and Data Gaps.
- **Anti-Bias Firewall:** **Cannot** propose strategies, invent targets, or cite URLs from memory.
- **Handoff:** `01_fact_base.md`.

### 2. Strategist Agent
- **Subagent mode:** Read-only reasoning + web counter-search.
- **Skills loaded:** `business-case-breakdown` (Stages 4–5) + **`business-frameworks`**.
- **Owns:** MECE Root-Cause Tree, 5-Lens Opportunity Scan, Strategy Choice Cascade (including explicit *"Not Doing"* list), **Channel Economics Gate**, **7 Powers Copycat Test**, **Vision/Mission Identity-Fit Check**, and **1+ adversarial counter-search**.
- **Anti-Bias Firewall:** **Cannot** fabricate new baseline facts or skip counter-search. Must flag uncomfortable trade-offs.
- **Handoff:** `02_strategy_brief.md` → triggers **★ Checkpoint 1** with the user.

### 3. Data & Financial Modeler Agent
- **Subagent mode:** Code execution (Python).
- **Skills loaded:** `business-case-breakdown` (Stage 6) + **`business-frameworks`**.
- **Owns:** Runnable `03_financial_model.py` (`VERIFIED_INPUTS` vs. `ASSUMED_INPUTS`), phased ramp, **Asymmetric Stress Test** (`-30%` sticky Opex / `+30%` step-up Opex / `-10pp` margin), **Break-Even Floor**, and real P&L tie-back.
- **Anti-Bias Firewall:** **Zero mental math.** Every output must be programmatically generated into `03_model_output.json`.
- **Handoff:** `03_financial_model.py` + `03_model_output.json`.

### 4. Deck & Dossier Builder Agent
- **Subagent mode:** Write/edit + Figma MCP + DOCX generator.
- **Skills loaded:** **`deck-design` (`taste.md`)** + `figma-use` (when building Figma slides).
- **Owns:** 3-Layer Output (**Main Slide(s)** · **Appendix Slides** · **Full `.docx` Dossier**), SCQA Action Titles, official logos, true visual diagrams, and in-place preservation of any user-edited Figma slides.
- **Anti-Bias Firewall:** **Cannot** alter strategy thesis or change numbers outside `03_model_output.json`.
- **Handoff:** Figma Slides link + rendered PNGs + `.docx` Dossier.

### 5. Independent Validator Agent (Adversarial Gate)
- **Subagent mode:** **Brand-new fresh context** (never saw draft deliberations) — read-only audit + verification scripts.
- **Skills loaded:** `business-case-breakdown` (Anti-BS Protocol) + **`deck-design` (`taste.md` QA)**.
- **Owns 4 Audits:**
  1. **Live Link & Fact Audit:** Re-pings every cited URL (HTTP-200) and confirms quoted figures exist on the live page.
  2. **Math Reconciliation:** Checks every figure on every slide and DOCX section against `03_model_output.json`.
  3. **Visual & `taste.md` Audit:** Inspects rendered PNGs for overlap/clipping, color restraint, real diagrams (e.g., true flywheel), label redundancy, and compression typos.
  4. **Hostile Judge Red-Team:** Writes Top 5–7 toughest judge Q&As with crisp 2-sentence data-backed answers and flags any weak logical links.
- **Anti-Bias Firewall:** **Cannot** silently edit files—outputs a strict **`PASS` or `FAIL`** in `04_validation_report.md` with exact defect items to bounce back until clean.

---

## Final Audit Receipt (Delivered at ★ Checkpoint 2)

Every completed case ends with a 5-line receipt so the user never has to verify sources manually:
- **URLs Verified:** `X / X` HTTP-200 live (list any replaced dead links)
- **Numbers Reconciled:** `100%` matched to `03_model_output.json` (`VERIFIED` vs. `ASSUMPTION` clearly separated)
- **Visual QA (`taste.md`):** `clean: true` bounds + rendered PNGs inspected
- **Data Gaps Flagged:** Top 2–3 private/unavailable metrics noted
- **Judge Q&A Ready:** Top 5–7 hostile questions pre-answered
