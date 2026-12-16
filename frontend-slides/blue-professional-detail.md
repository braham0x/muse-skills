# Blue Professional — Detail

Companion to `~/workspace/custom-skills/frontend-slides/bold-template-pack/templates/blue-professional/design.md`. Holds source-template behavior, CJK adaptation, and known gaps — material worth keeping but not worth reading on every build. The fixed 1920×1080 stage policy in the main document overrides the source responsive behavior below; treat `100vw`/`100vh`/`vw`/`vh`/`clamp()` values as design proportions to translate into stage coordinates, not live responsive rules.

## Source-Template Responsive and Presenter Behavior

The source template is a landscape presentation system sized with CSS `clamp()` for type and `vw`/`vh`/`rem` for spacing, with minimal responsive behavior. Slides are absolutely positioned, animated in via opacity + translateX (40px → 0) on 500ms ease; only the `.active` slide is `opacity: 1`, the previous gets `.prev` and translates −40px out. Scaling ranges are the token clamps in the main document (h1 44.8→67.2px, h2 28.8→41.6px, body 13.6→16.8px, metric values 35.2→48px). Card padding is rem-based, so it scales with the user's font-size setting; default cards stay around 24–26px internal padding. Borders (1px, 1.5px, 2px), border-radii (10–14px), and pill radius (100px) are fixed and do not scale.

One `@media (max-height: 700px)` block tightens dense slides on shorter laptop screens: slide padding reduces from 3.5vw/8.5vh to 2.5vh/3vw, agenda grid gap reduces, metric and detail card padding reduces to 1rem, bar item padding reduces.

Presenter behavior: `ArrowRight`/`Space`/`PageDown` advance, `ArrowLeft`/`PageUp` reverse, `Home` first, `End` last; horizontal touch swipe with a 50px threshold advances/reverses; nav-buttons disable at first/last slide (opacity 0.3); the progress bar animates to the current slide percentage with a 400ms ease.

Print: no `@media print` rule; the transition is screen-only and printing produces only the active slide. For static export, screenshots of each slide preserve all atmospheric elements (cover decoration, dots, concentric circles are all CSS).

Interactive states: nav-buttons invert on hover (cobalt fill, cream icon); agenda items get a subtle `{colors.card-bg}` background on hover (200ms transition); the CTA lifts −2px on hover with the soft cobalt drop shadow (the only shadow in the system); bar fills animate from 0 to the data value with a 0.8s ease transition, most visible on slide entry.

## CJK & International Content

For Chinese (or other CJK) content, swap the Latin stack for an equivalent Chinese pairing and apply the universal adjustments. All recommended Chinese fonts load via CDN — no install required.

| Role | Latin (default) | Chinese counterpart |
|---|---|---|
| h1/h2/h3/h4-eyebrow/metric numerals/chart percentages | Space Grotesk 500–700 (negative tracking, uppercase on h4) | 思源黑体 Noto Sans SC 700 (0 tracking, no transform) |
| Body/metric description/list body | Inter 400 | 思源宋体 Noto Serif SC 400 |
| Mono/counter/tag pill/cite | Space Grotesk 500–600 (often uppercase) | 思源黑体 Noto Sans SC 500 (no transform) |

**Strategy A** — single CJK family per role with Latin glyph coverage built in: 思源黑体 Noto Sans SC for every Space Grotesk role (display, eyebrow, numerical, chrome), 思源宋体 Noto Serif SC for the Inter body role. Both ship Latin glyphs that read cleanly alongside Chinese. The serif body reinforces the consulting-grade editorial register — investor reports and McKinsey-style briefings often pair sans display with serif body in Chinese.

Loading, in the template `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500;600;700&family=Noto+Serif+SC:wght@400;500;700&display=swap" rel="stylesheet">
```

Universal CJK adjustments:

