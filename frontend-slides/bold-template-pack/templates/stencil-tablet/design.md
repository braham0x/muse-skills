---
version: alpha
name: Stencil & Tablet
description: A West Coast skate-poster meets municipal stencil signage system. Stardos Stencil carries every headline, numeral, and chunky display moment with its characteristic ink-break gaps; Barlow Condensed runs all metadata and uppercase chrome at extra-heavy weights; Inter handles body. The palette is bone (#E2DCC9) and black, energized by a saturated retro-print accent set — sienna, magenta, orange, teal, blue, mustard, olive. Soft rounded "tablet" cards (22–26px radius) tile across slides in colored blocks. Type runs huge and uppercase, numerals dominate at 160–540px, and color blocks act as the layout. The mood is industrial poster, vintage workshop sign, and music festival lineup all at once.
colors:
  bone: "#E2DCC9"
  black: "#000000"
  ink: "#0A0A0A"
  paper: "#F4EFE0"
  sienna: "#A06A3C"
  magenta: "#C73B7A"
  orange: "#EE7A2E"
  teal: "#2D7E73"
  blue: "#3F73B7"
  mustard: "#D8A93B"
  olive: "#6F7A2E"
canvas:
  width: 1920px
  height: 1080px
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve the 16:9 canvas on every screen, including phones; letterbox or pillarbox, never reflow slide content for mobile. This policy outranks any source-template responsive behavior: viewport-fluid values (`100vw`, `100vh`, `vw`, `vh`, `clamp()`) are design proportions to translate into 1920×1080 stage coordinates, not live responsive rules. Use `deck-stage.js` or an equivalent inline stage scaler — render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for text overflow and panel overlap.

## Overview

Stencil & Tablet is **poster-loud and type-led**. One display face — Stardos Stencil, its ink-break gaps giving every glyph a distressed industrial register — handles every headline, numeral, and featured moment. Barlow Condensed (extra-heavy, uppercase, generously tracked) runs all metadata, chrome, pills, and legends. Inter handles the few body paragraphs, which mostly caption the loud type above them.

The visual logic is **color blocks as layout**. The bone field (#E2DCC9) is the default page; rounded "tablet" cards in saturated retro-print colors tile across it and divide the canvas geometrically — a slide's structure reads from across the room. Accents read as printed ink: slightly muted, unmistakably saturated, never pastel. A black field with bone type serves agenda-style, bold-statement, section-divider, stats-headline, and quote-panel slides.

Type runs **huge and uppercase**: cover titles 220px, tablet numerals 220–240px, section dividers 540px (more than half the canvas in one character), statement headlines 120px, stat numerals from 160px. Scale is the primary expressive tool, color the secondary, body text the supporting cast.

Depth is **flat with rounded chrome**: no drop shadows, no gradients. Saturated fills and 22–26px radius are the whole depth system; tablets are flat siblings, never stacked. The only z-index is the organic SVG blob behind agenda items. Inside cards, dividers are 1.5–2px solid warm-ink hairlines.

**Density is high and confident.** A typical slide covers most of its canvas in color blocks; bone shows mainly as 22–28px gaps between cards and the 64px outer padding. A mostly-empty bone slide is broken — except the section divider, where one 540px numeral on a dark field is the design and the empty space is intentional.

## Colors

- **Bone #E2DCC9** — default page field; warm cream with a green-grey undertone, like canvas or aged poster. Also the light text color on dark fills — never white.
- **Black #000000** — dark field for agenda, bold-statement, divider, stats-headline, and quote slides.
- **Ink #0A0A0A** — near-black text on light surfaces, reads as ink not digital black.
- **Paper #F4EFE0** — lighter cream for cards sitting lighter against bone: matrix tables, chart frames, timeline bars.
- **Sienna #A06A3C** — warm brown-orange, earthiest accent; process steps, principle cards.
- **Magenta #C73B7A** — saturated retro pink-red, loudest warm accent; covers, quotes, statements, matrix "no" pills.
- **Orange #EE7A2E** — most-used accent and default for single-color moments; section dividers, principle cards, cover marks, stat cards.
- **Teal #2D7E73** — deep blue-green, cool counterpart to orange and default cool accent; process cards, matrix "yes" pills, chart accents.
- **Blue #3F73B7** — mid-tone process blue; fifth-step process cards, cool variety.
- **Mustard #D8A93B** — saturated yellow-orange; action bars (the callout default), stat cards, matrix "partial" pills.
- **Olive #6F7A2E** — muted yellow-green, least-used; variety in seven-up palettes, sixth-position cards.

The palette is closed — no eighth accent. Warm-moment defaults are magenta or orange.

**Text on fill:** ink on bone, paper, sienna, magenta, orange, mustard, and olive; bone on teal, blue, and black. Light text is always bone, never white.

**Matrix pills are the one semantic use of color:** teal fill with bone text = yes, mustard with ink = partial, magenta with bone text = no, paper with ink text and a 1.5px ink border = note. (The magenta pill's bone text is the exception to the ink-on-magenta rule.) Don't invent new statuses with new colors; outside the matrix, accent choice is decorative — a process card can be magenta or teal without meaning yes/no.

## Typography

Three families plus one specialist; crossing the rails breaks the register:

- **Stardos Stencil** (serif fallback) — every headline, numeral, and featured moment, 24px to 540px, always uppercase, weight 700. Single-weight face (400 italic exists for quotes): the 400 quote token renders nearly identically to 700. Never body text (illegible under ~22px), never sentence case.
- **Barlow Condensed** (sans-serif fallback), a tall narrow grotesque at weights 500–900 (600–900 in use) — every chrome label, metadata, pill, legend, and footer, always uppercase with letter-spacing at least 0.04em (mostly 0.06–0.14em). Without tracking it reads as broken. Never sentence case.
- **Inter** (sans-serif fallback), a humanist grotesque at weights 400–600, used at 400 — body paragraphs and card copy at 18–24px, always sentence case; the quiet voice against the loud type. Never headlines or chrome. Bold within body is not used — strong stays 400; emphasis means switching to Barlow uppercase.
- **Bowlby One** — only the 320px quote-mark glyph inside quote panels, where its fatter, more solid form is non-negotiable. Drop it from the font load if no quote panel is used.

Line-height is tight at display scale (0.8–0.92) and opens to 1.4–1.45 on body. Stencil headlines track slightly negative (−0.005 to −0.02em; numerals typically −0.02em); chrome tracks positive. Exact per-token line-height and tracking are in the detail file.

### Type scale

| Size | Face / weight | Use |
|---|---|---|
| 540px | Stardos 700 | Section-divider numeral, fills most of the slide |
| 320px | Bowlby One 700 | Quote-mark glyph in a quote panel |
| 240px | Stardos 700 | Mega numeral in a principle/feature card |
| 220px | Stardos 700 | Cover hero; standard tablet numeral |
| 160px | Stardos 700 | Stat numeral in a stat card |
| 120px | Stardos 700 | Section-divider headline |
| 110px | Stardos 700 | Headline anchoring a chart frame |
| 92px | Stardos 700 | Standard slide headline |
| 64px | Stardos 700 | Process-step ordinal |
| 60px | Stardos 400 | Pull-quote text |
| 36px | Stardos 700 | Date/marker in cover lockup |
| 34px | Stardos 700 | Action-bar headline |
| 32px | Stardos 700 / Barlow 800 | Meta headline in a consult column / top chrome |
| 30px | Stardos 700 / Barlow 700 | Card h3 (sub-headline at the bottom of tablets) / cover lockup name |
| 28px | Barlow 800 | Superscript label above cover headlines |
| 26px | Stardos 700 / Barlow 800 | Matrix row label / quote attribution |
| 24px | Stardos 700, Barlow 600–800, Inter 400 | Matrix head; chrome meta and section eyebrow; standalone body |
| 22px | Barlow 600–700 / Inter 400 | Footer, process sub, legend / default card body |
| 20px | Barlow 700 / Inter 400 | Timeline marker / consult-column and dense card body |
| 18px | Barlow 600–700 / Inter 400 | Pill and chart-axis labels / smallest body, process-card descriptions |

Defaults: page headline 92px (110px only when it anchors a chart; unsure, pick 92), section headline 120px, cover hero 220px, tablet numeral 220px (240px when it dominates), stat 160px, body 22px in cards and 24px standalone, chrome 22–32px by tier. Headline color follows the fill rule above.

Non-optional treatments: the 540px divider numeral is always a saturated accent (typically orange or magenta) on a black or near-black field — never a light field. Stat numerals take a Barlow Condensed superscript suffix (%, ×, K, M) at 40px/800, vertical-align top. Tablet cards always carry a numeral above their headline; without one it is a generic card, not a tablet.

## Layout

Fixed 1920×1080 canvas via `<deck-stage>`, absolute positioning from slide edges, no media queries. Outer padding 64px left/right, top chrome at top 48px, footer at bottom 36px, card gaps 22–28px — never under 22px; the bone between cards is structural, so shrink content, not gaps. Card padding runs 24px 22px (compact) to 38px 32px (spacious).

Every standard slide carries chrome: top bar with section name left and one or two 24px Barlow meta columns right; footer with date or slide marker left and deck name right, 22px at 0.75 opacity, both uppercase. Cover, agenda, section-divider, quote, and CTA slides omit standard chrome and carry their own labels (cover super + lockup, divider eyebrow, etc.). Chrome positions are non-negotiable across standard slides.

Radius: 999px pills; 26px tablet, principles, quote, and CTA panels; 22px standard cards, action bars, process nodes, matrix table, chart frames, consult columns, stats cards; 14px cover mark and timeline bar (18px decorative timeline token). Square corners only on chart plot frames, 32×6px legend bars, and the organic SVG. Minimum card radius is 22px.

Borders: 2px solid ink for chart plot frames (left and bottom edges), consult h3 underlines, and vertical tag/headline separators; 1.5px solid rgba(10,10,10,0.35) matrix cells; 1px dashed rgba(10,10,10,0.18–0.35) chart grid lines and source-attribution top rules.

## Components

Exact paddings and token properties are in the detail file.

- **Tablet card** — 26px radius, any accent or bone fill; giant numeral filling the upper half, stencil headline and Inter body at the bottom (`margin-top: auto`).
- **Color card** — generic 22px-radius accent card for principles, process, stats, consult columns.
- **Section divider** — 540px accent numeral absolute top-left on black, Barlow eyebrow top-right, 120px headline bottom-right. The numeral is the layout; don't compress dividers into smaller frames.
- **Action bar** — full-width mustard card, 22px radius, near the top: Barlow tag, vertical ink rule, 34px stencil headline. For important section openers.
- **Status pill** — 999px radius, uppercase Barlow, matrix color convention above.
- **Matrix table** — paper-fill rounded card, 1.5px-bordered cells, head row inverted to black with bone stencil type, row labels stencil uppercase, status cells hold pills, last row drops its bottom border.
- **Process node** — 22px radius, 64px ordinal, stencil h3, small Inter body, a different accent per step, 5-up grid with arrow connectors.
- **Timeline bar** — paper fill, 14px radius, 50px tall, across the bottom of process diagrams, Barlow markers spread evenly.
- **Cover lockup** — bottom row: 56px rounded-square accent mark (14px radius, default orange), uppercase Barlow name + subtitle, stencil date.
- **Quote panel** — magenta or any saturated accent, 26px radius, filling most of the slide; 320px Bowlby One mark beside 60px stencil quote text.
- **Organic blob** — SVG amoeba behind agenda items on the dark agenda layout; number and label float on top.
- **Legend bar** — flat 32×6px swatch beside an uppercase Barlow label.

## Scaling, presenter, print

The deck-stage scales the 1920×1080 canvas uniformly; a 540px numeral stays 540px internally at any viewport. Navigation is the external `deck-stage.js`; each slide carries `data-label`, some `data-om-validate="false"` to opt out of auto-validation. Without the script, slides render at intrinsic 1920×1080. There is no print stylesheet; PDF export renders each slide as one 1920×1080 page.

Fonts load from Google Fonts; if they fail, fallbacks (serif, sans-serif, Helvetica, Arial) lose the stencil and condensed personality entirely. Omit Bowlby One when no quote panel is used; the detail file's loading link adds the Noto SC families for Chinese decks.

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Stardos+Stencil:wght@400;700&family=Bowlby+One&family=Barlow+Condensed:wght@500;600;700;800;900&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

## CJK content

For Chinese content, replace the Latin display face with Noto Serif SC 900 (display, numerals, body) and chrome with Noto Sans SC 700–900, zero the letter-spacing, loosen line-height, and keep Latin digits in Stardos. Full pairing table, font stacks, loading link, spacing/punctuation rules, and gaps are in the detail file — open it before generating any deck with Chinese text.

## Known gaps

Organic agenda blobs are hand-tuned inline SVG, not parametric — a new shape must be drawn. Chart plot SVGs use hardcoded coordinates; data updates mean recomputing points manually. Accents are non-semantic outside the matrix (loose orange = primary, teal = secondary, unenforced). Negative tracking may make glyphs touch at very small viewport scaling; uniform stage scaling avoids it in practice.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/stencil-tablet-detail.md` — exact typography-token properties (line-height, tracking, weights), spacing tokens, per-component padding/specs, the full CJK pairing/loading/adjustment rules and CJK gaps. Open with `muse.read` when building a component to exact spec, when the deck contains Chinese/CJK content, or when a limitation matters.
