---
version: alpha
name: Capsule
description: Playful editorial system — pill containers (9999px, 2px ink outline, soft 4–12px offset shadow) on sun-bleached cream, eight-color candy palette, Bodoni Moda headlines with Space Grotesk body, decorative floating pills as wallpaper. "Memphis-meets-editorial" — a literary magazine at a 1970s ice-cream parlor.

colors:
  cream: "#F5F5F0"
  ink: "#1A1A1A"
  outline: "#1E1E1E"
  white: "#FFFFFF"
  coral: "#E85D4E"
  lime: "#C4D94E"
  lavender: "#C5B5E0"
  sky: "#8BB4F7"
  violet: "#A06CE8"
  yellow: "#F2D160"
  peach: "#F5B895"
  mint: "#A8E6CF"
  shadow: "rgba(26, 26, 26, 0.08)"

color-aliases:
  bg: cream
  fg: ink
  outline: outline                  # same hue family as ink; reserved for stroke role

typography:
  display:
    fontFamily: "Bodoni Moda, serif"
    fontSize: "clamp(3rem, 8vw, 7rem)"
    fontWeight: 800
    lineHeight: 0.9
    letterSpacing: -0.02em
  closing-display:
    fontFamily: "Bodoni Moda, serif"
    fontSize: "clamp(2.5rem, 6vw, 5rem)"
    fontWeight: 800
    lineHeight: 0.95
    letterSpacing: -0.03em
  headline:
    fontFamily: "Bodoni Moda, serif"
    fontSize: "clamp(2rem, 4vw, 3.5rem)"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.02em
  section-headline:
    fontFamily: "Bodoni Moda, serif"
    fontSize: "clamp(1.8rem, 3.5vw, 3rem)"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.01em
  quote-display:
    fontFamily: "Bodoni Moda, serif"
    fontSize: "clamp(1.6rem, 3.5vw, 3rem)"
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: -0.01em
  card-headline:
    fontFamily: "Bodoni Moda, serif"
    fontSize: "1.5rem"
    fontWeight: 700
    lineHeight: 1.1
  stat-number:
    fontFamily: "Bodoni Moda, serif"
    fontSize: "clamp(2rem, 3.5vw, 3rem)"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: -0.03em
  orbit-numeral:
    fontFamily: "Bodoni Moda, serif"
    fontSize: "2.5rem"
    fontWeight: 700
    lineHeight: 1
  body:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "clamp(0.95rem, 1.2vw, 1.15rem)"
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "0.9rem"
    fontWeight: 400
    lineHeight: 1.55
  subtitle:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "clamp(0.8rem, 1.5vw, 1.1rem)"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.15em
    textTransform: uppercase
  pill-text-md:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "0.85rem"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0.12em
    textTransform: uppercase
  pill-text-sm:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "0.7rem"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 0.1em
    textTransform: uppercase
  label:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "0.75rem"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.1em
    textTransform: uppercase
  mini-label:
    fontFamily: "Space Grotesk, sans-serif"
    fontSize: "0.65rem"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: 0.08em
    textTransform: uppercase

spacing:
  pad-lg: "3rem 4rem"
  pad-md: "2rem"
  gap-xl: "4rem"
  gap-lg: "3rem"
  gap-md: "2rem"
  gap-sm: "1.5rem"
  gap-xs: "0.75rem"
  card-pad: "2.5rem 2rem"
  pill-pad-lg: "1.5rem 3.5rem"
  pill-pad-md: "1rem 2.5rem"
  pill-pad-sm: "0.4rem 1.2rem"
  pill-pad-xs: "0.35rem 1rem"

canvas:
  width: 100vw
  height: 100vh

