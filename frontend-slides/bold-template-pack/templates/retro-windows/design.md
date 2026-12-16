---
version: alpha
name: Retro Windows
description: "Windows 95/98 desktop-OS aesthetic as a presentation system: every slide is a beveled window with navy gradient title bar and MS Sans Serif type; chart areas, group boxes, and panels arranged as 1995 software UI. Palette is the original Win9x system colors (gray button-face, navy title bars, white sunken inputs) with retro accents (DOS green, brick red, mustard yellow, teal cyan) for status text and chart data. Press Start 2P and VT323 appear sparingly for nostalgic punctuation. Half playful nostalgia, half functional dashboard — a deck that reads as software running on a CRT monitor."

colors:
  bg-gray: "#c0c0c0"
  bg-light: "#d4d0c8"
  bg-dark: "#808080"
  white: "#ffffff"
  black: "#000000"
  text-dark: "#222222"
  blue-navy: "#000080"
  blue-bright: "#0000a0"
  blue-light: "#1084d0"
  green-retro: "#008000"
  red-retro: "#800000"
  yellow-retro: "#808000"
  cyan-retro: "#008080"
  text-gray: "#555555"

color-aliases:
  btn-face: bg-light
  btn-highlight: white
  btn-shadow: "#404040"
  btn-dark-shadow: black

# MS = "MS Sans Serif, Segoe UI, Tahoma, Geneva, Verdana, sans-serif"
typography:
  body: {fontFamily: MS, fontSize: 16px, fontWeight: 400, lineHeight: 1.5}
  text-xl: {fontFamily: MS, fontSize: 32px, fontWeight: 700, lineHeight: 1.2}
  text-lg: {fontFamily: MS, fontSize: 22px, fontWeight: 700, lineHeight: 1.3}
  text-md: {fontFamily: MS, fontSize: 18px, fontWeight: 400, lineHeight: 1.6}
  text-sm: {fontFamily: MS, fontSize: 14px, fontWeight: 400, lineHeight: 1.5}
  text-xs: {fontFamily: MS, fontSize: 12px, fontWeight: 400, lineHeight: 1.4}
  metric-xl: {fontFamily: MS, fontSize: 30px, fontWeight: 700, lineHeight: 1.1}
  title-bar: {fontFamily: MS, fontSize: 14px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.5px}
  group-box-title: {fontFamily: MS, fontSize: 13px, fontWeight: 700, lineHeight: 1.0}
  pixel-display: {fontFamily: "'Press Start 2P', cursive", fontSize: "20–24px", fontWeight: 400, lineHeight: 1.8}
  terminal: {fontFamily: "'VT323', monospace", fontSize: 22px, fontWeight: 400, lineHeight: 1.2}
  nav-hint: {fontFamily: "'VT323', monospace", fontSize: 16px, fontWeight: 400, lineHeight: 1.0}

spacing:
  slide-pad: "24px 32px 44px 32px"
  win-body-pad: "20px 24px 24px 24px"
  panel-pad: 16px
  group-box-pad: "20px 18px 16px 18px"
  panel-sunken-pad: 12px
  gap-1: 6px
  gap-2: 10px
  gap-3: 16px
  gap-4: 24px

canvas: {width: 100vw, height: 100vh}

