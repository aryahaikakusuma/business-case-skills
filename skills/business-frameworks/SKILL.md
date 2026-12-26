---
name: business-frameworks
description: Use when selecting, applying, or visualizing business, strategy, competitive, growth, operational, or financial frameworks for business cases, corporate strategy, market analysis, or executive slide decks.
---

# Business Frameworks

## Core Principle

**Named frameworks are scaffolding, not destinations.** Real consulting teams (MBB, PE, corporate strategy) use custom **MECE logic** and **driver trees** to solve the problem, then pick only the 1 framework that proves a slide's claim. Customize every pattern to the company's actual economics.

## Quick Routing: Question → Framework → Visual Form

Load [references/frameworks-catalog.md](references/frameworks-catalog.md) for build steps, pitfalls, and exact visual specs.

| Analytical Question | Best Framework | Required Visual Form |
| :--- | :--- | :--- |
| Why is performance lagging? | **MECE Issue Tree** | Left-to-right branching tree (1 neutral card color) |
| Is this real strategy or fluff? | **Rumelt's Strategy Kernel** | 3-stage flow: *Diagnosis → Guiding Policy → Coherent Actions* |
| How should the story flow? | **Pyramid Principle + SCQA** | Conclusion-first Action Titles on every slide |
| Where do industry margins hide? | **Profit Pools** | **Marimekko (Mosaic) chart** (width = size, height = margin) |
| Which micro-segments actually grow? | **Granularity of Growth** | De-averaged segment matrix / bubble chart |
| Why do customers switch or stay? | **Jobs-to-be-Done (JTBD)** | Trigger → Functional/Emotional Job → Switching Barrier |
| Is the market & plan realistic? | **Commercial Due Diligence (CDD)** | 4-pillar scorecard (Market · Moat · Customer · Plan) |
| How big is the real addressable prize? | **TAM / SAM / SOM (Bottom-Up)** | 3-tier nested funnel/bars (*TAM → SAM → SOM*) + bottom-up SOM formula |
| Who do we win & how do we position? | **STP (Needs-Based)** | 3-stage `S → T → P` flow (with *"Not Targeting"*) or Logo 2×2 Map |
| What trade-offs define our strategy? | **Playing to Win (Choice Cascade)** | 5-step vertical/chevron cascade + explicit *"Not Doing"* list |
| Can competitors copy this in 6 mo? | **Hamilton Helmer's 7 Powers** | Benefit × Barrier moat check (1–2 dominant powers) |
| How do we escape a price war? | **Blue Ocean ERRC Grid** | Crisp 4-quadrant grid (*Eliminate · Reduce · Raise · Create*) |
| How do we scale reach asset-light? | **B2B2C Value-Exchange Ecosystem** | 3-tier flow (*Supply → Gatekeepers → End-User*) + logos |
| How does growth compound? | **Reinforcing Flywheel** | **True circular loop** (3–4 short nodes + curved arrows) |
| Where should GTM budget go? | **Channel Economics Matrix** | Proportional bars / table (*CAC · Conversion · LTV*) |
| Where does delivery break or stall? | **Service Blueprint / SLA Swimlane** | Horizontal time-stamped swimlane (*Frontstage vs. Backstage*) |
| Which operational lever moves profit? | **ROIC / Value Driver Tree** | Equation-linked branching tree |
| What drives profit change? | **EBITDA / Value Creation Bridge** | **Waterfall chart** (*Baseline → Levers → Target*) |
| Is growth hiding a leaky bucket? | **Cohort & Unit Economics** | Retention curves + *LTV/CAC · NRR · Payback* KPI cards |
| What do we fund first vs. kill? | **Impact vs. Feasibility 2×2 + Stage Gates** | Logo/dot 2×2 + Q1–Q4 kill-switch milestones |

## Policy on Classic Classroom Frameworks

Do **not** place standalone **SWOT**, **PESTEL**, or **4Ps** slides in final decks unless the brief explicitly requires them:
- **SWOT:** Scratchpad only. If mandated, upgrade to **TOWS** (pair `S+O`, `W+T` into concrete actions).
- **PESTEL:** Scratchpad only. Extract the **1–2 binding external forces** (e.g., a law or macro shock) and embed them directly in the Diagnosis or Solution.
- **4Ps:** Valid for classic FMCG shelf goods only. For B2B, healthcare, SaaS, or platforms, use **B2B2C Ecosystem + Channel Economics + Service Blueprint**.

## Visual & Discipline Rules

1. **Max 1 framework per slide.** Never cram multiple named models onto one canvas.
2. **Draw the actual diagram.** A Flywheel must be a visual loop—never a 1-line text footer. A Bridge must be a waterfall—never a bullet list.
3. **One neutral surface for sibling nodes.** Never use 3 different colored boxes just to display 3 MECE roots or pillars.
4. **Action Titles over topic labels.** State the takeaway in the headline (*"6–8 insurer ties unlock Rp148.7B without CapEx"*), not *"B2B2C Framework"*.
5. **Test channel economics before prescribing GTM.** Never default to generic SEO/social ads without verifying how customers actually convert in that industry.

## Suite Correlation (`business-case` Skill Suite)

- Upstream orchestrator: **`business-case-breakdown`** (`~/.agents/skills/business-case-breakdown/SKILL.md`) — calls this skill during Stages 4–6 (Diagnosis, Strategy & Financial Modeling).
- Downstream visual execution: **`deck-design`** (`~/.agents/skills/deck-design/SKILL.md` + `references/taste.md`) — renders the selected framework's required visual form on slides.
