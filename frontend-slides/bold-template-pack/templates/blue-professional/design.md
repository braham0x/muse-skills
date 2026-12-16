---
version: alpha
name: Blue Professional
description: "Consulting-grade presentation system: warm cream canvas (#fdfae7), single saturated cobalt accent (#1e2bfa), Space Grotesk headlines/numerals, Inter body. Cards soft-tinted cobalt at 4% with 1.5px translucent borders, 10-14px radii. Investment-research / McKinsey-briefing register: measured, data-dense, executive-readable."

colors:
  bg: "#fdfae7"
  primary: "#1e2bfa"
  text: "#111111"
  text-muted: "#6b6b6b"
  text-light: "#9a9a9a"
  accent-light: "rgba(30, 43, 250, 0.08)"
  accent-medium: "rgba(30, 43, 250, 0.15)"
  border: "rgba(30, 43, 250, 0.2)"
  card-bg: "rgba(30, 43, 250, 0.04)"
  positive: "#059669"
  negative: "#dc2626"

typography:
  h1: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: "clamp(44.8px, 5vw, 67.2px)", lineHeight: 1.1, letterSpacing: -0.02em}
  h2: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: "clamp(28.8px, 3vw, 41.6px)", lineHeight: 1.1, letterSpacing: -0.02em}
  h3: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 500, fontSize: "clamp(17.6px, 1.8vw, 24px)", lineHeight: 1.3, letterSpacing: -0.02em}
  h4-eyebrow: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: "clamp(13.6px, 1.2vw, 16px)", lineHeight: 1.1, letterSpacing: 0.08em, textTransform: uppercase, color: "{colors.primary}"}
  body: {fontFamily: "'Inter', sans-serif", fontWeight: 400, fontSize: "clamp(13.6px, 1.1vw, 16.8px)", lineHeight: 1.6, color: "{colors.text-muted}"}
  metric-value: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: "clamp(35.2px, 3.4vw, 48px)", lineHeight: 1, color: "{colors.primary}"}
  metric-label: {fontFamily: "'Inter', sans-serif", fontWeight: 600, fontSize: "clamp(15.2px, 1.3vw, 17.6px)", lineHeight: 1.3, color: "{colors.text}"}
  metric-desc: {fontFamily: "'Inter', sans-serif", fontWeight: 400, fontSize: "clamp(12.5px, 0.95vw, 14.4px)", lineHeight: 1.5, color: "{colors.text-muted}"}
  metric-support: {fontFamily: "'Inter', sans-serif", fontWeight: 400, fontSize: "clamp(12px, 0.9vw, 13.6px)", lineHeight: 1.45, color: "{colors.text-muted}"}
  stat-num: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: "clamp(25.6px, 2.4vw, 33.6px)", lineHeight: 1, color: "{colors.primary}"}
  stat-name: {fontFamily: "'Inter', sans-serif", fontWeight: 500, fontSize: "clamp(13.6px, 1vw, 15.2px)", lineHeight: 1.35, color: "{colors.text}"}
  stat-context: {fontFamily: "'Inter', sans-serif", fontWeight: 400, fontSize: 12px, lineHeight: 1.4, color: "{colors.text-light}"}
  agenda-num: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 28.8px, lineHeight: 1, color: "{colors.primary}"}
  insight-num: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: 12.5px, lineHeight: 1.7, letterSpacing: 0.05em, color: "{colors.primary}"}
  split-highlight: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 500, fontSize: "clamp(18.4px, 1.55vw, 24px)", lineHeight: 1.4, color: "{colors.text}"}
  blockquote: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 500, fontSize: "clamp(25.6px, 2.8vw, 38.4px)", lineHeight: 1.35, color: "{colors.text}"}
  quote-mark: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: "128px", lineHeight: 0.5, color: "{colors.primary}", opacity: 0.15}
  step-circle-text: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 20.8px, lineHeight: 1}
  step-title: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: "clamp(15.2px, 1.4vw, 18.4px)", lineHeight: 1.2}
  bar-label: {fontFamily: "'Inter', sans-serif", fontWeight: 500, fontSize: "clamp(12.8px, 1.1vw, 16px)", lineHeight: 1.3, color: "{colors.text}"}
  bar-pct: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: 15.2px, color: "{colors.primary}"}
  tag: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 500, fontSize: 12px, lineHeight: 1, color: "{colors.primary}"}
  counter: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 500, fontSize: 12.8px, lineHeight: 1, letterSpacing: 0.05em, color: "{colors.text-muted}"}
  meta: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 400, fontSize: 12.8px, lineHeight: 1.4, letterSpacing: 0.05em, color: "{colors.text-light}"}
  cite: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 500, fontSize: 12.5px, lineHeight: 1.4, letterSpacing: 0.04em, textTransform: uppercase, color: "{colors.text-muted}"}

