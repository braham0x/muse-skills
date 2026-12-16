---
version: alpha
name: Scatterbrain
description: "A Post-it-note-and-cork-board presentation system. Every content block is a colored sticky note on a textured paper or cork surface, layered with red thumbtacks, masking tape, and doodles. Display type is Shrikhand (chunky decorative display serif); body is Zilla Slab (friendly slab serif); handwritten emphasis is Caveat. Pastel sticky-note colors (yellow, blue, pink, green, orange, purple) on cream paper / cork / warm gradient backgrounds, borrowed from creative-workshop wall art and brainstorming boards: scattered rotations, pin / tape / drop-shadow combinations, warmth and tactile creative-process energy."

colors:
  yellow: "#ffe066"
  yellow-deep: "#ffd43b"
  blue: "#a5d8ff"
  blue-deep: "#74c0fc"
  pink: "#ffc9c9"
  pink-deep: "#ff9f9f"
  green: "#b2f2bb"
  green-deep: "#8ce99a"
  orange: "#ffcc80"
  purple: "#d0bfff"
  cream: "#faf8f3"
  paper: "#f7f5f0"
  ink: "#2d2a26"
  ink-light: "#5c5750"
  shadow: "rgba(45, 42, 38, 0.15)"
  shadow-deep: "rgba(45, 42, 38, 0.25)"

typography:
  display-hero: {fontFamily: "'Shrikhand', cursive", fontSize: "clamp(2.5rem, 5vw, 4.5rem)", fontWeight: 400, lineHeight: 1.1, letterSpacing: 0.02em}
  statement: {fontFamily: "'Shrikhand', cursive", fontSize: "clamp(2rem, 4vw, 3.5rem)", fontWeight: 400, lineHeight: 1.1, letterSpacing: 0.02em}
  headline: {fontFamily: "'Shrikhand', cursive", fontSize: "clamp(1.8rem, 3.5vw, 3rem)", fontWeight: 400, lineHeight: 1.1, letterSpacing: 0.02em}
  title: {fontFamily: "'Shrikhand', cursive", fontSize: "clamp(1.3rem, 2.5vw, 1.8rem)", fontWeight: 400, lineHeight: 1.1, letterSpacing: 0.02em}
  body: {fontFamily: "'Zilla Slab', serif", fontSize: "clamp(1rem, 1.5vw, 1.25rem)", fontWeight: 400, lineHeight: 1.7}
  list-item: {fontFamily: "'Zilla Slab', serif", fontSize: "1.1rem", fontWeight: 400, lineHeight: 1.6}
  handwritten: {fontFamily: "'Caveat', cursive", fontSize: "clamp(1.2rem, 2vw, 1.6rem)", fontWeight: 400, lineHeight: 1.4}
  handwritten-lg: {fontFamily: "'Caveat', cursive", fontSize: "clamp(1.4rem, 2.5vw, 2rem)", fontWeight: 600, lineHeight: 1.3}
  handwritten-sm: {fontFamily: "'Caveat', cursive", fontSize: "clamp(1.2rem, 1.5vw, 1.4rem)", fontWeight: 500, lineHeight: 1.3}
  label-script: {fontFamily: "'Caveat', cursive", fontSize: "0.9rem", fontWeight: 400, lineHeight: 1.2, letterSpacing: 0.15em, textTransform: uppercase}
  stat-value: {fontFamily: "'Shrikhand', cursive", fontSize: "1.8rem", fontWeight: 400, lineHeight: 1.1}
  caption-subtitle: {fontFamily: "'Zilla Slab', serif", fontSize: "1.3rem", fontWeight: 400, lineHeight: 1.6}

spacing:
  slide-pad: 3rem
  post-it-pad-lg: "3rem 4rem"
  post-it-pad-md: "2.5rem"
  post-it-pad-sm: "1.5rem"
  post-it-pad-statement: "3.5rem 4rem"
  gap-lg: "3rem"
  gap-md: "2.5rem"
  gap-sm: "2rem"

canvas:
  width: 100vw
  height: 100vh

