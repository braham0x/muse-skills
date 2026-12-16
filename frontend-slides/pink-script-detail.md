# Pink Script (After Hours) — Detail

Companion to `bold-template-pack/templates/pink-script/design.md`, which holds the tokens and core rules. Open this file when building a specific slide type (chart, process, matrix, stats, CTA/QR) or when the deck contains Chinese/CJK content.

## Which type token for which moment

All DM Serif Display, weight 400 (`callout-num` is a component, not a typography token). Pink = "script"; paper-blush = serif headline.

| Token | Size | Use |
|---|---|---|
| `script-section` | 600px | Section-divider mega numeral |
| `script-huge` | 540px | Hero script in a feature display position |
| `script-giant` | 360px | Large editorial script title |
| `script-cover` | 280px | Cover script title |
| `script-large` | 220px | TOC primary script |
| `script-med` | 156px | Process slide primary headline |
| `serif-cta` | 140px | Closing CTA headline (paper-blush) |
| `script-sm` | 132px | Stat-slide headline, matrix headline |
| `serif-h2` | 132px | Editorial headline (paper-blush) |
| `callout-num` | 120px | Chart callout numeral |
| `serif-stat` | 116px | Stat row figure |
| `serif-quote` | 92px | Quote-slide body text |
| `serif-chart-h` | 90px | Chart-slide headline |
| `serif-section-h` | 88px | Section divider supporting headline |
| `serif-toc-num` | 64px | TOC row numeral |
| `serif-toc-title` | 56px | TOC row title |
| `serif-quote-attr` | 48px | Quote attribution name |
| `serif-process-h` | 38px | Process step heading |
| `serif-matrix-label` | 32px | Matrix row label |

Inter 300: `body` 24px standard paragraph, `body-muted` 22px muted lead/description, `body-toc-desc` 24px TOC row description. JetBrains Mono uppercase: `mono-cover-pre` 28px cover preamble (0.42em tracking), `mono-runner` 24px runner/footer, `mono-kicker` 22px pink eyebrow, `mono-label` 22px paper-blush label, `mono-pill` 16px pill text.

## Decorative element catalogue

- **Hero script title** — DM Serif Display at 220–600px in pink with the halo text-shadow. The defining moment of any slide that uses it.
- **Paper-blush serif headline** — DM Serif Display at 88–140px in paper-blush, when the moment should read as ink rather than highlight. May contain `<em>` to switch one word to pink (upright).
- **Pink kicker** — 22px JetBrains Mono uppercase eyebrow in pink above a headline.
- **Mono runner / footer** — JetBrains Mono chrome at 24px / 0.14em tracking; runner brand left and section tag right, footer source/confidentiality left and page position right.
- **Pink rule** — 1px pink at 45% opacity, soft separator. **Hairline rule** — 1px paper-blush (14% for frame/TOC dividers; the `hair-rule` component is 25%), muted separator.
- **Callout rail** — 1px pink left border, `padding-left: 24px`, right-aligned content. Vertical callout container beside charts or beside a chapter explanation.
- **Stat row** — grid `240px 1fr`, large pink serif figure (116px, paper-blush `<sup>` unit at ~36px) paired with a mono label + Inter description, rows separated by a 1px paper hairline, `padding-bottom: 16px`.
- **Pills** — three 0-radius rectangle states: outline (1px pink border, pink mono text, `6px 14px` padding — default), solid (pink fill, deep-ink text, weight 500 — affirmative/featured), dim (hair-paper border, mute-paper text — de-emphasized).
- **QR tile** — 180×180 paper-blush square, 12px white padding around the SVG QR inside. The only large light-surface element; a "ticket" object on the CTA slide. The template's hand-coded `<rect>` pattern does not encode a real code — generate real QR codes externally.
- **Chart callout** — 120px pink serif numeral with a 0.5em paper-colored unit suffix, small mono label, 22px muted Inter description, anchored right of a chart by a 1px pink callout rail.
- **Chart line** — 3px solid pink primary series; 2px paper-blush dashed secondary. Inflection point: 9px solid pink circle, 18px hollow ring at 50% opacity, vertical dashed line dropping to the axis. Grid lines 1px dashed pink at 18%; axis lines line-pink (32%). Points are hand-computed SVG `<polyline>` coordinates; there is no data-binding layer.
- **Process step** — vertical column anchored by a 1px solid pink top border: 96px pink serif numeral, 38px paper-blush serif heading, Inter description. Steps separated by a 24px gap, connected by a 24×24 pink arrow glyph.
- **Matrix table** — 4-column grid, first column 32px paper-blush serif labels, column header row pink, cells Inter 22px/300 with `16px 24px` padding and 1px line-pink bottom borders, no vertical borders. The "our column" is tinted `rgba(237, 61, 140, 0.08)`; tinting other columns needs per-column classes (the wash is hardcoded).

