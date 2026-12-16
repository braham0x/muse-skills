# 8-Bit Orbit — Detail

Companion to `bold-template-pack/templates/8-bit-orbit/design.md`. Open this for CJK content, source-template behavior, decorative modules beyond the core components, or known implementation gaps. The main document's fixed 1920×1080 stage policy overrides the source responsive behavior below.

## Decorative Modules

- **Pixel face** — 120×120 grouping of square facial features (cyan eyes, pink mouth) as absolutely positioned divs inside a navy avatar zone; friendly mascot and system-signature module. Anatomy is pixels, not curves: square eyes, rectangular mouth.
- **Tier card** — white rectangle, `6px 6px 0 rgba(15, 27, 61, 0.15)` offset shadow. Featured tier: deep-navy fill, `8px 8px 0 #F4D03F` shadow, `-12px` translateY lift. Tier features use a `+` ::before glyph in cyan instead of standard bullets.
- **Pixel landscape** — row of variable-height navy mountains at the bottom of CTA-class surfaces, opacity 0.3; pure decoration suggesting an arcade horizon. JS-generated from a hardcoded heights array `[30, 50, 70, ...]`; width varies per mountain as `60 + (i % 3) * 20px`. Replacing it means editing the JS heights array.

## Source-Template Behavior

The source template is viewport-fluid; in `frontend-slides` output these values are design proportions to translate into 1920×1080 stage coordinates, not live responsive rules.

- Canvas `100vw × 100vh` per slide, stacked vertically in a `slides-container`, navigated by `transform: translateY(...)`; one slide in the viewport at a time; 800ms transition, cubic-bezier `(0.22, 1, 0.36, 1)`.
- No hard breakpoints for the deck; font sizes, padding, and gaps interpolate via `vw`/`vh` and `clamp()`: hero 48→128px, stat numerals 32→56px, body 14.4→18.4px.
- The 4px pixel unit, 40px grid, 4px scanline stripe, and corner-bracket dimensions are fixed and do not scale, so at larger viewports the pixel chrome reads proportionally finer — intentional.
- Component breakpoints: `max-width: 1024px` feature grid 4→2 columns and two-column splits stack; `max-width: 900px` feature grid collapses further and the hbar chart label column shrinks; `max-width: 500px` feature grid single column, stats grid stacks.

### Presenter Behavior

- Advance: `ArrowDown`, `ArrowRight`, or `Space`. Reverse: `ArrowUp` or `ArrowLeft`. `Home` first slide, `End` last.
- Vertical touch swipe advances/reverses with a 50px threshold.
- Mouse wheel advances/reverses with an 800ms debounce lock.
- Chart bars and stat counters animate in on slide entry with `setTimeout` staggers of 100–150ms between items; on exit they reset to 0 so re-entry replays.
- `prefers-reduced-motion` disables transitions and the starfield/particle twinkle keyframes. Atmospheric overlays (scanlines, grain, vignette) are not animated and stay on.
- No `@media print` rule: screen-first, printing produces only the active slide. For static export, screenshots preserve the CSS-rendered scanlines and grain.

## CJK & International Content

For Chinese (or other CJK) content, swap the Latin stack for an equivalent Chinese pairing; all recommended fonts load via CDN, no install required.

| Role | Latin (default) | Chinese counterpart |
|---|---|---|
| Display / hero / stat numerals | Tektur 700–900 | 思源黑体 Noto Sans SC 900 |
| Body / hero tagline / quote body | Chakra Petch 400–500 | 思源黑体 Noto Sans SC 400 |
| HUD labels / badges / chart values / counter | Space Mono 400–700 (uppercase + wide tracking) | 思源黑体 Noto Sans SC 500 (no transform, no tracking) |