components:
  bg-cork: {backgroundLayers: "radial-gradient ellipse + linear-gradient (warm browns) + SVG plus-sign pattern at 15% opacity", description: "Cork-board background: warm tan/brown gradient, faint plus-sign cork texture. For 'wall of pinned notes' slides."}
  bg-paper: {backgroundLayers: "linear-gradient (cream) + 40px grid lines at 8% opacity", description: "Desk-paper background: cream gradient, faint 40px grid. For 'notes arranged on a desk' slides."}
  bg-warm: {backgroundLayers: "multiple radial-gradients (yellow/blue/pink soft glows) + linear-gradient cream base", description: "Warm gradient background: soft yellow/blue/pink glows on cream. For softer, hero/atmospheric slides."}
  grain-overlay: {backgroundImage: "SVG fractal-noise filter, 256×256 tile", opacity: 0.04, zIndex: 9999, description: "Fixed full-viewport grain above all content. Always present."}
  post-it: {padding: "2rem", boxShadow: "2px 3px 15px {colors.shadow}, 0 1px 3px {colors.shadow-deep}", description: "Colored sticky-note base, slight lift off the surface. Fill from the post-it palette or white."}
  post-it-yellow: {background: "linear-gradient(135deg, {colors.yellow} 0%, {colors.yellow-deep} 100%)", description: "Default sticky. 135° light-to-deep gradient."}
  post-it-blue: {background: "linear-gradient(135deg, {colors.blue} 0%, {colors.blue-deep} 100%)", description: "Secondary sticky."}
  post-it-pink: {background: "linear-gradient(135deg, {colors.pink} 0%, {colors.pink-deep} 100%)", description: "Warm-accent sticky."}
  post-it-green: {background: "linear-gradient(135deg, {colors.green} 0%, {colors.green-deep} 100%)", description: "Cool-accent sticky."}
  post-it-orange: {background: "{colors.orange}", description: "Flat fill, no gradient. Tertiary accent."}
  post-it-purple: {background: "{colors.purple}", description: "Flat fill, no gradient. Tertiary accent."}
  post-it-white: {background: "#fff", border: "2px solid {colors.ink}", description: "Plain/neutral note for timelines and comparisons; border keeps it visible on cream/paper."}
  pin: {width: 16px, height: 16px, position: "::before, top: -12px, centered", background: "radial-gradient(circle at 30% 30%, #ff6b6b, #c92a2a)", boxShadow: "0 2px 4px {colors.shadow-deep}, inset -2px -2px 4px rgba(0,0,0,0.2)", description: "Default red thumbtack, 3D bead highlight."}
  pin-blue: {background: "radial-gradient(circle at 30% 30%, #4dabf7, #1864ab)", description: "Blue thumbtack variant."}
  pin-green: {background: "radial-gradient(circle at 30% 30%, #69db7c, #2f9e44)", description: "Green thumbtack variant."}
  pin-gold: {background: "radial-gradient(circle at 30% 30%, #ffd43b, #f59f00)", description: "Gold thumbtack variant."}
  tape: {width: 80px, height: 25px, position: "::after, top: -15px, centered, rotate(-2deg)", background: "rgba(255, 255, 255, 0.4)", border: "1px solid rgba(255, 255, 255, 0.3)", description: "Translucent masking tape across the top-center. Often combined with .pin."}
  card-rotation: {rotation: "±1° to ±15°", description: "Statement/feature cards ±1–3°; accent/floating notes ±5–15°. Alternate direction across adjacent notes."}
  feature-icon: {width: 60px, height: 60px, border: "3px solid {colors.ink}", borderRadius: "50%", fontFamily: "'Shrikhand', cursive", fontSize: 1.5rem, description: "Round category marker with a single character, atop feature post-its."}
  versus-circle: {width: 60px, height: 60px, background: "{colors.ink}", color: "{colors.paper}", borderRadius: "50%", fontFamily: "'Shrikhand', cursive", fontSize: 1.2rem, boxShadow: "0 2px 8px {colors.shadow-deep}", description: "'vs'/'and' connector, absolutely centered between two compare-cards."}
  photo-frame: {background: "#fff", padding: "1rem", boxShadow: "2px 3px 15px {colors.shadow}", rotation: "±1° to ±2°", description: "Polaroid frame; inner image area 4:3."}
  chart-canvas: {background: "#fff", padding: "2.5rem", boxShadow: "2px 3px 15px {colors.shadow}", rotation: "±1°", description: "White card hosting an inline SVG chart; fills from the post-it palette."}
  stat-row: {borderBottom: "1px dashed rgba(45, 42, 38, 0.2)", padding: "1rem 0", description: "Zilla Slab label + Shrikhand value row inside a stat post-it."}
  doodle: {opacity: 0.15, stroke: "{colors.ink}", strokeWidth: 3, description: "Corner SVG mark — circle, squiggle, triangle, line, or X+ pair. 0–2 per slide."}
  timeline-connector: {height: 60px, pathStyle: "Q (quadratic) bezier curve at 0.3 opacity, stroke-dasharray '8 4', polygon arrowhead at end", description: "Dashed curve between timeline nodes; direction alternates row to row."}
  custom-cursor: {cursor: "URL data-svg red-and-white thumbtack, 24×24, hotspot 12×12", description: "Thumbtack cursor over any slide."}
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; letterbox or pillarbox, but do not reflow slide content for mobile.