components:
  crt-overlay: {backgroundImage: "repeating-linear-gradient(0deg, rgba(0,0,0,0.03) 0px, rgba(0,0,0,0.03) 1px, transparent 1px, transparent 3px)", zIndex: 9999, note: "fixed full-viewport 3px-period scanlines at 3% black, above all content, pointer-events disabled"}
  win-window: {background: "{colors.bg-light}", border: "2px white top/left + 2px black right/bottom", boxShadow: "inset 1px 1px 0 white, inset -1px -1px 0 #404040", note: "signature frame; every slide is one or more; asymmetric border + double inset = beveled raised"}
  win-titlebar: {background: "linear-gradient(90deg, {colors.blue-navy}, {colors.blue-bright})", color: white, padding: "4px 8px", fontSize: 14px, fontWeight: 700, note: "left icon + uppercase filename, right _ [] X buttons"}
  win-titlebar-inactive: {background: "linear-gradient(90deg, #808080, #a0a0a0)", note: "gray variant for secondary windows in a stack"}
  win-btn: {width: 20px, height: 18px, background: "{colors.bg-light}", border: "2px white top/left + 2px black right/bottom", note: "title-bar _ [] X and elsewhere; active inverts bevel"}
  btn-retro: {background: "{colors.bg-light}", border: "2px white top/left + 2px black right/bottom", padding: "6px 24px", fontSize: 14px, note: "command button; active inverts bevel (pressed in)"}
  group-box: {border: "2px #404040 top/left + 2px white right/bottom", padding: "20px 18px 16px 18px", background: "{colors.bg-light}", note: "sunken fieldset/legend container; title breaks top border"}
  group-box-title: {position: absolute, top: -10px, left: 12px, background: "{colors.bg-light}", padding: "0 8px", fontSize: 13px, fontWeight: 700, note: "background-painted notch masks border behind title"}
  panel-raised: {background: "{colors.bg-light}", border: "2px white top/left + 2px black right/bottom", padding: 16px, note: "tool palettes, button strips, elevated regions"}
  panel-sunken: {background: white, border: "2px #404040 top/left + 2px white right/bottom", padding: 12px, note: "inputs, read-only data, status; white = content, not chrome"}
  progress-bar: {width: "100%", height: 24px, background: white, border: "2px #404040 top/left + 2px white right/bottom", padding: 2px, note: "sunken well, solid {colors.blue-navy} fill div, width = value, no gradient, width transition only; 16px tall inside a feature card"}
  retro-list: {listStyle: none, marker: "> navy chevron via ::before", note: "never list-style bullets"}
  retro-check: {checkBoxSize: 16px, checkBoxBorder: "2px black top/left + 2px white right/bottom", checkMarker: "x", note: "sunken white square, literal lowercase x when checked"}
  retro-table: {borderCollapse: collapse, fontSize: 14px, headerBackground: "{colors.bg-gray}", headerBorder: "1px solid #404040", cellBackground: white, cellBorder: "1px solid {colors.bg-gray}", zebraRowBackground: "#f0f0f0", cellPadding: "6px 10px"}
  marquee: {background: white, border: "1px inset {colors.bg-gray}", padding: "3px 0", animation: "marquee 14s linear infinite", note: "scrolls 100% right to -100% left; splash/closing"}
  win-icon: {width: 18px, height: 18px, background: white, border: "1px solid black", fontSize: 11px, color: "{colors.blue-navy}", fontWeight: 700, note: "1-char mnemonic letter (P, R, D...) beside title-bar filename"}
  tree-item: {fontSize: 14px, indent: "24px per level", glyphs: "📁 folder / 📄 file", markers: "- expanded / + collapsed", note: "Explorer-style tree row: marker, glyph, label"}
  separator-vertical: {width: 2px, background: "#404040", borderLeft: "1px solid white", margin: "0 12px"}
  hr-retro: {borderTop: "1px solid #404040", borderBottom: "1px solid white", margin: "14px 0", note: "engraved horizontal rule"}
  nav-dot: {width: 12px, height: 12px, background: "{colors.bg-gray}", border: "2px white top/left + 2px black right/bottom", activeBackground: "{colors.blue-navy}", note: "beveled square slide chip; active has 4px white center square"}
  chart-canvas-host: {background: "{colors.bg-light}", note: "Chart.js canvas in panel-raised; colors navy, blue-bright, blue-light, green, cyan, yellow; axis labels MS 11–12px text-dark; gridlines bg-gray"}
  scrollbar: {width: 16px, trackBackground: "{colors.bg-gray}", thumbBackground: "{colors.bg-gray}", thumbBorder: "2px white top/left + 2px black right/bottom", note: "webkit, Win9x default width"}
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; it may letterbox or pillarbox, but must not reflow slide content for mobile.

This policy outranks any source-template responsive behavior. If the detail file describes the original template as viewport-fluid (`100vw`, `100vh`, `vw`, `vh`, `clamp()`), treat that as source history and design proportions to translate into 1920×1080 stage coordinates, not live responsive rules.

Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for text overflow and panel overlap.

## Overview

Every slide is a `win-window`: beveled chrome, navy-gradient title bar, three buttons (`_`, `[]`, `X`) upper right, and a body of application-style content. The conceit is total — no modern slide titles, only window titles as filenames (`README.DOC`, `DATAVIEW.CSV`, `METRICS.LOG`). The slide is software running on a 1995 desktop; the content is what the software displays.

**Density is high.** Win9x UIs packed every pixel: group-boxes full of controls, status bars with multiple readouts, tightly composed dialogs. A slide with one centered headline and empty space reads as broken. Pack the window body with stacked panels, group-boxes, tables, charts, button strips, and status footers so each slide feels like an application screen with several regions working at once; the CRT scanline texture only reads over dense content.

