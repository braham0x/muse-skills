# Grove — Detail

Companion to `~/workspace/custom-skills/frontend-slides/bold-template-pack/templates/grove/design.md`. Open this file when the deck uses Chinese or other CJK content, when wiring presenter/print behavior, or when a build hits one of the known gaps below. The main design doc holds the palette, type tokens, components, and rules needed for an ordinary Latin-script deck, including the fixed 1920×1080 stage policy that overrides the source-template responsive behavior recorded here.

## Source-Template Responsive, Presenter, and Print Behavior

Source history only: the main doc's fixed-stage policy overrides this for `frontend-slides` generation — a fixed 1920×1080 stage scaled uniformly, letterboxed or pillarboxed, never reflowed for mobile. The original template was viewport-fluid: each `.slide` was `100vw × 100vh` with `padding: {spacing.pad-y} {spacing.pad-x}` (6.5vh / 8vw), slides side-by-side in a horizontal `#deck` flex strip translating via `transform: translateX(-N * 100vw)` at `{motion.dur-slide}` / `{motion.ease-slide}` (0.9s, `cubic-bezier(0.77, 0, 0.175, 1)`). Only one slide is `is-active` at a time; non-active slides hold `[data-anim]` content at `opacity: 0` until the active class triggers the entrance animations. Treat the vw/vh values as design proportions to translate into 1920×1080 stage coordinates, not as live responsive rules.

### Scaling Behavior

- Display headline scales linearly with viewport width (10vw → 192px at 1920, 128px at 1280); the same composition rendered at 1280×720, 1920×1080, and 2560×1440 without breakpoints.
- Body text scales similarly (1.05vw → 20.16px at 1920, 13.44px at 1280), except list-slide body, where the `max(1.4vw, 17px)` floor prevents unreadable text on smaller viewports.
- Padding, gaps, and the grove-num watermark all scale proportionally with vw/vh.
- The 1px hairline borders are fixed-pixel and do not scale, so at larger viewports they appear proportionally finer. This is by design.

### Presenter Behavior

- Advance: right/down arrow, space, or page-down. Reverse: left/up arrow or page-up (handled by the deck JavaScript).
- Bottom nav-dots reflect current slide position; clicking a dot jumps to that slide.
- The fixed slide-counter (`#slide-counter`) is disabled — the slide-foot bar already shows "NN / TT", so the fixed counter was a duplicate.

### Animation Transforms

The `[data-anim]` + `[data-delay]` system (delays 0 / 0.08s / 0.18s / 0.3s / 0.44s / 0.6s / 0.78s, all at `{motion.ease-enter}` / `{motion.dur-enter}`, 0.7s):

- `fade-up`: opacity 0 → 1, translateY 28px → 0
- `fade-in`: opacity 0 → 1
- `reveal-right`: clip-path inset(0 100% 0 0) → inset(0 0 0 0)
- `reveal-left`: clip-path inset(0 0 0 100%) → inset(0 0 0 0)
- `scale-in`: opacity 0 → 1, scale 0.94 → 1

### Print / Export

The system has no `@media print` rule. Print export inherits the horizontal-strip layout and is unlikely to paginate cleanly. Treat Grove as screen-first; PDF export requires a dedicated print stylesheet.

## CJK & International Content

The published source loads Noto Serif SC / Noto Sans SC as Chinese fallbacks for every role, so Chinese characters render through the Noto cuts when present — but no actual Chinese content is in the published source; the bilingual support is structural, not active. The pairing below is the recommended upgrade for a deck that actually carries Chinese.

### Recommended Chinese Pairing