This policy outranks any source-template responsive behavior. If the detail file describes viewport-fluid behavior (`100vw`, `100vh`, `vw`, `vh`, `clamp()`), treat those values as design proportions to translate into 1920×1080 stage coordinates, not live responsive rules.

Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for text overflow and panel overlap.

## Overview

Scatterbrain is a **Post-it-note-and-cork-board presentation system**: every content block is a colored sticky note (`{components.post-it}`) on one of three textured backgrounds — cork board, desk paper, or warm gradient — pinned with thumbtacks and sometimes masking tape. The deck is a creative-workshop wall or thinker's desk; content is the cluster of notes pinned across it.

Three Google Fonts carry distinct roles: **Shrikhand** display (hand-lettered marker pen, not typeset publication), **Zilla Slab** body, **Caveat** hand-script for anything scribbled on the note in pen.

Depth is soft drop shadow + small rotation + pins/tape/doodles over textured ground. This is the one template that embraces soft blurred shadows — most prohibit them — because the metaphor depends on a note lifting off a textured surface.

**Density: medium.** Anchor each slide with 1–4 sticky notes plus 1–2 accent decorations (floating side-notes, doodles). One large centered post-it is a manifesto moment; three feature-cards are a layout slide; a hero post-it with 2–4 small floating accents is a hero spread. Crowding the canvas with overlapping notes collapses the playful energy into chaos; leave enough negative space to read each note.

## Colors

Sticky-note fills: **yellow** #ffe066 → #ffd43b (default, classic sticky), **blue** #a5d8ff → #74c0fc (secondary), **pink** #ffc9c9 → #ff9f9f (warm accent), **green** #b2f2bb → #8ce99a (cool accent) — all 135° gradients — plus flat **orange** #ffcc80 and **purple** #d0bfff as tertiary accents, and bordered **white** #fff for plain/neutral notes in timelines and comparisons. Pair gradient-filled with flat-filled notes for textural variation.

Surfaces: **cream** `{colors.cream}` #faf8f3 inside the paper/warm background gradients; **paper** `{colors.paper}` #f7f5f0 as the page color behind the slides and the inverted text color on ink surfaces. **Ink** `{colors.ink}` #2d2a26 — soft warm charcoal, not pure black — is every headline, border, and doodle stroke; **ink-light** `{colors.ink-light}` #5c5750 is paragraph body, captions, and de-emphasized text (list items and emphasized body take full ink). Shadows: `{colors.shadow}` rgba(45,42,38,0.15) outer, `{colors.shadow-deep}` rgba(45,42,38,0.25) contact layer.

The pastels are pale enough that ink text stays legible on every sticky color without inversion. The seven colors have **no fixed semantic meaning** — yellow is not "warning," green is not "success." They are categorical: the choice signals which note in the cluster this is. Cycle yellow → blue → pink → green → orange → purple in multi-card grids; never repeat one color across all cards.

## Typography

