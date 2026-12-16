---
version: alpha
name: Pink Script (After Hours)
description: A nocturnal couture editorial system — hot fuchsia ink on dim warm-black paper, soft film grain, hairline interior frame. DM Serif Display carries every script/editorial moment up to 600px; Inter 300 is the body voice; JetBrains Mono carries boutique-catalog metadata. Glossy fashion spreads, late-night perfume ads, high-end zines — a Maison's seasonal lookbook, not a startup deck.

colors:
  ink-deep: "#060507"
  ink-violet: "#0F0D11"
  paper-blush: "#F5EDF1"
  pink: "#ED3D8C"
  pink-light: "#FF66A8"
  pink-deep: "#B81D67"
  line-pink: "rgba(237, 61, 140, 0.32)"
  mute-paper: "rgba(245, 237, 241, 0.55)"
  hair-paper: "rgba(245, 237, 241, 0.14)"
color-aliases: {c-bg: ink-deep, c-fg: paper-blush, c-accent: pink, c-line: line-pink}

# Serif tokens: DM Serif Display, weight 400. Token-to-slide-moment mapping: see Detail Files.
typography:
  script-section: {fontFamily: "DM Serif Display, serif", fontSize: 600px, fontWeight: 400, lineHeight: 0.82, letterSpacing: -0.02em, color: "{colors.pink}"}
  script-huge: {fontFamily: "DM Serif Display, serif", fontSize: 540px, fontWeight: 400, lineHeight: 1.05, letterSpacing: -0.01em, color: "{colors.pink}"}
  script-giant: {fontFamily: "DM Serif Display, serif", fontSize: 360px, fontWeight: 400, lineHeight: 1.05, color: "{colors.pink}"}
  script-cover: {fontFamily: "DM Serif Display, serif", fontSize: 280px, fontWeight: 400, lineHeight: 1.02, letterSpacing: -0.015em, color: "{colors.pink}"}
  script-large: {fontFamily: "DM Serif Display, serif", fontSize: 220px, fontWeight: 400, lineHeight: 1.04, color: "{colors.pink}"}
  script-med: {fontFamily: "DM Serif Display, serif", fontSize: 156px, fontWeight: 400, lineHeight: 1.04, color: "{colors.pink}"}
  script-sm: {fontFamily: "DM Serif Display, serif", fontSize: 132px, fontWeight: 400, lineHeight: 1.06, color: "{colors.pink}"}
  serif-cta: {fontFamily: "DM Serif Display, serif", fontSize: 140px, fontWeight: 400, lineHeight: 1.04, letterSpacing: -0.015em, color: "{colors.paper-blush}"}
  serif-h2: {fontFamily: "DM Serif Display, serif", fontSize: 132px, fontWeight: 400, lineHeight: 1.06, color: "{colors.paper-blush}"}
  serif-stat: {fontFamily: "DM Serif Display, serif", fontSize: 116px, fontWeight: 400, lineHeight: 0.9, color: "{colors.pink}"}
  serif-quote: {fontFamily: "DM Serif Display, serif", fontSize: 92px, fontWeight: 400, lineHeight: 1.05, letterSpacing: -0.005em, color: "{colors.paper-blush}"}
  serif-chart-h: {fontFamily: "DM Serif Display, serif", fontSize: 90px, fontWeight: 400, lineHeight: 1.06, color: "{colors.paper-blush}"}
  serif-section-h: {fontFamily: "DM Serif Display, serif", fontSize: 88px, fontWeight: 400, lineHeight: 1.06, color: "{colors.paper-blush}"}
  serif-toc-num: {fontFamily: "DM Serif Display, serif", fontSize: 64px, fontWeight: 400, lineHeight: 1.0, color: "{colors.pink}"}
  serif-toc-title: {fontFamily: "DM Serif Display, serif", fontSize: 56px, fontWeight: 400, lineHeight: 1.05, color: "{colors.paper-blush}"}
  serif-quote-attr: {fontFamily: "DM Serif Display, serif", fontSize: 48px, fontWeight: 400, lineHeight: 1.05, color: "{colors.paper-blush}"}
  serif-process-h: {fontFamily: "DM Serif Display, serif", fontSize: 38px, fontWeight: 400, lineHeight: 1.05, color: "{colors.paper-blush}"}
  serif-matrix-label: {fontFamily: "DM Serif Display, serif", fontSize: 32px, fontWeight: 400, lineHeight: 1.2, color: "{colors.paper-blush}"}
  body: {fontFamily: "Inter, system-ui, sans-serif", fontSize: 24px, fontWeight: 300, lineHeight: 1.55, color: "{colors.paper-blush}"}
  body-muted: {fontFamily: "Inter, system-ui, sans-serif", fontSize: 22px, fontWeight: 300, lineHeight: 1.5, color: "{colors.mute-paper}"}
  body-toc-desc: {fontFamily: "Inter, system-ui, sans-serif", fontSize: 24px, fontWeight: 300, lineHeight: 1.4, color: "{colors.mute-paper}"}
  mono-runner: {fontFamily: "JetBrains Mono, monospace", fontSize: 24px, fontWeight: 400, letterSpacing: 0.14em, textTransform: uppercase}
  mono-kicker: {fontFamily: "JetBrains Mono, monospace", fontSize: 22px, fontWeight: 400, letterSpacing: 0.14em, textTransform: uppercase, color: "{colors.pink}"}
  mono-label: {fontFamily: "JetBrains Mono, monospace", fontSize: 22px, fontWeight: 400, letterSpacing: 0.14em, textTransform: uppercase, color: "{colors.paper-blush}"}
  mono-cover-pre: {fontFamily: "JetBrains Mono, monospace", fontSize: 28px, fontWeight: 400, letterSpacing: 0.42em, textTransform: uppercase, color: "{colors.paper-blush}"}
  mono-pill: {fontFamily: "JetBrains Mono, monospace", fontSize: 16px, fontWeight: 400, letterSpacing: 0.08em, textTransform: uppercase}

