# Emerald Editorial — Detail

Companion to `~/workspace/custom-skills/frontend-slides/bold-template-pack/templates/emerald-editorial/design.md`. Open this file when the deck uses Chinese or other CJK content, when wiring presenter/print behavior, or when a build hits one of the known gaps below. The main design doc holds the palette, type tokens, components, and rules needed for an ordinary Latin-script deck, including the fixed 1920×1080 stage policy.

## Type Token Use

Sizes, weights, line-heights, and tracking are in the main doc's frontmatter; this table records what each token is for.

| Token | Use |
|---|---|
| `{typography.numeral-jumbo}` | Hero numeral on an inverse section-opener panel |
| `{typography.display-section}` | Agenda / section-title hero |
| `{typography.display-cover}` | Cover masthead title |
| `{typography.display}` | Statement / pull-quote scale |
| `{typography.display-md}` | KPI-row introductory headline |
| `{typography.display-sm}` | Process-flow introductory headline |
| `{typography.headline-xl}` | Chart / data introductory headline |
| `{typography.headline}` | Routine slide headline |
| `{typography.ornament-word-lg}` | Large ornament-bracketed word (statement variant) |
| `{typography.ornament-word}` | Standard ornament-bracketed word (cover variant) |
| `{typography.ornament-word-sm}` | Cover preposition between the double-rule brackets |
| `{typography.kpi-figure}` | KPI-tile numeral |
| `{typography.kpi-figure-unit}` | Unit suffix on a KPI numeral |
| `{typography.stat-figure}` | Secondary stat numeral (in a side panel) |
| `{typography.stat-figure-unit}` | Unit suffix on a secondary stat |
| `{typography.title-card-lg}` | Title inside a large card / agenda-row name |
| `{typography.title-card}` | Chart-card take-away title |
| `{typography.title-card-sm}` | Statement-supporting cell title |
| `{typography.step-numeral}` | Process-step ordinal |
| `{typography.step-title}` | Process-step title (sits below a top rule) |
| `{typography.body-lg}` | Lede / subtitle paragraph |
| `{typography.body}` | Standard body paragraph |
| `{typography.body-sm}` | Compact body in a tile / chart side panel |
| `{typography.eyebrow}` | Section eyebrow above a headline |
| `{typography.label}` | Masthead / footline label |
| `{typography.label-tight}` | Cover top/bottom strings |
| `{typography.tag}` | Inverse pill / tag (mark, delta, side-tag) |
| `{typography.caption}` | Agenda-row kind label, chart x-axis, kpi label |
| `{typography.credit}` | Author / org credit row |

## Scaling, Presenter, Print, and Ornament Switch

This is a fixed 1920×1080 presentation system rendered through `deck-stage.js`. The canvas is not responsive in the CSS sense — no media queries, no breakpoints, no fluid sizing. Every measurement is fixed pixels at 1920×1080. The main doc's fixed-stage policy governs generation: scale uniformly, letterbox or pillarbox, never reflow for mobile; treat any source-template `100vw`/`100vh`/`vw`/`vh`/`clamp()` values as design proportions to translate into stage coordinates, not live responsive rules.

- **Scaling:** `deck-stage.js` wraps each `<section class="slide">` and scales the canvas uniformly to fit the viewport, letterboxing as needed. Type, padding, gaps, and rule weights are fixed pixels and scale proportionally.
- **Presenter:** navigation is delegated to `deck-stage.js`; each `<section class="slide">` is one frame and the runtime handles transitions.
- **Print / export:** fixed-pixel measurements inside a 1920×1080 canvas export cleanly to PDF at 16:9. Bodoni Moda renders well at print resolution because the heavy display weight carries the page even at large physical sizes. There is no `@media print` rule.
- **Ornament variant switch:** `:root[data-ornament]` controls a global ornament style — `"double"` (default, two stacked rules), `"single"` (one rule centered), or `"none"` (no rule, word floats alone). It is a presentation-level decision per deck, not per slide or per ornament; switching applies deck-wide.

## CJK & International Content

### Recommended Chinese Pairing

