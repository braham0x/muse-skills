# Pin & Paper — Detail

Companion to `bold-template-pack/templates/pin-and-paper/design.md`. Open this for CJK content, the full decorative-element catalog, source-template presenter/print behavior, or known implementation gaps. The main document's fixed 1920×1080 stage policy overrides the source behavior below.

## Decorative Elements (beyond the main document's specs)

Component dimensions and fills are in the main document's frontmatter; this catalog adds placement and use.

- **Pin illustration** — hand-drawn safety-pin SVG, closed (`#pin`) and open (`#pin-open`) variants, `currentColor`, always rotated off-axis. Appears overlapping card top edges, as decorative overlays on the cover, as oversized accents on section dividers (up to 640px wide), and pinned to agenda rows. Wherever a pin appears, the page reads as a pinned document.
- **Stamp** — cinnabar-red rotated rubber-stamp tag for status marks (CONFIDENTIAL, RECEIVED). One of only two roles where red is used.
- **Scribble** — Caveat hand-script block, often rotated -1.5° to -3°, for marginal notes and "me" voice annotations; may include `.underline` spans (2px solid ink) for handwritten emphasis.
- **Pinned card** — the universal card pattern; often carries a pin overlapping its top edge. Three alternate fills (cream, paper-2, paper-extra) break up adjacent same-tone cards.
- **Top chrome lockup** — brand text with the inline `#mark` SVG glyph (circle on the right, arrow shaft pointing left); the glyph is part of the brand identity.
- **Dashed border separators** — `1.5px dashed rgba(31,58,138,.45)` between agenda rows, CTA steps, and above source notes inside cards; the "graph-paper line break" feel.
- **Caveat pills** (`pill-yes`, `pill-part`) — hand-script letterforms (Caveat 28px) inside a rounded 999px pill; the mismatch between UI shape and handwritten text is intentional.
- **Process / CTA script numerals** — Caveat 60–70px ordinals; ordering feels hand-counted, not algorithmic.
- **Oversized script quote-mark** — Caveat at 360px as the opening glyph on the quote slide; at that size it functions as composition, not punctuation.

## Source-Template Behavior

The `<deck-stage>` web component (loaded via `deck-stage.js`) handles navigation and presenter chrome: keyboard, touch, and mouse-wheel navigation are handled by the stage component.

Print export depends on the deck-stage component's print handling. The fractal-noise grain overlay may not render in all PDF exports — test before assuming texture transfers.

## CJK & International Content

### Recommended Chinese Pairing

| Role | Latin face | Chinese face | Weight |
|---|---|---|---|
| Display / headline (Space Grotesk 700) | Space Grotesk | 龙藏体 Long Cang | 400 (only weight available) |
| Body (Space Grotesk 400) | Space Grotesk | 霞鹜文楷 LXGW WenKai | 400 |
| Handwritten / scribble (Caveat) | Caveat | 龙藏体 Long Cang | 400 |
| Label / mono (DM Mono UPPERCASE tracked) | DM Mono | 霞鹜文楷 LXGW WenKai | 400 (do not force monospace on CJK) |

### Mixed-Content Strategy

Strategy A — extend each token's `fontFamily` to include the Chinese face after the Latin face. Space Grotesk display tokens become `"Space Grotesk, Long Cang, Helvetica Neue, Arial, sans-serif"`; Space Grotesk body tokens become `"Space Grotesk, LXGW WenKai, Helvetica Neue, Arial, sans-serif"`; Caveat tokens become `"Caveat, Long Cang, cursive"`. Latin glyphs render in the original face; CJK falls through automatically.

