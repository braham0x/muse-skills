---
version: alpha
name: 8-Bit Orbit
description: Retro-futuristic pixel-art presentation system — 16-bit arcade nostalgia with editorial discipline. Tektur display, Chakra Petch body, Space Mono HUD labels. Deep cosmic navy lit by cyan, hot pink, and yellow neons plus soft lavender. Depth from stacked hard offset shadows in 4px increments, CRT scanlines, grain, vignettes, and animated starfields. Between an arcade cabinet and a Tron-era boardroom — unmistakably digital, intentionally lo-fi, engineered to feel just booted up.

colors:
  dark-void: "#0A0E27"
  deep-navy: "#0F1B3D"
  neon-cyan: "#5EDCF4"
  neon-pink: "#F0A6CA"
  neon-yellow: "#F4D03F"
  soft-lavender: "#E2D5F2"
  white: "#FFFFFF"

shadows:
  pixel-stack-cyan-yellow: "4px 0 0 0 {colors.deep-navy}, 0 4px 0 0 {colors.deep-navy}, 4px 4px 0 0 {colors.deep-navy}, 8px 4px 0 0 {colors.neon-yellow}, 4px 8px 0 0 {colors.neon-yellow}, 8px 8px 0 0 {colors.neon-yellow}"
  pixel-stack-pink-cyan: "4px 0 0 0 {colors.deep-navy}, 0 4px 0 0 {colors.deep-navy}, 4px 4px 0 0 {colors.deep-navy}, 8px 4px 0 0 {colors.neon-cyan}, 4px 8px 0 0 {colors.neon-cyan}, 8px 8px 0 0 {colors.neon-cyan}"
  pixel-l-shape: "4px 0 0 0 {colors.deep-navy}, 0 4px 0 0 {colors.deep-navy}, 4px 4px 0 0 {colors.deep-navy}"
  pixel-text-shadow: "4px 4px 0 {colors.neon-yellow}, 8px 8px 0 {colors.deep-navy}"
  pixel-text-shadow-small: "3px 3px 0 {colors.deep-navy}"
  card-offset: "6px 6px 0 rgba(15, 27, 61, 0.15)"
  card-featured: "8px 8px 0 {colors.neon-yellow}"

typography:
  pixel-hero: { fontFamily: "'Tektur', cursive", fontSize: "clamp(48px, 10vw, 128px)", fontWeight: 900, lineHeight: 1.05, letterSpacing: 0.04em }
  display: { fontFamily: "'Tektur', cursive", fontSize: "clamp(32px, 5vw, 64px)", fontWeight: 700, lineHeight: 1.15 }
  headline: { fontFamily: "'Tektur', cursive", fontSize: "clamp(24px, 3.5vw, 45px)", fontWeight: 700, lineHeight: 1.15 }
  subhead: { fontFamily: "'Tektur', cursive", fontSize: "clamp(17.6px, 2vw, 24px)", fontWeight: 700, lineHeight: 1.15 }
  stat-number: { fontFamily: "'Tektur', cursive", fontSize: "clamp(32px, 4vw, 56px)", fontWeight: 900, lineHeight: 1 }
  body: { fontFamily: "'Chakra Petch', sans-serif", fontSize: "clamp(14.4px, 1.2vw, 18.4px)", fontWeight: 400, lineHeight: 1.7 }
  hero-tagline: { fontFamily: "'Chakra Petch', sans-serif", fontSize: "clamp(14.4px, 1.5vw, 19.2px)", fontWeight: 400, lineHeight: 1.8 }
  quote-body: { fontFamily: "'Chakra Petch', sans-serif", fontSize: "clamp(17.6px, 2.2vw, 25.6px)", fontWeight: 500, lineHeight: 1.8 }
  label-pill: { fontFamily: "'Space Mono', monospace", fontSize: 12px, fontWeight: 700, lineHeight: 1, letterSpacing: 0.2em, textTransform: uppercase }
  label-eyebrow: { fontFamily: "'Space Mono', monospace", fontSize: 13.6px, fontWeight: 400, lineHeight: 1, letterSpacing: 0.3em, textTransform: uppercase }
  badge: { fontFamily: "'Space Mono', monospace", fontSize: 11.2px, fontWeight: 400, lineHeight: 1, letterSpacing: 0.1em, textTransform: uppercase }
  chart-value: { fontFamily: "'Space Mono', monospace", fontSize: 12px, fontWeight: 700, lineHeight: 1 }
  chart-label: { fontFamily: "'Space Mono', monospace", fontSize: 11.2px, fontWeight: 400, lineHeight: 1, letterSpacing: 0.05em }
  date-chip: { fontFamily: "'Space Mono', monospace", fontSize: 11.2px, fontWeight: 400, lineHeight: 1 }
  counter: { fontFamily: "'Space Mono', monospace", fontSize: 12.8px, fontWeight: 400, lineHeight: 1, letterSpacing: 0.15em }

