# Retro Zine — Detail

Companion to `bold-template-pack/templates/retro-zine/design.md`. Open this for CJK content, source-template responsive/presenter/print behavior, or known implementation gaps. The main document's fixed 1920×1080 stage policy overrides the source behavior below; treat the fluid values here as source history and design proportions, not live responsive rules.

## Source-Template Behavior

The source template targets `100vw × 100vh`. Each `.slide` is absolutely positioned to fill the viewport; only the `.active` slide is visible (opacity 1, others opacity 0 with `translateY(20px)`). Transitions use 0.6s opacity + translateY ease for a soft paper-shuffle feel. Persistent chrome (progress bar, counter, nav hint) is specified in the main document.

### Responsive (source only)

`clamp()` throughout for fluid scaling. A single media query at `max-width: 768px` reflows multi-column layouts to single-column, removes inter-column border rules and replaces them with bottom borders, and reduces slide padding to 32px.

- Display headlines scale 48px minimum to 140–160px maximum; body 13px to 16–18px; padding 32px (mobile) to 60–80px (desktop).
- Borders, tape sizes, and stamp rotations are fixed — they do not scale with viewport.

### Presenter

- Advance: `ArrowRight`, `ArrowDown`, `Space`, `Enter`, `PageDown`, or click on the right half of the viewport.
- Reverse: `ArrowLeft`, `ArrowUp`, `PageUp`, or click on the left half.
- Touch swipe horizontal advances/reverses on mobile.

### Print

No `@media print` rule is defined. The deck is web/viewport-first.

## CJK & International Content

### Recommended Chinese Pairing

| Role | Latin | Chinese | Weight mapping |
|---|---|---|---|
| Display / Headline / Statement / Title / Number / Drop-cap / Label-eyebrow | Bebas Neue (400) | **思源宋体 Noto Serif SC** | 900 |
| Body / Body-md / Label-spaced | Space Grotesk (400 / 600) | **思源宋体 Noto Serif SC** | 400 (body), 600 (label) |
| Hand-script (Caveat) — Latin only | Caveat (400 / 600) | *(no CJK substitute)* | n/a |

### Mixed-Content Strategy

**Strategy A — single CJK family (思源宋体 Noto Serif SC) carries every typeset role.** Bebas Neue's condensed-industrial-uppercase voice has no Chinese sans equivalent that preserves the heavy poster weight without reading as a clichéd kanji-style display. Noto Serif SC at weight 900 carries genuine print-press weight that maps to the zine register: the deep serif strokes echo letterpress and woodblock printing, closer to the mid-century-activist-poster aesthetic than any Chinese sans. Latin Bebas + Chinese Noto Serif SC reads as "translated edition of the same zine," not two competing systems. For body, the same family at weight 400 sits comfortably at 13–16px and preserves magazine column density.

### Loading

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;600;700;900&display=swap" rel="stylesheet">
```

Then append `'Noto Serif SC'` to the font stacks:

```css
/* Display roles */
font-family: 'Bebas Neue', 'Noto Serif SC', sans-serif;
/* Body roles */
font-family: 'Space Grotesk', 'Noto Serif SC', sans-serif;
```

### Universal CJK Adjustments

- Line-height: body 1.75–1.85, display 1.15–1.25
- Letter-spacing: 0 on CJK
- Text-transform: no uppercase on CJK
- Full-width punctuation
- No period on display headlines
- Pangu spacing (盘古之白): `使用 Claude` not `使用Claude`
- One font per sentence

### Aesthetic Notes for This System

- **Drop Bebas's 0.02–0.04em tracking to 0 on CJK.** Tracked Chinese characters look broken, each divided into a separate word. Lean on weight 900 alone to carry the display voice.
- **Open display line-height from 0.85–0.95 to 1.15–1.25.** CJK characters fully occupy their em-box and need vertical breathing room.
- **Drop caps need re-thinking.** A Noto Serif SC drop cap at `clamp(48px, 6vw, 80px)` in `{colors.green}` works visually but lacks editorial-tradition resonance — Chinese typography has historically not used drop caps. Either retain it as a Western-editorial nod, or replace it with a green vertical sidebar (3px wide, green fill) alongside the opening paragraph.
- **Inline highlights, ribbon bars, and stamp marks translate cleanly** — color-block treatments, not glyph-dependent.
- **Caveat has no Chinese equivalent** preserving the ballpoint-cursive personality. Treat Caveat moments as Latin-only: attributions, side notes, and RSVP fills in Latin even on otherwise-Chinese slides. Chinese typeset body against Latin handwritten margin notes deepens the zine voice — it reads as translator's annotation, which fits the small-press register.

### Known CJK Gap

The three-face contrast (Bebas + Space Grotesk + Caveat) is a Latin-typographic argument; collapsing it to a single CJK serif loses one rhythm and gains another. Serif (Noto Serif SC) over sans (Noto Sans SC) is deliberate — the mid-century printed-press lineage maps better to Chinese serif tradition than to Chinese geometric sans. A mixed Chinese/English deck must accept that the English Bebas voice and Chinese Serif voice are different registers; that is unavoidable in any heavy-poster CJK adaptation.

## Known Gaps

- Three Google Fonts (Bebas Neue, Caveat, Space Grotesk) load from a CDN. Bebas Neue is single-weight (400 only); a heavier weight falls back. Self-hosting is recommended for production.
- The grain overlay is an inline SVG data URI with `feTurbulence`; rendering varies slightly across browsers, especially older Safari and Firefox.
- Caveat has a strong cultural register (casual American handwriting) and does not pair well with non-Latin scripts; a CJK or Cyrillic deck needs a different hand-script substitution (for CJK, keep Caveat Latin-only — see above).
- The closing slide uses a `{colors.black}` background with `{colors.bg}` khaki text. The grain overlay still applies but is much less visible at 0.07 opacity over black, so the print register is weaker there than on khaki slides.