components:
  pill:
    borderRadius: 9999px
    border: "2px solid {colors.outline}"
    fontFamily: "Space Grotesk, sans-serif"
    fontWeight: 500
    letterSpacing: 0.02em
    whiteSpace: nowrap
    description: "The universal container shape. Any text container — chip, button, label, statement-highlight, stat tile, card, bar — is a pill with 2px outline. Background can be any palette accent or white."
  pill-card:
    background: "{colors.white}"
    border: "2px solid {colors.outline}"
    borderRadius: "2rem"
    padding: "{spacing.card-pad}"
    boxShadow: "8px 8px 0 {colors.shadow}"
    description: "Larger pill-shaped card (slightly squared corners at 2rem rather than full pill) for content blocks. Always white background, always shadowed."
  stat-pill:
    background: "{colors.white}"
    border: "2px solid {colors.outline}"
    borderRadius: "2rem"
    padding: "2rem 1.5rem"
    boxShadow: "6px 6px 0 {colors.shadow}"
    description: "Stat tile — pill-shaped white card containing a colored stat number, label, and a tiny accent bar."
  bar-track:
    height: 36px
    background: "{colors.cream}"
    border: "2px solid {colors.outline}"
    borderRadius: 9999px
    overflow: hidden
    description: "Horizontal bar chart track shaped as a pill. Fills use the candy palette."
  bar-fill:
    height: "100%"
    borderRadius: 9999px
    borderRight: "2px solid {colors.outline}"
    description: "Inner bar pill with the value label printed at right edge inside the fill."
  accent-line:
    width: 60px
    height: 4px
    background: "{colors.coral}"
    borderRadius: 9999px
    description: "Pill-shaped 60×4 accent rule. Default color coral; closing-context variant uses 80×4."
  card-icon:
    width: 60px
    height: 60px
    borderRadius: "50%"
    border: "2px solid {colors.outline}"
    fontFamily: "Bodoni Moda, serif"
    fontSize: "1.5rem"
    fontWeight: 700
    description: "Circular pill icon (60px) used as a card mark. Background is an accent color; contains a 1–3 character Roman numeral or letter."
  step-node:
    width: 56px
    height: 56px
    borderRadius: "50%"
    border: "2px solid {colors.outline}"
    background: "{colors.white}"
    fontFamily: "Bodoni Moda, serif"
    fontSize: "1.3rem"
    fontWeight: 700
    boxShadow: "4px 4px 0 {colors.shadow}"
    description: "Circular pill node (56px) used as a timeline step or sequence marker. Step accent color appears as filled-pill class on the node."
  orbit-center:
    width: 160px
    height: 160px
    borderRadius: "50%"
    background: "{colors.lime}"
    border: "2px solid {colors.outline}"
    fontFamily: "Bodoni Moda, serif"
    fontSize: "2.5rem"
    fontWeight: 700
    description: "Large circular pill (160px) used as the gravitational anchor of an orbit composition. Default fill lime; small satellite pills orbit around it."
  diagram-node:
    borderRadius: 9999px
    border: "2px solid {colors.outline}"
    padding: "1rem 2rem"
    boxShadow: "6px 6px 0 {colors.shadow}"
    background: "{colors.white}"
    description: "Flow-diagram node — pill-shaped container with shadow. Connected by 50×4 ink connectors with triangular arrowheads."
  diagram-connector:
    width: 50px
    height: 4px
    background: "{colors.outline}"
    description: "Solid 50×4 ink bar with a triangular arrowhead at the right end, connecting two diagram nodes inline."
  visual-frame:
    borderRadius: "2rem"
    border: "2px solid {colors.outline}"
    boxShadow: "12px 12px 0 {colors.shadow}"
    description: "Large image/illustration frame — slightly squared pill (2rem radius) with thicker 12px offset shadow. Often filled with a tri-stop linear gradient and a dot-pattern overlay."
  grain-overlay:
    position: fixed
    inset: 0
    pointerEvents: none
    zIndex: 9999
    opacity: 0.04
    mixBlendMode: multiply
    backgroundImage: "fractalNoise SVG"
    description: "Subtle film-grain noise overlay applied to the entire viewport at 4% opacity in multiply blend mode. Always present, never absent."
  radial-glow:
    description: "Soft radial gradient wash anchored to a corner or center of a slide background. Uses one of the candy palette colors at 6–15% opacity, blended into the cream canvas. Provides atmospheric warmth without changing the surface color."
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; it may letterbox or pillarbox, but must not reflow slide content for mobile.

This policy outranks source-template responsive behavior: viewport-fluid values in the tokens (`100vw`, `100vh`, `vw`, `vh`, `clamp()`) are design proportions to translate into 1920×1080 stage coordinates, not live responsive rules. Source behavior is kept in the detail file as history only.

Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for both text overflow and panel overlap.

## Overview

Capsule's premise is the **pill**: every text container, icon, bar, and diagram node is a pill (`9999px`, larger panels 2rem) wrapped in a 2px ink outline — inflated and friendly, Memphis / late-70s ice-cream-parlor signage with editorial discipline. No sharp-cornered text containers.

**Bodoni Moda** (high-contrast didone serif) carries display, headlines, stat numerals, card titles, quotes; **Space Grotesk** (geometric sans) carries body, labels, pill text, subtitles — glamorous serif statements plus clean grotesk structure.

Canvas is sun-bleached cream (`{colors.cream}`), magazine paper not screen white; ink (`{colors.ink}`) is text and, as `{colors.outline}`, the universal stroke. The eight candy accents are interchangeable (pill fills, stat numbers, bars, decoration) with no semantic mapping — none means "warning" or "success"; choose by balance, not meaning.

**Density: medium-high atmospheric.** Slides feel populated: one or two substantive content blocks (a pill-card, a stat grid, a diagram) paired with 5–8 decorative floating pills around the edges as typographic confetti. Empty corners or unrelieved cream on a declarative slide read as broken — the palette wants to participate even where the content doesn't require it. Persistent chrome: a full-height nav-dot column at right and a mono slide counter at bottom-right.

