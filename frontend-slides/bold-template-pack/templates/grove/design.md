---
version: alpha
name: Grove
description: A quiet, editorial-serif presentation system in the register of a well-bound monograph or boutique brand book. Playfair Display at weight 400 (never bold) carries every headline, italicized in terracotta coral for accent emphasis as the signature move. Jost weight 300 carries every paragraph as the "good paper" body face. JetBrains Mono at weight 300 holds labels, kickers, and the thin chrome bars. The palette pairs a deep forest green canvas (#192b1b) with warm cream text (#d4cfbf) and a single terracotta coral accent (#c8524a). Generous negative space, hairline 1px borders, and a near-invisible serif watermark numeral give it the calm authority of a literary journal.

colors:
  bg: "#192b1b"
  bg-alt: "#1e3221"
  bg-light: "#e8e4d6"
  bg-light-alt: "#dedad0"
  fg: "#d4cfbf"
  fg-2: "rgba(212, 207, 191, 0.6)"
  fg-3: "rgba(212, 207, 191, 0.32)"
  fg-light: "#192b1b"
  fg-light-2: "rgba(25, 43, 27, 0.58)"
  fg-light-3: "rgba(25, 43, 27, 0.33)"
  accent: "#c8524a"
  border: "rgba(212, 207, 191, 0.12)"
  border-light: "rgba(25, 43, 27, 0.14)"
  watermark-dark: "rgba(212, 207, 191, 0.06)"
  watermark-light: "rgba(25, 43, 27, 0.06)"

color-aliases:
  fg-light: bg
  fg-light-canonical: "fg-light shares hex #192b1b with bg — the green is reused as both surface and primary text-on-light"

typography:
  display:
    fontFamily: "'Playfair Display', 'Noto Serif SC', Georgia, serif"
    fontSize: "10vw"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.01em
  h1:
    fontFamily: "'Playfair Display', 'Noto Serif SC', Georgia, serif"
    fontSize: "5.5vw"
    fontWeight: 400
    lineHeight: 1.1
  h1-statement:
    fontFamily: "'Playfair Display', 'Noto Serif SC', Georgia, serif"
    fontSize: "min(4.5vw, 7.5vh, 88px)"
    fontWeight: 400
    lineHeight: 1.15
  h2:
    fontFamily: "'Playfair Display', 'Noto Serif SC', Georgia, serif"
    fontSize: "3.2vw"
    fontWeight: 400
    lineHeight: 1.2
  h3:
    fontFamily: "'Playfair Display', 'Noto Serif SC', Georgia, serif"
    fontSize: "2vw"
    fontWeight: 400
    lineHeight: 1.3
  quote-text:
    fontFamily: "'Playfair Display', 'Noto Serif SC', Georgia, serif"
    fontSize: "3.2vw"
    fontWeight: 400
    lineHeight: 1.35
    letterSpacing: -0.01em
    fontStyle: italic
  quote-mark:
    fontFamily: "'Playfair Display', 'Noto Serif SC', Georgia, serif"
    fontSize: "8vw"
    fontWeight: 400
    lineHeight: 0.6
  stat-value:
    fontFamily: "'Playfair Display', 'Noto Serif SC', Georgia, serif"
    fontSize: "4.5vw"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.02em
  grove-num:
    fontFamily: "'Playfair Display', 'Noto Serif SC', Georgia, serif"
    fontSize: "18vw"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: -0.03em
  lead:
    fontFamily: "'Jost', 'Noto Sans SC', system-ui, sans-serif"
    fontSize: "1.45vw"
    fontWeight: 300
    lineHeight: 1.65
  body:
    fontFamily: "'Jost', 'Noto Sans SC', system-ui, sans-serif"
    fontSize: "1.05vw"
    fontWeight: 300
    lineHeight: 1.75
  body-list-emph:
    fontFamily: "'Jost', 'Noto Sans SC', system-ui, sans-serif"
    fontSize: "max(1.4vw, 17px)"
    fontWeight: 300
    lineHeight: 1.6
  caption:
    fontFamily: "'Jost', 'Noto Sans SC', system-ui, sans-serif"
    fontSize: "0.82vw"
    fontWeight: 300
    lineHeight: 1.55
  label:
    fontFamily: "'JetBrains Mono', monospace"
    fontSize: "0.7vw"
    fontWeight: 300
    letterSpacing: 0.12em
  kicker:
    fontFamily: "'JetBrains Mono', monospace"
    fontSize: "0.7vw"
    fontWeight: 300
    letterSpacing: 0.14em
    textTransform: uppercase
  chapter-num:
    fontFamily: "'JetBrains Mono', monospace"
    fontSize: "0.7vw"
    fontWeight: 300
    letterSpacing: 0.2em
    textTransform: uppercase
  stat-label:
    fontFamily: "'JetBrains Mono', monospace"
    fontSize: "0.7vw"
    fontWeight: 300
    letterSpacing: 0.12em
    textTransform: uppercase

spacing:
  pad-x: "8vw"
  pad-y: "6.5vh"
  pad-quote-x: "calc(8vw * 1.1)"
  pad-quote-y: "calc(6.5vh * 1.2)"
  gap-lg: "4.5vh"
  gap-md: "2.8vh"
  gap-sm: "1.4vh"
  rule-short: "36px"

motion:
  ease-slide: "cubic-bezier(0.77, 0, 0.175, 1)"
  dur-slide: "0.9s"
  ease-enter: "cubic-bezier(0.16, 1, 0.3, 1)"
  dur-enter: "0.7s"
  stagger-delays: "0 / 0.08s / 0.18s / 0.3s / 0.44s / 0.6s / 0.78s"

canvas:
  width: 100vw
  height: 100vh

components:
  slide-chrome:
    description: "Thin top bar separating slide content from the page edge. A flex space-between row holding mono label text on each side, separated below by a 1px hairline in {colors.border} (or {colors.border-light} on light slides). Pads with {spacing.gap-sm} above the rule, then {spacing.gap-md} below before content starts."
    border: "1px solid {colors.border}"
    typography: "{typography.label}"
  slide-foot:
    description: "Matching bottom bar. Flex space-between row holding section name and 'NN / TT' counter, with 1px hairline border-top. The chrome and foot together frame every content slide; cover, chapter, quote, and end slides hide both."
    border: "1px solid {colors.border}"
    typography: "{typography.label}"
  grove-num:
    description: "Massive serif digit placed in the background at very low opacity (6%) as compositional texture. Sits absolutely at right: {spacing.pad-x}, bottom: -0.15em, with pointer-events disabled. The system's signature wallpaper element on chapter and section moments."
    fontSize: "18vw"
    color: "{colors.watermark-dark} on dark / {colors.watermark-light} on light"
  grove-stat:
    description: "Stat card: large Playfair value in {colors.accent}, mono uppercase label beneath, 1px border-bottom hairline. No background fill — the card is defined by the rule and the type ratio alone."
    valueColor: "{colors.accent}"
    valueSize: "4.5vw"
    labelTypography: "{typography.stat-label}"
    borderBottom: "1px solid {colors.border}"
  bullet-list:
    description: "Two-column grid list (2em / 1fr) where the bullet is a coral em-dash glyph rendered in JetBrains Mono, not a CSS bullet. The em-dash is the system's bullet language."
    bulletGlyph: "—"
    bulletColor: "{colors.accent}"
    bulletFont: "'JetBrains Mono', monospace"
  rule-coral:
    width: "{spacing.rule-short}"
    height: "1px"
    background: "{colors.accent}"
    description: "A 36px-wide 1px-tall terracotta coral rule. The compositional beat between a kicker and the headline that follows."
  rule-full:
    width: "100%"
    height: "1px"
    background: "{colors.border} on dark / {colors.border-light} on light"
    description: "Full-width hairline divider. Used between stacked sections inside a slide."
  kicker:
    typography: "{typography.kicker}"
    color: "{colors.accent}"
    description: "Mono uppercase eyebrow in coral, placed above an h1/h2 headline."
  chapter-num:
    typography: "{typography.chapter-num}"
    color: "{colors.accent}"
    marginBottom: "{spacing.gap-md}"
  quote-mark:
    typography: "{typography.quote-mark}"
    color: "{colors.accent}"
    description: "Massive Playfair opening-quote glyph in coral, placed above the italic quote body."
  img-placeholder:
    background: "{colors.bg-alt} on dark / {colors.border-light} on light"
    color: "{colors.fg-3} on dark / {colors.fg-light-3} on light"
    typography: "{typography.label}"
    minHeight: "30vh"
    description: "Image-region marker — solid darker-than-background fill with a mono caption stating the placeholder text. Use this in place of <img> until a real image is available."
  nav-dots:
    position: "fixed"
    placement: "bottom: 24px, horizontally centered"
    dotSize: "5px"
    dotBackground: "rgba(255, 255, 255, 0.22)"
    activeBackground: "rgba(255, 255, 255, 0.8)"
    activeTransform: "scale(1.4)"
    description: "Small white dots at the bottom of the viewport indicating slide position. The fixed counter (#slide-counter) is intentionally disabled — the slide-foot already shows NN / TT."
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. The deck preserves a 16:9 slide canvas on every screen, including phones; it may letterbox or pillarbox, but it must not reflow slide content for mobile.

This policy overrides any source-template responsive behavior. The original template was viewport-fluid (`100vw`, `100vh`, `vw`, `vh`, `clamp()`); treat those values as proportions to translate into 1920×1080 stage coordinates, not live responsive rules. Source behavior: detail file, history only.

Use `deck-stage.js` or an equivalent inline stage scaler for final output: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for both text overflow and panel overlap.

## Overview

Grove is a **quiet, editorial-serif presentation system** in the register of a literary monograph or boutique brand book. The premise is restraint: one content moment per slide in deep negative space, framed by thin 1px chrome bars, with a small library of beats — coral kicker, 36px coral rule, italic-coral accent, em-dash bullet, near-invisible watermark numeral.

**Density: sparse and breathing.** One headline, one supporting paragraph, three stats in a row, two columns of text-and-image; the 8vw / 6.5vh padding is generous by design. Crowding 6 elements into the canvas breaks the system; one headline, one lede, and one accent rule reads as authoritative. If a slide feels full, remove a supporting element rather than shrinking type.

Depth is **flat and air-based**: no shadows, gradients, blur, or glow. The only depth devices are 1px hairlines (chrome bars, stat divider, compare-panel separator, section divider), the three-step text-opacity ladder (primary / muted / hint), and the watermark at 6% opacity — printed ink on linen paper, not a digital surface.

Motion is part of the identity: slide transitions pan at 0.9s on `cubic-bezier(0.77, 0, 0.175, 1)`; entrances stagger via `[data-anim]` + `[data-delay]` (fade-up / fade-in / reveal-right / reveal-left / scale-in) at 0.7s on `cubic-bezier(0.16, 1, 0.3, 1)`, delays 0–0.78s (`data-delay` 0–6; exact steps in frontmatter). New content uses that stack, never custom transitions or no entrance; non-active slides hold `[data-anim]` content invisible until `is-active`.

## Colors

A tight two-surface system with one accent. Token values are in the frontmatter; roles and defaults:

- **Dark slides (default):** `{colors.bg}` deep forest green canvas, `{colors.fg}` warm cream text — never pure white; the off-white temperature is essential to the printed-ink feel. `{colors.bg-alt}`, a slightly lighter forest, is the secondary dark surface and the image-placeholder fill.
- **Light slides:** `{colors.bg-light}` warm parchment (good paper stock, not digital white) with `{colors.fg-light}` text — **the same hex as `{colors.bg}`**, the green reused as both canvas and text-on-light. `{colors.bg-light-alt}` separates adjacent light regions. Reach for light for a literal "page" feel — quote slides, lighter chapters, contrast.
- **Muted / hint text:** `{colors.fg-2}` / `{colors.fg-light-2}` for ledes, captions, and supporting copy that recedes (use the `.muted` utility); `{colors.fg-3}` / `{colors.fg-light-3}` for image-placeholder captions and the faintest metadata.
- **Accent:** `{colors.accent}` terracotta coral (#c8524a), used only in small deliberate places: italic headline emphasis, kicker and chapter ordinal, 36px rule, em-dash bullet, stat figure, opening quote mark. Never a surface fill or body text.
- **Borders:** 1px solid `{colors.border}` on dark, `{colors.border-light}` on light. Never thicker, never dashed or dotted; the hairline is the structural rhythm. The short 36px rule is the one coral border; full-width dividers use the hairline colors.
- Headline and body color match the surface's primary text color; headlines take coral only through the italic `<em>` accent inside them.

The forest / parchment / coral triad is the entire color vocabulary; a fourth color breaks the restraint.

## Typography

Four families, strict by role, each in exactly one used weight — no weight ladder; switching any weight breaks the register:

- **Playfair Display 400** — every serif moment: display, headlines, quotes, stat figures, watermark. **Bold serif is not permitted**; the no-bold rule is the system's most important typographic commitment. (Weight 500 is loaded but reserved; 700 is banned.)
- **Jost 300** — every paragraph and bullet body; the "good paper" voice that lets the serif lead. (200/400/500 loaded but unused.)
- **JetBrains Mono 300** — every label, kicker, footline, counter, stat caption. Always uppercase, at least 0.12em letter-spacing; sentence-case or untracked mono reads as code, not chrome. (400 loaded but unused.)
- **Noto Serif SC / Noto Sans SC 300–500** — Chinese fallbacks for every role, so the deck is bilingually aware. For a deck actually carrying Chinese, open the detail file: it recommends LXGW WenKai ahead of Noto Serif SC and gives the CJK adjustments.

No typeface beyond these four. Sizes, line-heights, and tracking are in the frontmatter; what each token is for:

| Token | Use |
|---|---|
| `{typography.grove-num}` | Watermark ordinal numeral, 6% opacity, absolute bottom-right |
| `{typography.display}` | Cover hero title |
| `{typography.quote-mark}` | Opening quotation glyph, coral |
| `{typography.h1}` | Chapter title, statement headline |
| `{typography.h1-statement}` | Statement moments; caps at `min(4.5vw, 7.5vh, 88px)` to prevent overflow on short viewports |
| `{typography.stat-value}` | Stat-card numeric value, coral |
| `{typography.h2}` | Routine slide headline (the default headline) |
| `{typography.quote-text}` | Quote body, always italic |
| `{typography.h3}` | Sub-headline, compare-panel title |
| `{typography.lead}` | Lead paragraph |
| `{typography.body-list-emph}` | List-slide body / bullets, emphasized for legibility |
| `{typography.body}` | Standard body paragraph |
| `{typography.caption}` | Captions, footnotes, chart sources |
| `{typography.label}` | Chrome label, mono metadata (0.12em) |
| `{typography.kicker}` | Eyebrow above a headline, coral (0.14em, uppercase) |
| `{typography.chapter-num}` | Chapter ordinal label, coral (0.2em, uppercase) |
| `{typography.stat-label}` | Mono label beneath a stat figure (0.12em, uppercase) |

When a slide's primary content is a body paragraph or bulleted list, use `{typography.body-list-emph}` (`max(1.4vw, 17px)`): the default `{typography.body}` 1.05vw is calibrated for projector viewing, not laptop reading.

### Signature Treatments

Non-optional whenever the element type is used:

- **`<em>` inside any Playfair headline (h1, h2, h3, quote) renders italic in `{colors.accent}` coral**, automatically via CSS. Italicizing a word in coral is how emphasis is added to a headline — never author a manual color/italic style.
- **The opening quote mark is a massive Playfair glyph at 8vw in coral**, above an always-italic quote body. A quote without the oversized coral mark, or with roman quote text, is broken.
- **Bullet glyphs are em-dashes (`—`) in JetBrains Mono coral.** Never round bullets (`•`), hyphens, or asterisks.
- **Every chrome bar carries its 1px hairline rule** — that is what makes the chrome read as a frame around the page rather than a banner.

Italics exist only in those two roles (coral headline accent, quote body). No italic body paragraphs, no underline; body emphasis uses the `.accent` color utility, not italic or bold.

## Layout and Components

Slide padding is `{spacing.pad-x}` 8vw by `{spacing.pad-y}` 6.5vh (quote slides roomier: ≈8.8vw / 7.8vh), as stage proportions. Gaps: `{spacing.gap-lg}` 4.5vh major sections, `{spacing.gap-md}` 2.8vh related elements, `{spacing.gap-sm}` 1.4vh tightly coupled ones.

**Zero structural radius** — no rounded cards, buttons, or image placeholders. The only round shapes are the 5px nav-dots.

Component specs are in the frontmatter; composing behavior:

- **Slide chrome + foot** (`{components.slide-chrome}`, `{components.slide-foot}`): thin flex space-between mono-label bars, hairline below the top and above the bottom (section name + "NN / TT" counter). They frame every content slide as a page — never omit them there. Cover, chapter, quote, and end slides hide both. The fixed `#slide-counter` stays disabled; the foot already shows the counter.
- **Kicker → coral rule → headline** is one compositional unit: mono uppercase coral kicker, then the 36px × 1px `{components.rule-coral}`, then the h1/h2. Never a kicker without the rule below it; use the coral rule once per slide where a kicker leads, and do not stack multiple coral rules. `{components.rule-full}` is the full-width hairline section break inside a slide body.
- **Chapter number** (`{components.chapter-num}`): mono uppercase coral ordinal above the chapter title, setting the chapter's identity on opener slides.
- **Watermark numeral** (`{components.grove-num}`): Playfair digit at 18vw, 6% opacity, absolute at `right: {spacing.pad-x}`, `bottom: -0.15em`, pointer-events disabled. Texture, never content or UI. Put it on chapter, section-opener, and statement slides to anchor the empty bottom-right.
- **Stat** (`{components.grove-stat}`): large Playfair coral value, mono uppercase label beneath, 1px border-bottom hairline, no background fill — the card is the rule and the type ratio alone.
- **Bullet list** (`{components.bullet-list}`): two-column grid (2em / 1fr), coral mono em-dash in the first column.
- **Image placeholder** (`{components.img-placeholder}`): solid `{colors.bg-alt}` on dark / `{colors.border-light}` on light, mono caption like "[ image ]" in the hint color, min-height 30vh. A layout reservation in place of `<img>` until a real image is available.
- **Nav dots** (`{components.nav-dots}`): fixed, bottom 24px, horizontally centered; 5px white dots at 22% opacity, active at 80% scaled 1.4×.

## Iteration Guide

1. New headline: Playfair Display 400, size from the ladder (10vw display / 5.5vw h1 / 3.2vw h2 / 2vw h3) — do not invent a new size, and never bold.
2. New headline emphasis: `<em>`, rendering italic coral automatically.
3. New body paragraph: Jost 300 at 1.05vw (1.45vw lede; `max(1.4vw, 17px)` on list-style slides).
4. New label / kicker / footline / counter: JetBrains Mono 300, uppercase, at least 0.12em letter-spacing. (Captions are Jost `{typography.caption}`.)
5. New chrome or divider line: 1px solid hairline in `{colors.border}` (dark) or `{colors.border-light}` (light). No thicker borders, no shadows, gradients, blur, or rounded corners.
6. New bullet list: the `{components.bullet-list}` pattern — coral mono em-dash, no other bullet style.
7. New accent moment: `{colors.accent}` coral, and only for italic headline emphasis, kicker, chapter ordinal, 36px rule, em-dashes, stat figures, and the quote mark. Nothing else; never a fill or body text.
8. New chapter or section-opener slide: add the `{components.grove-num}` watermark in the bottom-right; keep chrome and foot on content slides, off cover/chapter/quote/end.
9. New content element: `[data-anim]` (fade-up, fade-in, reveal-right, reveal-left, or scale-in) plus `[data-delay]` 0–6 for staggered entrance. No custom transitions.
10. When in doubt, add space rather than content — silence, not density.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/grove-detail.md` — source-template responsive/presenter/print behavior; full CJK section (LXGW WenKai pairing, Strategy C stacks and loading, universal adjustments, `<em>` italic gap); known gaps (offline fallbacks, unused weights, browser-default `<em>` italic, watermark overflow, disabled sidebar/counter, inert CSS stubs, placeholder replacement). Open with `muse.read` for CJK decks, presenter/print wiring, or when a build hits a gap.