spacing: {edge-x: 60px, edge-top-chrome: 60px, edge-bottom-chrome: 60px, content-top: 140px, content-bottom: 140px, inner-frame-inset: 36px}
canvas: {width: 1920px, height: 1080px}

components:
  slide-surface: {background: "radial-gradient(ellipse 90% 70% at 30% 30%, #1A1218 0%, #0A0709 55%, #050306 100%)", description: "Universal dark surface, lit upper-left fading to near-black lower-right; the off-center light is part of the identity."}
  film-grain: {selector: ".slide::before", background: "fractalNoise SVG via data URI, baseFrequency=0.9, octaves=2", opacity: 0.08, mixBlendMode: screen, description: "Photographic grain on every slide, barely visible."}
  hairline-frame: {selector: ".slide::after", position: "absolute; inset: 36px", border: "1px solid {colors.hair-paper}", description: "Editorial interior frame, always present."}
  runner: {position: "absolute; top: 60px; left: 60px; right: 60px", fontFamily: "JetBrains Mono, monospace", fontSize: 24px, letterSpacing: 0.14em, textTransform: uppercase, description: "Brand left in pink, section/chapter tag right in muted paper-blush."}
  footer: {position: "absolute; bottom: 60px; left: 60px; right: 60px", fontFamily: "JetBrains Mono, monospace", fontSize: 24px, letterSpacing: 0.14em, textTransform: uppercase, description: "Source/confidentiality left; page position right, paper-blush with pink em on current number (03 / 09)."}
  pink-rule: {height: 1px, background: "{colors.pink}", opacity: 0.45, description: "Soft section separator."}
  hair-rule: {height: 1px, background: "{colors.paper-blush}", opacity: 0.25, description: "Muted section separator."}
  pink-glow: {textShadow: "0 0 80px rgba(237, 61, 140, 0.18)", description: "Soft halo behind hero script titles only."}
  pink-glow-mega: {textShadow: "0 0 120px rgba(237, 61, 140, 0.22)", description: "Stronger halo for section-divider mega numerals."}
  callout-rail: {borderLeft: "1px solid {colors.pink}", paddingLeft: 24px, description: "Right-aligned callout container beside a chart or chapter explanation."}
  matrix-cell: {padding: "16px 24px", borderBottom: "1px solid {colors.line-pink}", fontFamily: "Inter, sans-serif", fontSize: 22px, fontWeight: 300, color: "{colors.paper-blush}", description: "Rows split by pink-32% hairlines; columns gap-separated, no vertical borders."}
  matrix-cell-us: {background: "rgba(237, 61, 140, 0.08)", description: "Soft pink wash marking the 'our' column."}
  pill-outline: {border: "1px solid {colors.pink}", color: "{colors.pink}", padding: "6px 14px", fontFamily: "JetBrains Mono, monospace", fontSize: 16px, letterSpacing: 0.08em, textTransform: uppercase, description: "Hollow pink pill, the default state."}
  pill-solid: {background: "{colors.pink}", color: "{colors.ink-deep}", border: "1px solid {colors.pink}", fontWeight: 500, description: "Affirmative/featured state."}
  pill-dim: {borderColor: "{colors.hair-paper}", color: "{colors.mute-paper}", description: "De-emphasized state."}
  qr-tile: {width: 180px, height: 180px, background: "{colors.paper-blush}", padding: 12px, description: "Only large light-surface element; 12px white padding around the SVG QR."}
  stat-row: {display: "grid; columns: 240px 1fr", borderBottom: "1px solid {colors.hair-paper}", paddingBottom: 16px, description: "Pink serif figure (paper-blush superscript unit) left; mono label + Inter description right."}
  callout-num: {fontFamily: "DM Serif Display, serif", fontSize: 120px, lineHeight: 0.9, color: "{colors.pink}", description: "Chart callout numeral with smaller paper unit suffix."}
  arrow-glyph: {width: 24px, height: 24px, color: "{colors.pink}", description: "Pink right-arrow SVG between process steps."}