- **Shrikhand** (400, its only weight): every display moment — headlines, statements, titles, feature-icon glyphs, stat values, versus-circle text. Substituting another display serif loses the workshop voice.
- **Zilla Slab** (300–700, italics at 300/400 rarely used): body at 400, light captions at 300, emphasis at 500–700. Emphasis comes from weight or face switching, not italics; underline is not used.
- **Caveat** (400–700): personal notes, side annotations, label-script eyebrows, stat-divider quips, closing sign-offs, decorative asides ("Jot it down before you forget!", ":)").

| Token | Size | Face / weight | Use |
|---|---|---|---|
| `{typography.display-hero}` | 2.5–4.5rem | Shrikhand 400 | Cover/closing oversized headline |
| `{typography.statement}` | 2–3.5rem | Shrikhand 400 | Centered statement, pulled quote |
| `{typography.headline}` | 1.8–3rem | Shrikhand 400 | Primary slide/section headline |
| `{typography.title}` | 1.3–1.8rem | Shrikhand 400 | Card or sub-region title |
| `{typography.caption-subtitle}` | 1.3rem | Zilla Slab 400 | Subtitle below a hero headline |
| `{typography.body}` | 1–1.25rem | Zilla Slab 400 | Paragraph body |
| `{typography.list-item}` | 1.1rem | Zilla Slab 400 | Bulleted/check-marked/compare row |
| `{typography.handwritten}` | 1.2–1.6rem | Caveat 400 | Decorative quip, personal note |
| `{typography.handwritten-lg}` | 1.4–2rem | Caveat 600 | Larger handwritten subtitle |
| `{typography.handwritten-sm}` | 1.2–1.4rem | Caveat 500 | Small accent label |
| `{typography.label-script}` | 0.9rem | Caveat 400 | Eyebrow label, uppercase, 0.15em tracking |
| `{typography.stat-value}` | 1.8rem | Shrikhand 400 | Value in a stat-row |

Defaults are the table's uses. Between headline and title for a card's primary text: headline if the card dominates the slide, title if it is one of several smaller cards. Rhythm is three-face contrast — loud Shrikhand → steady Zilla Slab → personal Caveat; a slide using only one face reads monotonous, all three reads workshop-correct. Line-height: display 1.1, body 1.6–1.7, hand-script 1.3–1.4. Display letter-spacing 0.02em; body untracked.

Signature treatments, non-optional when the element is used: every display headline in Shrikhand (even 1.3rem card titles); every body paragraph and list item in Zilla Slab (Shrikhand body is overproduced and unreadable); every casual note in Caveat (italic Zilla loses the hand-drawn voice); every label-script eyebrow uppercase at 0.15em tracking (untracked Caveat reads as body cursive, tracked caps read as a categorical label); every feature-icon a 3px ink circle with a Shrikhand glyph; every headline post-it pinned; every hero/statement post-it pinned **and** taped — the "officially posted" treatment.

## Backgrounds and Post-its

Each slide picks one background and varies it across the deck for tactile variety: `{components.bg-cork}` for wall-of-notes energy, `{components.bg-paper}` for desk-surface focus, `{components.bg-warm}` for morning-light atmosphere. Never let post-its float on plain white — the textured ground is foundational. The fixed SVG grain overlay (`{components.grain-overlay}`, 4% opacity) sits above all content on every slide and ties the deck to its paper register.

Every post-it carries the standard shadow `2px 3px 15px {colors.shadow}, 0 1px 3px {colors.shadow-deep}` — the 15px-blur outer layer suggests the note hovers off the surface, the 1px contact layer grounds its bottom edge — plus a small rotation: hero/statement/feature ±1–3°, accent/floating/closing-cluster ±5–15°, never beyond ±15° (hand-placed becomes wonky), directions alternating across adjacent notes so nothing aligns to a grid and the cluster never reads as a tilted canvas.

Pins (`{components.pin}`, 16px red thumbtack via `::before` at top-center; blue/green/gold variants match the note color when variety is wanted) mark every primary post-it — a pinless headline note reads as floating and undefined. Tape (`{components.tape}`, 80×25px translucent strip via `::after`, rotated −2°) is sparing: hero/statement notes get pin + tape together. The custom thumbtack cursor (`{components.custom-cursor}`) is the only persistent chrome — there is no progress bar, slide counter, or nav hint.

## Layout

