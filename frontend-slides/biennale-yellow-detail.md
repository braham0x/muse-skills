# Biennale Yellow — Detail

Companion to `~/workspace/custom-skills/frontend-slides/bold-template-pack/templates/biennale-yellow/design.md`. Open this file when the deck uses Chinese or other CJK content, when wiring presenter/print behavior, or when a build hits one of the known gaps below. The main design doc holds the palette, type tokens, components, and rules needed for an ordinary Latin-script deck.

## CJK & International Content

Swap the Latin typeface stack for an equivalent Chinese pairing and apply the universal CJK adjustments. All recommended Chinese fonts load via CDN — no install required.

### Recommended Chinese Pairing

| Role | Latin (default) | Chinese counterpart |
|---|---|---|
| Display / numerals / headlines / date rail | Instrument Serif 400 | 得意黑 Smiley Sans (oblique) — display moments; 思源宋体 Noto Serif SC 400 as fallback for long-form serif headlines |
| Body / lede / micro-label | Archivo 400–600 | 思源宋体 Noto Serif SC 400 for body; 思源黑体 Noto Sans SC 600 for micro-labels |
| Mono data / dates / page numbers | JetBrains Mono 400 | 思源黑体 Noto Sans SC 500 with tabular-feeling alignment — see Known CJK Gap below |

**Strategy A** — single CJK family per role, with Latin glyphs handled by the same CJK family. Both 思源宋体 and 思源黑体 ship Latin glyphs that read cleanly alongside Chinese characters, so a mixed sentence renders in a consistent face. 得意黑 is used surgically — only on the biggest display moments where its slight oblique slant matches the Italian-poster register Instrument Serif provides in the Latin original. For everything else (body, micro-label, mono), Noto Serif SC / Noto Sans SC carries both scripts.

### Loading