spacing:
  pad-slide-x: "4vw"
  pad-slide-y-top: "3.5vw"
  pad-slide-y-bottom: "8.5vh"
  pad-card-lg: "1.5rem 1.6rem"
  pad-card-md: "1.4rem 1.5rem"
  pad-card-sm: "1rem 1.2rem"
  pad-mini: "0.9rem 1rem"
  gap-grid-lg: "3.5rem"
  gap-grid-md: "2rem 3rem"
  gap-grid-sm: "1.5rem"
  gap-cards: "1.2rem"
  gap-mini: "1rem"
  header-margin: "2.5vh"
  accent-line-width: "60px"
  accent-line-height: "4px"

canvas: {width: 100vw, height: 100vh, background: "{colors.bg}"}

radii: {pill: "100px", card-lg: "14px", card-md: "12px", card-sm: "10px", bar: "6px", circle: "50%"}

components:
  card-tinted: {background: "{colors.card-bg}", border: "1.5px solid {colors.border}", borderRadius: 14px, padding: "1.5rem 1.6rem", description: "Primary content card; never solid-colored or full-primary outlined."}
  card-tinted-sm: {background: "{colors.card-bg}", border: "1px solid {colors.border}", borderRadius: 12px, padding: "1.4rem 1.5rem", description: "Stat cells and small data blocks."}
  card-tinted-xs: {background: "{colors.card-bg}", border: "1px solid {colors.border}", borderRadius: 10px, padding: "0.9rem 1rem", description: "Inline mini-stats."}
  detail-block: {background: "{colors.card-bg}", border: "1px solid {colors.border}", borderRadius: 10px, padding: "1rem 1.2rem", description: "Small h3 + bulleted ul; detail-analysis grids."}
  tag-pill: {background: "{colors.accent-light}", color: "{colors.primary}", padding: "0.35rem 0.9rem", borderRadius: 100px, fontFamily: "'Space Grotesk', sans-serif", fontWeight: 500, fontSize: 12px, description: "Slide-header top-right tag."}
  cta-button: {background: "{colors.primary}", color: "{colors.bg}", padding: "0.9rem 2.2rem", borderRadius: 100px, fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: 15.2px, description: "Primary CTA; hover lifts -2px with soft cobalt shadow."}
  nav-btn: {width: 44px, height: 44px, borderRadius: 50%, border: "1.5px solid {colors.border}", background: "{colors.bg}", color: "{colors.primary}", description: "Nav arrow; hover inverts cobalt/cream; disabled 30% opacity."}
  accent-line: {width: 60px, height: 4px, background: "{colors.primary}", borderRadius: 2px, description: "Above cover titles; eyebrow separator."}
  accent-dot: {width: 8px, height: 8px, background: "{colors.primary}", borderRadius: 50%, description: "Decorative inline marker."}
  bar-track: {height: 28px, background: "{colors.accent-light}", borderRadius: 6px, description: "Bar chart track."}
  bar-fill: {height: "100%", background: "{colors.primary}", borderRadius: 6px, description: "Width carries data; animates 0 to value on entry."}
  step-circle: {width: 56px, height: 56px, borderRadius: 50%, background: "{colors.primary}", color: "{colors.bg}", description: "Step marker; sequential opacity 1.0/0.85/0.7/0.55."}
  metric-change-positive: {color: "{colors.positive}", fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: 12.5px, description: "Inline up-arrow + percentage; no fill/border."}
  metric-change-negative: {color: "{colors.negative}", fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: 12.5px, description: "Inline arrow + percentage; no fill/border."}
  insight-list-item: {paddingLeft: "2.6rem", description: "Decimal-leading-zero counter absolute left; cobalt number, default body."}
  split-highlight-block: {background: "{colors.accent-light}", borderLeft: "4px solid {colors.primary}", borderRadius: 12px, padding: "1.3rem 1.5rem", description: "Inline pull-quote in split layouts."}
  progress-bar: {position: "fixed bottom 0 left 0", height: 3px, background: "{colors.primary}", description: "Bottom-edge progress; width grows with slide index."}
  cover-decoration: {background: "{colors.accent-light}", clipPath: "polygon(30% 0, 100% 0, 100% 100%, 0% 100%)", description: "Diagonal panel, right ~35% of cover, angled left cut."}
  cover-dots: {layout: "3x3 grid of 6px cobalt dots at 12px gap, 25% opacity", description: "Cover/open-space decoration."}
  closing-circles: {border: "1px solid {colors.border}", borderRadius: "50%", description: "Concentric 500/360px closing decoration, opacity 0.3-0.4."}
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; it may letterbox or pillarbox, but must not reflow slide content for mobile.

