---
version: alpha
name: Coral
description: "A bold magazine-poster system that runs on three surface registers — coral fire, ink black, and warm cream — animated by Bebas Neue display caps and a constant 45° diagonal hatch pattern. Inter handles body copy; Bebas Neue handles every headline, stat, title, and meta-figure at heavy letter-spacing. The cultural reference is mid-century travel posters, Saul Bass film titles, and modern editorial sport magazines: solid color planes meeting at hard edges, oversized condensed caps as architectural elements, and a single coral hue used both as accent and as full-slide environment."

colors:
  coral: "#E85D5D"
  coral-dark: "#D44A4A"
  cream: "#F5F0E8"
  cream-dark: "#E8E0D4"
  black: "#1A1A1A"
  gray: "#6B6B6B"
  light-gray: "#B0B0B0"
  white: "#FFFFFF"

color-aliases:
  bg: cream
  ink: black

typography:
  hero-title:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "min(120px, 9vw, 13vh)"
    fontWeight: 400
    lineHeight: 0.9
    letterSpacing: 4px
  jumbo-feature:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "clamp(80px, 15vw, 200px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 12px
  display-statement:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "clamp(42px, 7vw, 100px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 2px
  section-headline:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "clamp(40px, 6vw, 80px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 2px
  column-title:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "clamp(36px, 5vw, 72px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 2px
  stat-numeral:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "clamp(48px, 7vw, 96px)"
    fontWeight: 400
    lineHeight: 1
  card-stat:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "clamp(36px, 4vw, 56px)"
    fontWeight: 400
    lineHeight: 1
  sidebar-value:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "clamp(28px, 3vw, 48px)"
    fontWeight: 400
    lineHeight: 1
  card-title:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "clamp(24px, 2.5vw, 36px)"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: 1px
  bar-title:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "clamp(28px, 4vw, 56px)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 2px
  meta-figure:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "min(44px, 3.5vw, 5.5vh)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 2px
  meta-date:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "min(38px, 3vw, 4.8vh)"
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 2px
  background-numeral:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "clamp(100px, 15vw, 200px)"
    fontWeight: 400
    lineHeight: 1
    description: "Decorative oversized numeral placed inside a coral region at rgba(0,0,0,0.12) — wallpaper opacity. Sits behind the actual column title at full opacity."
  giant-mark:
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "clamp(140px, 20vw, 280px)"
    fontWeight: 400
    lineHeight: 1
    description: "Oversized quote mark or single character placed inside a coral region at opacity 0.35 — half-decorative, half-content."
  body:
    fontFamily: "Inter, sans-serif"
    fontSize: "clamp(15px, 1.4vw, 20px)"
    fontWeight: 400
    lineHeight: 1.7
  body-sm:
    fontFamily: "Inter, sans-serif"
    fontSize: "clamp(13px, 1.1vw, 16px)"
    fontWeight: 400
    lineHeight: 1.6
  body-light:
    fontFamily: "Inter, sans-serif"
    fontSize: "clamp(20px, 2.5vw, 36px)"
    fontWeight: 300
    lineHeight: 1.5
    description: "Lighter-weight Inter for pull quotes — weight 300 to contrast against the Bebas Neue dominant voice."
  item-text:
    fontFamily: "Inter, sans-serif"
    fontSize: "clamp(14px, 1.2vw, 18px)"
    fontWeight: 400
    lineHeight: 1.6
  card-text:
    fontFamily: "Inter, sans-serif"
    fontSize: "clamp(13px, 1.1vw, 16px)"
    fontWeight: 400
    lineHeight: 1.6
  bar-meta:
    fontFamily: "Inter, sans-serif"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 2px
    textTransform: uppercase
  section-label:
    fontFamily: "Inter, sans-serif"
    fontSize: "12px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 4px
    textTransform: uppercase
  item-label:
    fontFamily: "Inter, sans-serif"
    fontSize: "11px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: 3px
    textTransform: uppercase
  meta-label:
    fontFamily: "Inter, sans-serif"
    fontSize: "11px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 3px
    textTransform: uppercase
  sidebar-label:
    fontFamily: "Inter, sans-serif"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 1px
  quote-attribution:
    fontFamily: "Inter, sans-serif"
    fontSize: "14px"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: 3px
    textTransform: uppercase
  quote-role:
    fontFamily: "Inter, sans-serif"
    fontSize: "12px"
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 1px

spacing:
  pad-y: "clamp(40px, 6vh, 80px)"
  pad-x: "clamp(40px, 8vw, 100px)"
  pad-y-tight: "clamp(28px, 4.5vh, 60px)"
  pad-col: "clamp(32px, 4vw, 60px)"
  gap-grid: "32px"
  gap-md: "40px"
  card-pad: "clamp(24px, 3vh, 40px)"
  bar-pad: "clamp(24px, 4vh, 40px)"

