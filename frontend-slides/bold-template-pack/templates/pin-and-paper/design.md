---
version: alpha
name: Pin & Paper
description: "A field-notebook editorial system rendered as yellow legal-pad paper with deep cobalt-blue ink. Every slide carries a fractalnoise paper-grain overlay, hand-drawn safety-pin SVG illustrations that 'pin' cards to the page, and a hand-script Caveat face for personal annotations. Space Grotesk at heavy weights carries the printed headlines; DM Mono handles archival labels. Analog field reports, vintage public-notice boards, and diary pages of scientific notebooks — closer to a lab journal pinned to a corkboard than a polished deck."

colors:
  paper: "#EFE56A"
  paper-2: "#F5ECA0"
  paper-3: "#E8D85A"
  paper-extra: "#FBE6A4"
  cream: "#F8F1D6"
  kraft: "#C9A66B"
  ink: "#1F3A8A"
  ink-soft: "#2D4FB8"
  ink-line: "#3457C4"
  ink-deep: "#0E1430"
  red: "#C2342B"
  olive: "#6B7A2E"
  orange: "#D8702A"

color-aliases:
  c-bg: paper
  c-text: ink
  c-card: cream
  c-stamp: red

typography:
  display-mega: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 196px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.04em}
  display-section: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 168px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.04em}
  display-stat: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 168px, fontWeight: 700, lineHeight: 0.85, letterSpacing: -0.04em}
  h1-cta: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 130px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.035em}
  h1-chart: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 110px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.035em}
  h2: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 96px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.03em}
  h2-md: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 84px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.03em}
  h2-sm: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 50px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.02em}
  quote-text: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 50px, fontWeight: 500, lineHeight: 1.1, letterSpacing: -0.02em}
  card-row: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 44px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -0.02em}
  card-h3: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 38px, fontWeight: 700, lineHeight: 1.02, letterSpacing: -0.02em}
  card-h3-sm: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 28px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.015em}
  body: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 22px, fontWeight: 400, lineHeight: 1.45}
  body-md: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 21px, fontWeight: 400, lineHeight: 1.35}
  body-sm: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 19px, fontWeight: 400, lineHeight: 1.45}
  body-list: {fontFamily: "Space Grotesk, Helvetica Neue, Arial, sans-serif", fontSize: 18px, fontWeight: 400, lineHeight: 1.4}
  scribble-mega: {fontFamily: "Caveat, cursive", fontSize: 360px, fontWeight: 700, lineHeight: 0.8}
  scribble-lg: {fontFamily: "Caveat, cursive", fontSize: 70px, fontWeight: 700, lineHeight: 0.9}
  scribble-md: {fontFamily: "Caveat, cursive", fontSize: 60px, fontWeight: 700, lineHeight: 0.9}
  scribble-sm: {fontFamily: "Caveat, cursive", fontSize: 38px, fontWeight: 600, lineHeight: 1.05}
  scribble-xs: {fontFamily: "Caveat, cursive", fontSize: 32px, fontWeight: 600, lineHeight: 1.05}
  label-top: {fontFamily: "DM Mono, ui-monospace, monospace", fontSize: 18px, fontWeight: 500, letterSpacing: 0.12em, textTransform: uppercase}
  label-meta: {fontFamily: "DM Mono, ui-monospace, monospace", fontSize: 16px, fontWeight: 500, letterSpacing: 0.18em, textTransform: uppercase}
  label-footer: {fontFamily: "DM Mono, ui-monospace, monospace", fontSize: 15px, fontWeight: 500, letterSpacing: 0.14em, textTransform: uppercase}
  stamp: {fontFamily: "DM Mono, monospace", fontSize: 16px, fontWeight: 500, letterSpacing: 0.18em, textTransform: uppercase}

spacing:
  pad-edge: 64px
  pad-top: 110px
  pad-bottom: 90px
  card-pad-md: "28px 28px 24px"
  card-pad-lg: "32px 22px 22px"
  card-pad-xl: "36px 28px 28px"
  card-pad-quote: "60px 80px"
  grid-gap-sm: 22px
  grid-gap-md: 28px
  grid-gap-lg: 32px

canvas:
  width: 1920px
  height: 1080px