Composition patterns: centered single-card (statement, closing, RSVP); 2- or 3-column grid of post-its at small rotations; chart + legend (white chart-card beside a colored legend note); image + text (polaroid photo-frame beside a text cluster); free cluster (hero note with 2–4 small accents); timeline rows; compare (two post-its, ink versus-circle centered between them). Doodles sit in unoccupied corners in every pattern.

Spacing: slide padding `{spacing.slide-pad}` 3rem; post-it padding lg `3rem 4rem` (hero/title), statement `3.5rem 4rem`, md `2.5rem` (standard), sm `1.5rem` (small accent); gaps lg 3rem (multi-column), md 2.5rem (feature grid), sm 2rem (timeline rows).

## Shapes and Components

Radius: 0px on all post-its, chart-cards, photo-frames, diagram-canvases, and compare-cards; 50% only for feature-icons, versus-circles, and pins; 3px on chart-bar `<rect>` corners for friendliness. Borders are always ink, never colored: 2px solid ink on white notes and chart SVG strokes, 3px solid ink on feature-icon circles and doodle paths, 1px dashed rgba(ink,0.2) stat-row dividers, 1px solid rgba(ink,0.1) compare-list dividers.

- **Feature icon** (`{components.feature-icon}`) — 60px ink-ringed circle, one Shrikhand character (letter, number, symbol) as category marker atop a feature post-it.
- **Versus circle** (`{components.versus-circle}`) — 60px ink disc, cream Shrikhand text, own drop shadow, absolutely centered between compare-cards.
- **Photo frame** (`{components.photo-frame}`) — polaroid: white, 1rem padding, 4:3 inner image, single-layer soft shadow, ±1–2°.
- **Chart / diagram canvas** (`{components.chart-canvas}`) — white card, 2.5rem padding, single-layer soft shadow, ±1°, hosting an inline SVG bar/donut/pie chart. Fills from the post-it palette (yellow, blue, pink, green); axis labels Zilla Slab, value labels Caveat; legend rows ink text.
- **Stat row** (`{components.stat-row}`) — Zilla Slab label, Shrikhand stat-value, dashed ink-alpha divider below.
- **Timeline row** — left post-it node (phase label, Caveat caption) + center dashed-bezier connector (`{components.timeline-connector}`: quadratic curve, 0.3 opacity, dash `8 4`, triangle arrowhead, curve direction alternating) + right white-bordered content post-it; even rows reverse via `flex-direction: row-reverse`.
- **Doodle** (`{components.doodle}`) — corner SVG circle, squiggle, triangle, line, or X+ pair, 3px ink stroke at 0.15 opacity; 1–2 per slide is plenty.

## Don'ts

Don't: omit background textures or the grain overlay; substitute another display face for Shrikhand or another script for Caveat; set headlines in Zilla Slab or body in Shrikhand; assign semantic meaning to post-it colors; rotate past ±15° or all notes the same direction; use white fill without the 2px ink border (invisible on cream); omit the pin on a headline post-it; crowd a slide with overlapping notes (1–4 main + 1–2 accents is the ceiling).

## Iteration Guide

1. New slide: pick cork, paper, or warm background; vary across the deck; keep the 4% grain overlay.
2. New content block: a post-it in one of seven colors — yellow default, cycle for multi-card variety.
3. Rotate it: hero/statement ±1–3°, accent/floating ±5–15°, alternating direction from its neighbors.
4. Apply the standard soft drop shadow.
5. Pin every primary post-it (red default; blue/green/gold for color cohesion).
6. Add tape to hero/statement/closing notes for the "officially posted" treatment.
7. Headlines Shrikhand, title size for small cards up to display-hero for cover/closing; body Zilla Slab; personal notes Caveat.
8. Feature post-its open with the 60px feature-icon holding one Shrikhand character (A/B/C, 1/2/3, !/✓/✗).
9. Place 1–2 doodles in unoccupied corners at 0.15 opacity.
10. Charts and diagrams go in a white chart-canvas with soft shadow and small rotation; SVG fills from the post-it palette.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/scatterbrain-detail.md` — CJK (Chinese) pairing, loading, and adjustments; source-template viewport/presenter/print behavior; and known implementation gaps. Open with `muse.read` when building CJK content, reproducing source behavior, or checking a limitation.