## Colors

- **Cream** `{colors.cream}` `#F5F5F0` — default slide surface, bar-track interior, any neutral region wanting paper warmth without pure white.
- **Ink** `{colors.ink}` `#1A1A1A` — headlines and body text. **Outline** `{colors.outline}` `#1E1E1E` — functionally identical, reserved as the 2px stroke on every pill, card, icon, and frame.
- **White** `{colors.white}` — default fill for pill-cards, stat-pills, diagram nodes, and any pill needing highest contrast against cream. Always outlined.
- **Coral** `{colors.coral}` — warm orange-red, the most "voice-y" accent: default accent-line, first card icon in a sequence, most frequent stat-number color. **Lime** `{colors.lime}` — chartreuse; pairs with coral, default orbit-center fill, frequent stat color. **Lavender** `{colors.lavender}` — soft lilac; calming header pill fill, frequent quote-highlight. **Sky** `{colors.sky}` — cornflower, the default third accent beside coral and lime. **Violet** `{colors.violet}` — deeper purple, for when lavender is already in play. **Yellow** `{colors.yellow}` — marigold; title pills, closing pills, anything reading "important / featured." **Peach** `{colors.peach}` — softest accent; floating pills and circular spots. **Mint** `{colors.mint}` — pale aqua; visual-frame gradient and lower-emphasis decor.
- **Shadow** `{colors.shadow}` `rgba(26, 26, 26, 0.08)` — the universal soft hard-offset shadow color. Never use a different shadow color.

Defaults: body text ink at opacity 0.6–0.7; color appears only on stat numerals and inside accent pills. Card fill white; accent-line coral; title- and closing-pill fill yellow; orbit-center lime; decorative pills full saturation, loud on purpose. Default accent sequence coral → lime → sky → violet → yellow → lavender → peach → mint, so the palette doesn't feel random. Pair warm + cool + lime (coral with sky, yellow with lavender, peach with mint); avoid two same-family accents adjacent (two purples, two greens, two warms).

## Typography

Two faces, no third, both loaded from Google Fonts at variable-axis weights: Bodoni Moda (400–900, opsz axis) for display, Space Grotesk (300–700) for body. Bodoni's thin-thick contrast is most pronounced at large sizes, so display weights are always 700+. An inline `<em>` inside a Bodoni headline keeps Bodoni and shifts to italic; a `quote-highlight` inside a Bodoni quote switches the wrapped phrase to a candy pill in Space Grotesk uppercase.

Token uses (sizes/weights in the frontmatter): `display` largest cover/title; `closing-display` conclusive declarative headline; `headline` primary headline on split/two-column layouts; `section-headline` section-opening or centered headline above cards/charts; `quote-display` pull-quote body; `card-headline` card/pillar title; `stat-number` large stat figure; `orbit-numeral` ordinal inside the orbit-center; `body` paragraph; `body-sm` compact card body; `subtitle` uppercase tracked line below a display headline; `pill-text-md` title/closing pill text; `pill-text-sm` small floating pill text; `label` header tag pills and attribution; `mini-label` mini-pill chips in a tag cluster.

Defaults: `section-headline` for the slide's primary text moment (when unsure reach for it, not `card-headline`, which is block-level); `headline` for split layouts; `display` for cover moments; `body` for paragraphs; `label` for inline chips; Bodoni 700 minimum, 800 for the largest display; Space Grotesk body 400; `stat-number` for hero stats.

Signature treatments, non-optional for their element type:

- Every display, headline, stat-number, card-headline, and quote-display element is Bodoni Moda; every body, subtitle, pill-text, label, and chip is Space Grotesk. Neither crosses over.
- Every Bodoni display element uses negative letter-spacing (−0.01em to −0.03em); default tracking reads loose at scale.
- Every Space Grotesk subtitle, label, pill-text, and chip is uppercase with 0.08em+ tracking — the small-text identity signal.
- Bodoni headlines are always `{colors.ink}`, never candy; stat numerals may be colored, and the orbit-center numeral stays ink inside its colored circle.
- Every pill carries the 2px solid outline; every `9999px`/`2rem` container is outlined or sits inside an already-outlined parent.
- Every card or elevated pill carries a hard-offset shadow (below).

Italic appears only inside pull-quote bodies via `<em>`; underline is not used. Pill-encapsulation is the primary emphasis mechanism — wrapping a phrase in a candy pill is this system's bold-italic. Line-height tightens at scale: display 0.9, headline 1.05, body 1.6.

## Layout

Spacing token uses: `pad-lg` default slide outer padding; `gap-xl` major two-column gutter; `gap-lg` section-block spacing; `gap-md` standard inter-element; `gap-sm` tight card-internal; `gap-xs` inline mini-pill gap; `card-pad` pillar-card padding; `pill-pad-lg` title/closing pill; `pill-pad-md` featured pill; `pill-pad-sm` header-tag pill; `pill-pad-xs` mini-pill chip; `pad-md` mid padding.