### Loading

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Caveat:wght@500;600;700&family=DM+Mono:wght@400;500&family=Long+Cang&display=swap" rel="stylesheet">
<link href="https://cdn.jsdelivr.net/npm/cn-fontsource-lxgw-wen-kai-regular/font.css" rel="stylesheet">
```

### Universal CJK Adjustments

- Line-height: body 1.75–1.85, display 1.15–1.25
- Letter-spacing: 0 on CJK
- Text-transform: no uppercase on CJK
- Full-width punctuation （，。：；！？「」（））
- No period on display headlines (Chinese typography convention)
- Pangu spacing 盘古之白 (space between CJK and Latin: `使用 Claude` not `使用Claude`)
- One font per sentence

### Aesthetic Notes for This System

Pin & Paper is the strongest fit for Chinese in this entire library. The yellow legal-pad surface, the cobalt ink, the safety-pin illustrations, and the field-notebook register all translate naturally into Chinese — the system reads as a 笔记本 / 手账 page in either script.

**龙藏体 Long Cang** is a hard-pen handwritten Chinese face — the brushless, ballpoint-on-paper equivalent of Chinese handwriting, and the perfect Chinese substitute for the Space Grotesk + Caveat dual-role headline-and-scribble voices. Long Cang at large sizes (96–168px) reads as a confident handwritten field-note headline. Use it for both display headlines and the Caveat-equivalent scribble layer; layering two visually distinct hand-script faces in pure Chinese is unnecessary.

**霞鹜文楷 LXGW WenKai** is a kaishu-derived body face designed for screen reading — it carries the warmth and slight irregularity of handwritten 楷书 but stays legible at body sizes (18–22px). Set every Chinese body paragraph in LXGW WenKai 400.

The pin illustrations, the rotated red stamp, and the cream cards with hard ink offset shadows all transfer unchanged. The Caveat pill (handwritten letters inside a rounded pill) translates to Long Cang inside the same pill shape and reads as charmingly hand-counted in Chinese.

The system's most recognizable rhythm (printed headline + printed body + handwritten margin note) becomes (Long Cang headline + LXGW WenKai body + Long Cang margin note in a slightly different size). The voice distinction in pure Chinese comes from size, rotation, and color rather than face swap — Long Cang at 38px rotated -3° in the margin reads clearly as "marginal annotation" against Long Cang at 96px upright in the headline.

DM Mono uppercase tracked labels do not transfer to CJK. Chinese metadata in the top chrome should use LXGW WenKai 400 mixed case with letter-spacing 0. Pure Latin metadata (date strings, source URLs) stays in DM Mono.

### Known CJK Gap

Long Cang and LXGW WenKai are visually adjacent — both carry handwritten kaishu DNA. The three-voice editorial pairing (print / handwritten / archival) collapses into a two-voice pairing in pure Chinese (handwritten-display / handwritten-body / archival-Latin-only). This is not a bug — pure-Chinese decks in Pin & Paper read as more uniformly hand-touched than their Latin counterparts, which is actually closer to the field-notebook aesthetic the system aims for.

## Known Gaps

- The system depends on a `<deck-stage>` web component loaded via `deck-stage.js`. Without it, the 1920×1080 canvas will not scale and slides will render at native pixel size.
- The pin illustrations are embedded as inline SVG symbol definitions at the top of the document. New slides that need pin illustrations must reference them via `<use href="#pin">` or `<use href="#pin-open">` — and the symbol definitions must be present in the document.
- The fractal-noise grain overlay uses a data-URI SVG with `feTurbulence`. Some browsers (especially older Safari versions) may render the noise inconsistently or skip it during PDF export.
- The Caveat font carries hand-script ligatures and may render inconsistently between operating systems. Default fallback is `cursive`, which varies wildly across systems.
- The pill-yes component uses Caveat letterforms inside a rounded pill shape — intentionally unusual, but may read as a UI bug to viewers unfamiliar with the system.
- The bar chart and line chart components use SVG with manually positioned points. There is no data-binding layer.
- The hand-drawn pin SVG is a fixed-path illustration. Re-coloring works via `currentColor`, but the pin proportions cannot be adjusted without editing the SVG path data.
