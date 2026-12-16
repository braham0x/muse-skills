---
version: alpha
name: Bold Poster
description: "Populist editorial poster: Shrikhand display at poster scale, routinely tilted; Libre Baskerville body; tiny uppercase Space Grotesk labels. White, ink #1C1410, single tomato red #D8000F, off-white #F5F2EF; bold ink rules; only shadow is a stacked offset on red. 1970s European annual report / wine catalogue, not a contemporary deck."
colors: {bg: "#FFFFFF", dark: "#1C1410", red: "#D8000F", light: "#F5F2EF"}
typography:
  hero-title: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(72px, 16vw, 220px)", lineHeight: 0.88, letterSpacing: 1px, color: "{colors.dark}"}
  hero-title-red: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(84px, 18vw, 260px)", lineHeight: 0.85, color: "{colors.red}", transform: "rotate(-4deg)"}
  hero-title-bottom: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(64px, 14vw, 200px)", lineHeight: 0.9, color: "{colors.dark}", transform: "rotate(2deg)"}
  close-big: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(80px, 18vw, 260px)", lineHeight: 0.88, color: "{colors.red}", transform: "rotate(-5deg)"}
  stat-big: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(120px, 26vw, 320px)", lineHeight: 0.82, color: "{colors.red}", transform: "rotate(-6deg)"}
  red-quote: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(32px, 7vw, 90px)", lineHeight: 1.15, color: "{colors.bg}", textShadow: "2px 2px 0 rgba(28,20,16,0.25), 4px 4px 0 rgba(28,20,16,0.2), 6px 6px 0 rgba(28,20,16,0.15)"}
  section-header: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(32px, 5vw, 64px)", lineHeight: 1, color: "{colors.dark}"}
  section-header-lg: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(36px, 6vw, 72px)", lineHeight: 1, color: "{colors.dark}"}
  cell-number-lg: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(28px, 3.5vw, 52px)", lineHeight: 1, color: "{colors.red}"}
  cell-number-md: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(28px, 3.5vw, 48px)", lineHeight: 1, color: "{colors.red}"}
  card-title: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(22px, 3vw, 36px)", lineHeight: 1.1, color: "{colors.dark}"}
  card-title-sm: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(20px, 2.5vw, 32px)", lineHeight: 1.1, color: "{colors.dark}"}
  pillar-num: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(36px, 5vw, 64px)", lineHeight: 1, color: "{colors.red}"}
  pillar-title: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(18px, 2.2vw, 28px)", lineHeight: 1.15, color: "{colors.dark}"}
  stat-item-num: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(28px, 4vw, 56px)", lineHeight: 1, color: "{colors.dark}"}
  roadmap-title: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(18px, 2.5vw, 32px)", lineHeight: 1.1}
  inline-stat: {fontFamily: "'Shrikhand', cursive", fontWeight: 400, fontSize: "clamp(18px, 2vw, 28px)", lineHeight: 1, color: "{colors.red}"}
  body: {fontFamily: "'Libre Baskerville', serif", fontWeight: 400, fontSize: "clamp(13px, 1.2vw, 16px)", lineHeight: 1.75, color: "{colors.dark}"}
  body-card: {fontFamily: "'Libre Baskerville', serif", fontWeight: 400, fontSize: "clamp(12px, 1.1vw, 14px)", lineHeight: 1.6, color: "{colors.dark}"}
  body-cell: {fontFamily: "'Libre Baskerville', serif", fontWeight: 400, fontSize: "clamp(11px, 1vw, 13px)", lineHeight: 1.55, color: "{colors.dark}"}
  body-small: {fontFamily: "'Libre Baskerville', serif", fontWeight: 400, fontSize: "clamp(11px, 1vw, 13px)", lineHeight: 1.5, color: "{colors.dark}"}
  hero-meta: {fontFamily: "'Libre Baskerville', serif", fontWeight: 400, fontSize: "clamp(11px, 1vw, 14px)", lineHeight: 1.5, color: "{colors.dark}"}
  tag-body: {fontFamily: "'Libre Baskerville', serif", fontWeight: 400, fontSize: "clamp(13px, 1.2vw, 16px)", lineHeight: 1.6, color: "{colors.dark}"}
  red-cite: {fontFamily: "'Libre Baskerville', serif", fontWeight: 400, fontSize: "clamp(13px, 1.3vw, 16px)", lineHeight: 1.5, color: "{colors.bg}"}
  close-sub: {fontFamily: "'Libre Baskerville', serif", fontWeight: 400, fontSize: "clamp(14px, 1.5vw, 18px)", lineHeight: 1.6, color: "{colors.dark}"}
  label: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: 10px, letterSpacing: 2px, textTransform: uppercase, color: "{colors.dark}"}
  label-red: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: 10px, letterSpacing: 2px, textTransform: uppercase, color: "{colors.red}"}
  rm-label: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: 9px, letterSpacing: 3px, textTransform: uppercase, color: "{colors.red}"}
  tag-label: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: "clamp(10px, 0.9vw, 12px)", letterSpacing: 3px, textTransform: uppercase, color: "{colors.red}"}
  bullet-body: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 400, fontSize: "clamp(10px, 0.9vw, 12px)", lineHeight: 1.45, color: "{colors.dark}"}
  counter: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: 11px, lineHeight: 1, letterSpacing: 2px, textTransform: uppercase, color: "{colors.dark}"}
  link: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: "clamp(10px, 0.9vw, 12px)", letterSpacing: 2px, textTransform: uppercase, color: "{colors.dark}"}
  fc-micro: {fontFamily: "'Space Grotesk', sans-serif", fontWeight: 400, fontSize: 10px, lineHeight: 1.4, color: "{colors.dark}"}