components:
  paper-surface: {background: "radial-gradient(120% 90% at 20% 10%, rgba(255,255,255,.18), transparent 60%), radial-gradient(140% 100% at 80% 95%, rgba(0,0,0,.05), transparent 55%), {colors.paper}", description: "Default slide surface — yellow paper, soft upper-left highlight and lower-right shadow gradients over the base paper color."}
  paper-grain-overlay: {selector: ".slide::before", background: "fractalNoise SVG via data URI, baseFrequency=1.4, octaves=2", opacity: 0.35, mixBlendMode: multiply, description: "Non-optional grain on every slide. On ink slides, opacity 0.25 with screen blend."}
  pinned-card: {background: "{colors.cream}", border: "1.5px solid {colors.ink}", borderRadius: 4px, boxShadow: "5px 6px 0 0 {colors.ink}", padding: "{spacing.card-pad-md}", description: "Universal card — cream paper pinned to the surface."}
  pinned-card-alt: {background: "{colors.paper-2}", description: "Lighter card variant; breaks up adjacent same-tone cards."}
  pinned-card-alt2: {background: "{colors.paper-extra}", transform: "rotate(0.6deg)", description: "Deepest paper tone, slight rotation 0.6–1.5deg — pinned slightly askew."}
  pin-illustration: {width: "varies (110–640px)", color: "currentColor", transform: "rotate(-14deg to +20deg)", description: "Hand-drawn safety-pin SVG, ink-blue or paper on ink surfaces. Closed #pin, open #pin-open. Always off-axis."}
  scribble: {fontFamily: "Caveat, cursive", color: "{colors.ink}", lineHeight: 1.05, description: "Handwritten notes and 'me' voice annotations; may rotate -3 to -1.5deg, .underline span gets 2px solid ink."}
  stamp: {border: "3px solid {colors.red}", color: "{colors.red}", padding: "6px 16px", fontFamily: "DM Mono, monospace", fontSize: 16px, letterSpacing: 0.18em, textTransform: uppercase, transform: "rotate(-4deg)", description: "Cinnabar-red rubber stamp for status marks like CONFIDENTIAL or RECEIVED."}
  top-chrome: {position: "absolute; top: 44px; left: 64px; right: 64px", fontFamily: "DM Mono, ui-monospace, monospace", fontSize: 18px, fontWeight: 500, letterSpacing: 0.12em, textTransform: uppercase, description: "Brand lockup left (inline #mark glyph), meta tags right; line-height 1."}
  footer-chrome: {position: "absolute; left: 64px; right: 64px; bottom: 36px", fontFamily: "DM Mono, ui-monospace, monospace", fontSize: 15px, fontWeight: 500, letterSpacing: 0.14em, textTransform: uppercase, opacity: 0.65, description: "Left source + right page-position pair."}
  pin-glyph-closed: {svgId: "#pin", viewBox: "0 0 360 110", description: "Closed safety pin — coiled spring right, shaft sweeping left, oval clasp cap left."}
  pin-glyph-open: {svgId: "#pin-open", viewBox: "0 0 360 130", description: "Open safety pin — clasp lifted, sharp point exposed pointing left."}
  mark-glyph: {svgId: "#mark", viewBox: "0 0 32 16", description: "Top-chrome brand glyph — circle right, arrow shaft pointing left."}
  table-cell: {padding: "18px 22px", borderBottom: "1.5px solid rgba(31,58,138,.5)", borderRight: "1.5px solid rgba(31,58,138,.5)", fontSize: 21px, lineHeight: 1.35, description: "Comparison table cell; sits inside the cream + ink-border + offset-shadow card."}
  pill-yes: {background: "{colors.ink}", color: "{colors.paper}", border: "1.5px solid {colors.ink}", borderRadius: 999px, padding: "4px 14px", fontFamily: "Caveat, cursive", fontSize: 28px, fontWeight: 600, description: "Affirmative pill — handwritten letterforms inside a UI pill shape."}
  pill-no: {background: transparent, color: "{colors.red}", border: "1.5px solid {colors.red}", fontFamily: "DM Mono, monospace", fontSize: 16px, letterSpacing: 0.14em, textTransform: uppercase, description: "Negative pill — the only regular use of red outside the stamp."}
  pill-part: {background: "{colors.paper-2}", color: "{colors.ink}", fontFamily: "Caveat, cursive", description: "Partial-state pill — light paper fill, Caveat script ink text."}
  number-script: {fontFamily: "Caveat, cursive", fontWeight: 700, fontSize: "60–70px", color: "{colors.ink}", description: "Hand-script step numerals in process diagrams and ordered CTA steps."}
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; letterbox or pillarbox, but do not reflow slide content for mobile.

This policy outranks any source-template responsive behavior. If a later section or the detail file describes viewport-fluid behavior (`100vw`, `100vh`, `vw`, `vh`, `clamp()`), treat those values as design proportions to translate into 1920×1080 stage coordinates, not live responsive rules.

Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for both text overflow and panel overlap.

## Overview

Pin & Paper is a **field-notebook editorial system** on one material premise: every slide is yellow legal-pad paper. The surface is base paper (`{colors.paper}`, saturated cadmium yellow), two soft radial gradients (upper-left light, lower-right shadow), and a non-optional fractal-noise grain overlay on `::before` with multiply blend — physical paper under raking light. Without the grain it collapses into flat cartoon-yellow; the texture is foundational, not decorative.