---

## Frontend Slides Fixed-Stage Policy

When used by the `frontend-slides` skill, generate a **fixed 1920×1080 stage** that scales uniformly to the viewport — 16:9 on every screen including phones, letterboxed/pillarboxed, never reflowing content for mobile. This overrides any source-template responsive behavior: viewport-fluid CSS (`100vw`, `100vh`, `vw`, `vh`, `clamp()`) is design proportions to translate into stage coordinates, not live rules. Use `deck-stage.js` or an equivalent inline scaler (one transform for the whole stage) and verify screenshots for text overflow and panel overlap.

## Overview

Pink Script is a **nocturnal couture editorial system**: a deep warm-black surface lit from the upper-left by a warmer #1A1218 radial ellipse fading to near-black at the lower-right — a studio softbox catching one corner of a magazine spread. Over it, film grain at 8% opacity (screen blend) adds late-night photographic texture, and a 1px hairline frame (paper-blush at 14%, inset 36px) borders every page. Without all three layers the system collapses into flat dark UI; they are non-optional on every slide.

Three type voices, never swapped: **DM Serif Display** (weight 400 only, the face has one weight) carries every editorial moment, 32px table labels to 600px section numerals — editorial, perfume-magazine, couture. **Inter at weight 300** carries all body copy — calm, contemporary, neutrally elegant. **JetBrains Mono** carries labels, kickers, page numbers, runner and footer — archival, boutique-catalog, edition-numbered, always uppercase with ≥0.08em tracking.

**Density: sparse-medium, one hero moment.** One oversized script anchors 60–70% of the canvas; 2–4 small fragments (runner, kicker, paragraph, footer) orbit in generous negative space. Multiple equally-weighted regions break the late-night magazine feeling. Exceptions, denser by design because their purpose is reference: stats (5 stat rows side-by-side), comparison matrix (full-grid table), system slide (multiple panels). Process and TOC slides are populated but hierarchical — giant script header, smaller rows beneath.

Depth is atmospheric, never structural: the lit gradient, the grain, and the pink halo text-shadow behind hero scripts. **Zero box-shadow anywhere.**

## Colors

Pink `#ED3D8C` is the single chromatic accent and the whole editorial accent system: script titles, kickers, chart line, pill borders, `<em>` emphasis inside paper-blush headlines, callout numerals, rules, and the halo glow. Never introduce a second chromatic accent — the identity is monochromatically pink. Paper-blush `#F5EDF1` (warm off-white, reads as paper not pure white) is the primary text color, secondary highlight surface, and QR-tile background; mute-paper (55%) is secondary text/metadata; hair-paper (14%) is the frame, TOC/footer separators, and dim pill borders; line-pink (32%) is table dividers and chart axes; ink-deep `#060507` is the base surface. Ink-violet, pink-light, and pink-deep are defined but unused — reserved, not part of current slide types.

Defaults: headline pink for a hero script moment, paper-blush when it should read as ink; body paper-blush, muted lead/description mute-paper; soft rules pink at 45%, muted hairlines hair-paper; pill outline by default; chart primary pink line, secondary muted paper-blush dashed.

## Typography

Loads: DM Serif Display 400 (italic not loaded), Inter 300/400/500/600, JetBrains Mono 400/500. Hierarchy comes from size alone — no bold or italic serif exists in this system, bold Inter breaks the calm prose voice, and underline is not used.