spacing:
  pixel-unit: 4px
  pad-slide-y: "3vh"
  pad-slide-x: "4vw"
  pad-card-lg: "32px 40px"
  pad-card-md: "28px"
  pad-card-sm: "16px 20px"
  gap-grid-lg: 32px
  gap-grid-md: 24px
  gap-grid-sm: 16px
  content-max-width: 1200px

canvas:
  width: 100vw
  height: 100vh

components:
  label-pill:
    background: "{colors.deep-navy}"
    color: "{colors.neon-yellow}"
    padding: "6px 14px"
    fontSize: 12px
    fontWeight: 700
    letterSpacing: 0.2em
    textTransform: uppercase
    fontFamily: "'Space Mono', monospace"
    description: "Universal section tag; variants swap text to cyan or pink on the navy fill."
  pixel-button:
    background: "{colors.neon-cyan}"
    color: "{colors.deep-navy}"
    padding: "16px 36px"
    fontFamily: "'Tektur', cursive"
    fontWeight: 700
    letterSpacing: 0.08em
    textTransform: uppercase
    boxShadow: "{shadows.pixel-stack-cyan-yellow}"
    description: "Signature stacked-shadow CTA; pink variant swaps cyan body for pink, yellow halo for cyan. Hover: translate +2/+2, shadow collapses to 4 steps."
  pixel-corner-bracket:
    width: 24px
    height: 24px
    borderWidth: 4px
    description: "Outward L-shapes, top-left + bottom-right, 8px outside the element. Default cyan; yellow and pink variants."
  feature-card:
    background: "rgba(255, 255, 255, 0.15)"
    backdropFilter: "blur(8px)"
    padding: "32px 24px"
    border: "2px solid rgba(15, 27, 61, 0.2)"
    description: "Frosted-glass card, inset navy L-brackets instead of rounded corners. Light (colored-grid) surfaces."
  stat-block:
    background: "rgba(94, 220, 244, 0.08)"
    border: "2px solid rgba(94, 220, 244, 0.2)"
    padding: "32px 16px"
    description: "Cyan-tinted glass stat tile, cyan L-brackets at opposite corners. Dark surfaces; numeral takes pixel-text-shadow-small over a Space Mono pink label."
  bar-track-light:
    height: 32px
    background: "rgba(15, 27, 61, 0.1)"
    description: "Hbar track on light surfaces; fill solid navy/cyan/pink with yellow offset shadow."
  bar-vertical:
    background: "{colors.neon-cyan}"
    boxShadow: "{shadows.pixel-l-shape}"
    description: "Vertical chart bar, three-piece navy L-shadow; color cycles cyan, pink, yellow."
  timeline-node:
    width: 24px
    height: 24px
    background: "{colors.neon-cyan}"
    border: "4px solid {colors.deep-navy}"
    description: "Square pixel node; active fill swaps to neon-yellow."
  timeline-rail:
    width: 4px
    background: "repeating-linear-gradient(to bottom, {colors.deep-navy} 0px, {colors.deep-navy} 16px, transparent 16px, transparent 24px)"
    description: "Dashed pixel rail between timeline nodes (16px on, 8px off)."
  date-chip:
    background: "{colors.deep-navy}"
    color: "{colors.neon-cyan}"
    padding: "2px 10px"
    fontFamily: "'Space Mono', monospace"
    fontSize: 11.2px
    description: "Inline date marker on timeline events."
  hero-badge:
    border: "2px solid {colors.neon-yellow}"
    color: "{colors.neon-yellow}"
    padding: "8px 16px"
    fontFamily: "'Space Mono', monospace"
    fontSize: 11.2px
    letterSpacing: 0.1em
    textTransform: uppercase
    description: "Outline-only chip, clustered under hero headlines as feature tags."
  bg-grid:
    backgroundColor: "{colors.dark-void}"
    backgroundImage: "linear-gradient(rgba(94, 220, 244, 0.07) 1px, transparent 1px), linear-gradient(90deg, rgba(94, 220, 244, 0.07) 1px, transparent 1px)"
    backgroundSize: "40px 40px"
    description: "40px cyan-on-navy grid for dark surfaces. Pink, cyan, and lavender variants invert: colored ground, low-opacity navy grid."
  scanlines:
    background: "repeating-linear-gradient(0deg, transparent 0px, transparent 2px, rgba(10, 14, 39, 0.04) 2px, rgba(10, 14, 39, 0.04) 4px)"
    mixBlendMode: multiply
    description: "CRT scanline overlay via ::after, z-index 50. Every slide."
  grain:
    opacity: 0.035
    description: "SVG fractal-noise grain via ::before, z-index 49. Every slide."
  crt-glow:
    background: "radial-gradient(ellipse at center, transparent 50%, rgba(10, 14, 39, 0.25) 100%)"
    description: "Radial vignette, CRT bulge; dark surfaces via ::after, z-index 51."
  starfield:
    description: "4-6px colored squares (cyan, yellow, pink), absolute, 3s twinkle. Dark surfaces only."
  pixel-particles:
    description: "Floating 8px colored squares, 8s float. Hero and CTA surfaces."
  nav-dot:
    width: 12px
    height: 12px
    border: "2px solid {colors.neon-cyan}"
    background: transparent
    description: "Hollow square pip, 2px inset cyan fill when active. Fixed vertical rail, right edge."
  quote-line:
    width: 60px
    height: 4px
    background: "{colors.neon-yellow}"
    boxShadow: "4px 4px 0 {colors.deep-navy}"
    description: "Yellow rule with navy offset shadow, separator under quote bodies."
