---
version: alpha
name: Vellum
description: An essay-pinned-to-a-wall presentation system — a single monochromatic field of deep periwinkle (#2A3870) with warm chartreuse-yellow type (#E8D85C) floating centered on it, every slide. Italic Cormorant Garamond carries every headline at all sizes — the italic serif is the personality, against the bold colorfield. DM Sans handles body in a quiet supporting role. Courier Prime mono provides the typed annotation voice — appearing as a "pin-note" attribution sitting in the bottom-left corner of every slide. The mood is gallery exhibition wall meets archive folder — quiet, monochromatic, deeply still. One field, two accents, three typefaces, zero motion.

colors:
  navy: "#2A3870"
  navy-alt: "#343F80"
  navy-deep: "#1F2858"
  navy-mid: "#34407A"
  yellow: "#E8D85C"
  yellow-2: "rgba(232,216,92,0.62)"
  yellow-3: "rgba(232,216,92,0.32)"
  emphasis-yellow: "#F5E168"
  teal: "#3A7878"
  border: "rgba(232,216,92,0.20)"

color-aliases:
  c-bg: navy
  c-bg-alt: navy-alt
  c-bg-light: navy
  c-fg: yellow
  c-fg-2: yellow-2
  c-fg-3: yellow-3
  c-fg-light: yellow
  c-emphasis: emphasis-yellow
  c-accent: teal
  c-border: border

typography:
  display:
    fontFamily: "Cormorant Garamond, Noto Serif SC, Georgia, serif"
    fontSize: 11vw
    fontWeight: 400
    fontStyle: italic
    lineHeight: 0.92
    letterSpacing: -0.01em
  h1:
    fontFamily: "Cormorant Garamond, Noto Serif SC, Georgia, serif"
    fontSize: 7vw
    fontWeight: 400
    fontStyle: italic
    lineHeight: 0.95
    letterSpacing: -0.01em
  h2:
    fontFamily: "Cormorant Garamond, Noto Serif SC, Georgia, serif"
    fontSize: 4vw
    fontWeight: 400
    fontStyle: italic
    lineHeight: 1.05
  h3:
    fontFamily: "Cormorant Garamond, Noto Serif SC, Georgia, serif"
    fontSize: 2.4vw
    fontWeight: 500
    fontStyle: italic
    lineHeight: 1.15
  quote-text:
    fontFamily: "Cormorant Garamond, Noto Serif SC, Georgia, serif"
    fontSize: 3.2vw
    fontWeight: 400
    fontStyle: italic
    lineHeight: 1.25
  quote-mark:
    fontFamily: "Cormorant Garamond, Noto Serif SC, Georgia, serif"
    fontSize: 7vw
    fontWeight: 400
    fontStyle: italic
    lineHeight: 0.6
    color: "{colors.teal}"
  stat-value:
    fontFamily: "Cormorant Garamond, Noto Serif SC, Georgia, serif"
    fontSize: 5.5vw
    fontWeight: 400
    fontStyle: italic
    lineHeight: 1
    letterSpacing: -0.02em
  lead:
    fontFamily: "DM Sans, Noto Sans SC, system-ui, sans-serif"
    fontSize: 1.5vw
    fontWeight: 400
    lineHeight: 1.6
  body:
    fontFamily: "DM Sans, Noto Sans SC, system-ui, sans-serif"
    fontSize: 1.05vw
    fontWeight: 400
    lineHeight: 1.65
  caption:
    fontFamily: "DM Sans, Noto Sans SC, system-ui, sans-serif"
    fontSize: 0.85vw
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Courier Prime, Courier New, monospace"
    fontSize: 0.72vw
    fontWeight: 400
    letterSpacing: 0.06em
  pin-note:
    fontFamily: "Courier Prime, Courier New, monospace"
    fontSize: 1.15vw
    fontWeight: 500
    lineHeight: 1.5
    color: "{colors.teal}"
    letterSpacing: 0.01em
  bar-val:
    fontFamily: "Courier Prime, Courier New, monospace"
    fontSize: 1.1vw
    fontWeight: 400
    lineHeight: 1

spacing:
  pad-x: 6vw
  pad-y: 6vh
  gap-lg: 5vh
  gap-md: 3vh
  gap-sm: 1.5vh

canvas:
  width: 100vw
  height: 100vh

components:
  pin-annotation:
    position: "absolute bottom-left, padding ~0.9 * pad-y from bottom and 1 * pad-x from left"
    typography: "{typography.pin-note}"
    color: "{colors.teal}"
    maxWidth: "22vw"
    description: "The system's signature element — a small stack of Courier Prime mono lines in dusty teal, sitting in the bottom-left of every slide. Holds slide counter (e.g., '03 / 09'), a short pinned label, and an optional second pin note. Functions as the 'tag stuck to the wall.'"
  kicker:
    typography: "{typography.label}"
    color: "{colors.teal}"
    description: "Small Courier Prime mono label in dusty teal, sits above a headline as a section marker."
  rule:
    width: 28px
    height: 1px
    background: "{colors.teal}"
    description: "A 28px hairline accent rule in dusty teal, used as a small kicker separator."
  chrome-bar:
    borderBottom: "1px solid {colors.border}"
    paddingBottom: "{spacing.gap-sm}"
    marginBottom: "{spacing.gap-md}"
    description: "Top chrome bar — mono label left, mono counter right, low-opacity hairline rule beneath."
  foot-bar:
    borderTop: "1px solid {colors.border}"
    paddingTop: "{spacing.gap-sm}"
    marginTop: "{spacing.gap-md}"
    description: "Bottom chrome bar — mirror of chrome-bar."
  bullet-list-numbered:
    listStyle: "none"
    counter: "list-counter"
    markerFontFamily: "{typography.label.fontFamily}"
    markerColor: "{colors.teal}"
    markerSize: "{typography.label.fontSize}"
    description: "Numbered list using CSS counters — the counter renders in Courier Prime mono at label size in dusty teal, with a 2em column for the number and 0.5em gap to the body."
  pin-stat:
    borderRight: "1px solid {colors.border}"
    padding: "{spacing.gap-md}"
    description: "Vertically-arranged centered stat (italic serif numeral above mono label), separated from neighbors by a single 1px low-opacity hairline. Last stat in row drops the border."
  pin-stat-val:
    typography: "{typography.stat-value}"
    color: "{colors.yellow}"
    description: "Large italic serif stat numeral (5.5vw italic Cormorant Garamond), centered in a pin-stat tile."
  pin-stat-label:
    typography: "{typography.caption}"
    fontFamily: "{typography.label.fontFamily}"
    color: "{colors.yellow-2}"
    description: "Small mono caption beneath a pin-stat numeral."
  compare-panel-dark:
    background: "{colors.navy-deep}"
    description: "Left compare panel — a slightly deeper navy to create internal contrast against the standard navy field."
  compare-panel-light:
    background: "{colors.navy-mid}"
    borderLeft: "1px solid {colors.border}"
    description: "Right compare panel — a slightly lighter navy with a hairline left-border, creating the two-shade panel pair."
  bar-fill-default:
    background: "{colors.yellow-3}"
    description: "Default chart bar fill — yellow at 32% opacity (the tier-3 muted color)."
  bar-fill-accent:
    background: "{colors.yellow}"
    description: "Highlighted chart bar — full yellow."
  chart-baseline:
    height: 1px
    background: "{colors.border}"
    description: "1px hairline baseline beneath chart bars."
  img-placeholder:
    background: "rgba(42,56,112,0.12)"
    border: "1px dashed {colors.border}"
    description: "Image slot — translucent navy fill with a dashed yellow-low-opacity border, centered mono label inside."
  quote-mark:
    typography: "{typography.quote-mark}"
    color: "{colors.teal}"
    description: "A 7vw italic Cormorant Garamond opening quote glyph in dusty teal, sitting centered above a centered pull-quote. The teal color is the system's only large-graphic accent."
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; it may letterbox or pillarbox, but it should not reflow slide content for mobile.

This policy has higher priority than any source-template responsive behavior. If a section or the detail file describes the original template as viewport-fluid (`100vw`, `100vh`, `vw`, `vh`, `clamp()`), treat those values as design proportions to translate into 1920×1080 stage coordinates, not as live responsive rules in the generated deck.

Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for both text overflow and panel overlap.

## Overview

Vellum is a **monochromatic essay-on-a-wall** system — gallery exhibition wall meets archive folder. Every slide is the same deep periwinkle navy field (`{colors.navy}` — #2A3870) with warm chartreuse-yellow type (`{colors.yellow}` — #E8D85C) floating centered on it. There is no alternate surface, no light/dark theme, no second background color. The field is the constant; the type and one small annotation in the bottom-left corner are everything else.

**Italic serif is the personality.** Cormorant Garamond italic (weight 400, h3 at 500) carries every headline, numeral, and quote against the bold colorfield — personal, considered, slightly intimate. DM Sans handles body in a quiet supporting role so headlines lead. Courier Prime mono is the typed annotation voice: the "pin-note" attribution in the bottom-left of every slide, like a typewriter label pinned beside the framed essay. That pin-annotation is the signature.

**Density is sparse and centered.** Each slide holds a small amount of content centered with significant breathing room; the empty navy around it is structural, not negative space. A statement slide is one short headline; a cover is a kicker, a display title, a lead sentence, and the pin-note; a list slide is four numbered rules in a 60% width column. Filled content rarely exceeds 70% of canvas width or 60% of height. The system reads as broken when crowded.

## Colors

One field, two accents, no semantic mapping (teal is not "warning," yellow is not "highlight"):

- **Navy** (`{colors.navy}` — #2A3870): the single surface, every slide. Slightly warmer than midnight, cooler than ultramarine.
- **Navy Alt** (`{colors.navy-alt}` — #343F80): slightly lifted navy for adjacent-surface differentiation; rarely used.
- **Navy Deep / Navy Mid** (`{colors.navy-deep}` — #1F2858 / `{colors.navy-mid}` — #34407A): compare panels only — deep on the left, mid on the right. The one place two navy shades create a visible split.
- **Yellow** (`{colors.yellow}` — #E8D85C): primary text, warm and slightly green-biased.
- **Yellow 2** (`{colors.yellow-2}` — 62% opacity): secondary text — lead paragraphs, descriptions.
- **Yellow 3** (`{colors.yellow-3}` — 32%): tertiary — muted captions, chart axis labels, default chart bars.
- **Emphasis Yellow** (`{colors.emphasis-yellow}` — #F5E168): brighter yellow, only for `<em>` inside italic headlines and small accent text labels.
- **Teal** (`{colors.teal}` — #3A7878): dusty desaturated teal, the only non-yellow visible color, used only for the large quote-mark glyph, pin-note text, kickers, the 28px accent rule, and list counter markers.
- **Border** (`{colors.border}` — yellow at 20%): hairlines on chrome bars, stat dividers, image placeholders — faint structural marks, not dividers.

## Typography

Three families in fixed roles; crossing the rails breaks the register:

- **Cormorant Garamond italic** — every headline (display through h3), stat numerals, quote-text, quote-mark glyph. Italic is the default presentation, not an emphasis variant. Weight 400 throughout, except h3 at 500.
- **DM Sans** — body, lead, bullet body text. It recedes; it is the substance, not the voice.
- **Courier Prime** — chrome labels, slide counters, pin-note, list counters, stat labels, bar values. The typed-note voice gives the archival register.

| Token | Size | Face | Weight / style | Use |
|---|---|---|---|---|
| `{typography.display}` | 11vw | Cormorant Garamond | 400 italic | Cover hero |
| `{typography.h1}` | 7vw | Cormorant Garamond | 400 italic | Chapter / statement headline |
| `{typography.quote-mark}` | 7vw | Cormorant Garamond | 400 italic, teal | Decorative opening quote glyph |
| `{typography.stat-value}` | 5.5vw | Cormorant Garamond | 400 italic | Stat numeral |
| `{typography.h2}` | 4vw | Cormorant Garamond | 400 italic | Primary slide headline (default) |
| `{typography.quote-text}` | 3.2vw | Cormorant Garamond | 400 italic | Pull-quote body |
| `{typography.h3}` | 2.4vw | Cormorant Garamond | 500 italic | Sub-headline, compare panel title |
| `{typography.lead}` | 1.5vw | DM Sans | 400 | Lead paragraph, intro sentence |
| `{typography.pin-note}` | 1.15vw | Courier Prime | 500, teal | Pin-annotation text |
| `{typography.bar-val}` | 1.1vw | Courier Prime | 400 | Chart bar value |
| `{typography.body}` | 1.05vw | DM Sans | 400 | Default body paragraph |
| `{typography.caption}` | 0.85vw | DM Sans | 400 | Caption, secondary text |
| `{typography.label}` | 0.72vw | Courier Prime | 400 | Chrome label, counter, kicker, stat label |

Line-height is tight at display scale (0.92 display, 0.95 h1) and opens to 1.5–1.65 on body. Display letter-spacing is slightly negative (–0.01em, stat-value –0.02em); mono labels carry 0.06em tracking, pin-notes 0.01em. When unsure between sizes, lean larger — the headline often is the slide and should anchor the empty field. Headline color is `{colors.yellow}`. No bold or underline in body; no small text in italic serif (italic is display scale only, body and caption stay upright sans).

### Signature Treatments

Non-optional whenever the element type is used:

- **Every headline is italic Cormorant Garamond 400** (h3: 500, still italic). Roman serif at display scale exists only as `<em>` emphasis.
- **`<em>` inside an italic headline (`display`, `h1`, `h2`) renders upright roman at weight 600 in `{colors.emphasis-yellow}`** — the inverse of the conventional pattern: italic is default, roman is emphasis. The same switch (upright, heavier, brighter yellow) is the emphasis pattern inside body text.
- **Every slide carries a pin-annotation in the bottom-left corner** — 1–3 Courier Prime lines in `{colors.teal}` at `{typography.pin-note}` (weight 500, letter-spacing 0.01em), typically a slide counter ("03 / 09") plus 1–2 short typed labels, stacked with 0.3vh gap, absolute at `bottom: ~0.9 * pad-y`, `left: pad-x`, max-width 22vw. A slide without it reads as a different system, chromed or chromeless.
- **Kickers are Courier Prime at label size in `{colors.teal}`** (0.1em letter-spacing, overriding the label token's 0.06em), above the headline. Sans, italic, or yellow kickers break the convention.
- **The quote-mark glyph (7vw italic) is teal, not yellow**, centered above a centered pull-quote — the only large-scale teal graphic; everywhere else teal is label-size text.
- **Lists are numbered** with CSS counters (`counter-reset: list-counter`) rendered in Courier Prime at label size in teal, 2em number column, 0.5em gap, body in DM Sans lead. Never bullet dots, never em-dashes.
- **Content is centered** on every layout (`text-align: center`, flex items aligned center). Left-aligned headlines break the pinned-essay register.

## Layout

Padding `{spacing.pad-x}` 6vw / `{spacing.pad-y}` 6vh; gaps `{spacing.gap-lg}` 5vh between major sections, `{spacing.gap-md}` 3vh between related elements, `{spacing.gap-sm}` 1.5vh between tightly coupled ones. Quote slides use 1.2× pad-y and 1.4× pad-x. Compare layouts override slide padding to 0; each panel carries its own internal padding, and the two equal panels center their content vertically.

Standard slides carry chrome and foot bars (mono label left, mono counter right, 1px hairline at 20% yellow beneath/above). Cover, statement, quote, end, and most of the deck are chromeless — content floats without structural framing. The pin-annotation is present regardless. Cover, statement, quote, and end use `align-items: center; justify-content: center`; list, stats, and chart use a centered body container at 60–80% width.

## Depth, Shapes, Components

Completely flat: no drop shadows, gradients, or elevation. Differentiation comes only from navy-family color shifts (compare panels), 1px hairlines at 20% yellow, and the three yellow opacity tiers. Radius is 0 on everything except deck-stage nav dots (50%, chrome only, not slide content). Every border is 1px: solid `{colors.border}` universally (chrome/foot bars, stat dividers, chart baselines), dashed only on the image placeholder frame, which marks "this is a slot." The compare-panel divider is the one exception at rgba(232,216,92,0.18).

Component specs are in the frontmatter; notes beyond them:

- **Pin-stat**: centered column, italic serif numeral (5.5vw) above a small mono caption in `{colors.yellow-2}`; in a row, stats are separated by single hairlines and the last drops its border.
- **Compare panel pair**: left `{colors.navy-deep}`, right `{colors.navy-mid}` with a 1px left divider at rgba(232,216,92,0.18); each holds a small mono compare-label in `{colors.yellow-2}`, an italic h3, an italic lead, and a numbered list.
- **28px accent rule**: 28px × 1px bar in `{colors.teal}`, a small kicker separator or chapter accent.
- **Image placeholder**: dashed hairline rectangle, faint navy interior (`rgba(42,56,112,0.12)`), centered Courier Prime label, minimum 28vh height.
- **Chart bars**: flat vertical rectangles in `{colors.yellow-3}` by default, `{colors.yellow}` for the highlighted bar, 1px hairline baseline, values in Courier Prime `{typography.bar-val}`.

## Don'ts

- Don't introduce a second background color — compare layouts use near-identical navy shades, not contrasting backgrounds.
- Don't render headlines in upright roman; roman appears only as the `<em>` mechanism.
- Don't add drop shadows, rounded corners, or gradients.
- Don't use yellow for the quote-mark glyph or kickers — those moments are teal.
- Don't use bullet dots or em-dashes; lists are mono-counter numbered in teal.
- Don't animate the slides; transitions and entrance animations are 0 duration.
- Don't omit the pin-annotation on any slide.
- Don't introduce a third typeface beyond Cormorant Garamond, DM Sans, Courier Prime.
- Don't crowd slides edge-to-edge; if a slide feels crowded, remove content rather than shrinking text or padding.

## Iteration Guide

1. New headline: italic Cormorant Garamond 400 in `{colors.yellow}`; emphasized phrase switches to upright roman 600 in `{colors.emphasis-yellow}`.
2. New slide: pin-annotation bottom-left, 1–3 Courier Prime teal lines (counter plus short typed phrases).
3. New kicker, list counter, or 28px rule: `{colors.teal}` — teal is reserved for these plus the quote-mark and pin-note.
4. New list: numbered with Courier Prime mono counters in teal.
5. New layout: content centered, sparse, generous empty navy around it.
6. New background: none — only `{colors.navy}` (compare uses slight navy variants, never a different hue).
7. New font: forbidden; the three families are the entire stack.
8. New chart, table, or data display: 1px hairlines at 20% yellow, no heavier borders, shadows, or rounded chrome.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/vellum-detail.md` — source-template canvas, responsive/scaling, presenter, and print behavior; CJK (Chinese) pairing, loading, adjustments, and gaps; known implementation gaps. Open with `muse.read` when building CJK content, reproducing source-template behavior, or checking a limitation.