- **Line-height**: increase ~15–25% from the Latin spec — body 1.75–1.85 (from 1.6), display 1.2–1.3 (from 1.1). CJK characters are visually full and crowd vertically more than Latin.
- **Letter-spacing**: 0 on every CJK run. The −0.02em on h1–h3 overlaps CJK strokes; the +0.08em on h4 eyebrows reads gappy on square glyphs.
- **Text transform**: no `uppercase` on Chinese — CJK has no case. Remove it from the h4-eyebrow and cite tokens for CJK runs.
- **Punctuation**: full-width Chinese punctuation （，。：；！？「」（））.
- **No period on display headlines**: Chinese convention omits trailing 。 at display scale.
- **Space between CJK and Latin （盘古之白）**: an ASCII space between every Chinese character and adjacent Latin character or digit — `2024 Q3 业绩复盘`, not `2024Q3业绩复盘`.
- **One font per sentence**: 思源黑体/思源宋体 cover both CJK and Latin glyphs; don't let the browser fall back to Space Grotesk or Inter for ASCII mid-sentence.

Aesthetic notes: the identity — cream ground, cobalt accent, soft tinted cards, no shadows — does not depend on Latin typography and transfers cleanly. The h4-eyebrow loses its "uppercase + 0.08em tracked + cobalt" character in CJK, so **always pair the eyebrow with the cobalt accent-line above the headline**; the 60×4 rule does the chrome-recognition work tracked uppercase did in Latin. Keep the eyebrow's cobalt color and weight-600 contrast against muted-gray body. The cobalt discipline (`#1e2bfa` only accent, full opacity on numerals/CTAs, 20% on borders, 4% on card fills) transfers entirely. Numerical callouts remain Latin Arabic digits in Chinese consulting decks by convention （业绩 $24.3M, 同比 +18%), so the swap mostly affects labels and headlines; keep numerals in 思源黑体 weight 700.

Known CJK gaps:

- **No CDN Chinese face matches Space Grotesk's "trustworthy consulting" register exactly.** 思源黑体 reads more institutional, slightly less contemporary — more "official report," less "AI startup." Generally desirable for executive-briefing contexts in Chinese.
- **The h4-eyebrow signal weakens** without uppercase and tracking; adding `{components.accent-line}` above or below the eyebrow is the recommended compensation, or eyebrows blend into body weight contrast.
- **Body in 思源宋体 changes the register** from neutral-modern to editorial-serious — "premium consulting" becomes "policy paper," fitting state-owned enterprise or government audiences, slightly heavy for startup pitches. For startup contexts, swap body to 思源黑体 Noto Sans SC 400.

## Known Gaps

- **Space Grotesk and Inter load from Google Fonts** via preconnect + `<link>`, with no system fallbacks beyond `sans-serif`; where Google Fonts fail, the system collapses to system defaults and loses its character.
- **Directional change colors (`{colors.positive}`, `{colors.negative}`) are inline-only** — no token support for status fills, success/error badges, or alerts beyond these two inline text colors.
- **Single-accent discipline limits categorical color encoding.** Multi-series charts must distinguish through positioning or labeling; there is no answer for "4 categorical series in different colors." Intentional, but limits chart expressiveness.
- **Agenda-item hover** changes background to `{colors.card-bg}`; may not work as expected in static screen-share contexts.
- **Bar fills animate from 0 on entry**, only the active slide's bars visible; re-entering replays the animation, state is not preserved.
- **Progress bar reads as decorative on slide 1** (~10% on a 10-slide deck) and is not very informative until later; combine with the slide-counter for explicit position.
- **Slide transition translateX (40px)** is barely perceptible on very wide displays and may feel jarring on small ones.
- **Inter weights 300–600 are loaded, but body uses only 400** (500–600 appear in metric-label/stat-name/bar-label); loading 300 is technically wasteful.
- **Metric-change arrows use HTML entities (`&uarr;`, `&darr;`)**, which may render as small/inconsistent glyphs depending on system font; SVG or Unicode characters would standardize rendering.
- **Closing concentric circles are fixed 500px/360px** absolutely positioned; on very small viewports they may exceed bounds, on very large ones feel undersized.
- **Cover decoration uses clip-path**, widely but not universally supported; without it the panel renders as a full right-column rectangle.