Every slide layers two baseline atmospheric treatments on the cream canvas — not options: one to three soft radial-gradient accent glows (`radial-gradient(ellipse at X% Y%, rgba(accent, 0.06–0.15), transparent)`) anchored to corners or center, and the fractal-noise grain overlay fixed at `inset: 0`, opacity 0.04, multiply blend, z-index 9999, always identical, never removed.

Decorative pill wallpaper: small pills (60–160px wide, 35–90px tall, some circular) tilted −20° to +25°, placed absolutely on the background, each containing a single uppercase Space-Grotesk word (0.55–0.85rem) on a candy fill. No informational role. Five to eight per cover/closing/quote layout; zero on dense data layouts, which instead get one or two radial glows so the cream never sits flat.

## Depth, Shapes, Components

Depth is a **solid hard-offset shadow** in low-opacity ink, always bottom-right, never blurred: 4px small nodes and small pills, 6px orbit pills / stat-pills / diagram nodes, 8px pillar-cards and chart container, 12px the visual frame. At 8% opacity it reads as a soft lift, not a brutalist stamp; the 2px outline does most of the elevation work. Decorative floating pills and radial glows are flat, no shadow — shadow is reserved for content-bearing containers, separating "content" from "atmosphere" at a glance.

Radius ladder: 9999px all small pills (title, closing, decorative, header tags, mini chips, bar tracks/fills, accent lines, orbit pills, quote highlights, diagram nodes); 2rem larger cards (pillar-cards, stat-pills, chart container, visual frame); 1.5rem the inner dashed frame inside the visual frame; 50% circles (card-icon 60px, step-node 56px, orbit-center 160px, nav dots 10px); 0 only the grain overlay, the slide itself, and gradient regions inside a visual frame.

Borders are always `{colors.outline}`, never colored: 2px solid universal; 2px dashed only on the visual-frame inner frame ("image placeholder"); 4px solid ink only on the timeline line connecting step nodes.

Component notes beyond the frontmatter specs: header tag pills (~0.7rem text, `pill-pad-sm`, typically lavender) center above a section headline; title/closing pills sit above the largest display headline on cover and closing slides. Pillar-cards hold a circular card-icon (1–3 character Roman numeral or letter on an accent fill), a Bodoni card-headline, and a Space Grotesk paragraph, in 3- or 4-card grids. Stat-pills hold a colored Bodoni number, a small uppercase label, and a tiny 40×4 accent bar, in 3- or 4-column grids. Bar fills print the value label at the right edge inside the fill. An orbit composition is the lime center circle with 4–6 tilted satellite pills at 8–45% offsets. Diagram nodes connect by 50×4 ink bars with triangular arrowheads; nodes may carry candy fills, arrows are always ink. The visual frame is filled with a tri-stop gradient (typically lavender → sky → mint) under a dot-grid pattern at 0.15 opacity. Quote-highlights are lime, sky, or another candy. The accent line is 60×4, or 80×4 on closing slides.

## Don'ts

Don't: render any text container with sharp corners; render a pill, card, or icon without the 2px ink outline; color a Bodoni headline; use blurred or re-colored shadows; pair Bodoni with a different sans; uppercase Bodoni headlines (sentence case, title case for proper nouns); sentence-case small Space Grotesk text; introduce a ninth accent color — the eight are the closed palette; shadow decorative floating pills; leave a declarative slide's corners bare.

## Iteration Guide

1. New text container: pill geometry — 9999px small, 2rem cards. No sharp corners.
2. New pill: 2px solid `{colors.outline}` stroke. No unstroked pills.
3. New headline: Bodoni Moda in `{colors.ink}`. No colored serif, no Space Grotesk display.
4. New card: `8px 8px 0 {colors.shadow}` offset (4px small nodes, 12px visual frame). No blur, no re-color.
5. New accent: the eight-color palette in coral → lime → sky → violet → yellow → lavender → peach → mint sequence. No ninth color.
6. New declarative slide (cover, closing, quote, statement): 5–8 floating decorative pills as wallpaper.
7. New data slide: one or two radial accent glows. No flat cream.
8. Inline emphasis in a Bodoni quote: `quote-highlight` pill. No bold; italic only via Bodoni `<em>`.
9. New components inherit pill geometry + 2px outline + 4–12px shadow; if one breaks any of the three, redesign it before adding it.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/capsule-detail.md` — source-template canvas, responsive/scaling, presenter, and print behavior; CJK (Chinese) pairing, loading, adjustments, and gaps; known implementation gaps. Open with `muse.read` when building CJK content, reproducing source-template behavior, or checking a limitation.
