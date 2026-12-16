---
version: alpha
name: Emerald Editorial
description: "A bold display-serif editorial system in the register of a fashion masthead or vintage magazine cover. Bodoni Moda runs at weight 900 across a wide scale (44–460px), set against a saturated emerald-green canvas with deep navy ink and oat-paper accents. The signature treatment is a stacked double-rule ornament that brackets centered display words like a 19th-century theatrical playbill. The aesthetic borrows from Harper's Bazaar / Vogue / Wallpaper covers: confident, theatrical, paper-and-ink committed, with a tight three-color palette and zero gradients or shadows."

colors:
  bg: "#3CD896"
  bg-2: "#2DC684"
  bg-3: "#25B377"
  ink: "#0F1A5C"
  ink-2: "#1B2774"
  ink-3: "#3A4593"
  paper: "#F1E9D6"
  rule: "rgba(15, 26, 92, 0.22)"
  rule-strong: "rgba(15, 26, 92, 0.85)"

typography:
  numeral-jumbo:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 460
    fontWeight: 900
    lineHeight: 0.9
    letterSpacing: -0.04em
  display-section:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 200
    fontWeight: 900
    lineHeight: 0.9
    letterSpacing: -0.015em
  display-cover:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 184
    fontWeight: 900
    lineHeight: 0.92
    letterSpacing: -0.01em
  display:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 130
    fontWeight: 900
    lineHeight: 0.96
    letterSpacing: -0.015em
  display-md:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 128
    fontWeight: 900
    lineHeight: 0.95
    letterSpacing: -0.015em
  display-sm:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 120
    fontWeight: 900
    lineHeight: 0.95
    letterSpacing: -0.015em
  headline-xl:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 104
    fontWeight: 900
    lineHeight: 0.95
    letterSpacing: -0.015em
  headline:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 92
    fontWeight: 900
    lineHeight: 1
    letterSpacing: -0.02em
  ornament-word-lg:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 84
    fontWeight: 800
    lineHeight: 1
  ornament-word:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 76
    fontWeight: 800
    lineHeight: 1
  ornament-word-sm:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 68
    fontWeight: 800
    lineHeight: 1
  title-card-lg:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 64
    fontWeight: 800
    lineHeight: 1
    letterSpacing: -0.005em
  title-card:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 48
    fontWeight: 800
    lineHeight: 1
    letterSpacing: -0.005em
  title-card-sm:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 44
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: -0.005em
  step-numeral:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 80
    fontWeight: 900
    lineHeight: 1
  step-title:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 40
    fontWeight: 800
    lineHeight: 1
    letterSpacing: -0.005em
  kpi-figure:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 144
    fontWeight: 900
    lineHeight: 0.9
    letterSpacing: -0.03em
  kpi-figure-unit:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 60
    fontWeight: 800
  stat-figure:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 92
    fontWeight: 900
    lineHeight: 1
    letterSpacing: -0.02em
  stat-figure-unit:
    fontFamily: "'Bodoni Moda', serif"
    fontSize: 48
    fontWeight: 900
  eyebrow:
    fontFamily: "'Manrope', sans-serif"
    fontSize: 28
    fontWeight: 800
    letterSpacing: 0.18em
    textTransform: uppercase
  label:
    fontFamily: "'Manrope', sans-serif"
    fontSize: 26
    fontWeight: 700
    letterSpacing: 0.08em
    textTransform: uppercase
  label-tight:
    fontFamily: "'Manrope', sans-serif"
    fontSize: 26
    fontWeight: 700
    letterSpacing: 0.05em
    textTransform: uppercase
  tag:
    fontFamily: "'Manrope', sans-serif"
    fontSize: 24
    fontWeight: 800
    letterSpacing: 0.12em
    textTransform: uppercase
  caption:
    fontFamily: "'Manrope', sans-serif"
    fontSize: 24
    fontWeight: 700
    letterSpacing: 0.1em
    textTransform: uppercase
  body-lg:
    fontFamily: "'Manrope', sans-serif"
    fontSize: 28
    fontWeight: 500
    lineHeight: 1.5
  body:
    fontFamily: "'Manrope', sans-serif"
    fontSize: 26
    fontWeight: 500
    lineHeight: 1.5
  body-sm:
    fontFamily: "'Manrope', sans-serif"
    fontSize: 24
    fontWeight: 500
    lineHeight: 1.45
  credit:
    fontFamily: "'Manrope', sans-serif"
    fontSize: 28
    fontWeight: 700
    letterSpacing: 0.18em
    textTransform: uppercase

