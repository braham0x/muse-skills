# BlockFrame — Detail

Companion to `bold-template-pack/templates/block-frame/design.md`. Open this for CJK content, the full decorative-element catalog, source-template responsive/presenter/print behavior, or known implementation gaps. The main document's fixed 1920×1080 stage policy overrides the source responsive behavior below.

## Decorative Elements (beyond the main document's specs)

Component dimensions and fills are in the main document's frontmatter; this catalog adds placement and use.

- **Label-pill** — pastel variants (pink, blue, green, yellow, cream) signal section type or decorate the eyebrow.
- **Corner-bracket** — two L-brackets at opposite corners (tl + br; tr + bl also available, four for full enclosure), inside the card edge: frame-within-frame.
- **Star-burst** — pinned to corners of close-frames and feature cards.
- **Stripe-block** — black + a pastel, 4px-on/8px-off diagonal; poster-class surfaces.
- **Dot-grid** — faint overlay in slide/card corners at 30–40% opacity.
- **Feature-deco notch** — protrudes from a feature card's top edge, breaking its border line, as if stapled on.
- **Icon-square** — pastel fills pink/blue/green; feature-card icons.
- **Avatar-square** — fills cycle through the pastels; team grids.
- **Step-connector** — 28×4 horizontal black bar pinned to the right edge of a timeline-step card at mid-height, visually linking adjacent steps. No frontmatter token.
- **Cards** — elevated for hero/quote/chart/feature frames, fill shifting to offwhite or a color on darker surfaces; flat for secondary grid cells where shadows would compound; small for intro/stat/team cards and timeline steps.
- **Buttons** — active state translates 2/2 and shadow shrinks to 2px (nav buttons the same). The hover-press behavior is unusual for a presentation system; it reflects BlockFrame's hybrid identity as deck and interactive product mockup.

## Source-Template Behavior

The source template is viewport-fluid; in `frontend-slides` output these values are design proportions to translate into 1920×1080 stage coordinates, not live responsive rules.

- Canvas `100vw × 100vh` per slide, absolutely positioned, toggled via `display: none` / `display: flex` on `.active`; instant transitions, no crossfade.
- Type scales by `clamp()` on viewport width (heading-xl 48→96px, heading-lg 32→64px, body 16→20px); borders (3px/4px), shadows (4px/8px), and 60px slide padding are fixed and do not scale.
- `max-width: 1024px` — slide padding 60px → 40px, two-column splits and feature-card row stack vertically, timeline stacks with step-connectors hidden, stats and team grids collapse to 2 columns, split visual loses its left border and gains a top border.
- `max-width: 640px` — stats and team grids collapse to 1 column, hero-frame and quote-frame padding shrink to 32px.
- Presenter: `ArrowRight`/`Space` advance, `ArrowLeft` reverses, horizontal touch swipe with 50px threshold advances/reverses.
- No `@media print` rule: only the active slide is visible, so printing produces one slide. For static export, screenshot each slide; borders, shadows, and decorations are all CSS and preserve.

## CJK & International Content

For Chinese (or other CJK) content, swap the Latin stack for an equivalent Chinese pairing and apply universal CJK adjustments. All recommended Chinese fonts load via CDN, no install required.

| Role | Latin (default) | Chinese counterpart |
|---|---|---|
| Display / hero / quote / close title / stat numerals | Inter 800–900 (uppercase, negative tracking) | 思源黑体 Noto Sans SC 900 (sentence case, 0 tracking) |
| Card title | Inter 700 (uppercase) | 思源黑体 Noto Sans SC 700 (no transform) |
| Body / list body | Inter 500 | 思源黑体 Noto Sans SC 400 |
| Label / mono tag / counter / legend | Space Grotesk 600–700 (uppercase, 0.05–0.1em tracking) | 思源黑体 Noto Sans SC 600 (no transform, no tracking) |

**Strategy A — single CJK family.** Set every text element to `font-family: 'Noto Sans SC', sans-serif`. 思源黑体 ships Latin glyphs that pair cleanly with its Chinese characters, so mixed sentences render in one face. The Inter/Space Grotesk distinction survives through weight contrast: 900 display, 600 label, 400–500 body.

Loading, in the template's `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500;600;700;900&display=swap" rel="stylesheet">
```

Universal adjustments:

- **Line-height** up ~15–25%: body 1.75–1.85 (from 1.6), display 1.15–1.25 (from 0.95–1); CJK at Latin display compression collides vertically.
- **Letter-spacing** 0 on every CJK run; negative display tracking overlaps strokes, positive label tracking reads gappy on square glyphs.
- **No uppercase** on Chinese text (no case): remove `text-transform: uppercase` from headings, card titles, label-pills, counters, and chrome.
- **Full-width punctuation** （，。：；！？「」（））; no trailing 。 on display headlines.
- **盘古之白**: an ASCII space between every Chinese character and adjacent Latin character or digit — `BlockFrame 设计系统`, not `BlockFrame设计系统`.
- **One font per sentence**: let 思源黑体 handle mixed sentences; don't let the browser switch to Inter/Space Grotesk mid-word.

Aesthetic notes: the Latin identity rests on heavy uppercase + negative tracking, which CJK cannot carry. The system survives because it is 80% structural, 20% typographic — 4px borders, 8px hard shadows, five-pastel palette, tilted decorations, label-pills, star bursts, stripe blocks, dot grids do the brutalist work. Set 思源黑体 900 in sentence case at the same large sizes. Chinese label-pills: weight 600, 0 tracking, slightly tighter 11–12px (from 13px); the bordered pill and shadow do the chrome-recognition work, and the pastel fill rotation stays intact.

Known CJK gaps: no CDN Chinese monospace face for the "system readout" voice — Space Grotesk's quasi-mono role does not survive translation, so keep Latin digits/labels in the slide counter and chart legend where possible and lean on pill border + shadow + pastel fill for purely Chinese chrome. The uppercase-brutalist signal is irreplaceable; compensate with more decorative disruption, more saturated pastel-ground rotation, and slightly tighter shadow offsets.

## Known Gaps

- Inter and Space Grotesk load from Google Fonts via inline `@import` inside `<style>` (slower than a `<link>` preconnect, may delay first paint), with no fallbacks beyond `sans-serif`/`monospace`; if Google Fonts fails, the system collapses to defaults and loses its identity.
- The chart is inline SVG with hardcoded coordinates (`viewBox="0 0 800 360"`, per-`<rect>` x/y/width/height); new chart slides need manual coordinate math, no data-binding layer.
- Button/nav hover-active lift assumes a pointing device; on touch it only triggers on tap and may feel inconsistent.
- Stat-card tilt is hardcoded `:nth-child(odd)` -2deg / `:nth-child(even)` +2deg; reordering cards changes tilt direction, no per-card control.
- The star's CSS clip-path renders as a colored rectangle in browsers without clip-path support (very old IE/Edge).
- Slide counter and nav controls overlap the bottom content edge; the 110px bottom padding (e.g. slide-4, slide-9) reserves space, but other slides may crowd the bottom-left counter pill.
- Black close surface with white text is high-contrast, but its colored decorations (yellow shadow, white border) don't pass WCAG contrast checks at small sizes.
- The dot-grid radial-gradient may read too small at very large viewports and merge into noise at very small ones.
- No slide transition beyond the binary display toggle; fade/slide animation requires modifying the JS and adding transition CSS.