Signature treatments, non-optional when the element is used:

- **Script is pink by definition.** DM Serif Display in any other color is a serif headline, not script.
- **Hero scripts (≥280px) carry the halo**: `pink-glow` (80px blur), `pink-glow-mega` (120px) for section-divider numerals — light bleed of neon-saturated type on photographic paper.
- **`<em>` inside a paper-blush serif headline switches that word to pink**, font-style upright. This is the headline emphasis mechanism.
- **`<sup>` inside a stat figure** renders ~36px in paper-blush with a slight top-padding offset — unit suffixes (%, ×, M).
- **Every DM Serif Display headline gets `padding-bottom: .1em`** (`.12em` for the largest script) to compensate descenders.
- **Mono is always uppercase, ≥0.08em tracking** (chrome/labels 0.12–0.18em; cover preamble 0.42em). **Body is always Inter 300** — 400 reads as a different tone. **Kicker is always pink.**
- **Runner brand left is pink, right-side meta muted; footer page position is paper-blush with pink `<em>` on the current number** (`<em>03</em> / 09`).

Defaults: content headline `script-sm` 132px; cover `script-cover` 280px; section numeral `script-section` 600px; body 24px, muted 22px; kicker 22px pink; runner/footer 24px; stat figure 116px. The canonical, most reliable rhythm: 22px pink kicker + 132–156px DM Serif headline (one `<em>` word in pink if emphasis is needed) + 22–24px Inter 300 paragraph in muted paper-blush.

## Layout

Fixed 1920×1080 canvas in a `<deck-stage>` component; pixel-fixed sizes scale uniformly. Mostly absolute positioning: content area `inset: 140px 60px` (140px top/bottom reserves for runner/footer, 60px side margins), runner at top 60px, footer at bottom 60px, hairline frame inset 36px on every slide unconditionally. Navigation (keyboard, touch, mouse-wheel), scaling, and presenter chrome belong to the stage. Print depends on the stage's print handling — halo and grain may render inconsistently in PDF; test before assuming parity.

## Shapes and Treatment

**Zero border-radius on everything** — cards, panels, table cells, QR tiles, and pills (rectangles despite the name). The only round element is the chart-callout circle marker. **1px borders only**, never 2px+: hair-paper frame/TOC/footer dividers, pink pill outlines and callout-rail/process top borders at full opacity, line-pink table dividers and chart axes, dashed pink at 18% for chart grid lines. No colored rule outside pink and paper. Cards/panels are flat regions defined by a border or left rule, never elevated. Element-by-element construction (hero script, stat row, pills, QR tile, chart, process, matrix) is in the detail file.

## Do's and Don'ts

Beyond the signature treatments above: put a pink kicker above every primary headline, and use the callout rail to anchor a stat or callout beside content. Don't set pink text on a paper-blush surface (contrast inverts, reads as a typo), put body copy in DM Serif or display headlines in Inter, substitute a second display face, or use blurred shadows — the halo glow is the only "shadow".

## Known Gaps

- Depends on `<deck-stage>` via `deck-stage.js`; without it the canvas renders at native pixel size and does not scale.
- Film grain is a data-URI SVG `feTurbulence`; older Safari renders it inconsistently or skips it in PDF export.
- DM Serif Display has only weight 400 — no bold/italic fallback; hierarchy is size alone.
- Halo blur is fixed at 80/120px: at very small scales the glow may dominate, at very large scales it may look weak.
- The QR tile's hand-coded `<rect>` pattern is not a scannable code; generate real QR codes externally.
- Chart points are hand-computed SVG `<polyline>` coordinates; no data-binding layer.
- Cover lockup second line uses hardcoded `padding-left: 180px` for the hanging indent; long second lines may break centering.
- Runner/footer use `white-space: nowrap`; very long brand or page strings may overflow the 60px margin.
- Matrix "us" wash is hardcoded `rgba(237, 61, 140, 0.08)`; tinting other columns needs per-column classes.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/pink-script-detail.md` — which type token fits which slide moment, the full decorative-element catalogue (stat row, pills, QR tile, chart line/callout, process steps, matrix), and the complete CJK guide (Noto Serif SC 900 pairing, ZCOOL XiaoWei limits, font stacks, loading link, spacing/punctuation rules). Open it with `muse.read` when building a specific slide type or when the deck contains Chinese/CJK content.