---

## Frontend Slides Fixed-Stage Policy

In `frontend-slides`, generate a **fixed 1920×1080 stage** scaling uniformly to the viewport: 16:9 on every screen including phones, letterbox/pillarbox, never reflow for mobile. This outranks source responsive behavior — viewport-fluid values (`100vw`, `100vh`, `vw`, `vh`, `clamp()`) are proportions to translate into stage coordinates, not live rules. Use `deck-stage.js` or equivalent: one transform scales the stage; verify screenshots for overflow and overlap.

## Overview

8-Bit Orbit is a **retro-futuristic pixel-art presentation system** built on the **4-pixel unit**: every shadow offset, border, corner bracket, and label height resolves to a multiple of 4px. Layouts feel rasterized on an old CRT and dragged into HTML, with scanlines, grain, vignette glow, and animated starfields on every surface.

Three type faces, locked to their roles: **Tektur** (chunky display) for headlines, hero text, and stat numerals; **Chakra Petch** (humanist sans) for body; **Space Mono** for labels, badges, chart values, dates, and counters — wide-tracked mono reads as HUD readout, not caption. Never substitute or mix roles.

**Deep navy is the ground** (`{colors.dark-void}`, `{colors.deep-navy}`), lit by **three neons** — cyan, pink, yellow — plus soft lavender. Surfaces alternate dark navy (cyan grid, white text, neon accents) with colored grounds (pink/cyan/lavender, navy text, navy grid at low opacity). Neons are never body text — headlines, stat numerals, accent rules, and label fills only, so they feel illuminated rather than printed.

Depth is **stacked hard offset shadows**: six-piece button shadow (three navy offsets at 4px, three colored halo offsets at 8px), two-layer hero text shadow (yellow +4/+4, navy +8/+8), 6px navy or 8px yellow card shadows — all hard-edged, zero blur, down-right only, plus the always-on **scanlines + grain + CRT glow** trio.

**Density: moderately dense, atmospherically loaded.** Clean surfaces look broken — without the overlays and grid, type reads as generic web typography. Always layer the atmosphere; inside content regions keep breathing room (24–32px card gaps, heavy stat padding, hero text dominating). A typical slide: one display moment plus a small constellation of badges, labels, a chart, or a grid on a decorated background.

## Colors

- **Dark Void** (`{colors.dark-void}` — `#0A0E27`): deepest ground, `<body>` and dark-grid base; black-with-blue-bias under the vignette.
- **Deep Navy** (`{colors.deep-navy}` — `#0F1B3D`): structural color — shadow stacks, label fills, dark cards, button text on neon, chart bar text. Ground and figure against the void.
- **Neon Cyan** (`{colors.neon-cyan}` — `#5EDCF4`): primary glow — headlines on dark, primary button fill, stat numerals, primary chart bars, timeline nodes, nav dots, corner brackets, dark-surface grid lines at 7% opacity.
- **Neon Pink** (`{colors.neon-pink}` — `#F0A6CA`): warm accent — colored surface ground (navy-on-pink grid), secondary button fill, secondary chart bars, pixel-avatar mouth, tertiary brackets.
- **Neon Yellow** (`{colors.neon-yellow}` — `#F4D03F`): high-key alert — button shadow halos, featured-tier card shadow, active timeline node, hero badges, label-pill text, quote-line, text-shadow layer 1.
- **Soft Lavender** (`{colors.soft-lavender}` — `#E2D5F2`): calm pastel surface for reprieve from neon-on-navy, same etched-navy grid.
- **White** (`{colors.white}` — `#FFFFFF`): text on dark/neon surfaces only, never a slide background.