| Role | Chinese Face | Weight | Why |
|---|---|---|---|
| Display headline (92–460px) | 霞鹜文楷 LXGW WenKai (with Noto Serif SC fallback at 900) | 400 / 900 | LXGW WenKai's hand-lettered warmth is the closest Chinese analog to Bodoni Moda's theatrical-playbill voice; Noto Serif SC at weight 900 carries the structural mass at jumbo sizes |
| Stat / KPI figure (144px+) | 思源宋体 Noto Serif SC | 900 | Mincho weight 900 provides the printed-ink mass Bodoni Moda achieves at 900 |
| Body paragraph (24–28px) | 思源宋体 Noto Serif SC | 400 | Mincho body voice for warm magazine-spread reading |
| Eyebrow / label / tag (24–28px) | 思源黑体 Noto Sans SC | 700–800 | Replaces Manrope for chrome-layer Chinese; geometric humanist quality |
| Tile mark / pill / caption | 思源黑体 Noto Sans SC | 700 | Maintains the uppercase-tracked chrome feel for inverse pills and tags |

### Mixed-Content Strategy

Use **Strategy C** — keep Bodoni Moda as the Latin display face and let CJK glyphs fall through to LXGW WenKai (display) or Noto Serif SC (body). The Bodoni Moda commitment at weight 900 is the entire brand identity of Emerald Editorial; replacing it with a CJK family would break the fashion-magazine / 19th-century playbill register that defines the deck. Stack:

```css
/* Bodoni Moda roles (every display moment) */
font-family: 'Bodoni Moda', 'LXGW WenKai TC', 'Noto Serif SC', Georgia, serif;
/* Manrope roles (every chrome / body moment) */
font-family: 'Manrope', 'Noto Sans SC', system-ui, sans-serif;
```

The per-glyph fallback strategy lets Latin words render in Bodoni 900 (with the theatrical compression that gives the system its voice) and Chinese characters render in LXGW WenKai or Noto Serif SC. Baseline mismatch at jumbo sizes (200–460px) is the biggest watchpoint — Bodoni Moda at -0.03em tracking sits visually denser than LXGW WenKai, so a mixed-script numeral panel like `第 3 期` may show wobble. For section-opener panels with jumbo numerals, prefer all-numeric (Bodoni) or all-Chinese (LXGW WenKai) lines.

### Loading