spacing:
  pad-default: "110px 110px 70px"
  pad-cover: "56px 110px"
  pad-closing: "80px 110px"
  pad-statement: "110px 110px 70px"
  masthead-inset: "56px 80px"
  rule-thick: "4px"
  rule-thicker: "5px"
  rule-thin: "2px"

canvas:
  width: 1920px
  height: 1080px

components:
  ornament-double-rule:
    description: "The system's signature treatment. A centered serif word framed by two stacked 4px horizontal rules on each side. The rules sit 3px apart on top and 3px apart on bottom, giving a 19th-century playbill / theatrical-poster bracket effect. Configurable via :root[data-ornament] to switch between double (default), single, or none."
    ruleHeight: "4px"
    ruleGap: "3px"
    wordWeight: 800
    wordFamily: "'Bodoni Moda', serif"
  ornament-vertical:
    description: "An inline horizontal pair of stacked rules (each 4px tall, 8px apart) on either side of a small serif word. Used as a side bracket around connector words like prepositions."
    ruleHeight: "4px"
    ruleGap: "8px"
    barWidth: "64px"
  masthead:
    position: "absolute"
    placement: "top: 56px, full-width between 80px side padding"
    layout: "flex space-between"
    typography: "{typography.label-tight}"
    color: "{colors.ink}"
  footline:
    position: "absolute"
    placement: "bottom: 56px, full-width between 80px side padding"
    layout: "flex space-between"
    typography: "{typography.label-tight}"
    color: "{colors.ink}"
  rule-h-thick:
    height: "4px"
    background: "{colors.ink}"
    description: "Universal 4px horizontal rule used as section separator and tile/row border. The system's standard rule weight."
  agenda-row:
    description: "A three-column grid row (130px / 1fr / 320px) with 4px ink top borders. Holds a serif ordinal, serif name, and sans-serif kind label. The last row in a list also carries a 4px bottom border, sealing the list."
    rowPad: "26px 0"
    topBorder: "4px solid {colors.ink}"
  inverse-tile:
    description: "A solid {colors.ink} rectangle holding {colors.bg} text. Used for chart-card containers, kpi tiles, process steps, section-opener panels. Carries no corner radius and no shadow."
    background: "{colors.ink}"
    color: "{colors.bg}"
    padding: "32px to 36px"
  paper-tile:
    description: "A solid {colors.paper} rectangle holding {colors.ink} text. The alt variant of inverse-tile — used in rotation across a row of process steps or kpi tiles to break the monotony of ink fills."
    background: "{colors.paper}"
    color: "{colors.ink}"
  mark-pill:
    background: "{colors.ink}"
    color: "{colors.bg}"
    padding: "10px 22px"
    fontWeight: 700
    letterSpacing: 0.1em
    fontSize: 24
    textTransform: uppercase
    description: "A small ink-on-bg pill used as a category mark or section tag. No border-radius — strict rectangle."
  tag-pill:
    background: "{colors.ink}"
    color: "{colors.bg}"
    padding: "8px 20px"
    fontWeight: 700
    letterSpacing: 0.12em
    fontSize: 24
    textTransform: uppercase
  delta-pill:
    background: "{colors.bg}"
    color: "{colors.ink}"
    padding: "6px 16px"
    fontWeight: 800
    letterSpacing: 0.08em
    fontSize: 24
    textTransform: uppercase
    description: "A small bg-on-ink delta indicator placed inside an inverse kpi tile to show change direction. Inverted to ink-on-bg when inside a paper-tile."
  bar:
    description: "A vertical rectangular chart bar in bg (primary), paper (alt). Value label printed above bar in Bodoni 30px. No corner radius."
    background: "{colors.bg} or {colors.paper}"
  chart-card:
    background: "{colors.ink}"
    color: "{colors.bg}"
    padding: "36px 50px 30px"
    gridLineColor: "rgba(60, 216, 150, 0.22)"
    description: "An ink container framing a bar chart on bg. Y-axis labels are Bodoni 26px on the left; x-axis labels are Manrope 24px. Grid lines are 2px at 22% bg-on-ink."
  ornament-numeral-panel:
    description: "A full-bleed inverse panel (ink background) holding a single oversized Bodoni numeral (~460px weight 900) centered. Used as a section-opener device. Topbar / footline strings sit absolutely positioned in the panel corners."