This policy outranks source-template responsive behavior: viewport-fluid values in the tokens (`100vw`, `vw`, `clamp()`) are design proportions to translate into stage coordinates, not live rules.

Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for text overflow and panel overlap.

## Overview

Blue Professional is a consulting-grade system for executive briefings, research deliverables, and quarterly reviews. Its premise is **restraint with one strong commitment**: warm cream (`{colors.bg}` `#fdfae7`) and a single saturated cobalt (`{colors.primary}` `#1e2bfa`) carrying every accent, metric, CTA, eyebrow, and chart fill. No secondary brand color, no pastels, no warm/cool pairing — cream, cobalt, and a tight ladder of muted grays. Differentiate categories by positioning, sizing, or labeling, never by adding hues (orange, teal, purple all break the identity).

**Density: balanced, data-dense without crowding.** Built to carry information — six-stat dashboards, six-detail-block grids, seven-bar rankings, multi-column splits with callouts and mini-stats. It reads authoritative when populated and timid when sparse; if a surface feels sparse, add information, not a second accent or heavier border. A typical surface: slide-header (eyebrow + tag pill) + section h2 + a grid or list of 3–6 information cells, card padding ~1.5rem, inter-card gap 1.2–1.5rem. Quote/cover and dashboard surfaces must still read as one system.

## Colors

- **Bg** `#fdfae7` — warm cream canvas, every surface, never pure white or gray. Its slightly green-cream warmth distinguishes it from corporate-template white.
- **Primary** `#1e2bfa` — signature cobalt for eyebrows, metric/stat/agenda numerals, bar fills and percentages, CTA fills, step circles, progress bar, accent lines, highlight-block left rule. The only accent.
- **Text** `#111111` — near-black for h1–h3 headlines, primary content, metric labels. Headlines are never cobalt; cobalt is reserved for accent moments, and reversing this collapses the hierarchy.
- **Text-muted** `#6b6b6b` — default body: paragraphs, metric descriptions, captions. Body defaults to muted, not full black (too heavy) and not text-light (too faint).
- **Text-light** `#9a9a9a` — tertiary: slide meta, stat context lines, hairline text dividers. The lightest readable gray.
- **Accent-light** cobalt 8% — tag pills, bar tracks, highlight callouts, cover-decoration panels. **Accent-medium** cobalt 15% — available, used sparingly. **Border** cobalt 20% — universal soft border for cards, nav buttons, decorative circles, structural rules; never opaque cobalt. **Card-bg** cobalt 4% — universal card fill, softer than accent-light, barely lifting off the cream.
- **Positive** `#059669` / **Negative** `#dc2626` — subdued green/red, inline text only on directional change indicators (arrow + percentage, e.g. "+11 pts vs. prior quarter"). Never fills or borders, never general emphasis.

