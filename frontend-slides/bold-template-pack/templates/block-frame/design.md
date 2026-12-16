---
version: alpha
name: BlockFrame
description: "Maximalist neobrutalist presentation system: 4px solid black borders, 8px hard offset shadows, high-key candy palette of five saturated pastels (pink, blue, green, yellow, cream) plus off-white, paired loudly and cycled through every region. Inter 800-900 tight uppercase display; Space Grotesk quasi-monospace labels; tilted stars, rectangles, and badges puncture the borders and break the grid. Zine layout meets 1990s-revival sticker books and toy packaging — bold, joyful, slightly chaotic, never timid."

colors:
  black: "#000000"
  white: "#FFFFFF"
  offwhite: "#FFFDF5"
  pink: "#FE90E8"
  blue: "#C0F7FE"
  green: "#99E885"
  yellow: "#F7CB46"
  cream: "#FFDC8B"

borders:
  primary: "4px solid {colors.black}"
  thin: "3px solid {colors.black}"

shadows:
  default: "8px 8px 0px {colors.black}"
  small: "4px 4px 0px {colors.black}"
  hover: "6px 6px 0px {colors.black}"
  close-yellow: "12px 12px 0px {colors.yellow}"
  close-white: "6px 6px 0px {colors.white}"

typography:
  heading-xl: {fontFamily: "'Inter', sans-serif", fontWeight: 900, fontSize: "clamp(48px, 6vw, 96px)", lineHeight: 0.95, letterSpacing: -0.03em, textTransform: uppercase}
  heading-lg: {fontFamily: "'Inter', sans-serif", fontWeight: 800, fontSize: "clamp(32px, 4vw, 64px)", lineHeight: 1, letterSpacing: -0.02em, textTransform: uppercase}
  heading-md: {fontFamily: "'Inter', sans-serif", fontWeight: 700, fontSize: "clamp(24px, 2.5vw, 40px)", lineHeight: 1.1, letterSpacing: -0.01em}
  close-title: {fontFamily: "'Inter', sans-serif", fontWeight: 900, fontSize: "clamp(40px, 5vw, 80px)", lineHeight: 0.95, letterSpacing: -0.03em, textTransform: uppercase}
  quote-text: {fontFamily: "'Inter', sans-serif", fontWeight: 900, fontSize: "clamp(28px, 3.5vw, 52px)", lineHeight: 1.15, letterSpacing: -0.02em, textTransform: uppercase}
  stat-number: {fontFamily: "'Inter', sans-serif", fontWeight: 900, fontSize: "clamp(36px, 4vw, 64px)", lineHeight: 1}
  card-title: {fontFamily: "'Inter', sans-serif", fontWeight: 700, fontSize: 22px, lineHeight: 1.2, textTransform: uppercase}
  step-num: {fontFamily: "'Inter', sans-serif", fontWeight: 900, fontSize: 48px, lineHeight: 1}
  body: {fontFamily: "'Inter', sans-serif", fontWeight: 500, fontSize: "clamp(16px, 1.2vw, 20px)", lineHeight: 1.6}
  body-card: {fontFamily: "'Inter', sans-serif", fontWeight: 500, fontSize: 15px, lineHeight: 1.6}
  list-body: {fontFamily: "'Inter', sans-serif", fontWeight: 500, fontSize: 16px, lineHeight: 1.5}
  label: {fontFamily: "'Space Grotesk', monospace", fontWeight: 600, fontSize: 13px, lineHeight: 1, letterSpacing: 0.08em, textTransform: uppercase}
  mono-tag: {fontFamily: "'Space Grotesk', monospace", fontWeight: 600, fontSize: 14px, lineHeight: 1, letterSpacing: 0.05em, textTransform: uppercase}
  mono-meta: {fontFamily: "'Space Grotesk', monospace", fontWeight: 500, fontSize: 15px, letterSpacing: 0.02em}
  subtitle-mono: {fontFamily: "'Space Grotesk', monospace", fontWeight: 500, fontSize: 18px, lineHeight: 1.5}
  counter: {fontFamily: "'Space Grotesk', monospace", fontWeight: 700, fontSize: 14px, lineHeight: 1, letterSpacing: 0.1em, textTransform: uppercase}
  legend-item: {fontFamily: "'Space Grotesk', monospace", fontWeight: 600, fontSize: 13px}

spacing:
  slide-pad: 60px
  card-pad-lg: 60px
  card-pad-md: 36px
  card-pad-sm: 28px
  card-pad-xs: 22px
  gap-lg: 48px
  gap-md: 32px
  gap-sm: 24px
  gap-xs: 16px
  pad-bottom-clearance: 110px

canvas:
  width: 100vw
  height: 100vh
  default-background: "{colors.offwhite}"