## CJK & International Content

### Recommended Chinese pairing

| Role | Latin face | Chinese face | Weight | Notes |
|---|---|---|---|---|
| Script / display | DM Serif Display | **思源宋体 Noto Serif SC** | **900** | Heavy serif that holds visual mass on dark backgrounds. The default. |
| Display alternate (delicate) | DM Serif Display | 站酷小薇体 ZCOOL XiaoWei | 400 | Couture-thin; only at 400px+ where delicacy reads as intentional. Too thin on dark at 40–200px. |
| Body | Inter 300 | Noto Serif SC (思源宋体) | 400 | Serif body keeps the editorial register cohesive. |
| Label / runner | JetBrains Mono uppercase tracked | Noto Sans SC | 400 | Do not force monospace on CJK. |

### Mixed-content strategy

Extend each token's `fontFamily` with the Chinese face after the Latin face: DM Serif Display tokens become `"DM Serif Display, 'Noto Serif SC', serif"` with `font-weight: 900` on the Chinese run; Inter body tokens become `"Inter, 'Noto Serif SC', system-ui, sans-serif"`; JetBrains Mono tokens become `"JetBrains Mono, 'Noto Sans SC', monospace"`. Latin glyphs render in their original face; CJK falls through automatically.

**Critical**: Chinese display text needs `font-weight: 900` explicitly. DM Serif Display's single weight is already visually heavy (high-contrast display serif); the equivalent CJK heaviness is Noto Serif SC 900, not 400. Weight 400/500/700 display Chinese will look limp against the pink glow + dark paper and break the couture register.

### Loading

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Serif+Display&family=Inter:wght@300;400;500;600&family=JetBrains+Mono:wght@400;500&family=Noto+Serif+SC:wght@400;500;700;900&family=Noto+Sans+SC:wght@400;500;700&family=ZCOOL+XiaoWei&display=swap" rel="stylesheet">
```

### Universal CJK adjustments

- Line-height: body 1.75–1.85, display 1.15–1.25
- Letter-spacing: 0 on CJK; no uppercase transform on CJK
- Full-width punctuation （，。：；！？「」（））
- No period on display headlines (Chinese typography convention)
- Pangu spacing 盘古之白 (space between CJK and Latin: `使用 Claude`, not `使用Claude`)
- One font per sentence

### What transfers, what doesn't

- The pink halo text-shadow (80–120px blur) transfers unchanged — apply the same glow to every Chinese display moment in pink. The pink-only accent and the `<em>` color switch (wrap one CJK character or phrase) also transfer exactly.
- ZCOOL XiaoWei is the only CDN-loadable Chinese face with the high-contrast couture-serif character, but its single 400 weight is too thin for most display sizes on this dark surface. Niche option for a single 400px+ pull-quote, hairline divider title, or cover wordmark — not the default.
- Inter 300 body does not transfer: use Noto Serif SC 400, body color still paper-blush. The ultra-light register comes from size, paper-blush color, and the muted 55% lead, not weight.
- JetBrains Mono uppercase tracked chrome does not transfer to CJK. Pure Latin chrome (brand name, `01 / 09`) keeps JetBrains Mono. Chinese chrome (e.g. the upper-right section tag) uses Noto Sans SC 400 at 24px, letter-spacing 0, no uppercase.
- Radial-gradient surface, film grain, interior frame, kicker, callout rail, stat row, and matrix cell are script-agnostic and transfer unchanged.
