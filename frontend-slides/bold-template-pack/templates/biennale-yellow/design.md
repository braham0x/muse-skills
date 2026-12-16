---
version: alpha
name: Biennale Yellow
description: "Literary-editorial system in the register of an art biennale catalogue or quiet exhibition poster: warm parchment (#E9E5DB) flooded with soft solar-yellow (#F1EE2E) radial blooms against a single deep indigo ink. Instrument Serif display, Archivo sans chrome, JetBrains Mono metadata. No drop shadows, no rounded corners, no bordered cards — only 1px hairline rules in ink. Mood: folded museum brochure, slow-reading literary quarterly, Mediterranean exhibition poster; confident, atmospheric, deeply restrained."

colors: {paper: "#E9E5DB", paper-deep: "#DCD6C4", sun: "#F1EE2E", sun-soft: "#F8F39B", haze: "#F0DA7C", ink: "#1B2566", ember: "#E26B4A"}
color-aliases: {line: ink}

typography:
  display:        {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(120px, min(14.6vw, 22vh), 240px)", lineHeight: 0.86, letterSpacing: -0.018em}
  display-md:     {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(80px, min(10vw, 16vh), 200px)", lineHeight: 0.86, letterSpacing: -0.018em}
  display-sm:     {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(110px, min(11vw, 18vh), 200px)", lineHeight: 0.86, letterSpacing: -0.018em}
  display-it:     {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontStyle: italic, fontSize: "clamp(56px, min(7vw, 11vh), 120px)", lineHeight: 1.04, letterSpacing: -0.005em}
  numeral-jumbo:  {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(220px, min(28vw, 64vh), 720px)", lineHeight: 0.84, letterSpacing: -0.04em}
  numeral-lg:     {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(120px, min(15vw, 22vh), 280px)", lineHeight: 0.9, letterSpacing: -0.04em}
  numeral-md:     {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(72px, min(7vw, 12vh), 144px)", lineHeight: 0.92, letterSpacing: -0.01em}
  headline:       {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(40px, min(4.6vw, 7vh), 88px)", lineHeight: 1.06, letterSpacing: -0.005em}
  headline-sm:    {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(32px, min(3.6vw, 6vh), 56px)", lineHeight: 1}
  date-rail:      {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(48px, min(5.2vw, 9vh), 96px)", lineHeight: 0.96, letterSpacing: -0.005em}
  ledger-title:   {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(20px, 1.6vw, 30px)", lineHeight: 1.15}
  strand-title:   {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(22px, 1.7vw, 32px)", lineHeight: 1.1}
  strand-num:     {fontFamily: "'Instrument Serif', Georgia, serif", fontWeight: 400, fontSize: "clamp(28px, 2vw, 38px)", lineHeight: 1}
  body-lede:      {fontFamily: "'Archivo', sans-serif", fontWeight: 400, fontSize: "clamp(15px, 1.05vw, 18px)", lineHeight: 1.55}
  body:           {fontFamily: "'Archivo', sans-serif", fontWeight: 400, fontSize: "clamp(14px, 0.95vw, 16px)", lineHeight: 1.5}
  body-sm:        {fontFamily: "'Archivo', sans-serif", fontWeight: 400, fontSize: "clamp(11px, 0.78vw, 13px)", lineHeight: 1.5}
  micro-label:    {fontFamily: "'Archivo', sans-serif", fontWeight: 600, fontSize: "clamp(11px, 0.85vw, 14px)", lineHeight: 1.2, letterSpacing: 0.18em, textTransform: uppercase}
  micro-label-tight: {fontFamily: "'Archivo', sans-serif", fontWeight: 600, fontSize: "clamp(10px, 0.72vw, 12px)", lineHeight: 1.2, letterSpacing: 0.16em, textTransform: uppercase}
  rail-label:     {fontFamily: "'Archivo', sans-serif", fontWeight: 600, fontSize: "clamp(11px, 0.85vw, 13px)", lineHeight: 1, letterSpacing: 0.32em, textTransform: uppercase}
  mono-data:      {fontFamily: "'JetBrains Mono', ui-monospace, monospace", fontWeight: 400, fontSize: "clamp(12px, 0.85vw, 14px)", lineHeight: 1.4, letterSpacing: 0.04em}
  mono-date:      {fontFamily: "'JetBrains Mono', ui-monospace, monospace", fontWeight: 400, fontSize: "clamp(13px, 0.95vw, 16px)", lineHeight: 1.4, letterSpacing: 0.02em}
  pagenum:        {fontFamily: "'JetBrains Mono', ui-monospace, monospace", fontWeight: 400, fontSize: "clamp(11px, 0.85vw, 13px)", lineHeight: 1, letterSpacing: 0.08em}

spacing:
  pad-edge: "clamp(40px, 4vw, 76px)"        # slide edge to content
  pad-region: "clamp(40px, 4.2vw, 80px)"    # inside a yellow panel / major region
  pad-foot: "clamp(56px, 5vh, 88px)"        # bottom padding when footer band present
  pad-strand-y: "clamp(12px, 1.6vh, 22px)"
  gap-region: "clamp(20px, 2.5vw, 48px)"    # between major columns/regions
  gap-strand: "clamp(14px, 1.8vh, 22px)"    # between strand rows
  gap-footer-col: "clamp(20px, 2.4vw, 44px)"
  pagenum-bottom: "clamp(22px, 2.4vh, 42px)"
  pagenum-right: "clamp(24px, 2.4vw, 48px)"

canvas: {width: 1920, height: 1080, background: "{colors.paper}"}

components:
  pagenum: {position: "absolute, right + bottom", color: "{colors.ink}", opacity: 0.75, fontFamily: "'JetBrains Mono', ui-monospace, monospace", fontSize: "clamp(11px, 0.85vw, 13px)", letterSpacing: 0.08em, description: "Mono NN / NN pinned bottom-right of every slide. The only persistent chrome."}
  hairline-rule: {border: "1px solid {colors.ink}", description: "The only border treatment — header bands, footer columns, ledger rows. No thicker rule exists."}
  hairline-rule-soft: {border: "1px solid rgba(27, 37, 102, 0.18-0.2)", description: "Between-row separators inside dense ledger/strand lists where full-weight ink would feel oppressive."}
  sun-bloom: {background: "radial-gradient using {colors.sun} {colors.sun-soft} {colors.haze} blending to transparent on {colors.paper}", description: "Large soft solar-yellow bloom, off-center or behind a focal element, 42-70% of the slide in the larger axis. Primary atmospheric layer."}
  ember-bloom: {background: "radial-gradient using {colors.ember} at 15-22% opacity blending to transparent", description: "Small warm peach counter-temperature bloom in a corner opposite the sun bloom. Always subordinate, never dominant."}
  block-tile: {background: "{colors.sun} at 40-70% opacity", description: "Translucent yellow geometric blocks on an 8-row × 4-column grid behind cover/colophon surfaces — layered poster underprint."}
  yellow-panel: {background: "{colors.sun}", color: "{colors.ink}", description: "Full-bleed yellow column, half, or third of the slide. Strongest color statement: poster-fill, not paper."}
  bar-ink: {background: "{colors.ink}", height: "clamp(14px, 1.6vh, 22px)", description: "Solid ink chart bar; width carries the data value."}
  bar-lit: {background: "{colors.sun}", border: "1px solid {colors.ink}", height: "clamp(14px, 1.6vh, 22px)", description: "Highlighted bar-ink — marks the current/featured row in a series."}
  strand-row: {layout: "grid 56px 1fr, gap clamp(14px, 1.4vw, 24px), border-bottom hairline-soft, padding-bottom clamp(12px, 1.6vh, 22px)", description: "Numbered editorial list row: serif numeral + serif title + sans body. Programmes, agendas, curated lists."}
  ledger-row: {layout: "grid 92px 1.6fr 0.9fr 80px, gap clamp(14px, 1.4vw, 28px), border-bottom hairline-soft, padding clamp(10px, 1.3vh, 18px) 0", description: "Four-column tabular row for calendars/itineraries: mono date, serif title, sans venue, mono duration right-aligned."}
  footer-band: {layout: "grid 4-column, hairline-rule top border on each cell, gap clamp(20px, 2.4vw, 44px)", description: "Four-column metadata strip at the bottom of cover/colophon surfaces; each cell a tiny uppercase tag + brief plain-English statement."}
  vertical-rail: {transform: "rotate(-90deg) translateY(-50%) at left edge", fontFamily: "'Archivo', sans-serif", fontSize: "clamp(11px, 0.85vw, 13px)", letterSpacing: 0.32em, textTransform: uppercase, description: "Rotated vertical label up the left edge; section marker on chapter/divider surfaces."}
  date-rail-stack: {fontFamily: "'Instrument Serif', Georgia, serif", fontSize: "clamp(48px, min(5.2vw, 9vh), 96px)", lineHeight: 0.96, textAlign: right, description: "Large serif date/date-range stacked top-right of cover surfaces; en-dash for spans."}
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; letterbox or pillarbox, but do not reflow slide content for mobile.

This policy outranks any source-template responsive behavior. The source template was viewport-fluid (`100vw`, `100vh`, `vw`, `vh`, `clamp()`); treat those values — including every clamp above — as design proportions to translate into 1920×1080 stage coordinates, not live responsive rules. Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for text overflow and panel overlap.

## Overview

Biennale Yellow is a **literary-editorial presentation system** modeled on European art biennale catalogues, slow exhibition posters, and quarterly literary publications. No cards, no buttons, no shadows, no rounded corners. The structural vocabulary is three things: paper, ink, and yellow.

**Density: editorial-restrained.** Elegant when sparse, broken when crowded. A typical surface holds one large display moment plus a handful of supports (a micro-label, a body paragraph, an ordered list, a single bloom). Even dense surfaces (calendar, programme) get density through tabular repetition — many quiet hairline-separated rows, not many bordered cells.

## Colors

- **Paper** `#E9E5DB` — warm parchment, the near-universal background; never white, gray, neutral, or cold.
- **Paper-deep** `#DCD6C4` — darker parchment for secondary surfaces or a shadow-band suggestion without actual shadow, staying in the warm-paper family.
- **Ink** `#1B2566` — deep indigo navy, the single text and line color: headlines, body, micro-labels, monos, hairlines, ink-bar fills. The `--line` CSS variable resolves to it.
- **Sun** `#F1EE2E` — saturated, slightly green-leaning solar yellow, deployed three ways: flooded full/column-bleed panel, core of soft radial blooms, 40–70% opacity geometric tile blocks.
- **Sun-soft** `#F8F39B` — paler buttery yellow for middle stops of sun-bloom gradients.
- **Haze** `#F0DA7C` — warmer mustard yellow for outermost bloom stops, extending into paper without a hard edge.
- **Ember** `#E26B4A` — warm peach-orange, only as a 15–22% opacity corner bloom balancing a sun-bloom. Never a fill, never text.

Defaults: background paper; every line of text ink at full opacity (contrast comes from size/weight, not color — no secondary or muted text color exists); primary rules 1px ink, secondary row rules ink at 18–20%; poster accent is a sun panel with ink text; chart bars ink, featured bar yellow with ink stroke; labels are ink text with no fill (tracking + uppercase + weight 600, never pills).

The system never inverts: ink text on a sun panel is a signature treatment, but yellow or paper text on an ink ground does not exist. Ink ground is reserved for chart bars and small rule elements. Variability lives behind the text, not in the text color.

## Typography

Three faces (Google Fonts), each with one job — the contrast between them is the entire typographic story. Voice: slow elegant serif ↔ wide-tracked uppercase sans ↔ tabular mono. Roman Instrument is the "statement" voice, italic Instrument the "feeling" voice, Archivo upper-tracked the "label" voice, mono the "data" voice.

- **Instrument Serif** (roman + italic) — every display moment, numeral, quote, ledger/strand title, date rail. High contrast, tall ascenders, flared terminals; closer to a magazine masthead than a book serif. Always weight 400 — bold serif display does not exist here; the face's contrast is its weight signal, and weight 700 collapses the elegance. Tight line-height 0.84–1.06 on display/headline/numeral tokens and their negative letter-spacing (−0.005 to −0.04em) are non-optional: generous line-height or neutral tracking reads as untreated, not poster.
- **Archivo** — body at weight 400 only (line-height 1.5, lede 1.55); labels at weight 600 only, uppercase, 0.16–0.32em tracking. Never intermediate weights, never headlines. A label without uppercase + wide tracking is not a label in this system; it reads as code, not editorial.
- **JetBrains Mono** — exclusively numerical/metadata chrome: ledger dates, chart values, page numbers, nav-hint. Serif numerals are display moments; mono numerals are data. Don't cross the line, and never set body or headlines in mono.

Token uses: `display` cover title (anything smaller reads section-level); `display-sm` editorial display in a panel; `display-md` closing statement — the three reserved for cover/colophon/poster scale; `display-it` manifesto-scale italic quote, meant to dominate (headline scale reads as a smaller moment); `numeral-jumbo` chapter-divider ordinal — don't shrink it, the jumbo numeral is the point; `numeral-lg` decorative quotation mark / oversized punctuation; `numeral-md` hero stat (a display moment, not data chrome); `headline` primary section headline or large quote; `headline-sm` region headline, ledger/calendar topbar; `date-rail` date/range at top of a surface; `ledger-title` / `strand-title` / `strand-num` row cells; `body-lede` lede after a chapter headline, `body` standard paragraph, `body-sm` footer-band/dense metadata; `micro-label` universal eyebrow, `micro-label-tight` footer-cell label, `rail-label` vertical rail; `mono-data` chart year/value, `mono-date` ledger date column, `pagenum` page number. When unsure: `headline` for the primary moment, `numeral-md` for a single hero statistic.

Mixing: an `<em>` inside an Instrument headline stays italic Instrument; inside Archivo body it becomes italic Archivo. Don't mix faces inline. Don't substitute Inter, Helvetica, or system-ui for Archivo, or Times for Instrument Serif — the font selection is the visual identity.

## Layout

- **Edge discipline**: minimum 40–76px inset (`pad-edge`) for every meaningful element; elegance depends on negative space at the edges. Only full-bleed panels, blooms, and tile blocks touch the bleed.
- **Persistent chrome**: the pagenum (`01 / NN`, JetBrains Mono 11–13px, ink at 75% opacity, bottom-right) is the only on-canvas element on every slide. A nav-hint (`← / → · space`, JetBrains Mono 10–12px, opacity 0.4) sits fixed bottom-left, outside the `.stage` — not part of the composition.
- **Atmospheric layer**: every slide carries at least one sun-bloom off-center or behind the focal element, optionally paired with an ember-bloom in the opposite corner for warm-cool tension without raising saturation. This is not optional decoration — a flat parchment surface reads as a CMS template, broken.
- **Rows and bands**: ordered programme items use `strand-row`; tabular itineraries use `ledger-row`; cover/colophon bottoms use the 4-column `footer-band`. Chart layouts are grid rows of mono year label + bar + mono value.
- **Dividers**: a `numeral-jumbo` ordinal dominates, with an optional rotated `vertical-rail` label at the left edge as section marker. Covers stack a `date-rail-stack` top-right.

## Depth and Shapes

Depth is atmospheric, not structural — blooms and tile underprint, never shadow; the lack of border weight is the aesthetic, printed not engineered. Zero drop shadows — no `box-shadow`, `text-shadow`, or `filter: drop-shadow(...)`. Zero border radius on everything; every shape is a strict rectangle (blooms are circles with no visible edge). Borders exist only as 1px ink hairlines, or the soft 1px ink-at-18–20% variant for secondary row separators. No 2px+ outlines anywhere; structure depends on the lightness of the hairline. Cards have no borders; never crowd the canvas with bordered cards, button stacks, or container grids.

**Sun-bloom anatomy** — layered radial gradient: 0% sun at 70–95% opacity (hot core); ~30–40% sun at 40–65%; ~55–65% haze at 18–22%; 80–90% paper at 0% (fade into ground), with sun-soft softening the middle transition. Placement by surface: cover centered or slightly off-center, 42% × 38% of the slide; chapter corner-anchored, 720px radius; closing bottom-anchored 55% × 50%, rising from below. Ember-bloom is always smaller, opposite-corner, 15–22% opacity. Block-tile underprint (cover/colophon only) suggests a layered poster without committing to a solid panel. The yellow panel is the only "hard" color treatment: no border or shadow, meeting paper or another panel edge directly, ink text on top at full opacity.

## Build Checklist

1. Start on paper, place at least one sun-bloom, pin the pagenum bottom-right.
2. Headlines in Instrument Serif 400, tight line-height, negative tracking — `headline` for primary moments, `display` only at cover scale.
3. Body in Archivo 400 at line-height 1.5 (`body-lede` after a chapter headline); eyebrows in the micro-label treatment, ink, no fill, never a pill or chip.
4. Every separator a 1px hairline in ink (soft variant for secondary rows); never thicker.
5. Every date, page number, chart value, and ledger figure in JetBrains Mono; serif numerals for display only.
6. Poster-scale color commitment via a flooded yellow panel with ink text on top.
7. Programme lists as strand rows; itineraries as ledger rows.
8. If a surface feels flat, add an ember-bloom opposite the sun-bloom — never a card border or shadow.

## CJK & International Content

For Chinese or other CJK content, swap the stack: 得意黑 Smiley Sans (oblique) for poster display moments, 思源宋体 Noto Serif SC 400 for body/editorial display, 思源黑体 Noto Sans SC 600 for micro-labels and 500 for mono-role data. Core adjustments: line-height up ~15–25% (body 1.75–1.85, display minimum 1.0, 1.15+ multi-line); letter-spacing 0 everywhere including micro-labels; no `uppercase` on CJK; full-width punctuation, 至 or 「—」 in date ranges, no trailing 。 on display headlines; a space between CJK and adjacent Latin/digits (盘古之白); one font per sentence. Compensate for the lost uppercase/tracking label signal with weight-600 sans labels always paired with a hairline-soft rule beneath. Full pairing table, font-loading code, aesthetic notes, and known CJK gaps are in the detail file below — read it before building a CJK deck.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/biennale-yellow-detail.md` — full CJK section (pairing, loading code, adjustments, known gaps), source-template presenter/print/mobile behavior, and known gaps (Google Fonts dependency, no chart engine, hardcoded block tiles, footer fractions, font-axis loading). Open with `muse.read` for CJK decks, presenter/print wiring, or when a build hits a limitation.
