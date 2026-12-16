# Vellum — Detail

Companion to `~/workspace/custom-skills/frontend-slides/bold-template-pack/templates/vellum/design.md`. Holds source-template canvas/responsive/presenter/print behavior, CJK adaptation, and known gaps — material worth keeping but not worth reading on every build. The fixed 1920×1080 stage policy in the main document overrides the source responsive behavior below; treat `100vw`/`100vh`/`vw`/`vh`/`clamp()` values as design proportions to translate into stage coordinates, not live responsive rules.

## Source-Template Canvas, Responsive, and Presenter Behavior

The source canvas is `100vw × 100vh`, full viewport; each `.slide` flexes to fill the viewport exactly and slides sit side-by-side in a horizontal strip. Sizes use viewport-relative units (`vw`, `vh`), scaling fluidly between 1280×720 and 2560×1440 (target 1920×1080). There are no media queries and no fixed-pixel sizes except deck-chrome nav dots and the pin-annotation positioning offsets, which are pad-relative and scale with slide padding.

Scaling examples: display headline 11vw → ~211px at 1920px viewport, ~141px at 1280px; body 1.05vw → ~20px at 1920px, ~13px at 1280px.

Presenter behavior: the deck is JS-driven but slide transitions are zero-duration — slides navigate via the deck-stage's translateX and the user perceives instant cuts. There is no entrance animation; `[data-anim]` attributes have no associated keyframes because animation durations are 0. Nav dots and a slide counter sit fixed at the bottom of the viewport.

Print: there is no embedded print stylesheet. Static export depends on the deck container being unwound for sequential page rendering.

## CJK & International Content

### Recommended Chinese Pairing

| Role | Latin face (default) | Chinese face | Weight | Notes |
|---|---|---|---|---|
| Display / h1 / h2 / quote-text / stat-value | Cormorant Garamond italic 400 | 霞鹜文楷 LXGW WenKai (LXGW WenKai TC) | 400 | LXGW WenKai's hand-written kaiti warmth mirrors Cormorant's italic personality — the only CJK face on CDN that carries an italic-like personal register. |
| h3 | Cormorant Garamond italic 500 | 霞鹜文楷 LXGW WenKai | 400 | Single-weight kaiti; the h2→h3 step must come from size, not weight. |
| Quote-mark glyph (7vw, teal) | Cormorant Garamond italic 400 | LXGW WenKai 400 or `「`/`『` in NSC | 400 | Replace `"` with `「` (full-width corner bracket) at the same teal color. |
| Body / lead | DM Sans 400 | 思源宋体 / Noto Serif SC | 400 | Body switches sans→serif in CJK to preserve the literary register — DM Sans beside kaiti reads as a textbook in Chinese. |
| Pin-note / kicker / chrome label / list counter | Courier Prime 400–500 | Courier Prime + Noto Sans Mono CJK SC fallback | 400–500 | Pin-notes are usually Latin; Chinese falls back to Noto Sans Mono CJK SC. Teal preserved. |

### Mixed-Content Strategy

**Strategy C (literary):** keep the Latin face for English glyphs and let the CJK fallback in only when a Chinese character appears, via a stacked `font-family`. Replacing Cormorant italic with kaiti for every headline strips the italic-serif-against-periwinkle moment; letting Latin stay in Cormorant italic while Chinese drops into LXGW WenKai preserves both registers.

```css
font-family: 'Cormorant Garamond', 'LXGW WenKai TC', 'Noto Serif SC', Georgia, serif;  /* headlines */
font-family: 'DM Sans', 'Noto Serif SC', system-ui, sans-serif;                         /* body */
font-family: 'Courier Prime', 'Noto Sans Mono CJK SC', 'Courier New', monospace;        /* pin-note / chrome */
```

**Warning — baseline mismatch at display sizes.** Cormorant Garamond italic's optical center sits below LXGW WenKai's, especially at 11vw display and 7vw h1; in a phrase like `Vellum 羊皮纸` the Chinese floats slightly high against the italic Latin baseline. Mitigations: `font-feature-settings: "palt"` on the Chinese segment; wrap CJK in `<span lang="zh">` with `vertical-align: -0.05em` on display tokens (display, h1, h2, quote-text, stat-value) — the italic slope makes the mismatch more visible than in upright pairings, so the offset may need to be slightly larger. Pure-CJK headlines have no mismatch.

### Loading

