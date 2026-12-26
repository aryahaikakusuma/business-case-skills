# business-case-skills

A correlated **3-skill Hub-and-Spoke Suite** for end-to-end business case competitions, corporate strategy analysis, and executive slide design—built around a **5-agent anti-bias workflow** and **6 mechanical Anti-BS verification rules**.

## Included Skills

| Skill | Role | Highlights |
| :--- | :--- | :--- |
| **`business-case-breakdown`** | **Hub & Master Orchestrator** | 8-stage pipeline anchored on **Company Identity, Profile, Vision & Mission** first · 6-Rule Anti-BS Protocol (`[CASE]`/`[VERIFIED]`/`[ASSUMPTION]`, live HTTP-200 URL checks, Python-only math, counter-search) · 5-agent anti-bias workflow (**Scout → Strategist → Data Modeler → Deck Builder → Independent Validator**) with 2 human checkpoints. |
| **`business-frameworks`** | **Analytical Specialist** | 20 active consulting & industry frameworks (*MECE, Rumelt Kernel, Playing to Win, 7 Powers, Profit Pools, Granularity of Growth, TAM/SAM/SOM, STP, JTBD, B2B2C Ecosystem, EBITDA Bridge, ROIC Tree, Service Blueprint, etc.*) with required visual chart grammar and scratchpad-only policy for SWOT/PESTEL/4Ps. |
| **`deck-design`** | **Slide Visual & Copy Specialist** | Standalone slide design skill + `taste.md` (12 anti-slop rules: white canvas + restrained brand palette, structure over stacked lists, chunked KPI cards, real logos, zero prose walls, true circular flywheels/waterfalls, in-place Figma edit preservation, and 4-question Pre-Flight QA gate). |

## Architecture

```text
business-case-breakdown (Hub + 5-Agent Anti-Bias Workflow)
 ├── Stages 4–6 (Analysis & Finance) ──► business-frameworks
 └── Stage 8 (Slides & Visual QA)    ──► deck-design (taste.md)
```

## Install

```bash
npx skills add aryahaikakusuma/business-case-skills
```

Or copy the folders under `skills/` into `~/.agents/skills/`.