## Typography

Two Google Fonts, non-overlapping roles; never substitute either. **Space Grotesk** (300–700) is display, numerical, and chrome: h1–h4, every numeral (metric, stat, agenda, bar percentage, step circle, slide counter, mini-stat), tag pills, CTAs, hint text, uppercase eyebrows. Its geometric-yet-warm character reads modern for AI/tech and trustworthy for finance, and its numerals mimic tabular figures without a monospace face. **Inter** (300–600) is body: paragraphs, list bodies, metric descriptions, agenda descriptions, detail-block body, table-style content. Don't cross the boundary — Inter h1 is a different brand; Space Grotesk body is a tech-startup landing page.

Token uses: `h1` cover/closing title; `h2` primary section headline, the structural workhorse on every content slide (default when unsure); `h3` agenda-item/region title; `h4-eyebrow` slide-header eyebrow; `body` standard paragraph; `metric-value` large callout numeral, stepping down to `stat-num` in dashboard cells; `metric-label`/`metric-desc` under a metric, `metric-support` its bullet list; `stat-name`/`stat-context` (context below a hairline divider) in stat cells; `agenda-num`, `insight-num` (counter prefix), `split-highlight` (pull-quote in a highlight block), `blockquote` + `quote-mark` (128px glyph at 15% opacity above it), `step-circle-text`, `step-title`, `bar-label`, `bar-pct`, `tag`, `counter`, `meta` (cover date/confidential line), `cite` (attribution under a pull-quote).

Signature treatments, non-optional for their element type:

- Every eyebrow: Space Grotesk 600, cobalt, uppercase, 0.08em tracking. Without all three it is not the system's eyebrow.
- Every headline h1–h3: `{colors.text}` near-black, −0.02em tracking. Default-tracked Space Grotesk display reads untreated.
- Weight ladder is fixed: h3 500 → h2/eyebrow 600 → h1/numerals 700. Don't reach for 400 or 800. Inter body is 400 (500–600 too assertive, 300 too thin; 500–600 appear only in metric-label/stat-name/bar-label).
- Every numerical callout: Space Grotesk 600–700 in cobalt — the system's data voice.
- Every body paragraph: Inter 400, text-muted, line-height 1.6.
- Voice contrast is near-black headlines ↔ cobalt eyebrows/numerals ↔ muted-gray body. No italic, no underline, no uppercase body (uppercase only on eyebrows and cite). Emphasis only via Space Grotesk weight, color shift (muted → text or cobalt), and uppercase + tracking on labels.

## Layout

Every content slide carries a `.slide-header`: h4 eyebrow left, tag pill right — the structural rhythm of the deck; never omit it. Below it the section h2, then the content region. Cover, quote, and closing slides skip the header for centered content.

Slide padding is asymmetric: top `{spacing.pad-slide-y-top}`, horizontal `{spacing.pad-slide-x}` (source layout text also describes 3.5vw left/right), bottom `{spacing.pad-slide-y-bottom}` — the extra bottom reserves room for fixed chrome at `bottom: 2.5vh`. Header margin below the slide-header is `{spacing.header-margin}`. Card padding by size: `pad-card-lg` metric cards, `pad-card-md` stat cells, `pad-card-sm` detail blocks, `pad-mini` mini-stats. Gaps: `gap-grid-lg` between split columns, `gap-grid-md` (row × col) two-column grids, `gap-grid-sm` 3-column metric grids, `gap-cards` dashboard stat cells, `gap-mini` mini-stats.

Persistent chrome on every slide: slide counter bottom-left (Space Grotesk 12.8px 500, text-muted, `bottom: 2.5vh; left: 3vw`); two circular 44px nav-buttons bottom-right (`bottom: 2.5vh; right: 3vw`, disabled at 30% opacity on first/last); 3px cobalt progress bar at the bottom edge, width `(currentSlide + 1) / total * 100%`; keyboard hint ("Use arrow keys to navigate") bottom center in text-light.