---

## Frontend Slides Fixed-Stage Policy

With the `frontend-slides` skill, generate a **fixed 1920×1080 stage** scaled uniformly to the viewport: preserve 16:9 on every screen including phones, letterbox/pillarbox as needed, never reflow for mobile. This outranks source-template responsive behavior — treat viewport-fluid values (`100vw`, `100vh`, `vw`, `vh`, `clamp()`) as proportions to translate into stage coordinates, not live rules. Use `deck-stage.js` or an equivalent inline scaler; verify screenshots for text overflow and panel overlap.

## Overview

Emerald Editorial is a **bold display-serif editorial system** in the register of a fashion masthead or vintage magazine cover — Harper's Bazaar / Vogue / Wallpaper — crossed with a 19th-century theatrical playbill. Every slide leads with type, not image: **Bodoni Moda at weight 900** at unapologetic scale (92px routine headlines, 130–200px statements/openers, 460px hero numerals) on a saturated emerald canvas with deep navy ink and oat-paper accents. The signature treatment is the **double-rule ornament**: a centered serif word bracketed by two stacked 4px rules on each side, like a playbill's "The [word] of [word]" framing. Depth is flat printed ink — no shadows, gradients, blur, or glow; elevation is color-block inversion plus 4px rules. Density is medium-full and centered: one display headline plus 3–4 supporting elements inside 110px padding. Six small elements reads as broken; one giant headline plus three tiles reads as authoritative. The agenda list is the exception — naturally dense, it should fill the canvas vertically.

## Colors

A tight three-color set; introducing a fourth chromatic family (red, yellow, orange, lavender) shatters the editorial commitment.