components:
  card-elevated: {border: "4px solid {colors.black}", background: "{colors.white}", boxShadow: "{shadows.default}", description: "Primary card; fill may shift to offwhite/color on darker surfaces."}
  card-flat: {border: "4px solid {colors.black}", background: "{colors.white}", description: "No shadow; secondary cells in multi-card grids."}
  card-small: {border: "3px solid {colors.black}", background: "{colors.white}", boxShadow: "{shadows.small}", description: "Intro/stat/team cards, timeline steps."}
  label-pill: {border: "3px solid {colors.black}", padding: "6px 16px", fontFamily: "'Space Grotesk', monospace", fontSize: 13px, fontWeight: 600, letterSpacing: 0.08em, textTransform: uppercase, background: "{colors.white}", boxShadow: "{shadows.small}", description: "Universal eyebrow; pastel fill variants swap background."}
  button-primary: {border: "3px solid {colors.black}", background: "{colors.yellow}", color: "{colors.black}", padding: "14px 32px", fontFamily: "'Inter', sans-serif", fontWeight: 700, fontSize: 16px, boxShadow: "{shadows.small}", description: "CTA; hover -2/-2, shadow to 6px."}
  corner-bracket: {width: 24px, height: 24px, border: "3px solid {colors.black}", description: "L-brackets at card corners (tl+br, tr+bl available)."}
  icon-square: {width: 64px, height: 64px, border: "3px solid {colors.black}", description: "Pastel square, one uppercase letter glyph 700/28px; feature icons."}
  feature-deco: {width: 48px, height: 48px, border: "3px solid {colors.black}", background: "{colors.yellow}", position: "absolute top -12px right 24px", description: "Yellow notch protruding from feature-card top edge."}
  stat-deco-dot: {width: 12px, height: 12px, borderRadius: 50%, border: "2px solid {colors.black}", description: "Only round shape; pastel fill cycles, top-right of stat card."}
  avatar-square: {width: 72px, height: 72px, border: "3px solid {colors.black}", background: "{colors.pink}", fontFamily: "'Inter', sans-serif", fontWeight: 900, fontSize: 28px, textTransform: uppercase, description: "Two-letter initials; fill cycles through pastels."}
  list-number: {width: 36px, height: 36px, border: "3px solid {colors.black}", background: "{colors.yellow}", fontFamily: "'Space Grotesk', monospace", fontWeight: 700, fontSize: 14px, description: "Square numerical bullet left of list items."}
  star-burst: {clipPath: "polygon(50% 0%, 61% 35%, 98% 35%, 68% 57%, 79% 91%, 50% 70%, 21% 91%, 32% 57%, 2% 35%, 39% 35%)", border: "3px solid", background: "{colors.pink}", description: "10-point star on close-frame/feature-card corners."}
  stripe-block: {background: "repeating-linear-gradient(45deg, {colors.black}, {colors.black} 4px, {colors.green} 4px, {colors.green} 12px)", border: "3px solid {colors.black}", description: "Diagonal stripe attention block, poster surfaces."}
  bg-dot-grid: {backgroundImage: "radial-gradient(circle, {colors.black} 1.2px, transparent 1.2px)", backgroundSize: "24px 24px", description: "Dot-grid overlay on light surfaces/card corners."}
  tilt-card: {transform: "rotate(±2deg) or rotate(±8deg)", description: "Stat cards alternate -2/+2deg; decorations to ±12deg."}
  nav-btn: {width: 48px, height: 48px, border: "3px solid {colors.black}", background: "{colors.white}", boxShadow: "{shadows.small}", description: "Hover -2/-2 shadow grows; active 2/2 shadow shrinks."}
  slide-counter: {border: "3px solid {colors.black}", background: "{colors.white}", padding: "10px 18px", boxShadow: "{shadows.small}", description: "Bottom-left pill, Space Grotesk NN / NN."}
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; letterbox or pillarbox, but do not reflow slide content for mobile.

This policy outranks any source-template responsive behavior. Where the source template is viewport-fluid (`100vw`, `100vh`, `vw`, `vh`, `clamp()` — including the canvas and typography tokens above), treat those values as design proportions to translate into 1920×1080 stage coordinates, not live responsive rules. Source behavior is kept as history in the detail file.

Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for text overflow and panel overlap.

## Overview

BlockFrame is a **maximalist neobrutalist presentation system** on five structural laws: every region has a 4px black border, every elevated element an 8px hard offset shadow, every corner is square, every accent is a saturated pastel, and every layout may be a little crooked. Bordered cards meet bordered cards, shadows stack against shadows, tilted decorations puncture the grid intentionally.