Content grids repeat by volume, not a fixed vocabulary: 2×3 agenda grid, 3-column metric row, 3-column stats grid (2 rows on dashboards), 1.05fr/1fr split-body, 4-step timeline row, 2-column detail grid.

## Depth, Shapes, Components

Depth is soft and tinted, never offset or shadowed. Cards (`card-tinted` and its sm/xs/detail variants) are cobalt-at-4% fills with 1–1.5px cobalt-at-20% borders and 10–14px radii; border + tint implies elevation. No `box-shadow` on any card or content container — the only shadow is the CTA hover: lift −2px, `0 8px 24px rgba(30, 43, 250, 0.25)`, 200ms. Don't crowd the canvas with hard-edged bordered elements.

Radius ladder: pill 100px (tag pills, CTA, pill chrome — the chrome signature); card-lg 14px metric cards; card-md 12px stat cells and split-highlight blocks; card-sm 10px detail blocks and mini-stats; bar 6px tracks/fills; circle 50% step circles, nav buttons, accent dots, decoration circles. No square (0px) corners anywhere except the progress bar; the soft radius is part of the depth language.

Border weights, always cobalt-at-20% except the callout rule: 1px universal soft (stat cells, mini-stats, detail blocks, agenda-item bottom borders, stat-context top dividers); 1.5px metric cards and nav-buttons; 2px split-column divider (border-left on the right column); 4px solid cobalt only as the `split-highlight-block` left rule, signalling a quoted callout distinct from body — the structural accent that pulls the block forward.

Component notes beyond the frontmatter specs: the CTA is the system's only solid-color element, used once per closing surface, always the solid cobalt pill with cream text, 0.9rem × 2.2rem. Tag pills are always soft tint + cobalt text, 0.35rem × 0.9rem, never solid or bordered. `accent-line` (60×4) sits above cover titles and as eyebrow separator on open surfaces. Step circles fade sequentially 1.0 → 0.85 → 0.7 → 0.55. Bar fill width carries the data and animates 0 → value on entry. Insight items use CSS `counter()` decimal-leading-zero prefixes ("01", "02") absolute-left at 2.6rem padding. Change chips are inline arrow + percentage, no fill or border; `split-highlight-block` carries a cite line below.

Decorative atmosphere — `cover-decoration` diagonal panel (right ~35%), `cover-dots` 3×3 grid, `closing-circles` concentric 500/360px, quote decoration circles, accent dots — appears only on cover, quote, and closing-class surfaces, softening open space without filling it.

## Don'ts

Don't: add a second accent color; set headlines in cobalt; use drop shadows on cards/content; use square corners; use opaque cobalt card borders; substitute fonts (Arial/Helvetica/Roboto/Open Sans collapse the identity); omit the slide-header on content slides; uppercase body text; use green/red chips for non-directional emphasis.

## Iteration Guide

1. New slide: `{colors.bg}` cream ground, constant across the deck.
2. New content slide: slide-header first — cobalt uppercase eyebrow left, tag pill right.
3. New headline: Space Grotesk 600–700, near-black, −0.02em; h2 for primary moments.
4. New card: cobalt-at-4% fill + 1–1.5px cobalt-at-20% border + 10–14px radius; never solid fills or opaque borders.
5. New numerical callout: Space Grotesk 600–700 in cobalt.
6. New accent line/divider: cobalt solid for the primary rule, 20% for borders.
7. New CTA: `cta-button` pattern only. New chart bar: solid cobalt `bar-fill` on 8% `bar-track`, 6px radius.
8. New step indicator: `step-circle` with diminishing opacity for future steps.
9. Surface too sparse: add stats/detail blocks, not color or heavier borders — elegant when populated with substance, not noise.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/blue-professional-detail.md` — source-template responsive/scaling, presenter, print, and interactive behavior; CJK (Chinese) pairing, loading, adjustments, and gaps; known implementation gaps. Open with `muse.read` when building CJK content, reproducing source-template behavior, or checking a limitation.