| Role | Chinese face | Weight | Why |
|---|---|---|---|
| Display / h1 / h2 / h3 (Playfair roles, 2–10vw) | 霞鹜文楷 LXGW WenKai | 400 | Literary, hand-set warmth mirroring Playfair Display at weight 400 — never bold, exactly the Grove rule |
| Quote text / mark (8vw mark, 3.2vw text) | 霞鹜文楷 LXGW WenKai | 400 | The same literary warmth carries the quote moment; Chinese has no italic, so the face does the expressive work |
| Stat figure (4.5vw, coral) | 霞鹜文楷 LXGW WenKai | 400 | Keeps stat figures in the Playfair register; the coral color carries the accent |
| Watermark numeral (18vw) | 霞鹜文楷 LXGW WenKai | 400 | The 6%-opacity watermark works at this scale with LXGW WenKai's open letterforms |
| Body / lede (Jost roles, 1.05–1.45vw) | 思源宋体 Noto Serif SC | 300–400 | Mincho body voice — calm, literary, sits back like Jost weight 300 |
| Label / kicker / chapter-num (JetBrains Mono roles) | 思源等宽 Noto Sans Mono CJK SC | 300–400 | Preserves the typewriter-chrome quality for kickers and footlines |

### Mixed-Content Strategy

Use **Strategy C** — keep Playfair Display as the Latin serif and let CJK glyphs fall through to LXGW WenKai. Playfair Display weight 400 (never bold) is the system's most important typographic commitment; replacing it with a CJK serif wholesale would break the monograph / boutique-brand-book register. Add LXGW WenKai as the preferred CJK display face ahead of Noto Serif SC:

```css
/* Playfair roles (display, h1, h2, h3, quote, stat, watermark) */
font-family: 'Playfair Display', 'LXGW WenKai TC', 'Noto Serif SC', Georgia, serif;
/* Jost roles (lead, body, caption) */
font-family: 'Jost', 'Noto Serif SC', system-ui, sans-serif;
/* JetBrains Mono roles (label, kicker, chapter-num, stat-label) */
font-family: 'JetBrains Mono', 'Noto Sans Mono CJK SC', monospace;
```

Note: the source frontmatter lists `'Noto Sans SC'` in the Jost stack — for Grove's literary register, swap to `'Noto Serif SC'` in CJK decks. The Mincho body voice is closer to Jost weight 300's "good paper" feel than the Hei sans face; running Chinese body in Noto Sans SC tips the system from "good paper" to "modern app."

Baseline mismatch at display sizes (5.5–10vw) is mild — LXGW WenKai and Playfair Display sit at similar optical baselines, so mixed-script headlines like `A Quiet 山林` read cleanly. The `<em>` italic-coral accent is the delicate piece (see Known CJK Gap below).