Defaults: surface `{colors.dark-void}` + 40px cyan grid (`{components.bg-grid}`) + scanlines/grain/crt-glow. Headlines cyan on dark (`{shadows.pixel-text-shadow}` hero, `{shadows.pixel-text-shadow-small}` below), deep-navy on colored grids — neon on neon is illegible. Body `rgba(255, 255, 255, 0.7)` on dark, `rgba(15, 27, 61, 0.75)` on colored. Pill navy/yellow (cyan or pink text if contrast holds). Accents, stat numerals, and brackets cyan; chart order cyan → pink → yellow. Softer/warmer slide: navy-on-pink, navy-on-cyan, or navy-on-lavender grid; typographic rules stay.

## Typography

**Tektur** is wide-bodied and semi-pixelated; its chunkiness is the arcade signal — replacing it with Inter or Space Grotesk breaks the aesthetic. It also carries quote marks and large numerals. **Chakra Petch** reads cleanly at 14–22px and sits beside Tektur without fighting it. **Space Mono** is exclusively chrome: labels, captions, badges, chart values/axes, counters, date chips. No Tektur body, no Chakra Petch chrome, no Space Mono headlines.

Token uses (sizes/weights in frontmatter): `pixel-hero` cover/CTA display only; `display` section opener; `headline` primary section headline — the workhorse, default when unsure; `subhead` region/card title; `stat-number` stat numeral; `body` paragraph; `hero-tagline` lede under a pixel-hero; `quote-body` quote text; `label-pill` pill text; `label-eyebrow` standalone eyebrow; `badge` hero badge; `chart-value`/`chart-label` chart numerals/labels; `date-chip` timeline date; `counter` slide counter (`NN / NN`).

Signature treatments, non-optional for their element type:

- Every pixel-hero carries `4px 4px 0 {colors.neon-yellow}, 8px 8px 0 {colors.deep-navy}` on cyan text; every stat numeral carries `3px 3px 0 {colors.deep-navy}`. Without them, display type reads flat and untreated.
- Every Space Mono element is uppercase with wide tracking: ≥0.05em chart labels, 0.08–0.2em pills and badges, 0.3em standalone eyebrows, exactly 12px / 0.2em inside the label pill. Sentence-case mono does not exist here; mono without tracking reads as code, not HUD.
- Tektur keeps native letter-spacing or slight positive (+0.04em at hero scale); negative tracking compresses it into a different face.
- Chakra Petch body line-height ≥1.6 (tokens run 1.7–1.8); tighter bleeds into unreadable.
- Chart bar values and axis labels are always Space Mono, never Tektur or Chakra Petch.

Voice contrast is **chunky display ↔ humanist body ↔ wide-tracked mono chrome**. No italic in display or body (only the implicit tilt on decorative pixel elements). Tektur is planted and left-aligned; centering only on hero and CTA titles. Chakra Petch is calm: left-aligned, sentence-case, no letter-spacing, never uppercase — uppercase is reserved for Space Mono and Tektur display.

## Layout

Every measurement snaps to the **4px grid**: borders 2px or 4px, shadow offsets 4px or 8px, corner brackets 24×24 with 4px stroke, background grid 40px (10 × pixel-unit), card padding in multiples of 8 (16, 24, 32, 48). This discipline makes the system feel rasterized rather than vector. Source proportions: slide padding `3vh 4vw`, inner `slide-content` capped at 1200px and centered — translate both into stage coordinates under the fixed-stage policy.

Persistent chrome on every slide:

- **Navigation dot rail** — vertical stack of 12×12 cyan-bordered squares, fixed `right: 24px`, vertically centered; active state fills the inner 8×8 with cyan.
- **Slide counter** — Space Mono `01 / 10`, fixed `bottom: 24px`, horizontally centered, dark-navy semi-transparent pill.
- **Nav hint** — `USE KEYS ↑ ↓`, Space Mono 11px at 50% opacity, fixed `bottom: 24px; right: 24px`.