Add to the template's `<head>`:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500;600;700&family=Noto+Serif+SC:wght@400;500;700;900&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/cn-fontsource-smiley-sans-oblique/font.min.css">
```

After loading, reference 得意黑 as `font-family: 'Smiley Sans Oblique', 'Noto Serif SC', serif` on the display tokens that should carry the strongest poster register.

### Universal CJK Adjustments

- **Line-height**: increase by ~15–25% from the Latin spec. Body 1.75–1.85 (up from 1.5–1.55), display 1.05–1.15 (up from the very tight 0.84–0.96 used on Instrument Serif). The Latin display tokens use line-height as low as 0.84 — at that compression, CJK characters collide vertically. Open display to a minimum of 1.0 for Chinese, and 1.15+ on multi-line headlines.
- **Letter-spacing**: set to 0 on every CJK run. The Latin display tokens use negative tracking from −0.005em down to −0.04em; on square CJK glyphs this overlaps strokes and reads as broken. Micro-labels at 0.16–0.32em wide tracking also drop to 0.
- **Text transform**: don't apply `uppercase` to Chinese text — CJK has no case. Remove it for CJK runs.
- **Punctuation**: use full-width Chinese punctuation （，。：；！？「」（））. Replace the en-dash separator in date ranges with a Chinese 至 or full-width 「—」 hyphen.
- **No period on display headlines**: Chinese typography convention omits trailing 。 on display-scale headlines.
- **Space between CJK and Latin (盘古之白)**: insert an ASCII space between every Chinese character and adjacent Latin character or digit. Write `2024 春季双年展` not `2024春季双年展`.
- **One font per sentence**: 思源宋体 covers both CJK and Latin glyphs in a unified serif style — let it handle mixed editorial sentences. Don't let the browser font-switch to Archivo mid-paragraph.

### Aesthetic Notes for This System

The editorial identity rests on Instrument Serif's high-contrast, tall-ascender personality — a face that signals "art biennale catalogue" and "slow literary quarterly". The closest Chinese equivalent for register is **思源宋体 Noto Serif SC** for body and editorial display, with **得意黑 Smiley Sans Oblique** reserved for the poster-scale display moments where Instrument Serif at 120–240px does the heaviest identity work in the Latin original. 得意黑's slight italic tilt and slab character matches the Italian-exhibition-poster register; pure Noto Serif SC at jumbo numerals reads as restrained academic Chinese rather than biennale-loud.

The "single text color, single accent" discipline transfers cleanly to CJK — ink-on-paper, sun-bloom atmosphere, hairline rules, no shadows. The micro-label treatment (Archivo weight 600, uppercase, 0.16–0.32em tracking) is the system's most fragile element when translated: CJK micro-labels lose both the uppercase signal and the wide tracking. Compensate by setting Chinese micro-labels in 思源黑体 weight 600 at 0 tracking with the **slightly heavier weight contrast** (drop body to weight 400 of 思源宋体, keep labels at 600 of 思源黑体) and by **always pairing the label with a hairline-soft rule beneath** — the rule does the chrome-recognition work the wide-tracked uppercase did in Latin.

### Known CJK Gap

- **No CDN-loadable Chinese monospace face for tabular data.** JetBrains Mono's role (calendar ledger dates, chart year/value labels, page numbers) depends on monospaced figure rhythm that CJK doesn't provide. 思源黑体 at weight 500 with `font-feature-settings: "tnum"` gives tabular Latin digits but Chinese characters remain proportional. For ledger rows where alignment is structural, keep the date and value columns in Latin digits (Arabic numerals + Latin date abbreviations) and use 思源黑体 only for the title/venue cells.
- **Instrument Serif italic has no direct Chinese counterpart.** The italic display token (manifesto-scale quote body) loses its slow-reading personality entirely in CJK. Use 思源宋体 400 with looser line-height (1.4) and slightly larger size to compensate; consider 「」 quotation framing to signal "this is a quoted passage".
- **得意黑 may not load on restricted networks.** The cn-fontsource CDN is reliable in mainland China but less proven internationally. Always include `'Noto Serif SC', serif` in the stack as fallback so display headlines remain editorial even when 得意黑 fails.

## Source-Template Behavior (Presenter, Print, Mobile)

The source template was viewport-fluid (`100vw × 100vh`, no breakpoints, every size a `clamp()` with vw/vh terms, display type scaling by the shorter axis via `min(vw, vh)`). Under the fixed-stage policy in the main doc, treat those values as proportions for the 1920×1080 stage, not live responsive rules. The behaviors below still apply to the generated deck:

- **Presenter**: slides advance via `ArrowRight`, `PageDown`, or `Space`; reverse via `ArrowLeft` or `PageUp`; `Home` jumps to first slide, `End` to last. Horizontal touch swipe with a 40px threshold advances/reverses. Slides are absolutely positioned, one `.active` at a time, crossfading at 280ms ease via `opacity` toggle; only the active slide is `pointer-events: auto`.
- **Print**: no `@media print` rule; the crossfade is screen-only. For static export, capture each slide individually via screenshot — the radial blooms are pure CSS gradients, not assets, so they preserve exactly.
- **Mobile**: the source design is landscape-first and functional but not optimized for sub-768px portrait — its `min(vw, vh)` display clamps shrink type to fit narrow widths, and the strand and ledger rows' fixed-px first columns (56px, 92px) feel tight. In fixed-stage output the whole 1920×1080 stage scales down instead of reflowing.

## Known Gaps

- **Instrument Serif, Archivo, and JetBrains Mono load from Google Fonts** via preconnect + `<link>`. Fallbacks (`Georgia`, `Helvetica Neue`, `ui-monospace`) are defined but render very differently — where Google Fonts fail, the system collapses to generic editorial defaults and loses its identity.
- **The Instrument Serif italic axis is loaded** but used only for the manifesto-scale quote treatment. Other italic moments (an `<em>` inside a body paragraph) will not stylistically signal the same as the dedicated italic display.
- **No chart engine** — the data slide uses inline `style="width: XX%"` on bar divs. Dynamic charts require computing widths in JS or templating markup server-side.
- **Block-tile underprint uses hardcoded grid positions** (`grid-column: 1 / 3; grid-row: 6 / 9;`) per tile, tuned per surface; there is no parametric tile placement system.
- **Vertical rail-label uses a rotated transform** that can produce subtle subpixel rendering artifacts on some browsers. It is decorative; if rendering looks off, drop it.
- **No slide indicator beyond the pagenum** — no dot-rails, progress bar, or thumbnail bar. The pagenum text is the only positional cue.
- **Crossfade doesn't degrade to a print/static state** — PDF export requires manual screenshot per surface.
- **Footer-band columns use fractional widths** tuned to demo content (cover `1.1fr 1fr 1.4fr 2fr`, colophon `1.2fr 1.1fr 1fr 1.4fr`); adjust if footer cells carry significantly different text length.
- **Font loading requests the `ital` axis only for Instrument Serif**, only `wght` axes for Archivo and JetBrains Mono. Italic body or italic mono moments require updating the font-loading request.