spacing: {pad-slide: "48px 56px", pad-cell: "22px 20px", pad-cell-sm: "20px 24px", pad-pillar: "32px 24px", pad-card: "24px", pad-roadmap: "40px 48px", gap-grid-md: "24px 32px", gap-grid-roadmap: "28px 36px", gap-grid-stats: "48px", gap-stat-row: "20px", pad-bottom-clearance: "40px", max-width-content: 1100px, max-width-services: 1000px}
components:
  progress-bar: {position: "fixed, bottom 0 left 0", height: 5px, background: "{colors.red}", description: "Thick red strip, width grows with slide index; most prominent chrome, also bottom-edge poster trim."}
  counter: {position: "fixed, bottom 18px right 24px", color: "{colors.dark}", opacity: 0.5, fontFamily: "'Space Grotesk', sans-serif", fontSize: 11px, letterSpacing: 2px, description: "Slide counter NN / NN, uppercase, 50% opacity."}
  hint-pill: {position: "fixed, bottom 18px center", background: "{colors.light}", padding: "6px 14px", borderRadius: 4px, fontSize: 10px, opacity: 0, description: "Fades to 50% opacity on body hover; subtle wayfinding only."}
  section-bordered-grid: {border: "3px solid {colors.dark}", description: "Grid whose cells carry 1.5px ink borders: hairline-on-heavy double edge. Financial-figure and summary-highlight grids."}
  cell-bordered: {border: "1.5px solid {colors.dark}", padding: "22px 20px", description: "Tabular cell inside the 3px parent grid."}
  red-leftbar-card: {borderLeft: "4px solid {colors.red}", paddingLeft: 18px, description: "Editorial card: red rule only, no outline. Shrikhand title + Baskerville body + red-bullet list."}
  red-leftbar-card-thin: {borderLeft: "3px solid {colors.red}", paddingLeft: 16px, description: "Thinner leftbar for dark surfaces (roadmap phases)."}
  bullet-em-dash: {glyph: "—", color: "{colors.red}", fontWeight: 700, paddingLeft: 14px, description: "Red em-dash at position absolute left; body indents to clear it. Primary list marker."}
  bullet-bullet: {glyph: "•", color: "{colors.red}", paddingLeft: 12px, description: "Red round bullet, same indent pattern; card and pillar bullets."}
  pillar-panel: {flex: 1, padding: "32px 24px", borderRight: "3px solid {colors.dark}", description: "Column separated by 3px ink rules, alternating bg/light striping. Red numeral, title, Baskerville lead, bullets."}
  pillar-bullet-row: {padding: "5px 0", borderBottom: "1px solid rgba(28, 20, 16, 0.08)", description: "Hairline-soft separator; last item drops it."}
  global-card: {border: "2px solid {colors.dark}", padding: 24px, description: "Global-presence card: red Space Grotesk label + Shrikhand title + Baskerville body + inline gc-stats row."}
  stacked-text-shadow: {textShadow: "2px 2px 0 rgba(28,20,16,0.25), 4px 4px 0 rgba(28,20,16,0.2), 6px 6px 0 rgba(28,20,16,0.15)", description: "Three-step decreasing-opacity ink offset. Only shadow in the system; display text on red panels."}
  red-panel: {background: "{colors.red}", color: "{colors.bg}", description: "Full-bleed red statement/quote surface; white display carries the stacked shadow."}
  dark-panel: {background: "{colors.dark}", color: "{colors.bg}", description: "Full-bleed brown-black roadmap surface; white text, red accents."}
  link-underline: {color: "{colors.dark}", borderBottom: "2px solid {colors.red}", paddingBottom: 4px, description: "Footer link, Space Grotesk uppercase; hover swaps text to red."}
  hero-title-stack: {description: "Three Shrikhand lines at different sizes, rotations -4deg and +2deg, one line red. Signature opener."}
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; it may letterbox or pillarbox, but it must not reflow slide content for mobile.