canvas:
  width: 100vw
  height: 100vh

components:
  diagonal-hatch:
    background: "repeating-linear-gradient(45deg, transparent, transparent 20px, rgba(0,0,0,0.06) 20px, rgba(0,0,0,0.06) 40px)"
    description: "Signature 45° diagonal hatch pattern in 6%-opacity black. Applied as a pseudo-element overlay on coral regions to provide texture without changing the surface color. Variant: -45° hatch on coral quote-left, with 30/60px stride. Variant: 90° vertical hatch in 10%-opacity black on coral gradient regions, with 60/62px stride. The hatch is a per-region atmospheric treatment, not a slide-level overlay."
  accent-line:
    width: "80px"
    height: "4px"
    background: "{colors.coral}"
    description: "Solid 80×4 coral rectangle used as a sub-headline accent rule. Closing or section-divider variant uses 60×4."
  quote-accent:
    width: "60px"
    height: "4px"
    background: "{colors.coral}"
    description: "60×4 coral rectangle placed above a quote attribution as a terminal accent."
  title-rule:
    width: "100%"
    height: "3px"
    background: "{colors.black}"
    opacity: 0.15
    description: "Full-width 3px ink rule at 15% opacity used as a subtle horizontal divider beneath the hero title on the cover composition."
  card:
    background: "{colors.white}"
    padding: "{spacing.card-pad}"
    borderTop: "5px solid {colors.coral}"
    description: "Column card — white surface with a 5px solid coral top border as the only border on the element. No shadow, no radius."
  sidebar-item:
    background: "{colors.white}"
    padding: "20px 24px"
    borderLeft: "4px solid {colors.coral}"
    description: "Compact data tile — white surface with a 4px solid coral left border. Holds a Bebas value and an Inter label."
  card-icon:
    width: "48px"
    height: "48px"
    background: "{colors.coral}"
    fontFamily: "Bebas Neue, sans-serif"
    fontSize: "24px"
    color: "{colors.white}"
    description: "48px solid coral square (no radius) containing a 1-character Bebas Neue glyph in white. Used as a card mark."
  timeline-line:
    height: "4px"
    background: "{colors.black}"
    description: "Horizontal 4px solid ink line spanning the timeline width. A ::after pseudo overlays a repeating linear-gradient (20px ink + 10px transparent) to create a dashed effect. The dashed pattern is rendered through the gradient, not the border-style."
  t-point-dot:
    width: "20px"
    height: "20px"
    borderRadius: "50%"
    background: "{colors.coral}"
    border: "4px solid {colors.cream}"
    description: "Timeline node — 20px coral circle with a 4px cream halo, sitting on the timeline-line."
  nav-dot:
    width: "10px"
    height: "10px"
    borderRadius: "50%"
    background: "rgba(255, 255, 255, 0.3)"
    border: "2px solid rgba(255, 255, 255, 0.5)"
    description: "Small 10px nav indicator. White-translucent default on dark/coral surfaces; ink-translucent .dark variant on cream surfaces. Active state fills with coral."
  nav-arrow:
    width: "44px"
    height: "44px"
    borderRadius: "50%"
    background: "rgba(255, 255, 255, 0.1)"
    border: "2px solid rgba(255, 255, 255, 0.3)"
    description: "44px circular nav button with translucent fill and 2px translucent border. .dark variant for cream surfaces. Hover state fills with coral."
  zigzag-layer:
    description: "SVG zigzag pattern overlay used decoratively on the cover's coral top-section. Renders as a thin black zigzag line at low opacity behind the title."
  pattern-overlay:
    description: "Decorative repeating-pattern overlay applied to feature regions — typically 90° vertical hatch in ink at 10% opacity on coral gradient backgrounds. Separate from the 45° diagonal-hatch which is the system's primary texture."
  bar-fill:
    description: "Chart.js horizontal bar fills use solid coral (#E85D5D) as the primary series color, with a darker coral (#D44A4A) for comparison or secondary series."
---

## Frontend Slides Fixed-Stage Policy

Generate the final deck as a **fixed 1920×1080 stage** scaling uniformly to the viewport — 16:9 on every screen including phones, letterboxed or pillarboxed, never reflowed for mobile. This outranks source-template responsive behavior: the original `100vw`/`100vh` canvas and `vw`/`clamp()` sizing (detail file) are proportions to translate into stage coordinates, not live rules.

Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for both text overflow and panel overlap.

## Overview

Coral is a **bold magazine-poster system** — mid-century travel posters, Saul Bass titles, editorial sport magazines. Three solid surfaces (coral fire, ink black, warm cream) meet at **hard edges**; the meeting point is the layout. No gradients between regions except the 135° coral-dark → coral feature gradient.