Add to the existing Google Fonts `<link>` (or as a second link tag):

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=LXGW+WenKai+TC&family=Noto+Serif+SC:wght@400;700;900&family=Noto+Sans+SC:wght@500;700;800&display=swap" rel="stylesheet">
```

LXGW WenKai TC is the version on Google Fonts (ships both traditional and simplified glyphs).

### Universal CJK Adjustments

These adjustments apply to **every CJK block** in this system, regardless of size or role:

- **Loosen line-height by 0.05–0.08.** CJK glyphs are full-width squares with more visual weight than Latin letterforms; line-heights tuned for Latin (0.9–0.95 on display, 1.45–1.5 on body) read as cramped in Chinese. Bump display to 1.0–1.1 and body to 1.55–1.65.
- **Remove negative letter-spacing on CJK headlines.** Bodoni Moda display uses -0.01em to -0.03em tracking, which collides Chinese glyphs into each other. For CJK runs, set `letter-spacing: 0` — or a tiny positive `0.02em` if the headline feels visually packed.
- **Never `text-transform: uppercase` on CJK text.** Chinese has no case; the CSS property does nothing on Han glyphs but will silently break any mixed-script line where the Manrope portion was meant to be capitalized. (This matters here — every Manrope label, eyebrow, tag, caption uses `text-transform: uppercase`.)
- **Use Chinese full-width punctuation** (`，。：；！？「」『』（）`) inside Chinese sentences, not the Latin equivalents (`,.:;!?""''()`). Mixing punctuation systems within one sentence reads as a typesetting error.
- **No period (。) at the end of CJK headlines.** Chinese headlines follow the same rule as Latin — title-style lines drop terminal punctuation. Body paragraphs keep their 。
- **Apply Pangu spacing (盘古之白) at the boundary between CJK and Latin runs.** A space (or 0.25em margin) belongs between a Chinese character and an adjacent Latin word or digit, e.g. `2026 年 5 月` not `2026年5月`. Either type the spaces manually or use a `pangu.js`-style auto-spacer.
- **One font per sentence.** Don't switch between LXGW WenKai and Noto Serif SC inside the same sentence — pick the face that matches the size tier (display = LXGW WenKai, body = Noto Serif SC) and commit to it for the whole run.

### Aesthetic Notes for This System

Emerald Editorial's whole voice is "fashion masthead / 19th-century theatrical playbill" — Bodoni Moda weight 900 at extreme scale with the double-rule ornament bracketing centered words. The Chinese equivalent of that theatrical heaviness is **LXGW WenKai at large display sizes** (its brush-warmth replicates Bodoni's hand-set character) with **Noto Serif SC at weight 900 for jumbo numerals** (where pure mass matters more than warmth). Avoid Noto Sans SC for display — the geometric grotesque flattens the playbill voice into "modern corporate."

The double-rule ornament works in Chinese — bracket a single Chinese word (e.g., 「春」) between the 4px stacked rules and let LXGW WenKai's warmth carry the theatrical bracket. For the "The X of Y" cover convention, Chinese reads naturally as `「X」之「Y」` or `X 与 Y`, with the connector preposition (之 / 与 / 的) replacing the Latin "of" inside the small-prep slot. The connector word should use LXGW WenKai at weight 400 (matching the ornament-word-sm role in Latin).

Manrope's role as the chrome layer (uppercase + 0.08em–0.18em tracking) translates to **思源黑体 Noto Sans SC weight 700–800 with 0.05em positive tracking** for Chinese. Don't try to fake uppercase — drop the `text-transform: uppercase` rule on CJK runs and let the geometric humanist quality of Noto Sans SC carry the chrome feel through weight and tracking alone.

### Known CJK Gap

The system's commitment to Bodoni Moda weight 900 at 460px (jumbo numerals on inverse navy panels) is the hardest to translate — there is no Chinese face on the Google Fonts CDN that delivers Bodoni 900's optical heaviness at that scale. Noto Serif SC at weight 900 is the closest, but the contrast profile of Han glyphs at 460px reads visually heavier than Bodoni numerals, which can overwhelm the navy panel. For jumbo-numeral section openers in Chinese, consider: (1) using a Chinese numeral character (一二三四五六七八九十) which sits visually lighter than Western digits, or (2) keeping the numeral in Bodoni (Latin) and letting the panel label below it carry the Chinese context. The pure-Chinese jumbo numeral on this system is the riskiest moment and benefits from per-slide manual review.

## Known Gaps

- The Google Fonts request loads Bodoni Moda, Playfair Display, DM Serif Display, Rozha One, Yeseva One, and Manrope. **In practice only Bodoni Moda and Manrope are used.** The other four serif families are dormant — loaded but not referenced in the CSS. They are available as alternate display voices but must be wired in explicitly.
- The system depends on `deck-stage.js` for canvas scaling and slide navigation. The script is not described in the main design.md — treat it as a runtime dependency.
- The `:root[data-ornament]` switch (`double` / `single` / `none`) is a global presentation setting. It cannot be applied per-slide or per-ornament — switching variants applies deck-wide.
- The ink-2 / ink-3 and bg-2 / bg-3 color tokens are defined but not actively used in the published CSS. They are reserved for tonal variation but currently dormant.
- The bar chart uses hand-set bar heights (CSS `%`). There is no data-binding layer — extending the chart requires manually computing percentages.
- Offline rendering will fall back to system serif (likely Georgia) for Bodoni and system sans (likely SF/Segoe) for Manrope. The Bodoni fallback dramatically flattens the display voice; self-hosting recommended for offline / print reliability.
- The 92px Bodoni headlines maintain WCAG AA contrast at navy-on-emerald and emerald-on-navy, but smaller text (24–28px Manrope) on the same color pairings approaches the contrast floor. Keep small text in navy-on-emerald (the more contrastful direction) when possible.
- The masthead and footline strings are hardcoded placeholders in the source (publication name, date, page numbers). They must be edited per-deck.
- The system has no `@media print` rule and no responsive breakpoints. It is fixed 1920×1080 and relies on `deck-stage.js` for any viewport adaptation.
