# Stencil & Tablet — detail

Exact token properties, component specs, and CJK rules for
`bold-template-pack/templates/stencil-tablet/design.md`. Open this when
building a component that needs its exact padding/typography, when the deck
contains Chinese/CJK content, or when a limitation below matters. The main
design.md carries the palette, type scale, and rules needed for every deck.

## Typography tokens (exact)

Stardos Stencil (serif fallback), weight 700 unless noted, uppercase where noted:

| Token | Size | Line-height | Letter-spacing | Notes |
|---|---|---|---|---|
| cover-hero | 220px | 0.82 | -0.015em | uppercase |
| numeral-mega | 540px | 0.8 | — | section divider |
| numeral-card-xl | 240px | 0.85 | -0.02em | |
| numeral-tablet | 220px | 0.9 | -0.02em | |
| numeral-stat | 160px | 0.85 | -0.02em | |
| section-headline | 120px | 0.92 | -0.005em | uppercase |
| chart-headline | 110px | 0.92 | -0.01em | uppercase |
| page-headline | 92px | 0.92 | -0.01em | uppercase |
| quote-text | 60px | 1.05 | -0.005em | weight 400 |
| quote-mark | 320px | 0.8 | — | Bowlby One, Stardos fallback |
| numeral-process | 64px | 0.9 | — | |
| date-mark | 36px | — | — | uppercase |
| card-headline | 34px | 1.15 | -0.005em | uppercase |
| meta-headline | 32px | 1.1 | — | |
| card-h3 | 30px | 1.05 | 0.02em | uppercase |
| matrix-row | 26px | 1.1 | 0.01em | uppercase |
| matrix-head | 24px | — | 0.02em | uppercase |

Barlow Condensed (sans-serif fallback), uppercase unless noted:

| Token | Size | Weight | Letter-spacing | Notes |
|---|---|---|---|---|
| topbar | 32px | 800 | 0.04em | line-height 1 |
| who-name | 30px | 700 | 0.04em | cover lockup name |
| super | 28px | 800 | 0.12em | above cover headlines |
| attribution | 26px | 800 | 0.08em | quote attribution; also stat suffix family |
| meta | 24px | 600 | 0.06em | not uppercase-transformed in token; chrome meta columns |
| section-eyebrow | 24px | 800 | 0.14em | |
| footer | 22px | 600 | 0.08em | |
| process-sub | 22px | 600 | 0.06em | |
| legend | 22px | 700 | 0.06em | |
| timeline-marker | 20px | 700 | 0.08em | |
| pill | 18px | 700 | 0.08em | |
| chart-axis | 18px | 600 | 0.06em | not uppercase-transformed in token |

Inter (sans-serif fallback), weight 400, sentence case: body-lg 24px/1.4,
body 22px/1.4, body-sm 20px/1.45, body-xs 18px/1.4.

Stat suffix (%, ×, K, M): Barlow Condensed 40px, weight 800,
vertical-align top, beside the 160px numeral.

## Spacing tokens

pad-outer 64px; pad-top 48px; pad-bottom 36px; card-pad 24px 22px to
38px 32px; gap-card 22–28px; radius-card 22px; radius-card-lg 26px;
radius-action 22px; radius-pill 999px; radius-mark 14px;
radius-timeline 18px (decorative timeline token; the timeline-bar
component itself is 14px — see below).

## Component specs (exact)

- **tablet** — 26px radius, padding 38px 32px 32px, any palette accent or
  bone fill; ink text on light fills, bone on dark. Giant stencil numeral
  (220px+) above stencil headline and Inter body; numeral usually fills
  more than half the card height, headline/body pushed to the bottom with
  `margin-top: auto`.
- **card-color** — 22px radius, card-pad padding, generic color-block card
  in any accent (sienna, magenta, orange, teal, blue, mustard, olive,
  paper). Used for principles, process nodes, stats, consult columns;
  stencil headline, optional body and accent elements.
- **pill-status** — 999px radius, padding 6px 16px, pill typography.
  Matrix cell value: teal=yes, mustard=partial, magenta=no,
  paper-with-ink-border=note.
- **action-bar** — mustard, 22px radius, padding 24px 32px, across the top
  of a slide: uppercase Barlow tag, vertical ink rule separator, 34px
  stencil headline. Important section openers.
- **num-mega** — numeral-mega typography, orange by default or any
  saturated accent. Giant 540px numeral as section divider; sits absolute
  top-left, section headline bottom-right.
- **num-tablet** — numeral-tablet typography inside a tablet, headline and
  body underneath.
- **num-stat** — numeral-stat typography with optional Barlow suffix.
- **cover-lockup** — cover-bottom row: 56px rounded mark (14px radius,
  accent fill, default orange), uppercase Barlow name with small subtitle,
  stencil date.
- **section-num-block** — 540px numeral fills the left, small Barlow
  eyebrow top-right, 120px stencil headline bottom-right.
