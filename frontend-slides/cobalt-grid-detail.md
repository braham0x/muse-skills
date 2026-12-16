# Cobalt Grid — Detail

Companion to `~/workspace/custom-skills/frontend-slides/bold-template-pack/templates/cobalt-grid/design.md`. Holds source-template responsive/presenter/print behavior, CJK adaptation, and known gaps — material worth keeping but not worth reading on every build. The fixed 1920×1080 stage policy in the main document overrides the source responsive behavior below; treat `100vw`/`100vh`/`vw`/`vh`/`clamp()` values as design proportions to translate into stage coordinates, not live responsive rules.

## Source-Template Responsive, Presenter, and Print Behavior

The source is a viewport-fluid presentation system using `clamp()` and viewport-relative units throughout, with no explicit responsive breakpoints — every dimension scales between a min and max. Canvas is `100vw × 100vh` with hidden overflow; each `.slide` is absolutely positioned to fill the viewport, one carrying `.active` (opacity 1, pointer-events auto), cross-fading in 280ms. A `.stage` wrapper inside `.deck` (`position: fixed; inset: 0`) provides the cream background and the permanent `::before` graph-paper grid.

Scaling ranges: display-hero ~100px at minimum viewport to ~200px at maximum; body 14–15px (deliberately narrow, stays compact); graph-paper grid 28px cells (smaller viewports) to 44px (larger), roughly 50–80 cells across the slide width; edge insets 36–80px. The 1.5px hairlines and 1px row dividers are fixed and do not scale.

Presenter behavior: navigation is JS-driven (`.deck` / `.slide.active` pattern); typical keyboard arrow / spacebar conventions apply. The nav hint at bottom-left displays interaction guidance in mono cobalt at 40% opacity.

Print/export is not explicitly handled. Each slide is a `100vw × 100vh` block; export workflows should snapshot each slide at 1920×1080. The grid and hairline overlays render correctly in PDF capture (no blend modes or filters).

## CJK & International Content

### Recommended Chinese Pairing

| Role | Latin font | Recommended Chinese pairing | Source |
|---|---|---|---|
| Display / Headline (Newsreader 400) | Newsreader | 思源宋体 Noto Serif SC 700 | Google Fonts |
| Body / Label (Hanken Grotesk 400–600) | Hanken Grotesk | 思源宋体 Noto Serif SC 400 | Google Fonts |
| Chrome / Mono (DM Mono) | DM Mono | DM Mono (Latin/digit only — keep mono chrome in Latin) | Google Fonts |

### Mixed-Content Strategy

Use **Strategy A — single-font-stack with fallback**: declare Noto Serif SC *after* the Latin font in the same `font-family` stack so Latin glyphs render in Newsreader / Hanken Grotesk and CJK glyphs fall through to NSC automatically. Mono chrome stays Latin/digit-only — page numbers, ticks, and vertical-stack tags need no CJK fallback (DM Mono has no CJK glyphs by design).