- **BG / Emerald** (`{colors.bg}` #3CD896) — dominant canvas, saturated like printed ink. **BG-2** #2DC684 / **BG-3** #25B377: darker variants reserved for separating adjacent emerald surfaces; rarely needed.
- **Ink / Navy** (`{colors.ink}` #0F1A5C) — structural color: text on emerald/paper, inverse fill, rules, borders. **Ink-2** #1B2774 / **Ink-3** #3A4593: lighter variants, reserved, rarely used.
- **Paper** (`{colors.paper}` #F1E9D6) — oat-cream secondary surface: alt-tile fill, alt chart series, warm break in a row of navy tiles. Carries ink text.
- **Rule** (`{colors.rule}`, navy 22%) — subtle internal grid lines only. **Rule Strong** (`{colors.rule-strong}`, navy 85%) — near-solid alternative.

Defaults: background `{colors.bg}`; `{colors.ink}` full-slide only for openers/closing. Headlines, body, labels: ink on emerald/paper, bg on navy — emerald-on-navy is the only display flip. Rules 4px solid ink, always. Inverse tiles ink fill/bg text; alt tile paper/ink. Delta/pill fills invert against their tile. No pairings beyond these without a clear semantic reason.

## Typography

Two faces only. **Bodoni Moda** display, almost exclusively **weight 900** — the heaviest cut is the playbill voice. Weight 800 for ornament words/tile titles, 700 only for smallest ornament prepositions, never 500 or lighter. Playfair Display, DM Serif Display, Rozha One, and Yeseva One are loaded but dormant — don't use them. **Manrope** for everything else: 500 body; 700–800 uppercase, 0.05em–0.18em tracking, for labels, eyebrows, tags, captions, footlines, credits. Manrope stops at 28px, never display; Bodoni never at chrome/body scale. No italics, no underline; emphasis via size, inversion, ornamentation.

Scale ladder (tokens in frontmatter, per-token uses in detail file): headline 92px routine; chart intro 104; process intro 120; KPI intro 128; statement 130; cover 184; section/agenda 200; jumbo numeral 460. KPI 144 + 60 unit; stats 92 + 48 unit; step numerals 80 over 40 titles; card titles 64/48/44; ornament words 84/76/68. Body 28 lede / 26 standard / 24 tiles; chrome 24–28. Pick from the ladder, never invent sizes, and don't spend the 120–200 tier on routine headlines. Defaults when unsure: headline 92, body 26, eyebrow 28 Manrope 800/0.18em, tag 24 Manrope 800/0.12em.

Signature treatments, non-optional for their element type:

- Every primary Bodoni headline: weight 900, negative letter-spacing (-0.01em to -0.03em), tight line-height (0.9–0.95). Changing any of the three reads as a different system.
- Every Manrope label, eyebrow, tag, caption, footline, and credit: UPPERCASE with at least 0.05em letter-spacing. Sentence case or default tracking reads as web-app body, not editorial chrome.
- The double-rule ornament is bilateral — rules on both sides of the centered word; a one-sided ornament breaks the bracket symmetry.
- Jumbo Bodoni numerals (200px+, especially 460px) live on inverse navy panels, never bare on the emerald canvas.

## Layout

Slides are `<section class="slide">` at exact 1920×1080, scaled by `deck-stage.js`; the canvas is paper-stock, not a viewport. Padding: `{spacing.pad-default}` 110px 110px 70px for content/statement slides (less at the bottom for the footline), `{spacing.pad-cover}` 56px 110px cover, `{spacing.pad-closing}` 80px 110px closing. Cover and closing carry a **masthead** (top) and **footline** (bottom): absolute flex space-between rows of two Manrope uppercase strings (publication + date; section + page), 56px from the edge, 80px side inset — don't omit them, the chrome makes those slides read as magazine title pages. Content slides typically skip both.

Rule weights: **4px** is the universal structural rule (section separators, list-row borders, tile dividers); **5px** for cover ornament rules, heavier so they hold next to the 184px headline; **2px** only for semi-transparent chart grid lines; the double-rule ornament span is 18px tall (4px rule + gap + 4px rule). Inside tiles, rules are 4px `currentColor` so they match the tile's text color. Rules are never 1px, dashed, dotted, or colored beyond ink/currentColor. **Border radius is zero everywhere** — cards, tiles, pills, bars, panels are strict rectangles; the only curves are the Bodoni glyphs themselves.

A signature opener layout: full-bleed two-column split, left side a solid `{colors.ink}` panel holding a 460px Bodoni numeral, right side emerald canvas with eyebrow + headline + lede + category marks. Heavy, anchored, ceremonial — an opener pattern, not a routine layout.

## Components

Specs are in the frontmatter; these are the uses.

- **Double-rule ornament** — signature: centered serif word, two stacked 4px rules per side, 3px apart. Cover centerpiece, statement bracket, framing for connector words ("of", "in", "for") between headlines. Deck-wide `:root[data-ornament]`: `double` (default) / `single` / `none`.
- **Vertical side-bracket** — inline variant: stacked 4px pairs (8px apart, 64px bars) either side of a small serif preposition within a sentence.
- **Masthead / footline** — cover/closing chrome rows (Layout).
- **Inverse tile** — ink fill, bg text, 32–36px padding; chart container, kpi tile, process step, opener panel. Default elevated element.
- **Paper tile** — paper/ink; rotate into inverse rows (four-step flow: ink → paper → ink → paper).
- **Mark / tag pills** — small ink-on-bg rectangles for category marks/tags (mark pill in a section opener's bottom margin); tag pill smaller, inside chart sides and kpi tiles.
- **Delta pill** — bg-on-ink chip (inverted in paper tiles), e.g. "↑ 12% YoY", at a kpi tile's corner.
- **Agenda row** — grid 130px / 1fr / 320px, 26px vertical padding, 4px ink top border (last row also bottom, sealing the list): serif ordinal, serif name, Manrope kind label. Stacked rows = table of contents.
- **Chart card** — ink panel (36px 50px 30px) with bar chart: bg/paper bars, Bodoni 30px value labels above bars, y-axis Bodoni 26px, x-axis Manrope 24px, 2px grid at 22% emerald-on-navy. Magazine data-spread.
- **Ornament numeral panel** — full-bleed ink half-slide, one centered 460px numeral, corner strings. Openers only.

## Build Checklist

1. Fixed 1920×1080 stage, uniform scale, no mobile reflow; verify screenshots for overflow and overlap.
2. Background emerald; navy full-slide only for openers/closing. Stay inside emerald/navy/paper (reserved bg-2/3, ink-2/3 only for tonal nuance). No fourth color, no extra color pairings.
3. Headlines Bodoni Moda 900, negative tracking, 0.9–0.95 leading, sizes from the ladder (92 routine; 104/120/128/130 intro/statement; 184/200 cover/section; 460 jumbo numeral on an ink panel). No other serif, no Bodoni below 700.
4. Body Manrope 500 (24–28px); all chrome Manrope 700/800 uppercase, 0.05em–0.18em tracking, 24–28px. Never sentence-case chrome, never Manrope at display scale.
5. Every separator, list border, and tile divider is a 4px solid ink rule (5px cover ornament, 2px chart grid only). Zero border radius, zero shadows/gradients/blur — depth is inversion plus rules.
6. Tiles inverse-fill by default, paper-fill in rotation; pills strict rectangles in the defined inverse/bg combinations. KPI figures 144px with optional 60px unit — no smaller KPI sizes.
7. Ornament moments use the double-rule bracket by default, bilateral around a centered word; single/none only via the global `:root[data-ornament]` switch, never per-element.
8. Cover and closing get masthead + footline. Section openers use the half-bleed ink panel + jumbo numeral, right half eyebrow + headline + lede + marks.
9. One headline + 3–4 supporting elements per slide. When it feels crowded, enlarge the headline rather than adding pieces — the system rewards bigger type, not more elements.

## CJK & International Content

Keep Bodoni Moda for Latin; CJK glyphs fall through per-glyph: **LXGW WenKai 霞鹜文楷** display (brush warmth = playbill analog; Noto Serif SC 900 fallback for jumbo mass), **Noto Serif SC 思源宋体** 900 stat/KPI, 400 body, **Noto Sans SC 思源黑体** 700–800 chrome. Adjustments: line-height +0.05–0.08, no negative tracking or uppercase on Hanzi, full-width punctuation, no terminal 。 on headlines, Pangu spacing at Hanzi/Latin boundaries, one CJK family per sentence. Ornament brackets a single Chinese word, 之/与/的 as connector. Full pairing, stacks, loading code, and jumbo-numeral gap in the detail file — read it before a CJK deck.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/emerald-editorial-detail.md` — type-token use table, scaling/presenter/print behavior and the ornament variant switch, full CJK section (pairing, stacks, loading code, adjustments, aesthetic notes, known gap), and known implementation gaps (dormant serif families and color tokens, `deck-stage.js` dependency, hand-set chart bar heights, offline font fallback, small-text contrast floor, hardcoded masthead/footline placeholders). Open with `muse.read` for CJK decks, presenter/print wiring, or when a build hits a limitation.