## Colors

Roles: `bg-light` #d4d0c8 is button-face chrome (windows, panels, group boxes, buttons) — the default fill for non-content regions. `bg-gray` #c0c0c0: table headers, scrollbar tracks, inactive nav dots. `bg-dark` #808080: desktop behind windows, inactive title-bar start. `white`: content fill inside sunken panels, inputs, table cells, progress wells, and title-bar text — white signals "content, not chrome." `black`: deepest bevel shadow. `text-dark` #222222: body text (softer than black so type doesn't compete with bevel shadow). `text-gray` #555555: secondary text, captions, status hints. `blue-navy` #000080: primary — title-bar start, chart bars, progress fills, headlines, active nav dots, list chevrons. `blue-bright` #0000a0: title-bar gradient end, second chart variant. `blue-light` #1084d0: tertiary chart variant. Status accents: `green-retro` #008000 = OK/success/growth/`READY`/`LIVE`/"On Track"; `red-retro` #800000 = error/warning; `yellow-retro` #808000 = moderate risk, warning chart segments; `cyan-retro` #008080 = tertiary chart segments, secondary status.

Defaults: desktop behind a window `bg-dark`, window body `bg-light`; headlines navy (not black — the application-title voice); body `text-dark`; captions `text-gray`; chart primary navy, then blue-bright/blue-light, then green/cyan/yellow for categorical segments; progress fill solid navy; title bar navy→blue-bright gradient (gray `bg-dark`→#a0a0a0 when inactive) with white text; sunken white panel text `text-dark`.

The accents are status signals, not paint: never green for decoration, never red for non-warning text. No modern saturated hues.

## Typography

Three faces. **MS Sans Serif stack** (Segoe UI / Tahoma / Geneva / Verdana fallbacks; macOS lands on Geneva/Verdana, Windows on Segoe UI/MS Sans Serif, Linux on a sans-serif fallback) is the system font for nearly all text — never substitute a custom display sans. **Press Start 2P** is nostalgic punctuation only: splash titles, closing send-off, oversized title moments; always navy, always centered, once or twice per deck. **VT323** is for the bottom navigation hint, marquee text, and terminal-output regions; optional. No italic, no decorative underline (links may underline); emphasis is weight 400→700 or color switch to navy/green/red.

Scale (frontmatter tokens): `text-xl` 32px/700 hero headline; `metric-xl` 30px/700 KPI value; `text-lg` 22px/700 section heading; `text-md` 18px prose; `body` 16px default working text (most working text is actually 14px — small by modern standards, part of the OS-UI aesthetic); `text-sm` 14px captions, list items, button labels, table cells; `text-xs` 12px fine print, status hints, slide counter; `title-bar` 14px/700; `group-box-title` 13px/700; `pixel-display` 20–24px; `terminal` 22px; `nav-hint` 16px.

Defaults: primary headline inside a window `text-lg` navy 700 (hero/splash: `text-xl`); with multiple stacked windows/panels the primary message sits in the first window's body at `text-lg` navy 700 — don't reach larger unless it's an explicit hero moment. Body paragraph `text-md`, working text/list rows `text-sm`. Title-bar filename `title-bar`, uppercase, white. Metric `metric-xl` navy. Caption/fine print `text-xs` in `text-gray`.

Fixed integer pixel sizes only (12, 13, 14, 16, 18, 22, 30, 32) — the system preserves Win9x 96-DPI rendering; avoid `rem`/`em`/`clamp` for body type, as sub-pixel sizes break the OS-UI illusion. Press Start 2P for body text is illegible; VT323 for headlines is overproduced.

Signature treatments, non-optional when the element is used:

- Title-bar text is an uppercase filename with extension: `PRESENTATION.EXE`, `README.DOC`, `METRICS.LOG`, `AGENDA.TXT`, `DATAVIEW.CSV`, `FEATURES.INI`, `EXPLORER.EXE`, `TIMELINE.PRJ`. Never modern title-case.
- Every title bar carries the decorative `_` `[]` `X` cluster top-right and the `win-icon` letter lockup left.
- Every window uses beveled-raised chrome; removing the bevel breaks the aesthetic.
- Body headlines are navy weight 700; black headlines read as wrong era.
- Status text is weight 700 in its status color; a green status word at 400 reads as incidental.
- Group-box titles sit in the 0–8px-padded notch over the upper border, background painted `bg-light`; never let the border run through the title.

## Layout

Slide outer padding `slide-pad` (24px 32px 44px 32px; extra bottom clears persistent nav chrome). Window anatomy, stacked vertically: (1) title bar, 4px 8px padding, icon + filename left, three buttons right; (2) body, `win-body-pad`, fills remaining height; (3) optional status strip at the body bottom (`panel-raised` or `panel-sunken`) with meta info — source, last updated, count, status badge. Multiple windows may sit side by side (timeline quarters, comparisons); only one gets the active navy title bar, the rest inactive gray.

Padding: `group-box-pad` (extra top clears the notched title) inside group boxes, `panel-pad` 16px raised, `panel-sunken-pad` 12px sunken.

Persistent chrome outside the slide: nav dots bottom-center (one per slide, active navy with 4px white center); slide counter bottom-right, sunken chip `N / TOTAL` at 12px; nav hint bottom-left, VT323 16px `<-- ARROW KEYS to navigate -->`. The CRT overlay sits above all of it at z-index 9999.

## Depth, Shapes, and Components

Depth is bevel illusion only — two-tone asymmetric borders plus inset shadows, no blurred `box-shadow`, `drop-shadow`, or rgba shadow tints; a soft modern shadow breaks the era immediately. **Raised:** 2px white top/left + 2px black right/bottom + `inset 1px 1px 0 white, inset -1px -1px 0 #404040` (windows, raised panels, buttons, nav dots). **Sunken:** 2px #404040 top/left + 2px white right/bottom (group boxes, sunken panels, inputs, progress tracks, checkboxes, scrollbar tracks). Pressed buttons invert the bevel; there are no hover states. Beyond bevels, white-vs-gray contrast gives regional depth: white wells project as content/data, gray recedes as chrome/structure. The CRT overlay adds texture, not depth — every surface reads as rendered on a 1995 CRT.

No rounded corners anywhere; border-radius 0 system-wide (tiny round details inside chart canvases excepted). Borders: 2px solid for bevels, 1px solid for table cells / win-icon / hr lines, `1px inset` on the marquee. Borders are never colored — white + black or darkgray + white only, never navy or green.

Component notes beyond the frontmatter specs: KPI tile is a square group-box variant — title label (`Revenue`, `Customers`, `Retention`, `NPS Score`), 30px navy metric, green delta (`▲ +18.3%`), 12px gray context (`vs previous quarter`), used in 4-up dashboard rows. Buttons (`btn-retro`, 14px MS Sans Serif 400) appear in clusters (OK / Cancel / Help, Export / Print). Charts: navy ladder first, status palette for categorical segments, canvas always wrapped in `panel-raised`. An oversized `⌛` or `💤` glyph (40–52px) marks splash/closing slides. Status footers carry three or four data points separated by `•`.

## Don'ts

Don't: round any corner; use blurred shadows; introduce modern brand colors (saturated purples, oranges, magentas); color borders; use `rem`/`em`/`clamp` body sizes; set body text in Press Start 2P or VT323; use title-case window titles; omit the `_ [] X` cluster; add button hover states; compose a sparse slide — spareness reads as broken, not minimal.

## Iteration Guide

1. New slide: `win-window`, navy title bar with `win-icon` letter, uppercase filename title (`.EXE`, `.DOC`, `.LOG`, `.TXT`, `.CSV`, `.INI`, `.PRJ`, `.BMP`), `_ [] X` cluster.
2. New content region: `group-box` for clustered items, `panel-raised` for tool strips/dashboards, `panel-sunken` for white-well displays.
3. New headline: `text-lg` navy 700; hero/splash `text-xl` or Press Start 2P 20–24px.
4. New metric tile: group-box + `metric-xl` navy + green delta + 12px gray context.
5. New chart: Chart.js, navy ladder primary, retro status colors for segments, wrapped in `panel-raised`.
6. New list: `retro-list` chevrons; checkbox: `retro-check`; hierarchy: `tree-item` emoji pattern.
7. New button: `btn-retro`, in clusters.
8. New status badge: green/red/yellow by meaning, always weight 700, never decorative.
9. Status footer: `panel-raised` strip, three or four `•`-separated data points.
10. Every slide visually dense: multiple panels, status footer, button strips or nav decoration where space allows.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/retro-windows-detail.md` — source-template responsive/scaling, presenter, print, and chart behavior; CJK (Chinese) pairing, loading, adjustments, and gaps; known implementation gaps. Open with `muse.read` when building CJK content, reproducing source-template behavior, or checking a limitation.