Cursor is `crosshair` deck-wide, another arcade signal.

Overlay stack: surface grid; grain z-49 (opacity 0.035); scanlines z-50 (multiply); CRT vignette z-51 (dark only — colored surfaces take scanlines + grain); starfield/particles z-1 inside the surface; `.slide-content` z-10. Without it a slide looks like a wireframe. Starfields/particles go on dark hero and CTA surfaces. Animated elements (starfield, particles, chart-bar grow, counter rollup) respect `prefers-reduced-motion`; the non-animated overlays stay on always.

## Depth and Elevation

Three shadow patterns, all zero-blur and down-right in 4px steps:

- **Three-step navy L-shape** (`{shadows.pixel-l-shape}`) — offsets at `4px 0`, `0 4px`, `4px 4px` in deep-navy; chart bars and small elevated chrome.
- **Six-step button cascade** (`{shadows.pixel-stack-cyan-yellow}` / `{shadows.pixel-stack-pink-cyan}`) — three navy offsets at 4px, then three colored halo offsets at 8px behind; exclusively `{components.pixel-button}`.
- **Two-layer text-shadow** (`{shadows.pixel-text-shadow}` / `{shadows.pixel-text-shadow-small}`) — yellow +4/+4 then navy +8/+8, or navy +3/+3 at stat scale; every Tektur display element.

Cards: `{shadows.card-offset}` (`6px 6px 0 rgba(15, 27, 61, 0.15)`) for non-featured tiers on light surfaces; `{shadows.card-featured}` (`8px 8px 0 {colors.neon-yellow}`) for the featured tier, paired with a `-12px` translateY lift. A blurred drop shadow exists nowhere in the system.

L-brackets (`{components.pixel-corner-bracket}`) replace full outlines: top-left + bottom-right imply a frame without enclosing it. On stat blocks and feature cards they sit inset `-2px` at opposite corners, breaking the cell edge slightly.

## Shapes and Treatment

Border radius is effectively zero — rounded buttons, cards, or pill chips break the pixel aesthetic immediately; radius is reserved for SVG donut chart geometry only. Even nav dots are square pips, not circles.

Border weights: **2px solid** feature-card outlines, hero badges, nav dots, stat-block frames, chart-bar inline edges; **3px** chart axes inside SVG charts (deep-navy); **4px solid** corner brackets, timeline node borders, quote-line, button inner pixel-bevel. Borders are always solid navy or neon, never dashed except the timeline rail (`{components.timeline-rail}`, 16px-on / 8px-off repeating gradient mimicking a pixel-dashed line).

Core components are specified in the frontmatter: label pill (universal eyebrow — never substitute a plain text eyebrow), pixel button, corner bracket, feature card, stat block, bar track/bar, timeline node/rail, date chip, hero badge, grid/scanlines/grain/crt-glow, starfield, pixel particles, nav dot, quote-line. Decorative modules (pixel face, tier card, pixel landscape) are in the detail file.

## Rules

- Apply scanlines + grain + CRT vignette to every slide (vignette on dark surfaces); never omit the overlay stack, even on chart- or table-heavy slides.
- Headlines cyan on dark, deep-navy on colored grids; never neon text on a neon surface.
- Pixel-hero gets `{shadows.pixel-text-shadow}`, stat numerals `{shadows.pixel-text-shadow-small}`.
- Snap every measurement to the 4px unit; off-grid values break the rasterized feel.
- Tektur display, Chakra Petch body, Space Mono chrome — exclusively; no font substitution, no cross-mixing, no Tektur sentence-case body runs, no Chakra Petch labels.
- Eyebrows go in `{components.label-pill}`; pair every navy region with at least one neon glow (text, chart bar, bracket, or button halo) — pure navy reads as dead screen.
- Charts cycle cyan → pink → yellow with Space Mono numerals and labels.
- No rounded corners, no blurred shadows, no off-axis (left/upward) shadow offsets, and no colored text shadow except the yellow→navy cascade. Every new slide gets the 40px etched grid surface under the overlays.
- No fourth neon: the palette is cyan + pink + yellow + lavender pastel; green or orange breaks the curated trio.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/8-bit-orbit-detail.md` — decorative modules (pixel face, tier card, pixel landscape), source-template responsive/presenter/print behavior, CJK pairing and adjustments, and known implementation gaps. Open with `muse.read` when building CJK content, reproducing source-template behavior, or checking a limitation.
