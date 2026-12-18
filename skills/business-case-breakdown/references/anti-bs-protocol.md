# Anti-BS Verification Protocol (6 Hard Rules)

Vague instructions like "be accurate" fail under pressure. Every business case run must enforce all 6 mechanical rules below before any deliverable reaches the user.

---

## Rule 1 — Mandatory 3-Tag Evidence System (Zero Unlabeled Numbers)
Every fact, metric, or forecast in working files (`01_fact_base.md`, `02_strategy_brief.md`, dossier) must carry one of 3 tags—never blended together:
- **`[CASE]`** — Directly stated in the user's case brief / PDF (include page number).
- **`[VERIFIED]`** — Live-fetched from a primary or reputable source in the current session, with **exact verbatim figure confirmed on the page + live HTTP-200 URL**.
- **`[ASSUMPTION]`** — Modeled estimate, always paired with its **empirical benchmark anchor** (e.g., *"35% contribution margin, anchored to IDX private hospital peers 30–40%"*).

## Rule 2 — Strict Source Hierarchy & Live-Fetch Gate
- **Tier 1 (Primary — preferred):** Official Annual Reports / IDX / SEC filings, government statutes (`peraturan.bpk.go.id`), WHO / Ministry / Association releases, peer-reviewed studies (PubMed / PMC).
- **Tier 2 (Reputable secondary):** Financial press (Kontan, CNBC, Reuters, Bloomberg) and published consulting/industry benchmarks (McKinsey, BCG, Bain, MGMA, DataReportal).
- **Tier 3 (Banned as sole proof):** SEO content-farm blogs, AI-written listicles, unverified forums, or memory-only recalls.
- **Zero memory URLs:** Every cited URL must be **live-tested (HTTP-200)** and checked that the quoted figure appears on the page. If a URL returns `403`, `404`, `410`, or fails DNS/SSL, **replace it with a live verified source or drop the claim**.

## Rule 3 — No Mental Math (Single-Source Python Model)
- Never calculate multi-step revenue projections, Opex splits, contribution margins, EBITDA, ROI, payback, or sensitivity scenarios in prose.
- Write one runnable Python script (`03_financial_model.py`) with two separate input blocks: `VERIFIED_INPUTS` and `ASSUMED_INPUTS`.
- Export `03_model_output.json` as the **single source of truth**. Every number on every slide and in the `.docx` dossier must match `03_model_output.json` to the decimal.

## Rule 4 — Mandatory Adversarial Counter-Search
- Before locking any strategic recommendation or GTM budget split, run at least **one disconfirming search**:
  - *"Why does [strategy X] fail in [industry/country]?"*
  - *"What empirical data contradicts [channel/hypothesis X]?"*
- Surface uncomfortable findings honestly to the user and adjust the strategy or risk controls accordingly.

## Rule 5 — Atomic Chain Rule (Kill Logical Leaps)
- Every commercial forecast must show its explicit causal bridge:
  `Addressable Pool → Reachable Partners/Channel → Conversion % → Realized Volume → Unit Price/Margin`
- Any link without an empirical benchmark must be flagged **`[HIGH-UNCERTAINTY]`**, stress-tested downward by 30–50%, and paired with a **Break-Even Floor** (*"Execution can miss by X% and still break even"*).

## Rule 6 — Explicit "What We Don't Know" Section
- Both `01_fact_base.md` and `04_validation_report.md` must include a short **Data Gaps & Private Information** block listing what internal figures are unavailable (e.g., proprietary utilization rates, negotiated B2B rebates) so the user never mistakes an estimate for an audited company fact during judge Q&A.