### Loading

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Newsreader:ital,opsz,wght@0,6..72,400..500;1,6..72,400..500&family=Hanken+Grotesk:wght@400..700&family=DM+Mono:wght@400..500&family=Noto+Serif+SC:wght@400;700&display=swap" rel="stylesheet">
```

```css
:root {
  --font-display: "Newsreader", "Noto Serif SC", Georgia, serif;
  --font-body: "Hanken Grotesk", "Noto Serif SC", sans-serif;
  --font-mono: "DM Mono", ui-monospace, monospace;
}
/* Headlines use Noto Serif SC 700; body uses Noto Serif SC 400. */
```

### Universal CJK Adjustments

- **Line-height**: bump CJK body line-height to ~1.7 (from 1.5) — Hanzi need more vertical breathing than Latin lowercase.
- **Letter-spacing**: zero out `letter-spacing` on Hanzi runs (the 0.16em+ Hanken caps tracking shatters Hanzi cadence). Keep tight tracking only on Latin spans.
- **Text-transform**: drop `text-transform: uppercase` on any micro/label/kicker when content is Hanzi — Chinese has no case; forcing uppercase does nothing for Hanzi but breaks mixed Latin acronyms inside.
- **Punctuation**: Chinese full-width punctuation (，。：；「」) for Chinese sentences, half-width (`,.:;""`) for Latin. Never mix half-width punctuation into a Chinese sentence.
- **No period on headlines**: Chinese headline convention omits the terminal 。 — strip it from display strings.
- **Pangu spacing**: insert a thin space (or a regular space) between adjacent Hanzi and Latin/digit runs (e.g. `2026 年`, `AI 产品`).
- **One font per sentence**: don't switch CJK families mid-sentence; pick a single weight of Noto Serif SC for a given text run, never two inside one phrase.

### Aesthetic Notes

Noto Serif SC (思源宋体) is the natural Hanzi partner for Newsreader — both quiet literary serifs with thin-thick modulation that holds at very large display sizes (up to 18vh / 240px on the vbig-numeral). The cobalt-on-cream two-color rule absorbs Chinese without negotiation because there's only one ink color to assign. NSC 700 carries display moments where Newsreader 400 would have at 100–200px; NSC 400 carries body and labels. The DM Mono chrome layer (page numbers, vertical-stack tags, ticks) intentionally stays Latin/digit-only — `编号 001` is rendered as Latin "001" in DM Mono with the Hanzi prefix in Hanken/NSC, preserving the mono catalogue chrome's "technical spec" voice. The graph-paper grid, pixel-glitch column, and QR-block decoration are content-agnostic and read identically in any language. Vertical-stack labels (`writing-mode: vertical-rl`) work for Hanzi too — Chinese is the original vertical script — but mixing Latin and Hanzi in the same vertical run rotates the Hanzi upright while keeping Latin rotated 90°; isolate runs by language.

### Known CJK Gap

Noto Serif SC has no italic axis (Chinese type historically has no italic), so the manifesto layout's italic-Newsreader-with-`.roman`-flip emphasis collapses when content is Hanzi. Substitute a weight contrast (NSC 700 vs NSC 400) or a faint-cobalt tone (`{colors.ink-faint}`) to recover the emphasis register. Newsreader's optical-size axis (6..72) has no NSC equivalent — the literary "small caption" optical refinement is unavailable for Hanzi, but at NSC's quality this is rarely noticeable.

## Known Gaps

- The pixel-glitch column is inline SVG hand-authored per usage; there is no generative component — adjusting the stair-step pattern means editing the SVG markup directly.
- The QR-block 8×8 cell pattern is hand-authored per usage (`.on` cells placed manually); there is no QR-code generation logic.
- Pixel-stack bar chart cell counts are hardcoded in markup; no data-binding layer translates numeric values to cell-on counts.
- The vertical-stack label column uses `writing-mode: vertical-rl`; it works in modern browsers, but mixed Latin/CJK rendering in this orientation may vary across engines.
- The manifesto's italic-with-`.roman`-flip pattern (italic Newsreader body, inline non-italic `.roman` spans for emphasis) is the inverse of typical italic emphasis; the rule lives in manifesto-specific CSS and is not generalized.
- The 1.5px paper-color outset on the QR-block is a `box-shadow` used as an anti-shadow (extends the paper fill outward to clear the grid behind the QR cells). It is the only `box-shadow` in the system and must not be repurposed for elevation.
- The colophon's pixel-glitch column anchors to the left edge (mirroring the cover); other slides anchor right — directionality is per-slide and should be considered when authoring new declarative layouts.
- The graph-paper grid cell size scales 28–44px via `clamp`; at extreme aspect ratios the grid count across the slide width may feel uneven.
- Three Google Fonts families (Newsreader, Hanken Grotesk, DM Mono) load with multiple weights; initial render requires successful font load to avoid Georgia/Helvetica fallback shifting the visual rhythm.