This policy outranks source-template responsive behavior: the original `100vw`/`100vh` canvas, `vw`/`clamp()` sizing, and 768px breakpoint (detail file) are proportions to translate into stage coordinates, not live rules.

Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for both text overflow and panel overlap.

## Overview

Bold Poster lifts its vocabulary from vintage Italian sports magazines, mid-century European annual reports, and wine catalogues. Every slide should feel printed: heavy display type, one red accent, white/off-white sheet, ink-ruled grids, minimal decoration.

**Density is high — populist and packed.** Dense reads authoritative, sparse timid. Roadmap/pillar/financial slides carry 3–6 cells (body, bullets, tabular data) and read energetic, not crowded; hero/closing/statement slides do the opposite: one or two huge elements, massive negative space, never crowded with cards. Typical content slide: header + 3–6 cells, each red numeral/title + Baskerville paragraph + 3–6 Space Grotesk bullets. Typical statement: one rotated red Shrikhand element, half the canvas, one tagline.

Depth is structural: heavy borders, surface inversion, tilted display type. No box-shadows; the only shadow is the stacked text-shadow on red panels.

## Colors

Four colors, committed hard: no fifth color, gradients (except in the stacked shadow), tints, or semantic colors. Differentiation is positioning, label, and tilt, never color.

- **Bg** (`#FFFFFF`): white canvas, the default ground; reads as fresh newsprint. Headlines on it are `{colors.dark}`, except numerals and the rotated statement elements (`stat-big`, `close-big`, `hero-title-red`), which are red. Don't set ordinary section headers in red on white.
- **Dark** (`#1C1410`): deep warm brown-black, not pure black. Every line of body text, every border, cell labels, and the full-bleed ground for roadmap-class surfaces (white text, red accents, red numerals). There are no colored cell borders.
- **Red** (`#D8000F`): the only accent — numerals, eyebrows, section rules, CTAs, leftbars, bullets, link underlines, progress bar, full-bleed statement panels (white text, stacked shadow). Never body text, tint, or card fill without text.
- **Light** (`#F5F2EF`): warm off-white for alternating pillar panels (vertical striping against white) and the hint-pill background.

Body text is dark on white/light; on dark/red surfaces it is white, at 0.5–0.8 opacity for tertiary content.