Three non-overlapping type voices carry the editorial rhythm: **Space Grotesk** at heavy weights, the printed official document; **Caveat** hand-script, the person writing in the margin; **DM Mono** 500, the archival catalog tag filing it. Switching any voice (marginal note in Space Grotesk, body in Caveat) collapses the register.

The palette is a yellow-and-blue complementary pair: paper yellow is every surface, ink blue (`{colors.ink}` #1F3A8A) is every text moment, border, divider, and pin, and cream (`{colors.cream}`) is the card fill that recedes from the loud page. Cinnabar red (`{colors.red}`) has exactly two roles — the rotated stamp and the negative pill — never general text, fill, or border. Tertiary tokens (kraft, olive, orange) are defined but not deployed in the source.

Depth is one signature mechanism: the **hard offset shadow**, `5px 6px 0 0 {colors.ink}` (4px 5px compact, 8px 9px on the largest quote panel, `6px 7px 0 0 rgba(239,229,106,.25)` yellow-tinted on the chart card) — solid, down-right, zero blur, no blurred shadows anywhere. With the 4px micro-radius and 1.5px ink border it defines the universal card: pinned, slightly lifted.

**Density: medium-dense, populated.** Typically 3–6 cards per slide, each with heading, body, and often a handwritten marginal annotation; pins appear, and the handwritten layer adds a note in at least half the slides. One centered headline in empty space reads as broken — a mostly blank notebook page is incomplete. Cover and section-divider slides are the sparse exception, compensating with 196px display type and large pin illustrations.

## Colors

- **Paper** `#EFE56A` — dominant surface. **Paper-2** `#F5ECA0` lighter, alternate card fill. **Paper-3** `#E8D85A` deeper, `.deep` slide variant. **Paper-extra** `#FBE6A4` warm cream-yellow, most differentiated card variant, often slightly rotated.
- **Cream** `#F8F1D6` — card background, off-white ivory against the yellow page.
- **Ink** `#1F3A8A` — universal text, border, divider, pin, shadow. **Ink-soft** `#2D4FB8` lighter cobalt and **ink-line** `#3457C4` brighter cobalt for line decorations, both rarely used. **Ink-deep** `#0E1430` near-black blue, `.ink` slide variant background.
- **Red** `#C2342B` — stamp and negative pill only. **Kraft** `#C9A66B` warm tan, **olive** `#6B7A2E`, **orange** `#D8702A` — defined, inactive, reserved.

Defaults: surface `{components.paper-surface}` always, grain at 0.35 multiply; headline and body `{colors.ink}` on yellow/cream, `{colors.paper}` on ink (body opacity 0.85 for muted lead); card `{colors.cream}`, reaching for paper-2/paper-extra to break adjacent same-tone cards; border `{colors.ink}` 1.5px always; label/chrome ink at opacity 0.65–0.75; Caveat always ink on yellow, paper on ink.

Cream is the card fill, yellow the page fill. A yellow card on a yellow page disappears; a cream card on a cream page collapses the layered-paper reading.

## Typography

Loaded faces: **Space Grotesk** (400, 500, 600, 700) for all printed display and body, **Caveat** (500, 600, 700) for all handwritten moments, **DM Mono** (400, 500) for all archival metadata, including source attribution and axis labels.

Token uses (sizes/weights/tracking in the frontmatter): `scribble-mega` decorative oversized quote-mark; `display-mega` cover headline; `display-section` section divider on ink; `display-stat` hero stat; `h1-cta` closing CTA; `h1-chart` chart headline; `h2` standard agenda/stats headline; `h2-md` heading in dense slides; `scribble-lg` process step numerals; `scribble-md` CTA step numerals and large script accents; `quote-text` pull-quote; `h2-sm` notice headline; `card-row` agenda row label; `card-h3` card title; `scribble-sm` marginal note on cover, notice-card meta; `scribble-xs` small in-card annotation; `card-h3-sm` sub-card heading; `body` standard paragraph; `body-md` table body; `body-sm` compact dense-card body; `body-list` list item; `label-top` top chrome; `label-meta` date strip and attribution; `stamp` stamp text; `label-footer` footer chrome.

Defaults: content headline `h2` (96px), cover `display-mega` (196px), section break `display-section` (168px) on ink, body 22px dropping to 19px in dense multi-card slides, card heading 38px (28px sub-cards), stat `display-stat` with a Caveat `<small>` suffix, top chrome 18px and footer 15px, marginal note `scribble-sm` (38px), step numerals `scribble-lg` (70px). Display weight 700, body 400.

Canonical card: 38px Space Grotesk heading + 22px body + 32px Caveat note at the bottom — print headline, print body, handwritten margin note. Two inline mixing rules: a `<small>` inside a Caveat number switches to smaller Caveat at 60px for unit suffixes (`M`, `×`, `%`), preserving the hand-counted feel; a `.underline` span inside Caveat gets a 2px solid ink underline, like a hand-drawn emphasis line.

Signature treatments, non-optional for their element type:

- Grain overlay on every slide; card = 1.5px ink border + 4px radius + hard offset shadow, all three together.
- Caveat always ink on yellow/cream, paper-yellow on ink; no other color exists.
- Pins always rotated off-axis (-14° to +20°); 0° breaks the hand-pinned aesthetic.
- Stamp always -4°, 3px red border, red DM Mono uppercase, zero radius.
- Space Grotesk display headlines mixed case, weight 700, negative letter-spacing -0.02 to -0.04em, tighter at larger sizes.
- Caveat 60–70px hand-script numerals are the only step-numbering mechanism; never substitute Space Grotesk numerals.
- Top-chrome lockup includes the inline `#mark` glyph; it is part of the brand identity.

Italic is not used. Underline only on `.underline` spans in Caveat. Bold in body is rare; emphasis is a heavier Space Grotesk weight at larger size, or a Caveat annotation below.

## Layout

Fixed 1920×1080 canvas in a `<deck-stage>` component; all sizes pixel-fixed, the stage scales proportionally. Most slides use absolute positioning with edge-anchored content (`left: 64px`, `right: 64px`, `top: 110px`, `bottom: 100px`) plus targeted grids for card rows; pins are absolutely positioned overlays on card stacks, typically `top: -14 to -22px; left: 28–90px; rotate(-6 to -12deg)` at a card's top edge — the pin explains the card's shadow and rotation.

Anchors: `pad-edge` 64px sides, `pad-top` 110px (below the 44px top chrome), `pad-bottom` 90px (above the 36px footer); gaps 22px process, 28px notice/stats, 32px notecard grid. Card padding 28–36px top, 22–28px sides and bottom.

Every slide carries both chrome bands: top at 44px/64px (brand lockup with `#mark` left, meta pair right, DM Mono 18px, 0.12em) and footer at 36px/64px (source left, page position right, DM Mono 15px, 0.14em, 65% opacity). On ink-blue slides both flip to `{colors.paper}` and grain drops to 0.25 with screen blend — multiply on dark turns muddy.

## Shapes and Treatment

Radius: 0px stamp/pin glyphs/page numbers, 4px cards/panels/table containers/image wrappers (the printed-corner micro-radius), 999px pills only — pills carrying Caveat hand-script is the intentional mismatch.

Borders: 1.5px solid ink universal; `1.5px dashed rgba(31,58,138,.45)` separators between agenda rows, CTA steps, and above source notes in cards; 3px solid red stamp only; 2px solid ink Caveat `.underline` only.

Slight rotation (0.6–1.5°) on one or two cards per slide reads as paper pinned askew — deliberate imperfection, never every card. Decorative units: pin illustrations, stamp, scribble, pinned card, `#mark` lockup, dashed separators, Caveat pills, script numerals, 360px script quote-mark (full catalog in the detail file).

## Don'ts

Don't: omit the grain; use blurred shadows; use red outside stamp and negative pill; render pins at 0°; fill a card yellow on the yellow page; set body copy in Caveat or headlines in DM Mono; substitute a list marker for the Caveat numeral; exceed 4px card radius; compose a near-empty slide; rotate every card.

## Iteration Guide

1. New slide: paper-surface background with grain on `::before`; populate 3–6 cards, handwritten note on at least half the slides.
2. New card: cream fill, 1.5px ink border, 4px radius, hard offset shadow; alternate cream/paper-2/paper-extra and rotate one card 0.6–1.5° to break same-tone adjacency.
3. New headline: Space Grotesk 700 mixed case, negative tracking.
4. New step numeral: Caveat 60–70px, paired with a Space Grotesk card heading.
5. New label: DM Mono uppercase, 0.12–0.18em tracking.
6. New pin: rotated off-axis; closed `#pin` for "secured", open `#pin-open` for "lifted".
7. Personal voice: append a Caveat marginal note, usually with a `.underline` span.
8. Status mark: stamp at -4° in the card's upper area.
9. Ink variant: flip text to `{colors.paper}`, grain 0.25 screen blend.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/pin-and-paper-detail.md` — full decorative-element catalog, source-template presenter/print behavior, CJK (Chinese) pairing, loading and adjustments, and known implementation gaps. Open with `muse.read` when building CJK content, reproducing source behavior, or checking a limitation.