**Strategy A — single CJK family.** Set every text element to `font-family: 'Noto Sans SC', sans-serif`. 思源黑体 ships Latin glyphs that read cleanly beside Chinese, so `使用 Tektur 字体` renders in one face instead of switching mid-word. Collapsing the three Latin voices to one CJK face is the right tradeoff — none of the three has a credible Chinese counterpart — and hierarchy still works through weight (900 / 700 / 500 / 400) plus the signature shadow stacks.

Loading, in the template `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500;700;900&display=swap" rel="stylesheet">
```

### Universal CJK Adjustments

- **Line-height**: up ~15–25% from Latin — body 1.75–1.85 (from 1.7–1.8), display 1.15–1.25 (from 1.05–1.15). Square, visually full glyphs crowd vertically.
- **Letter-spacing**: 0 on every CJK run. Tektur's +0.04em and Space Mono's 0.1–0.3em tracking look broken on evenly spaced square glyphs.
- **Text transform**: no `uppercase` on Chinese — CJK has no case. Remove it from every label run.
- **Punctuation**: full-width Chinese punctuation （，。：；！？「」（））.
- **No period on display headlines**: convention omits trailing 。 at display scale.
- **Space between CJK and Latin (盘古之白)**: ASCII space between Chinese and adjacent Latin/digits — `8 位赛博 / 1989 模式`, not `8位赛博/1989模式`.
- **One font per sentence**: let 思源黑体 handle mixed sentences; don't let the browser fall back to Tektur or Space Mono mid-sentence for ASCII.

### Aesthetic Notes

A CJK build cannot preserve the three-face contrast (Tektur display / Chakra Petch body / Space Mono HUD), so lean harder on the non-typographic signatures: the stacked text-shadow (yellow +4/+4, navy +8/+8) still works on 思源黑体 900 and carries the arcade voice when the face is generic. Keep every atmospheric overlay — scanlines, grain, CRT vignette, starfields, grid wallpaper — they do more identity work here than in the Latin original.

The label pill (navy fill, neon-yellow text, 0.2em tracking, uppercase) translates poorly: render Chinese pills in 思源黑体 500, 0 tracking, no transform, slightly tighter 10–11px (vs 12px) to keep the compact silhouette. The colored pill background and corner-bracket framing carry recognition.

### Known CJK Gaps

- **No CDN-loadable Chinese pixel font.** Tektur's semi-pixel character has no legible Chinese equivalent on Google Fonts or major CDNs; 思源黑体 900 gives heft but loses the pixel-grid signal. Overlays and pixel-bevel shadows must carry the arcade voice alone.
- **No CDN Chinese monospace for HUD labels.** Space Mono's readout voice (monospace rhythm + uppercase + tracking) does not transfer; lean on navy fill + neon text + brackets for chrome.

## Known Gaps

- **Fonts are Google Fonts** (Tektur, Chakra Petch, Space Mono) via preconnect + `<link>`, with no fallback beyond `cursive` / `sans-serif` / `monospace`. Where Google Fonts fail (offline, restricted networks), the aesthetic collapses to system defaults.
- **Starfield and pixel particles are JS-generated**: inline JS creates a fixed count of absolutely positioned divs with random positions and animation delays. Keyframes are in CSS, but elements exist only if the JS runs.
- **Charts are hardcoded**: bar heights, hbar widths, and stat counter targets live in `data-*` attributes, animated by `setTimeout` staggers keyed to slide-index matching. No data-binding layer; a new chart means copying the HTML pattern and updating the JS matcher.
- **CRT vignette is a fixed dark-navy radial gradient**; adjusting it means editing gradient stops — no tokenized intensity.
- **Cursor is `crosshair` deck-wide**, which may conflict with text-selection expectations when embedded.
- **Nav hint reads `USE KEYS ↑ ↓`** even though wheel and touch are wired up; no hint covers those fallbacks.
- **Slide counter is fixed `NN / NN` zero-padded**; decks over 99 slides render with a layout-shifting counter.
- **Corner brackets are fixed 24×24, 4px stroke**, and do not scale with viewport; on very large or small viewports they may feel proportionally off.