## Typography

Three Google Fonts faces, roles non-overlapping — don't cross or substitute them (Shrikhand body is illegible, Baskerville labels are footnotes, Space Grotesk headlines are a tech startup). Fallbacks are only `cursive`/`serif`/`sans-serif`.

- **Shrikhand** (400 only — hierarchy comes from size, color, rotation): heavy slab/script hybrid with chunky italic terminals and narrow apertures. Every display moment and every numerical figure, 18px inline stats to the 320px hero stat, routinely tilted -6° to +2°. Numerical content is always Shrikhand in red, even small inline stats inside body cells — that is the sports-magazine register. (Exceptions in dark: `hero-title`, `hero-title-bottom`, `stat-item-num`, card/pillar/section titles.)
- **Libre Baskerville** (400; 700 and italic loaded but sparing): classical literary serif, every paragraph, cell body, metadata line, cite, and close-sub, 11–16px at line-height 1.5–1.75, never tighter. This is what makes the system feel printed.
- **Space Grotesk** (400–700): the metadata voice — tiny uppercase labels (9–12px, 2–3px tracking, weight 600), bullet bodies (weight 400), counter, footer links.

Defaults: hero is the three-line stack (`hero-title` + red `hero-title-red` -4° + `hero-title-bottom` +2°); section headline `section-header` (32–64px; `-lg` 36–72px dense-data), optional red `tag-label` eyebrow; hero stat `stat-big` (120–320px, red, -6°); cell numeral `cell-number-md` red; body `body` (13–16px, 1.75), card body `body-card` (12–14px, 1.6). Unsure: `section-header`. Reserve `stat-big`/hero triple for cover/statement. `roadmap-title` is white on dark. Smaller tokens: `body-cell` in grids, `body-small` summary highlights, `hero-meta` above the hero stack, `label` dark in grid cells, `rm-label` roadmap phases, `card-title-sm` global cards.

Signature treatments, non-optional for their element type:

- Every hero is a multi-line stack with at least one rotated line and at least one red line; a single untilted line collapses into a generic display moment. The stack reads top-left to bottom-right, smallest line at the bottom, boldest red rotation in the middle.
- Statement Shrikhand (`stat-big`, `close-big`) is red and tilted -5° to -6°; untilted red at hero scale looks like a misplaced word. Fixed rotations: -6° stat-big, -5° close-big, -4° hero-title-red, +2° hero-title-bottom.
- Every section eyebrow is Space Grotesk 600, red, uppercase, 2–3px tracking. No exceptions.
- Display text on a red panel carries the stacked text-shadow (`2px 2px 0 rgba(28,20,16,0.25), 4px 4px 0 rgba(28,20,16,0.2), 6px 6px 0 rgba(28,20,16,0.15)`) — printed-and-pressed, not floating. It is tuned for ink-on-red only.
- Every list bullet is a red em-dash (—) or round bullet (•) at position absolute left, body padded 12–14px. Default disc bullets do not exist.
- Inline emphasis inside Baskerville is a face-switch, not bold: `<strong>` becomes Space Grotesk 600. Italic is rare; underline belongs only to the red-underline footer link.

## Layout

Slide padding `48px 56px`; hero `5vh 7vw` stage-translated, top-left; roadmap `40px 48px`; pillars `0` (columns carry `32px 24px`). Other spacing is in the frontmatter tokens.

Five surfaces cycle: white content (default), off-white striped pillar panels, full-bleed red statement/quote, full-bleed dark roadmap, and bordered tabular grids. If a surface feels monotone, switch its ground (white → red / dark / off-white) — don't add an accent color or typeface.

Persistent chrome on every slide: the 5px red progress bar at the bottom edge growing with slide index; the `NN / NN` counter bottom-right at 50% opacity; the uppercase Space Grotesk hint pill bottom-center, opacity 0 fading to 0.5 on `body:hover` (400ms ease). Footer links hover from dark to red.

## Depth and Shapes

