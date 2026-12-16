# Scatterbrain — Detail

Companion to `bold-template-pack/templates/scatterbrain/design.md`. Open this for CJK content, source-template presenter/print behavior, or known implementation gaps. The main document's fixed 1920×1080 stage policy overrides the source behavior below.

## Source-Template Behavior

The original template targets `100vw × 100vh`: each `.slide` is absolutely positioned to fill the viewport, `display: none` by default, `.active` is `display: flex` centered. In `frontend-slides` output, translate its `vw`/`vh`/`clamp()` values into 1920×1080 stage proportions instead of shipping them as live responsive rules.

- One media query at `max-width: 900px` reflows multi-column grids and timelines to single column, neutralizes some rotations (versus-circle becomes inline rather than absolute), and stacks compare-cards vertically.
- Post-it padding, drop shadows, pin/tape sizes, and decorative SVG sizes are fixed regardless of viewport; only type scales fluidly via `clamp()`.
- Navigation: `ArrowRight`/`ArrowDown`/`Space`/`PageDown` advance; `ArrowLeft`/`ArrowUp`/`PageUp` reverse; `Home` first, `End` last; horizontal touch swipe; mouse wheel locked 700ms between steps to prevent trackpad multi-skip.
- Print: `@media print` sets `page-break-after: always` on each slide with `min-height: 100vh`, producing one page per slide.

## CJK & International Content

### Recommended Chinese Pairing

| Role | Latin | Chinese | Weight |
|---|---|---|---|
| Display / headline / statement / title / stat-value / feature-icon glyph | Shrikhand (400) | 站酷快乐体 ZCOOL KuaiLe | regular (single weight) |
| Body / list-item / caption-subtitle | Zilla Slab (400) | 悠哉字体 Yozai | regular |
| Hand-script | Caveat (400/500/600) | *(no CJK substitute)* | n/a |

**Strategy A — display CJK + body CJK, each with its own personality.** ZCOOL KuaiLe is a chunky decorative display face with rounded curves and a hand-drawn marker-pen feel, the closest CJK match for Shrikhand's loud, friendly voice. Yozai is a warm rounded body face derived from M+ Rounded, carrying the same friendly humanist quality as Zilla Slab. Together they preserve the playful-chunky-display + warm-friendly-body rhythm.

### Loading

```html
<link href="https://chinese-fonts-cdn.deno.dev/packages/zcool-kuaile/dist/ZCOOLKuaiLe-Regular/result.css" rel="stylesheet">
<link href="https://cdn.jsdelivr.net/npm/cn-fontsource-yozai-regular/font.css" rel="stylesheet">
```

```css
font-family: 'Shrikhand', 'ZCOOL KuaiLe', cursive;  /* display roles */
font-family: 'Zilla Slab', 'Yozai', serif;          /* body roles */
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

- Drop Shrikhand's 0.02em display tracking to 0 on ZCOOL KuaiLe; tracked Chinese display characters look broken.
- Open display line-height from 1.1 to 1.2–1.3 for ZCOOL KuaiLe's rounded chunky strokes.
- Feature-icon circles work beautifully with a single Chinese character (新, 巧, 趣) in ZCOOL KuaiLe — it reads as a stamped category mark.
- Versus circles work with short Chinese words (对比, 与); the cream-on-ink contrast carries through.
- The Caveat label-script eyebrow is the hardest translation. Preferred: keep eyebrows in Latin (`CHAPTER ONE`, `THE SETUP`) above the Chinese headline — a common editorial convention that preserves the hand-script signature. The alternative, a Yozai eyebrow at 0.9rem with no tracking or uppercase, loses the categorical-label affordance.
- Keep personal notes and quips in Latin Caveat — Chinese body with English margin handwriting reads as an authentic modern Chinese brainstorm, not a gap.
- Pins, tape, drop shadows, rotations, custom cursor, doodles, and background textures are glyph-agnostic.
- Stat rows work with Chinese labels (用户数量, 转化率) in Yozai and Latin numerals in ZCOOL KuaiLe.

### Known CJK Gap

Caveat has no CJK equivalent. Handwritten-style Chinese web fonts exist (悠果手写体, 站酷庆科黄油体), but the cultural register of casual cursive differs sharply between Latin and CJK traditions, and none reads as the same voice. Retain Caveat for Latin margin annotations even on otherwise-Chinese slides.

## Known Gaps

- Three Google Fonts load (Shrikhand, Zilla Slab, Caveat). Shrikhand is single-weight (400); a heavier weight falls back. Self-hosting is recommended for production.
- The SVG thumbtack cursor renders inconsistently across browsers — Safari and Firefox may scale or position the hotspot differently than Chrome — and is irrelevant on touch-only devices. It also appears on text-heavy slides, where it can be visually noisy while reading; treat it as a deck-wide accent, not a per-slide affordance.
- Background textures combine CSS gradients with inline SVG data-URI patterns; rendering is consistent in modern browsers but tonal warmth varies slightly with screen color profiles.
- Pins (`::before`) and tape (`::after`) consume both pseudo-element slots on a post-it; extra decorative marks (corner curl, stain) need a real child element.
- The soft drop shadow on every post-it adds rendering overhead; slides with 10+ post-its may lag on lower-end devices.
- The custom cursor and absolutely-positioned pins/tape do not interact with screen readers as expected; keep decorative elements hidden from assistive tech.
- Inline SVG charts (bar, donut, pie) are hardcoded — bar heights, segment paths, and labels are baked in, with no data-binding layer. New values require manual SVG recalculation.
- The 700ms mouse-wheel navigation lock is unusual and may surprise users expecting smooth scroll.