**Density: comfortably dense.** A typical surface holds a label-pill eyebrow + large headline + multi-card grid (3–6 cards) + at least one decorative element (tilted rectangle, star burst, stripe block, corner bracket, deco dots). Packed reads authoritative, sparse reads timid; empty space inside a region reads broken — fill every card, complete every grid.

## Colors

- **Black** `#000000` — structural: every border, primary text, every shadow. Pure black, no warm bias.
- **White** `#FFFFFF` — default card fill; label-pill and nav-button backgrounds.
- **Off-white** `#FFFDF5` — warm canvas, default slide background; white cards on it still read layered.
- **Pink** `#FE90E8` — candy magenta, most saturated pastel: grounds, label-pill/icon-square/star-burst fills, chart series.
- **Blue** `#C0F7FE` — pale cyan-ice: grounds (the "intro"/"stats" feel), label-pill/icon fills, chart series.
- **Green** `#99E885` — spring green: grounds, label-pill/icon fills, stripe-block pattern, chart series.
- **Yellow** `#F7CB46` — CTA color, brightest pastel: buttons, close-frame shadow, list-numbers, feature-deco notch, label-pills.
- **Cream** `#FFDC8B` — warm yellow-cream, softer than yellow: grounds (the "team"/"cover" feel), label-pills, tertiary chart accent.

Defaults: surface `{colors.offwhite}` for content-heavy slides, cycling cream/blue/pink/green/yellow for stronger grounds — a typical deck runs offwhite cover → blue intro → offwhite content → green chart → pink quote → yellow split → offwhite timeline → blue stats → cream team → black close, and staying on one ground for many slides flattens the system. Pastels are full-bleed grounds, not light accents. Headline and body text black on light/pastel, white (body may be cream) on the black close. Borders always black, except 4px white on the inverted close-frame, visual-box, and its ::after offset frame. Pastel card fill only when each card in a row needs distinct color identity (e.g. timeline steps). Label-pill pastel variants signal section type. Stat-card deco dot cycles pink/blue/green/yellow. Chart series order pink → blue → green, then yellow/cream.

Pastels are interchangeable — no fixed semantics (green is not "success"; red does not exist). Pair by juxtaposition: pink + blue + green is the common trio, cream + yellow the warm pair, blue + pink the cool-warm contrast. Never introduce a sixth pastel.

## Typography

Two faces only; do not add a third. **Inter** (400–900): display, body, headlines, stats — 900 hero/close/quote, 800 primary headlines, 700 medium headlines and card titles, 500 body. **Space Grotesk** (400–700): label/chrome voice — 600 for label-pills, 500 for mono meta; not truly monospace, but its geometric character plus wide tracking reads as the system's "code" voice. Both are widely available open sans-serifs; the pairing is deliberately ordinary and the treatment gives it the neobrutalist register.

Token uses (sizes/weights/tracking in the frontmatter): `heading-xl` hero/cover, `heading-lg` primary section headline, `heading-md` region/chart title, `close-title` closing statement, `quote-text` quote body, `stat-number` stat numeral, `card-title` feature card, `step-num` timeline numeral (opacity 0.6), `body`/`body-card`/`list-body` paragraphs, `label` label-pill text, `mono-tag` tag/badge and slide counter, `mono-meta` inline metadata, `subtitle-mono` hero/close subtitle, `counter` persistent NN / NN, `legend-item` chart legend.