- **process-node** — 22px radius, padding 24px 22px 22px, 64px stencil
  ordinal, uppercase stencil h3 (component prose: 28px; card-h3 token:
  30px), small Inter body, different accent per step, 5-up grid with arrow
  connectors between nodes.
- **timeline-bar** — paper fill, 14px radius, padding 0 28px, height 50px,
  uppercase Barlow timeline markers spread evenly; runs across the bottom
  of process diagrams.
- **matrix-cell** — 1.5px solid rgba(10,10,10,0.35) border, padding
  18px 22px; head row inverts to black fill with bone text; last row drops
  its bottom border. The matrix table is a paper-fill rounded card;
  row-label cells are stencil uppercase, status cells contain pills.
- **quote-panel** — magenta or any saturated accent, 26px radius, padding
  60px 80px, filling most of the slide; 320px Bowlby One quote mark beside
  60px stencil quote text.

## CJK & international content

### Recommended Chinese pairing

| Role | Latin face | Chinese face | Weight | Notes |
|---|---|---|---|---|
| Display / cover / divider | Stardos Stencil 700 uppercase | 思源宋体 / Noto Serif SC | 900 | Song-style strokes carry equivalent mass at 120–540px |
| Numerals | Stardos Stencil 700 | 思源宋体 / Noto Serif SC | 900 | 一二三四五 / 〇一二三四 in NSC 900; Latin/Arabic digits stay Stardos |
| Chrome / metadata / pill | Barlow Condensed 800 uppercase | 思源黑体 / Noto Sans SC | 700–900 | No condensed CJK equivalent; shorter labels |
| Body | Inter 400 | 思源宋体 / Noto Serif SC | 400 | Serif body softens the register slightly, stays legible |

Strategy A: replace the Latin display face entirely with the CJK display
face for any element rendering Chinese characters. Stardos Stencil's
ink-break gaps are tied to Latin stroke topology; no CDN Chinese stencil
face reproduces them, and forcing Stardos onto CJK fails or falls back
ugly.

```css
font-family: 'Noto Serif SC', 'Stardos Stencil', serif;        /* display / headlines — CJK first */
font-family: 'Noto Sans SC', 'Barlow Condensed', sans-serif;   /* chrome / pills — heavy weights only */
font-family: 'Noto Serif SC', 'Inter', sans-serif;             /* body */
```

CJK-first stacks also render mixed Latin/numeric content in NSC, losing
the stencil register. For mixed-script headlines (e.g. `STUDIO 工作室`),
split into two spans — Stardos for the Latin word, NSC 900 for the Chinese
phrase — sized so visual weight matches (NSC 900 at the same px renders
slightly heavier than Stardos 700).

### Loading

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Stardos+Stencil:wght@400;700&family=Bowlby+One&family=Barlow+Condensed:wght@500;600;700;800;900&family=Inter:wght@400;500;600&family=Noto+Serif+SC:wght@400;500;700;900&family=Noto+Sans+SC:wght@400;500;700;900&display=swap" rel="stylesheet">
```

Noto Serif SC 900 is critical — the only weight at visual parity with
Stardos at large scale; 700 or below reads thin beside Stencil Latin.

### Universal CJK adjustments

Scope via `:lang(zh)` or `<span lang="zh">`:

- Line-height: body 1.75–1.85 (Inter's 1.4 is too tight); display
  1.15–1.25 (Latin 0.8–0.92 collides CJK strokes at 220–540px).
- Letter-spacing 0: Latin negative display tracking and positive chrome
  tracking both break pre-spaced CJK glyphs.
- No uppercase on CJK (no-op, but ensure no parent rule attempts it).
- Full-width punctuation `，。：；！？`, not half-width.
- No terminal `。` on display headlines.
- Pangu spacing (盘古之白): thin space between CJK and adjacent
  Latin/numerals — `使用 Claude`, `2024 年`. Matters here because Stardos
  numerals often sit beside Chinese labels.
- One font per sentence: serif/sans switch at element boundaries only.

### Aesthetic notes

NSC 900 on a saturated accent reproduces the poster-loud register; the
identity shifts from industrial stencil toward Chinese newspaper headline.
Where the stencil feel is essential, lean on Stardos for Latin words and
accept authoritative newspaper-poster type for pure-Chinese headlines.

Matrix pills translate directly: NSC 700 labels `是` / `部分` / `否`,
999px radius kept, slightly wider pills accepted (single-character labels
tightest).

The 540px divider works with `一` `二` `三` in NSC 900 on black at equal
authority; two-digit numerals are narrower than Stardos at the same px, so
bump to 600–620px to keep the numeral-fills-the-canvas register.

### Known CJK gaps

- No condensed CJK equivalent for Barlow Condensed; Noto Sans SC 900 is
  the closest fallback and Chinese chrome will feel wider than Latin.
- Bowlby One is Latin-only: for Chinese quote panels use `「` or `『` in
  NSC 900 at 320px in magenta or teal.
- Stardos is single-weight; use NSC 900 (not the Latin spec's 700) to
  match visual mass.
- Pill letter-spacing 0.04–0.14em is meaningless on CJK; zero it.