Add to `<head>` (Google Fonts hosts LXGW WenKai TC, Noto Serif SC, and Courier Prime):

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;1,400;1,500&family=DM+Sans:wght@400;500&family=Courier+Prime:wght@400;700&family=LXGW+WenKai+TC&family=Noto+Serif+SC:wght@400;500;700&display=swap" rel="stylesheet">
```

LXGW WenKai TC is the Traditional Chinese cut on Google Fonts; it includes the full CJK Unified Ideographs range and renders Simplified Chinese cleanly. Noto Serif SC carries body text in Simplified Chinese with proper hinting. The Cormorant italic axis stays as-is for Latin.

### Universal CJK Adjustments

Apply on any element rendering Chinese content (scope via `:lang(zh)` or `<span lang="zh">`):

- **Line-height**: body 1.75–1.85 (bump from Vellum's 1.65); display 1.15–1.25 (looser than Latin 0.92–1.05 — CJK glyphs at 7–11vw need vertical breathing).
- **Letter-spacing**: 0 on CJK. Vellum's negative Latin tracking (-0.01 to -0.02em) causes CJK overlap; glyphs are pre-spaced.
- **Text-transform**: no uppercase on CJK (Vellum doesn't uppercase Latin either — italic serif is sentence case throughout).
- **Full-width punctuation**: `，。：；！？` not `,.:;!?`; Chinese quotes `「…」` or `『…』`, matching the teal quote-mark treatment.
- **No period on display headlines**: drop terminal `。`.
- **Pangu spacing (盘古之白)**: thin space between CJK and adjacent Latin/numerals — `使用 Claude`, `2024 年`.
- **One font per sentence**: don't mix LXGW WenKai and Noto Serif SC in one line; the metric jolt is especially visible in this sparse, centered layout.

### Aesthetic Notes and Substitutions

LXGW WenKai's hand-written warmth is closely related to Cormorant italic's intimate voice; at 7–11vw in chartreuse-yellow on periwinkle it reads as handwritten chartreuse on a gallery wall. The `<em>` mechanism (italic → upright roman 600 in `{colors.emphasis-yellow}`) does not translate — LXGW WenKai has no italic/roman pair — so CJK emphasis is **NSC 700 in `{colors.emphasis-yellow}`**: heavier weight plus brighter color gives the same "this is the moment" signal, and the emphasis weight must differ visibly from kaiti regular.

The pin-annotation works unmodified in mixed-script decks. For pure-Chinese pin-notes, Noto Sans Mono CJK SC preserves mono spacing but loses the typewriter character; consider keeping pin-notes in Latin (dates, slide counters, studio names) even on Chinese decks — conventional in Chinese gallery exhibition design. Numbered lists keep Courier Prime numerals (`01.` `02.` `03.`), not Chinese numerals (`一、` `二、`), with teal color and 2em column unchanged.

### Known CJK Gaps

- LXGW WenKai is single-weight (regular): h3 (500 italic) cannot step up in weight; hierarchy comes from size alone (h2 4vw → h3 2.4vw). For stronger sub-headline emphasis, consider NSC 500 as an h3 alternate.
- No italic axis: the italic-as-default convention is impossible in CJK; upright kaiti's "handwritten warmth" is the closest analogue and the largest aesthetic loss.
- LXGW WenKai TC may render a small number of characters with Traditional forms (e.g., 設 instead of 设). For pure Simplified decks, prefer `Noto Serif SC` as primary CJK face and reserve LXGW WenKai for accent moments (cover, chapter titles).
- Baseline mismatch is more pronounced in italic-Latin + upright-CJK pairings; per-deck tuning is required for mixed-script covers.

## Known Gaps

- The three families load from Google Fonts. Fallbacks: Georgia (italic serif), system-ui (sans), Courier New (mono). Without Cormorant italic the system loses much of its character; Georgia italic substitutes acceptably with different proportions.
- Chinese fallbacks (Noto Serif SC, Noto Sans SC) are wired into the stacks, but Noto Serif SC has no true italic — Chinese italic headlines fall back to upright, losing the defining italic moment (see CJK pairing above for the LXGW WenKai route).
- The `.light` class is preserved for backwards compatibility but renders identically to `.dark` (both navy field); `.light` aliases (`--c-bg-light`, `--c-fg-light`) point at the dark tokens.
- Animation durations are 0 by design; keyframes and `[data-anim]` infrastructure exist in the engine but are no-ops. Re-enabling motion requires changing `--dur-slide` and `--dur-enter` in the token block.
- Pin-annotation positioning uses `bottom: calc(var(--pad-y) * 0.9)`, just inside the pad-y boundary; at very small viewports the pin-note may approach the slide edge.
- Compare panels use two near-identical navy shades (`{colors.navy-deep}`, `{colors.navy-mid}`); at low-contrast displays or in heavy ambient light the split may be hard to perceive.
- Teal (`{colors.teal}` — #3A7878) is desaturated and may read as muted blue rather than teal on some displays.
- No light theme, inversion, or alternate surface: a "reset" slide in a different background either accepts the monochromatic limitation or steps outside the design system.