**Density is medium-high, structured by region.** Each region holds a self-contained composition (one title + body block, one stat tile + label, one timeline + dots); pair 2–3 fully expressed regions. Sparse coral or an overloaded cream region reads broken — fill underweight coral with a decorative numeral at 12% opacity behind the title.

Depth is **flat** — no shadows, rounded surfaces, or soft elevations. Hierarchy comes from region splits, accent borders, the 45° hatch, and oversized decorative type.

## Colors

- **Coral** (`{colors.coral}` — #E85D5D): the signature warm orange-red, vivid but not neon. Both accent (sidebar/card borders, icon square, accent lines, timeline dot, chart primary, hover fills, eyebrows, stat numerals on cream) and full-region surface (cover top, column panel, feature, quote left).
- **Coral Dark** (`{colors.coral-dark}` — #D44A4A): start stop of the 135° feature gradient; chart secondary/comparison series.
- **Cream** (`{colors.cream}` — #F5F0E8): the warm canvas — default slide background, cover bottom-section, info-bar surfaces, body text on ink, timeline-dot halo.
- **Cream Dark** (`{colors.cream-dark}` — #E8E0D4) and **Light Gray** (`{colors.light-gray}` — #B0B0B0): defined but sparingly used; available for subtle region differentiation / tertiary text.
- **Black** (`{colors.black}` — #1A1A1A): near-black ink — headlines on cream and coral, full-background register for quote/feature slides, timeline line, title rule, decorative numerals (12%) and giant marks (35%) inside coral.
- **Gray** (`{colors.gray}` — #6B6B6B): body text on cream, meta/sidebar labels, card copy, quote roles. Never headlines.
- **White** (`{colors.white}` — #FFFFFF): card fills against coral/cream, item text on ink, nav translucent fills; never a region surface.

Defaults by surface: headline ink on cream, **ink on coral (never white)**, cream on ink; body gray on cream, ink on coral, cream on ink; eyebrow coral on cream/ink, ink on coral (coral-on-coral does not exist). Accent borders are coral. There is no semantic mapping between surfaces — choose by compositional balance and contrast, and don't introduce a fourth surface color.

## Typography

Two faces, roles fixed — **Bebas declares, Inter explains.** Switching either, or using Bebas for body, breaks the system.

- **Bebas Neue** (400, its only weight): tall narrow condensed display for every headline, stat, column title, meta figure, bar title, card stat, sidebar value, decorative numeral. Always native uppercase, always letter-spaced — 1px minimum, 2px standard headlines, 4px hero title, 12px jumbo feature. Untracked or sentence-case Bebas does not exist here. Line-height 0.9–1.0. Rendered only in ink, cream, or coral by surface contrast, never gray.
- **Inter** (300–700): every body paragraph, label, eyebrow, attribution, role, chart legend. 300 for pull-quote bodies (the system's one voice break — personal rather than declarative, and its only Inter Light deployment), 400 body, 600 meta labels, 700 section eyebrows. Line-height 1.6–1.7 body. Every label/eyebrow/meta is uppercase with 1–4px tracking (section 4px, item 3px, bar-meta 2px, sidebar/quote-role 1px); sentence-case small Inter breaks the editorial register.

No italic, no underline. Emphasis is weight, case, coral-on-cream color, or surface inversion only.

Defaults: section headline `{typography.section-headline}` (when unsure, this is the slide's primary text moment); cover title `{typography.hero-title}`; dominant feature word `{typography.jumbo-feature}` at 12px tracking; body `{typography.body}`; eyebrow `{typography.section-label}`, or `{typography.item-label}` in lists; hero stat `{typography.stat-numeral}`, in-card stat `{typography.card-stat}`. Token sizes are in the frontmatter; what each token is for is in the detail file.

## Layout

No universal chrome bar — each slide is self-contained. Navigation floats over the surface (`.dark` ink-translucent on cream, white-translucent on coral/ink; active dot and arrow hover fill coral). Padding/gaps are the frontmatter spacing tokens: `pad-y`/`pad-x` slide, `pad-y-tight` cover bottom, `pad-col` regions, `gap-grid` columns, `gap-md` chart, `card-pad`/`bar-pad` inside cards/bars.

Standard region splits:
- `grid-template-rows: 32% 68%` — top accent strip + main body (cover).
- `grid-template-rows: 1fr auto` — large feature region + bottom info-bar.
- `grid-template-columns: 1fr 1fr` — equal vertical split (often coral left + ink right).
- `grid-template-columns: 40% 60%` — narrow accent column + wider content column (quote).
- Single surface — cream or ink as the whole canvas (statement, three-column, timeline).

Boundaries are always hard color edges: no soft transitions, no gradients across the junction, no rounded corners at the meeting point.

## Shapes and Components

Radius is only 50% (nav-dot, nav-arrow, timeline node) or 0 (everything else). Borders: 5px coral top (cards), 4px coral left (sidebar), 4px ink (timeline), 4px cream ring (dot halo), 3px ink 15% (title rule), 2px translucent (nav). Specs in frontmatter; patterns:

- **Diagonal hatch** — signature texture: `repeating-linear-gradient(45deg, transparent, transparent 20px, rgba(0,0,0,0.06) 20px, rgba(0,0,0,0.06) 40px)` as a `::before` overlay on coral regions. Variants: -45° at 30/60px stride (quote-left panel); 90° vertical at 60/62px stride, 10% opacity (coral gradient feature regions — the separate pattern-overlay). Per-region atmosphere, not a slide overlay; 6–10% opacity so it never competes with content.
- **Background numeral** — oversized Bebas numeral at `rgba(0,0,0,0.12)` inside a coral region, behind the column title at full opacity: ordinal wallpaper.
- **Giant mark** — oversized Bebas character (typically a quote mark) at `rgba(0,0,0,0.35)` inside a coral region; half-decorative, half-content.
- **Card** — white rectangle, 5px coral top border as its only chrome (no other border, shadow, or radius): 48px coral icon square, Bebas card-title, Inter card-text, coral card-stat at the bottom.
- **Sidebar item** — white rectangle, 4px coral left border as its only chrome: Bebas sidebar-value + Inter sidebar-label.
- **Icon square** — 48px solid coral square, one white Bebas glyph; the standard card mark.
- **Info bar** — full-width flex row, Bebas bar-title left, uppercase Inter bar-meta right, cream background; footer band beneath a feature region.
- **Timeline** — 4px ink line with a `::after` repeating gradient (20px ink + 10px transparent) for the dashed effect; 20px coral dots with 4px cream halos distributed evenly.
- **Accent line** — 80×4 coral rectangle under a headline; 60×4 for closing/quote contexts.
- **Title rule** — full-width 3px ink at 15% opacity beneath the cover hero title.
- **Zigzag layer** — inline SVG thin ink zigzag at low opacity over the cover's coral top-section.
- **Charts** — Chart.js via CDN, styling inline in JS: coral primary series, coral-dark comparison; don't introduce additional series colors.

## Build Checklist

1. Compose each slide as one to three surface regions (coral, ink, cream) meeting at hard edges; choose the split by content emphasis. Fully populate coral regions or add a 12% wallpaper numeral / 35% giant mark — never sparse coral.
2. Headlines Bebas uppercase, tracked (2px standard, 4px hero, 12px jumbo), ink on cream/coral, cream on ink, coral on cream only for emphasis; never gray, never white on coral.
3. Eyebrows Inter 700 uppercase, 3–4px tracking, coral on cream/ink, ink on coral.
4. Every coral region carries the 45° hatch at 6% opacity (variants above for quote/gradient regions).
5. Cards: 5px coral top border, white fill, 48px icon square, no shadow/radius. Sidebar tiles: 4px coral left border, white fill, no radius.
6. Quote layouts: coral left panel with giant mark at 35%, ink or cream right panel, quote body in Inter 300.
7. Charts coral + coral-dark only. No fourth surface, no second accent, no rounded rectangles, no shadows, no softened region boundaries.

## CJK & International Content

For Chinese content, pair **站酷小薇体 ZCOOL XiaoWei** (Google Fonts) after Bebas Neue for display and **悠哉字体 Yozai** (cn-fontsource CDN) after Inter for body/labels — one fallback stack per role, Latin glyphs render in Bebas/Inter and Hanzi fall through automatically. Core adjustments: body line-height ~1.8; letter-spacing 0 and no uppercase on Hanzi runs (Bebas's tracked-uppercase rule doesn't apply to CJK — let ZCOOL XiaoWei stand on size alone); full-width Chinese punctuation, no terminal 。 on headlines; a space between Hanzi and Latin/digit runs (盘古之白); one CJK family per sentence. Region splits, hatch, Latin wallpaper numerals (01, 02, 03), and coral top borders work unchanged. Full pairing, loading code, adjustments, aesthetic notes, and known gaps (glyph coverage, Traditional Chinese swap, ~20% wider titles) are in the detail file — read it before building a CJK deck.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/coral-detail.md` — type-token use table, source-template responsive/presenter/print behavior superseded by the fixed-stage policy, full CJK section (pairing, loading code, adjustments, aesthetic notes, known gaps), and known implementation gaps (Chart.js inline styling, hardcoded hatch strides and numerals, inline zigzag SVG, timeline dash gradient, cover triple-cap sizing, manual nav `.dark` variant). Open with `muse.read` for CJK decks, presenter/print wiring, or when a build hits a limitation.