### Loading

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=LXGW+WenKai+TC&family=Noto+Serif+SC:wght@300;400;500&family=Noto+Sans+Mono+CJK+SC:wght@300;400&display=swap" rel="stylesheet">
```

LXGW WenKai TC is the version hosted on Google Fonts (covers both traditional and simplified glyphs).

### Universal CJK Adjustments

These apply to every CJK block, regardless of size or role:

- **Loosen line-height by 0.05–0.08.** CJK glyphs are full-width squares with more visual weight than Latin letterforms; Latin-tuned line-heights (1.0–1.1 display, 1.65–1.75 body) read as cramped in Chinese. Bump display to 1.15–1.25 and body to 1.7–1.85.
- **Remove negative letter-spacing on CJK headlines.** Playfair's -0.01em to -0.03em tracking collides Chinese glyphs. For CJK runs set `letter-spacing: 0`, or a tiny positive `0.02em` if the headline feels packed.
- **Never `text-transform: uppercase` on CJK text.** Chinese has no case; the property does nothing on Han glyphs but silently breaks any mixed-script line where the JetBrains Mono portion was meant to be capitalized.
- **Use Chinese full-width punctuation** (`，。：；！？「」『』（）`) inside Chinese sentences, not the Latin equivalents. Mixing punctuation systems within one sentence reads as a typesetting error.
- **No period (。) at the end of CJK headlines.** Title-style lines drop terminal punctuation; body paragraphs keep their 。
- **Apply Pangu spacing (盘古之白)** between CJK and Latin runs: a space (or 0.25em margin) between a Chinese character and an adjacent Latin word or digit, e.g. `2026 年 5 月` not `2026年5月`. Type the spaces manually or use a `pangu.js`-style auto-spacer.
- **One font per sentence.** Don't switch between LXGW WenKai and Noto Serif SC inside the same sentence — pick the face matching the role (display = LXGW WenKai, body = Noto Serif SC) and commit for the whole run.

### Aesthetic Notes for This System

Grove's voice is "literary monograph / boutique brand book" with a single terracotta-coral accent. The Chinese equivalent of that quiet authority is LXGW WenKai for every serif moment (its hand-set warmth is the closest Chinese analog to Playfair Display at weight 400) and Noto Serif SC at weight 300–400 for body (the Mincho calm matching Jost weight 300's reticence).

The em-dash bullet glyph works in Chinese without modification — the em-dash character (—) is the same Unicode glyph and reads as a deliberate mark in front of a Chinese list item. Keep the bullet column in Noto Sans Mono CJK SC at weight 300 coral, exactly mirroring the Latin pattern.

The watermark numeral (18vw, 6% opacity) is particularly effective in Chinese — render a Chinese ordinal character (e.g. 「三」or 「五」) instead of a Western digit. At 6% opacity it reads as faint compositional texture, and the Han glyph's denser visual weight at that scale balances the slide better than a thin Western numeral.

### Known CJK Gap

The signature `<em>` italic-coral treatment is the hardest piece to translate: **Chinese has no italic concept** — slanted Han glyphs read as broken, not as emphasis. The Grove CSS depends on the browser's default `<em>` styling (italic) plus a CSS color rule for the coral; in Chinese the italic does nothing visually, so emphasis collapses to "just coral text inside a headline." That still reads as a deliberate accent inside an LXGW WenKai headline, but the system loses one of its two emphasis dimensions (color + slant).

Two options: (1) accept color-only emphasis on Chinese headlines and let the coral carry the weight, or (2) switch the `<em>` portion to a different face inside Chinese headlines — e.g. **站酷小薇体 (ZCOOL XiaoWei)** — for face-based contrast approximating the slant contrast of Latin italic:

```css
.h1 em, .h2 em, .h3 em, .quote-text em {
  color: var(--c-accent);
  font-family: 'Playfair Display', 'ZCOOL XiaoWei', 'LXGW WenKai TC', serif;
  font-style: italic; /* Latin renders italic; CJK ignores */
}
```

This gives the Latin portion italic-coral and the CJK portion face-shift-coral. Test per deck — for many Grove decks, color-only emphasis is sufficient.

## Known Gaps

- The four Google Fonts (Playfair Display, Jost, JetBrains Mono, Noto Serif SC / Noto Sans SC) load via `<link>`. Offline rendering falls back to Georgia, system-ui, monospace, and system serif/sans for the Noto roles — preserving the rough character but losing the typographic identity. Self-hosting is recommended for offline / print reliability.
- The system loads Playfair weight 500 and Jost weights 200/400/500, which the published CSS does not use. Using them would break the single-weight commitment (Playfair 400, Jost 300, JetBrains Mono 300 only).
- The `<em>` italic-coral treatment relies on `.h1 em, .h2 em, .h3 em { color: var(--c-accent); }` — the italic itself is not set in the rule; it comes from the browser's default `<em>` styling. If a stylesheet override removes the default italic, the coral accent loses its italic character.
- The grove-num watermark at 18vw becomes very large on extremely wide viewports (3000px+) and may push the slide-foot area. `bottom: -0.15em` absorbs some overflow, but very tall numerals at very wide viewports may need adjustment. (Under the fixed 1920×1080 stage this is a proportion to check in screenshots, not a live viewport risk.)
- The vertical sidebar component (`.grove-sidebar`) is loaded in the CSS but explicitly disabled (`display: none !important`). It was a chapter-tab decoration that read as clutter; the slide-chrome bar already provides the section name.
- The CSS has a few empty rule blocks (`.h1 em { }`, `.grove-stat-val em { }`, `.quote-text { ... }`), leftover stubs from earlier iterations. They are inert and can be removed without effect.
- The image-placeholder component is a layout reservation, not a real image. Replacing the placeholder div with an `<img>` requires manually matching the parent's flex behavior and background.
