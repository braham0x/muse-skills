---
version: alpha
name: Cobalt Grid
description: "A Japanese-magazine trend-report system built on warm cream paper, electric cobalt ink, and a graph-paper grid that lives permanently behind every slide. Newsreader serif headlines tower at 18vh while DM Mono carries chrome and ticker text. The signature decoration is a pixel-glitch column — vertical scanlines stair-stepped down the right edge of declarative slides — paired with QR-style 8×8 grid patches. The cultural reference is WIRED Japan, Shift magazine, and architectural trend reports printed in two-color risograph: cream + one cobalt."

colors:
  paper: "#F0EBDE"
  paper-2: "#E6E0CE"
  ink: "#1F2BE0"
  ink-soft: "#5560E5"
  grid: "rgba(31, 43, 224, 0.10)"
  ink-faint: "rgba(31, 43, 224, 0.18)"

color-aliases:
  rule: ink
  bg: paper

typography:
  display-hero:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(100px, min(11vw, 18vh), 200px)"
    fontWeight: 400
    lineHeight: 0.92
    letterSpacing: -0.008em
  display-closing:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(72px, min(8.4vw, 14vh), 180px)"
    fontWeight: 400
    lineHeight: 0.96
    letterSpacing: -0.005em
  display-chapter:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(56px, min(6vw, 10vh), 130px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.005em
  display-quote:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(50px, min(5.6vw, 9vh), 110px)"
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -0.005em
  display-manifesto:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(56px, min(6.4vw, 11vh), 120px)"
    fontWeight: 400
    lineHeight: 1.05
    letterSpacing: -0.005em
  headline:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(46px, min(4.8vw, 8.2vh), 92px)"
    fontWeight: 400
    lineHeight: 0.95
  headline-index:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(48px, min(5vw, 8.5vh), 100px)"
    fontWeight: 400
    lineHeight: 0.95
  vbig-numeral:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(110px, min(11vw, 18vh), 240px)"
    fontWeight: 400
    lineHeight: 0.92
    letterSpacing: -0.015em
  ed-callout:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(28px, min(2.8vw, 4.6vh), 50px)"
    fontWeight: 400
    lineHeight: 1.1
  row-headline:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(26px, 2vw, 40px)"
    fontWeight: 400
    lineHeight: 1.05
  table-name:
    fontFamily: "Newsreader, Georgia, serif"
    fontSize: "clamp(20px, 1.6vw, 28px)"
    fontWeight: 400
    lineHeight: 1.15
  micro:
    fontFamily: "Hanken Grotesk, sans-serif"
    fontSize: "clamp(12px, 0.9vw, 14px)"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0.16em
    textTransform: uppercase
  micro-strong:
    fontFamily: "Hanken Grotesk, sans-serif"
    fontSize: "clamp(13px, 1vw, 16px)"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0.18em
    textTransform: uppercase
  micro-sm:
    fontFamily: "Hanken Grotesk, sans-serif"
    fontSize: "clamp(11px, 0.75vw, 12px)"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0.18em
    textTransform: uppercase
  body:
    fontFamily: "Hanken Grotesk, sans-serif"
    fontSize: "clamp(14px, 0.95vw, 15px)"
    fontWeight: 400
    lineHeight: 1.5
  body-lede:
    fontFamily: "Hanken Grotesk, sans-serif"
    fontSize: "clamp(15px, 1vw, 18px)"
    fontWeight: 400
    lineHeight: 1.5
  body-stat:
    fontFamily: "Hanken Grotesk, sans-serif"
    fontSize: "clamp(15px, 1vw, 17px)"
    fontWeight: 400
    lineHeight: 1.5
  mono-tag:
    fontFamily: "DM Mono, ui-monospace, monospace"
    fontSize: "clamp(13px, 0.9vw, 15px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 0.04em
  mono-chrome:
    fontFamily: "DM Mono, ui-monospace, monospace"
    fontSize: "clamp(11px, 0.82vw, 13px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 0.06em
  mono-tick:
    fontFamily: "DM Mono, ui-monospace, monospace"
    fontSize: "clamp(12px, 0.85vw, 14px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 0.04em

spacing:
  edge: "clamp(36px, 3.6vw, 80px)"
  edge-inner: "clamp(60px, 8vw, 160px)"
  pad-top: "clamp(76px, 8vh, 130px)"
  pad-bottom: "clamp(100px, 10vh, 150px)"
  gap-lg: "clamp(28px, 3vw, 56px)"
  gap-md: "clamp(20px, 2.2vh, 36px)"
  gap-sm: "clamp(14px, 1.6vh, 24px)"
  gap-xs: "clamp(10px, 1.2vh, 18px)"

canvas:
  width: 100vw
  height: 100vh

components:
  graph-paper-grid:
    backgroundImage: "linear-gradient(to right, {colors.grid} 1px, transparent 1px), linear-gradient(to bottom, {colors.grid} 1px, transparent 1px)"
    backgroundSize: "clamp(28px, 2.2vw, 44px) clamp(28px, 2.2vw, 44px)"
    description: "Permanent ::before pseudo on every stage. 28–44px squared graph paper grid in 10%-opacity cobalt that sits behind every slide at z-index 1. Cannot be turned off — it is the canvas tone."
  hairlines:
    height: "1.5px"
    background: "{colors.ink}"
    description: "Two persistent slim cobalt rules — one at the top of every slide (≈2.6vh from top) and one near the bottom (≈2vh from bottom) — both inset from edges by {spacing.edge}. They frame the slide composition."
  pagenum:
    position: absolute
    right: "{spacing.edge}"
    bottom: "clamp(48px, 4.8vh, 76px)"
    fontFamily: "DM Mono, ui-monospace, monospace"
    fontSize: "clamp(11px, 0.82vw, 13px)"
    color: "{colors.ink}"
    letterSpacing: 0.06em
    description: "Mono cobalt page number anchored bottom-right above the bottom hairline. One per slide."
  nav-hint:
    position: fixed
    left: "{spacing.edge}"
    bottom: "clamp(48px, 4.8vh, 76px)"
    fontFamily: "DM Mono, ui-monospace, monospace"
    fontSize: "clamp(10px, 0.75vw, 12px)"
    color: "{colors.ink}"
    letterSpacing: 0.08em
    opacity: 0.4
    description: "Mono cobalt navigation hint anchored bottom-left, mirrors pagenum."
  pixel-glitch:
    description: "Stair-stepped column of vertical scanlines, rendered as inline SVG. Each stepped rectangle contains evenly-spaced cobalt vertical lines on cream. Sits absolutely positioned (typically right edge) at z-index 3, decorative only. Size ranges from 16vw × full-height (compact decoration) to 32vw × full-height (signature cover decoration)."
  qr-block:
    display: grid
    gridTemplateColumns: "repeat(8, 1fr)"
    gridTemplateRows: "repeat(8, 1fr)"
    gap: 1.5px
    background: "{colors.paper}"
    padding: 4px
    boxShadow: "0 0 0 1.5px {colors.paper}"
    description: "8×8 QR-style mosaic of cobalt cells on cream background. Paper-fill ensures it reads as a discrete patch when overlapping the pixel-glitch column. Typical size 58–100px square."
  topbar-rule:
    borderBottom: "1.5px solid {colors.ink}"
    paddingBottom: "clamp(12px, 1.4vh, 22px)"
    description: "1.5px cobalt rule under the topbar of an index, data, or table layout. Below the rule sits a Newsreader headline (left) and a mono lab-tag (right)."
  row-divider:
    borderBottom: "1px solid {colors.ink-faint}"
    description: "Faint 18%-opacity cobalt rule between rows of an index list, table, or ledger."
  attribution-rule:
    borderTop: "1px solid {colors.ink}"
    paddingTop: "clamp(10px, 1.2vh, 18px)"
    description: "Solid cobalt rule above a quote attribution or manifesto byline."
  pixel-stack-bars:
    description: "Vertical bar chart rendered as a column of stacked 'cells' — flex column-reverse with 3px gaps, each cell a small horizontal block. Cells default to 10%-opacity cobalt (the grid color); .on cells fill solid cobalt to represent the value. Reads as a pixelated bar made of grid units."
  ledger-row:
    display: grid
    gridTemplateColumns: "76px 0.6fr 1.4fr 0.7fr 0.5fr"
    gap: "clamp(14px, 1.4vw, 28px)"
    borderBottom: "1px solid {colors.ink-faint}"
    description: "Dense table row carrying a num-tag, name (Newsreader), description (Hanken Grotesk), mood-tag, and delta-tag (mono with up/down arrow prefix). Header row uses 1.5px solid cobalt bottom border."
  vstack-label:
    fontFamily: "DM Mono, ui-monospace, monospace"
    writingMode: "vertical-rl"
    textOrientation: "mixed"
    letterSpacing: 0.04em
    description: "Vertical-orientation mono label column anchored to the right edge of a slide. Replaces the Korean vertical column of the reference with mono catalogue text rotated 90°."
  delta-up:
    content: "↑ "
    description: "Up arrow prefix via ::before on a mono delta tag in the ledger table."
  delta-down:
    content: "↓ "
    opacity: 0.6
    description: "Down arrow prefix via ::before, dimmed 40% to read as decline."
  delta-flat:
    content: "— "
    opacity: 0.6
    description: "Em-dash prefix via ::before, dimmed 40% to read as neutral."
---

## Frontend Slides Fixed-Stage Policy

For `frontend-slides`, generate a **fixed 1920×1080 stage** scaling uniformly to the viewport: preserve 16:9 on every screen including phones, letterbox/pillarbox as needed, never reflow slide content for mobile. This outranks source-template responsive behavior — viewport-fluid descriptions elsewhere (including the detail file) are source history, and source `100vw`/`100vh`/`vw`/`vh`/`clamp()` values are design proportions to translate into stage coordinates, not live responsive rules. Use `deck-stage.js` or an equivalent inline scaler (one transform for the whole stage) and verify screenshots for text overflow and panel overlap.

## Overview

Cobalt Grid is a **two-color trend-report editorial system** — Japanese-magazine reference (WIRED Japan, Shift, architectural trend reports in two-color risograph) on three immovable foundations: warm cream paper (`{colors.paper}`), electric cobalt ink (`{colors.ink}`), and a **permanent graph-paper grid** behind every slide (`::before` on every `.stage`, z-index 1, cannot be turned off), giving the feel of architectural tracing paper. Signature decoration: a pixel-glitch column of vertical scanlines stair-stepped down the right edge of declarative slides, paired with QR-style 8×8 patches. Depth is flat and structural — no shadows, elevated cards, rounded surfaces, or gradients; hierarchy comes from the 1.5px hairline frame, 1.5px topbar rule, 1px faint row dividers, the 10% grid, and the glitch/QR patches.

**Density: medium to dense, structured by the grid** — magazine spreads, trend indices, data ledgers. Pair one large Newsreader headline with multiple structured rows (index of six trends, ledger of eight entries, chart of eight pixel-stack bars); sparse slides read as wireframe. Exception: chapter, manifesto, quote, and colophon stay sparse and let the grid breathe; index / data / table are dense.

## Colors

Strictly two-color, no accent or second hue — a red callout, green stat, or yellow highlight breaks the risograph identity. Emphasize by size, switching Hanken to Newsreader, a mono delta arrow, or dimming with opacity.

- **Paper** (`{colors.paper}` #F0EBDE): universal surface — warm cream, closer to newsprint than white — and QR-block fill, so patches read as discrete against the glitch column.
- **Paper-2** (`{colors.paper-2}` #E6E0CE): deeper cream, defined but sparing, for subtle region differentiation.
- **Ink** (`{colors.ink}` #1F2BE0): electric cobalt, the *only* ink — headlines, body, labels, chrome, borders, page numbers, grid, glitch, QR. Saturation is intentional: risograph cobalt, not navy.
- **Ink Soft** (`{colors.ink-soft}` #5560E5): lighter cobalt for secondary marks, sparing; most softened cobalt is opacity on ink.
- **Grid** (`{colors.grid}`, ink 10%): only the graph-paper grid and pixel-stack "off" cells; never full strength, never disabled.
- **Ink Faint** (`{colors.ink-faint}`, ink 18%): only faint row dividers in index lists, tables, ledgers.

Defaults: surface paper; headline, body, label, mono all ink (cobalt-on-cream is the only text relationship); structural rules 1.5px solid ink; row dividers 1px ink-faint; chart ink on, grid off.

## Typography

Three faces, no fourth: **Newsreader** (literary serif) = statement, **Hanken Grotesk** (humanist sans) = supporting copy, **DM Mono** = catalogue chrome. Loaded: Newsreader 400–500 + 300/400/500 italic, Hanken 400–700, DM Mono 400–500; used weights are narrower (below). No underline. Line-height collapses at the top — display-hero/vbig-numeral 0.92, display-chapter 1.0, body 1.5 — that tight-display/open-body contrast is the trend-report rhythm.

Non-optional treatments:

- **Newsreader 400 only, always ink** — never 600/700 or cream; size, not weight, makes hierarchy. Italic serves `<em>` and the manifesto, whose `.roman` flips italic body back to roman for a pull moment.
- **Hanken labels/kickers/lab-tags/micro: 600, uppercase, ≥0.16em tracking** (untracked caps read untreated); body 400.
- **DM Mono chrome: 400, ink, 0.04–0.08em tracking** (page numbers, tags, ticks, vertical-stack, deltas); tighter reads as code.
- **Negative display tracking**: hero −0.008em, vbig-numeral −0.015em, chapter/closing/manifesto/quote −0.005em. Display is enormous: hero to 18vh (≈194px at 1080 tall), vbig-numeral to 240px.

Type scale (sizes and tracking in frontmatter tokens):

| Token | Use |
|---|---|
| `{typography.vbig-numeral}` / `display-hero` | Largest numeral (hero stat) / largest title (cover, hero) |
| `{typography.display-closing}` / `display-chapter` | Colophon-closing headline / section-opening chapter title |
| `{typography.display-manifesto}` / `display-quote` | Manifesto statement / pull-quote body |
| `{typography.headline-index}` / `headline` | Index/trend-list header / data, table, chart header |
| `{typography.ed-callout}` | Editorial subtitle below a hero title |
| `{typography.row-headline}` / `table-name` | Index row headline / ledger row name cell |
| `{typography.body-lede}` / `body-stat` / `body` | Lead below chapter title / paragraph beside a stat / standard body |
| `{typography.micro-strong}` / `micro` / `micro-sm` | Largest / standard / smallest uppercase label (kicker, lab-tag, table header) |
| `{typography.mono-tag}` / `mono-tick` / `mono-chrome` | Mono catalogue/num tag; chart tick and vertical-stack entry; page number, nav hint, secondary meta |

Defaults: cover/hero `display-hero`; chapter opener `display-chapter` (chapter-opening moments only — when unsure for a section header, reach for `headline`, or `headline-index` on index layouts); body `body`; uppercase label `micro`; mono chrome `mono-tag`.

## Layout

Every slide carries a four-piece chrome frame, inherited from `.hairlines` and `.pagenum` / `.nav-hint` — never authored per-slide, never suppressed: **top hairline** 1.5px ink at ≈2.6vh from top, inset `{spacing.edge}`; **bottom hairline** 1.5px ink at `bottom: clamp(20px, 2vh, 32px)`, same insets; **page number** DM Mono ink bottom-right at `bottom: clamp(48px, 4.8vh, 76px)`, clear above the bottom hairline, never colliding; **nav hint** DM Mono ink at 40% opacity, bottom-left at the same level. On index/data/table/chapter layouts a `.frame` content rectangle sits inside at `inset: {spacing.pad-top} {spacing.edge} {spacing.pad-bottom}`.

Spacing uses (values in frontmatter): `edge` standard inset (content, page number, hairlines); `edge-inner` manifesto-style centered statements; `pad-top`/`pad-bottom` frame padding inside the hairlines; `gap-lg` major regions; `gap-md` standard inter-element; `gap-sm` tight (chrome-bar inner, attribution-to-quote); `gap-xs` vertical-stack rows, smallest.

Composition moves: `topbar` (Newsreader headline left, mono lab-tag right, 1.5px ink rule beneath) over the main region; pixel-glitch on the right edge (left on colophon); QR-block punctuation, typically top-right; vertical-stack mono column on one edge; dense ledger/index of equal-flex rows with faint dividers.

## Depth, Shapes, and Components

Every shape is a strict rectangle: **zero radius, no circles** — part of the trend-report identity. Borders, all cobalt at some opacity: 1.5px solid ink, primary structural rules (hairlines, topbar, table head, chart baseline); 1px solid ink, attribution rules; 1px ink-faint, row dividers; 1px grid, graph paper. Sole shadow-like effect: the QR-block's 1.5px paper outset, an anti-shadow clearing the grid behind the mosaic, not elevation.

Component notes beyond the frontmatter specs:

- **Pixel-glitch column**: inline SVG, stair-stepped rectangles of evenly-spaced ink scanlines on cream, steps narrowing downward (or vice versa). Absolute, usually right edge, z-index 3, pointer-events disabled, decorative only; 16vw × full-height compact to 32vw signature cover; opacity 0.6–1.0 (lower as background). Primary decoration on declarative slides.
- **QR-block patch**: 8×8 mosaic (`.on` solid ink, default paper) on paper fill, 4px padding, 1.5px paper outset; 58–100px, typically top-right. Pair with glitch for a discrete graphic anchor; never without fill and outset.
- **Vertical-stack labels**: DM Mono, `writing-mode: vertical-rl`, `text-orientation: mixed` (Latin rotated 90° clockwise), right edge, vertically centered, evenly spaced — catalogue metadata replacing the reference's Korean vertical column.
- **Index list**: 2×3 equal-flex rows, 56px num-tag column + Newsreader row-headline + Hanken body, 1px ink-faint dividers.
- **Pixel-stack chart**: 8 stacks, flex column-reverse, 3px gaps, small horizontal cells (off grid 10%, `.on` solid ink); cell counts carry the value; 1.5px ink axis border with mono ticks beneath. Pixelated grid units echoing the glitch — never one solid filled bar.
- **Ledger table**: dense 5-column rows (76px num-tag / 0.6fr Newsreader name / 1.4fr Hanken description / 0.7fr mood-tag / 0.5fr mono delta), ink-faint dividers, header 1.5px ink. Delta `::before` prefixes: `↑ ` up; `↓ ` down and `— ` flat at 0.6 opacity.
- **Manifesto**: centered `display-manifesto`, italic body with inline `.roman` emphasis; 1px ink top border below, Hanken who-tag + mono meta-tag side by side.
- **Quote**: Hanken kicker, `display-quote` pull, 1px ink attribution row, compact glitch at right.
- **Colophon**: right-aligned `display-closing` title with kicker above, glitch on the left mirroring the cover, 3–4 column credit footer.

## Don'ts

Don't: introduce a second ink color or third surface tone (paper-2 rarely, if ever); set Newsreader at 600/700 or in cream; disable the graph grid or suppress the hairlines; round any corner or add circles; add drop shadows, elevated cards, or gradients; set Hanken caps without 0.16em+ tracking; put the page number on the bottom hairline; render a QR-block without paper fill and outset; crowd manifesto, quote, or colophon layouts; use full-strength ink for row dividers (reserved for major structural rules); chart with solid filled bars instead of pixel stacks.

## Iteration Guide

1. New slide: inherits grid, hairlines, page number, nav hint from `.stage` / `.hairlines` — don't author them per-slide.
2. New headline: Newsreader 400 in ink. Don't bold, don't color.
3. New label: Hanken 600 uppercase, 0.16em+ tracking, ink. New chrome: DM Mono, ink, 0.04–0.08em tracking.
4. New index/data/table slide: topbar (Newsreader headline left + mono lab-tag right) with 1.5px ink bottom rule; dense rows divided by 1px ink-faint.
5. New chart: pixel-stack columns, ink on / grid off.
6. New declarative slide (cover, chapter, quote, colophon): pixel-glitch column as primary decoration; add a QR-block for a discrete graphic anchor; keep the layout sparse.
7. New component: zero radius, no shadow, no gradient, one ink on one surface — if it breaks any of these, redesign it before adding.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/cobalt-grid-detail.md` — source-template responsive/scaling, presenter, and print/export behavior; CJK (Chinese) pairing, loading, adjustments, aesthetic notes, and gaps; known implementation gaps. Open with `muse.read` when building CJK content, reproducing source-template behavior, or checking a limitation.
