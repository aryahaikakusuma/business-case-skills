# `taste.md` — Anti-Slop Slide Design & Copy Standards

Twelve concrete rules for executive-grade slides, distilled from real slide teardowns and user edits. Every slide built or reviewed under `deck-design` must satisfy these standards.

---

## Part 1: Six Major Structural & Visual Rules

### 1. White Canvas + Restrained Brand Palette (No Rainbow Boxes)
- Default content and appendix slides to a **pure white (`#FFFFFF`) canvas** anchored to the deck's primary brand palette (1 dark anchor + 1–2 restrained accents).
- **Never use 3 different colored boxes just to display 3 sibling items** (e.g., 3 MECE roots or 3 strategic pillars). Siblings share **1 neutral surface** (`#FFFFFF` or `#F8FAFC`); differentiate them with clean typography, index numbers (`01 / 02 / 03`), or a thin accent rule.

### 2. Structure Over Boring Stacked Lists
- Never stack 4–5 identical rounded-rectangle cards in a vertical column (classic LLM "5W list" fatigue).
- Break monotony with **directional flows** (e.g., `B → 2B → 2C`), **matrices**, **grids**, and **asymmetric layouts** (~60% dominant visual zone + ~40% sharp takeaway zone) with **≥25–30% open whitespace**.

### 3. Chunked KPI Cards Over Dense Text Rows
- Numbers deserve their own dedicated visual slot—never bury tariffs, Opex splits, or ROI mid-sentence inside cramped horizontal rows.
- Use **clean 2-column or 3-column metric cards** where the metric label and bold value breathe separately.

### 4. Real Logos Over Plain-Text Brand Lists
- Whenever citing real companies, partners, banks, insurers, or competitors on a slide, place **crisp official logos** (transparent PNG/SVG) instead of comma-separated plain text.
- Place official deck/host logos consistently in the header/footer lockup across all slides.

### 5. Kill Prose Walls & "Demo Descriptions"
- Zero multi-sentence paragraphs, boilerplate compliance boxes, or generic "demo descriptions" on slides.
- **Hard copy ceilings:**
  - Headline = **Action Title** (the conclusion, not a topic label).
  - Body bullets/captions = **≤10–12 words each**, max 3 points per zone; bold the metric or core noun.
  - Compliance / caveats = compress to 1 crisp tag line (*`UU 17/2023 Compliant · Risk-stratified · Zero outcome claims`*); move full prose to the `.docx` dossier or speaker notes.

### 6. Draw Real Diagrams — Never Fake a Diagram as a Text Bar
- If a slide claims a **Flywheel**, draw an **actual 3–4 node circular loop** with curved directional arrows and 3–5 word nodes—never bury it as a 1-line text footer at the bottom.
- If a slide claims a **Bridge**, draw a real **waterfall chart**. If it claims **Positioning**, plot a real **2×2** with logos.

---

## Part 2: Six Precision & Craft Polish Rules

### 7. Max 2 Levels of Box Nesting
- Eliminate "boxes inside boxes inside boxes" (triple rounded borders). Use alignment, spacing, and subtle dividers instead of extra strokes.

### 8. Zero Label Redundancy
- Never explain the same tier 3–4 ways (`Pill Badge` + `CAPS Title` + `— CAPS Subtitle` + `Right Counter` + `Parenthetical Tag`). Pick **one** crisp label per tier and cut the rest.

### 9. Lock Semantic Color Meaning (No Color Drift)
- Color must stay bound to *meaning* across the entire deck. If `P1` is Blue in Section A, `P1` stays Blue in Section B—never flip a tag's color just because it moved into another box.

### 10. Balance Visual Weight Across Peer Tiers
- Do not give Rows 1 and 2 rich logo strips while Row 3 collapses into a thin orphaned text strip. Give every peer tier comparable visual weight (icons, partner marks, or structured badges).

### 11. Preserve User Manual Edits in Figma (In-Place Surgery)
- Before modifying an existing Figma slide, inspect its live node tree first. Perform **surgical in-place edits** inside the user's refined layout—never nuke or regenerate over manual layout improvements.

### 12. Final Compression Proofread
- Tightening copy into short uppercase headers frequently introduces micro-typos (e.g., missing subject-verb agreement like `"WHAT X SUPPLY"` instead of `"SUPPLIES"`). Run a dedicated proofread pass on every headline and badge before sign-off.

---

## Pre-Flight Critique Gate (Run on Every Rendered PNG)

A slide **FAILS** review if any answer below is "No":
1. **5-Second Grasp:** Can a judge or executive state the slide's exact takeaway in 5 seconds?
2. **Color & Surface Restraint:** Are sibling elements on 1 clean neutral surface with consistent semantic tag colors?
3. **True Visual Form:** Is every named diagram (Flywheel, Bridge, 2×2, Swimlane) drawn as a real visual—not a text list or footer strip?
4. **30% Word-Cut Test:** Have all prose walls, filler verbs, redundant labels, and micro-typos been stripped out?