Defaults: hero `heading-xl`, primary headline `heading-lg` (when unsure, this is the slide's primary text moment), region/chart title `heading-md` — the only Inter heading not uppercase by default, though uppercase is permitted. Body weight 500 (400 too light, 700 oversized).

Signature treatments, non-optional for their element type:

- Every Inter display element (heading-xl, heading-lg, quote-text, close-title) is uppercase with negative letter-spacing; sentence-case or default-tracked heavy Inter does not exist here.
- Every label-pill carries 3px border + 4px shadow + uppercase Space Grotesk; without all three it is stray text, not a pill.
- Every card-title is uppercase Inter 700.
- Every Space Grotesk label/chrome/counter is uppercase at 0.05–0.1em tracking, except body-adjacent metadata (mono-meta, mono inline).
- Every stat numeral is Inter 900, line-height 1 — a display moment, not data chrome.
- Every Inter body block is sentence case, line-height 1.6 (1.5 compact card body); uppercase or tight body reads broken.
- Timeline step numbers are 48px/900 at opacity 0.6; full opacity overwhelms the step title.

Voice contrast is **bold uppercase display ↔ sentence body ↔ wide-tracked label**. Italic and underline are never used; emphasis is weight contrast and the uppercase/sentence switch. Let display dominate the canvas at poster scale — lean into the upper bound of every clamp.

## Layout

Slide padding 60px (`{spacing.slide-pad}`); slides with bottom-anchored grids (timeline, team grid, chart with stat column) add 110px bottom clearance (`{spacing.pad-bottom-clearance}`) for the fixed chrome. Card padding: 60px hero/quote frames, 36px feature cards, 28px intro cards, 22px team/small cells. Gaps: 48px header-to-grid, 32px feature cards, 24px intro/stat cards, 16px list items and intra-card. Flex column, `justify-content: center` by default; row for two-column splits (intro, split image+text).

Persistent chrome on every slide, outside the slide composition and overlapping its bottom edge: slide counter bottom-left (3px border, white, 4px shadow, Space Grotesk 14px/700 uppercase, NN / NN) and two 48px square nav arrow buttons bottom-right (3px borders, white, 4px shadows).

Primary pattern is **cards on grounds on grounds**: colored ground, white card (4px border + 8px shadow) on it, smaller cards/icon-squares inside; 4px outer, 3px inner chrome. Tilted decorations are placed absolutely to puncture the grid — part of the composition, not background; a surface with none reads too clean.

## Depth, Shapes, Decoration

Shadows: `{shadows.default}` 8px on hero/feature/quote/chart frames and any elevated card; `{shadows.small}` 4px on intro/stat/team cards, timeline steps, label-pills, buttons, nav, counter; `{shadows.hover}` 6px on button/nav hover with a -2/-2 translate (peel-up), active 2/2 with shadow shrinking to 2px. All solid black, zero blur, bottom-right. On the dark close surface only, shadows invert color but keep offset logic: `{shadows.close-yellow}` 12px yellow on the close-frame (the system's loudest depth statement) and `{shadows.close-white}` 6px white on the close button — the only colored shadows allowed. Most layering comes from borders, not shadow: border-only still reads as an object, shadow makes it lifted; use border-only for secondary grid cells where stacked shadows compound into noise.

Tilt is the playful depth signature: stat cards alternate -2deg/+2deg, decorative rectangles to ±12deg, hero-frame yellow button tab -3deg.

Border radius 0px on everything structural — cards, pills, buttons, icon-squares, list-numbers, avatars, badges; 50% only for the 12×12 stat-deco dot, the system's only round shape. Border ladder is fixed at 2/3/4px, no 1px or 5px+: 4px black on primary cards (hero/feature/quote/chart frames, team/timeline/stat borders) and 4px white on the inverted close-frame, visual-box, and its ::after offset frame; 3px black on secondary chrome (label-pill, button, intro-card, icon-square, list-number, avatar, corner-bracket, nav-btn, slide-counter, stripe-block, star-burst); 2px black only on legend swatches (16×16) and stat-deco dots.

Decorative units (full catalog in the detail file): label-pill eyebrow; corner-brackets framing a card; star-burst on corners; stripe-block attention panel; dot-grid overlay at 30–40% opacity in corners; feature-deco yellow notch breaking a card's top border; icon-square letter glyph; stat-deco dot; list-number squares; avatar-square initials; step-connector 28×4 black bar linking timeline steps; tilted rectangles/badges/stars.

## Don'ts

Don't: round any corner except the stat-deco dot; blur any shadow; use colored borders (inverted white excepted); set Inter display in sentence case or without negative tracking; add a sixth pastel (no purple, orange, red); omit the label-pill or render it as plain text; use blurred/colored body text (solid black on light, white/cream on dark); align every card perfectly.

## Iteration Guide

1. New card: 4px or 3px black border + matched shadow (8px/4px), never without both.
2. New region: label-pill eyebrow in pastel fill → uppercase Inter 800+ headline → content.
3. New headline: uppercase, negative tracking, 800–900; `heading-lg` primary, `heading-xl` cover/hero.
4. New accent/surface fill: one of the five pastels only.
5. New CTA: `button-primary` — 3px border, yellow, 4px shadow, Inter 700/16px, hover -2/-2 to 6px shadow.
6. New chart: series pink → blue → green (yellow/cream extra), legend swatches 2px black border.
7. New stat: Inter 900/lh-1 numeral, Space Grotesk uppercase label below, pastel stat-deco dot.
8. New slide: at least one decorative disruption; empty surfaces feel timid.
9. New closing surface: black ground, white text, 4px white frame, 12px yellow shadow — the only colored shadow.
10. Surface too noisy: drop a decoration, never a border or shadow — borders and shadows are structural, decorations tunable.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/block-frame-detail.md` — decorative-element placement and use beyond the frontmatter specs, source-template responsive/presenter/print behavior, CJK (Chinese) pairing, loading and adjustments, and known implementation gaps. Open with `muse.read` when building CJK content, reproducing source-template behavior, or checking a limitation.