Cards do not float. The structural patterns:

- **Tabular grid**: 3px ink outer border, 1.5px ink inner cell borders touching at intersections — the double-border newsprint signature. Each cell: Shrikhand red numeral + Space Grotesk uppercase label + Baskerville body + optional `fc-micro` line at the bottom.
- **Red leftbar card**: 4px red left rule, 18px padding-left, no outline — the card cantilevers off the rule. 3px/16px variant on dark surfaces. The primary editorial card pattern.
- **Pillar panel**: columns split by 3px ink vertical rules, alternating white/off-white; red numeral, Shrikhand title, Baskerville lead, Space Grotesk bullets split by 1px `rgba(28,20,16,0.08)` hairlines (last row none).
- **Global card**: 2px ink outline, 24px padding — heavier and more contained than the leftbar.
- **Tilt**: rotated Shrikhand breaks the baseline and supplies the dimensionality; no perspective, no shadow.

Border radius is 0 on everything except the 4px hint pill (bar tracks, if ever used, also 0). Rounded corners collapse the printed-poster feel into generic web. The border ladder is fixed and always solid — no dashed or dotted: 5px red progress bar; 4px red leftbar; 3px dark grid outer / pillar separator; 3px red roadmap leftbar; 2px red link underline; 2px dark global card; 1.5px dark grid cells; 1px ink-at-8% pillar hairlines.

## Build Checklist

1. New content slide: optional red Space Grotesk eyebrow, then Shrikhand `section-header` in dark. Dense-data slide: `section-header-lg`, or a full-bleed dark panel with white text, red labels, 3px red leftbars, red round bullets.
2. Every numerical callout — cell figure, pillar number, inline stat, summary highlight — is red Shrikhand at the matching token scale (dark `stat-item-num` is the one exception).
3. Every body paragraph is Libre Baskerville 400 in dark (white on dark/red) at line-height 1.5–1.75; `<strong>` switches to Space Grotesk 600.
4. Editorial cards use the red-leftbar pattern; data grids use the 3px + 1.5px double border with the cell contents above; global cards use the 2px outline.
5. Statement slides: full-bleed red panel, white Shrikhand display with the stacked shadow, white Baskerville cite below, massive negative space. Closing mirrors it with red tilted `close-big` and `close-sub`.
6. Heroes are three-line Shrikhand stacks, at least one line rotated and one red. Lists use red em-dash or round-bullet glyphs, never discs.
7. Keep the chrome (progress bar, counter, hint pill), square corners, and the single-accent, three-face discipline; no drop shadows.

## CJK & International Content

For Chinese or other CJK content, swap the stack: 思源宋体 Noto Serif SC 900 for display/numerals, Noto Serif SC 400 for body, 思源黑体 Noto Sans SC 500 for labels/bullets/counter/links (no uppercase, no tracking). Core adjustments: line-height up ~15–25% (body 1.8, display 1.1–1.25, minimum 1.0 — Shrikhand's 0.82 collides in CJK); letter-spacing 0 everywhere; full-width punctuation, no trailing 。 on display headlines; a space between CJK and adjacent Latin/digits (盘古之白); one font per sentence. Shrikhand has no CJK equivalent, so compensate with the non-typographic signatures — keep every rotation, the stacked shadow, the single red, the double-border grids, red leftbars, and red em-dash bullets; `<strong>` switches to Noto Sans SC 600. Full pairing table, font-loading code, aesthetic notes, and known CJK gaps are in the detail file — read it before building a CJK deck.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/bold-poster-detail.md` — full CJK section (pairing, loading code, adjustments, known gaps), source-template responsive/presenter/print behavior superseded by the fixed-stage policy, and known gaps (single-weight Shrikhand, Google Fonts dependency, shadow tuning, fixed rotations, border-overlap artifacts, pillar scrollbars, hero-tagline and progress-bar placement, click-to-advance conflicts, unused global bullet class). Open with `muse.read` for CJK decks, presenter/print wiring, or when a build hits a limitation.
