---
version: alpha
name: Soft Editorial
description: A warm magazine spread aesthetic — the kind of layout a small print quarterly with field-notes pretensions would commission. Cormorant Garamond carries every headline and ornamental moment with mixed roman and italic; Work Sans recedes into supporting body. The palette is cream paper with five pastel candy accents (dusty pink, chartreuse lemon, soft peach blush, sage green, lilac) used as colored card backgrounds. Generous rounded cards (24–36px radius) float on translucent white over the cream field. The mood is editorial calm with a sprinkling of riso-print color — closer to a literary research notebook than a corporate deck.

colors:
  paper: "#F2EEDF"
  paper-2: "#ECE6D2"
  ink: "#2A241B"
  ink-soft: "#5C5345"
  pink: "#E1A4C2"
  lemon: "#D6DD63"
  blush: "#E8C9B6"
  sage: "#B7C7A8"
  lilac: "#C9BEDC"
  card-fill: "rgba(255,255,255,0.55)"
  rule-soft: "rgba(42,36,27,0.18)"
  rule-medium: "rgba(42,36,27,0.35)"

color-aliases:
  background: paper
  text-primary: ink
  text-secondary: ink-soft

typography:
  display:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 232px
    fontWeight: 500
    lineHeight: 0.92
    letterSpacing: -0.02em
  title:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 188px
    fontWeight: 500
    lineHeight: 0.95
    letterSpacing: -0.015em
  closer:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 168px
    fontWeight: 500
    lineHeight: 0.95
    letterSpacing: -0.015em
  numeral-hero:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 320px
    fontWeight: 500
    lineHeight: 0.9
    letterSpacing: -0.02em
  numeral-lg:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 200px
    fontWeight: 500
    lineHeight: 0.9
    letterSpacing: -0.02em
  panel-headline:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 124px
    fontWeight: 500
    lineHeight: 0.98
    letterSpacing: -0.01em
  section-headline:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 96px
    fontWeight: 500
    lineHeight: 0.98
    letterSpacing: -0.01em
  page-headline:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 88px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.01em
  quote-text:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 88px
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: -0.01em
  quote-mark:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 220px
    fontWeight: 500
    lineHeight: 0.7
    fontStyle: italic
  card-headline:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 72px
    fontWeight: 500
    lineHeight: 1
    letterSpacing: -0.01em
  drop-cap:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 132px
    fontWeight: 500
    lineHeight: 0.85
  opener:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 56px
    fontWeight: 500
    fontStyle: italic
    lineHeight: 1.1
  numeral-step:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 92px
    fontWeight: 500
    fontStyle: italic
    lineHeight: 0.9
  numeral-card:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 64px
    fontWeight: 500
    fontStyle: italic
    lineHeight: 1
  subhead-lg:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 56px
    fontWeight: 500
    fontStyle: italic
    lineHeight: 1.1
  subhead-md:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 44px
    fontWeight: 500
    lineHeight: 1.05
  subhead-sm:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 38px
    fontWeight: 500
    lineHeight: 1.05
  kicker:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 38px
    fontWeight: 400
    fontStyle: italic
    lineHeight: 1.2
  marker:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 32px
    fontWeight: 400
    fontStyle: italic
    lineHeight: 1.3
  card-sub:
    fontFamily: "Work Sans, sans-serif"
    fontSize: 32px
    fontWeight: 500
    lineHeight: 1.1
  eyebrow:
    fontFamily: "Work Sans, sans-serif"
    fontSize: 28px
    fontWeight: 400
    letterSpacing: -0.005em
  page-marker:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 26px
    fontWeight: 400
    fontStyle: italic
  footer:
    fontFamily: "Cormorant Garamond, Garamond, serif"
    fontSize: 26px
    fontWeight: 400
    fontStyle: italic
  body:
    fontFamily: "Work Sans, sans-serif"
    fontSize: 26px
    fontWeight: 400
    lineHeight: 1.5
  body-md:
    fontFamily: "Work Sans, sans-serif"
    fontSize: 24px
    fontWeight: 400
    lineHeight: 1.5
  attr:
    fontFamily: "Work Sans, sans-serif"
    fontSize: 24px
    fontWeight: 500
    lineHeight: 1.3
  swatch-label:
    fontFamily: "Work Sans, sans-serif"
    fontSize: 11px
    fontWeight: 400
    letterSpacing: 0.06em
    textTransform: uppercase

spacing:
  pad-outer: 80px
  pad-top: 60px
  pad-bottom: 50px
  card-pad-lg: "64px 48px"
  card-pad-md: "48px 52px"
  card-pad-sm: "28px 30px"
  gap-cards: 28px
  gap-cards-lg: 36px
  gap-stack: 36px

canvas:
  width: 1920px
  height: 1080px

components:
  card-soft:
    background: "{colors.card-fill}"
    borderRadius: "24px to 36px"
    padding: "{spacing.card-pad-sm} to {spacing.card-pad-lg}"
    description: "Translucent white card floating on the cream field. The system's default container — used for stats, columns, panels, content blocks."
  card-color:
    background: "any of pink, lemon, blush, sage, lilac"
    borderRadius: "22px to 36px"
    padding: "{spacing.card-pad-sm}"
    description: "Saturated pastel card containing numerals, step content, or featured items. Text stays ink/ink-soft on every accent fill — never inverted."
  pill:
    borderRadius: "999px"
    padding: "4px 14px"
    fontWeight: 500
    description: "Status pill in a pastel fill (lemon=yes, blush=partial, pink=no) or translucent white with a soft border for notes."
  swatch-dot:
    width: 56px
    height: 56px
    borderRadius: "50%"
    description: "Circular accent disc shown in a row at the top of cover slides — the visual signature of the system's color palette."
  swatch-tile:
    aspectRatio: "1/1.2"
    borderRadius: "16px"
    description: "Rounded rectangle paint chip used in palette displays and design-system layouts."
  rule-dashed:
    borderColor: "{colors.rule-soft}"
    borderStyle: "dashed"
    borderWidth: "1px"
    description: "1px dashed warm-ink hairline used inside matrix tables, panel dividers, and any subdivision that wants to read softer than a solid rule."
  rule-solid:
    borderColor: "{colors.rule-medium}"
    borderStyle: "solid"
    borderWidth: "1.5px"
    description: "Slightly heavier hairline for major dividers inside cards (head-row underlines, column rules)."
  drop-cap:
    typography: "{typography.drop-cap}"
    float: "left"
    description: "First letter of an opener paragraph floats left at ~132px, line-height 0.85, with 8px 14px 0 0 padding. The visible signature of editorial reads."
  legend-bar:
    width: 28px
    height: 12px
    borderRadius: "6px"
    description: "Rounded color bar used as a chart legend swatch."
  marker-rule:
    width: "auto"
    borderTop: "1px dashed {colors.rule-soft}"
    description: "Dashed top-rule used to mark source attributions or sign-offs beneath content."
  action-bar:
    background: "{colors.lemon}"
    borderRadius: "24px"
    padding: "24px 36px"
    description: "Lemon-yellow action band running near the top of a slide, containing a tag separator and a serif headline — used for important CTAs or callouts."
  chrome-eyebrow:
    position: "absolute top-left at 60px / 80px"
    typography: "{typography.eyebrow}"
    color: "{colors.ink}"
    description: "Section name in plain sans, sits at the top-left corner of standard slides."
  chrome-pagedot:
    position: "absolute top-right at 60px / 80px"
    typography: "{typography.page-marker}"
    color: "{colors.ink-soft}"
    description: "Roman or arabic page numeral in italic serif at the top-right corner."
  chrome-footer:
    position: "absolute bottom at 50px"
    typography: "{typography.footer}"
    color: "{colors.ink-soft}"
    description: "Two-column italic serif footer running across the bottom — date left, publication name right."
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; it may letterbox or pillarbox, but it must not reflow slide content for mobile.

This policy overrides any source-template responsive behavior. Treat original viewport-fluid CSS (`100vw`, `100vh`, `vw`, `vh`, `clamp()`) as design proportions to translate into 1920×1080 stage coordinates, not live responsive rules. Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for text overflow and panel overlap.

## Overview

Soft Editorial is a **warm magazine spread** system from small-press literary quarterlies and design-research notebooks: editorial calm with a sprinkling of riso-print color, closer to a literary research notebook than a corporate deck. Every slide sits on cream paper (`{colors.paper}`, #F2EEDF) — warm and aged, never screen white. Rounded cards float on it in two registers: translucent white (`{colors.card-fill}`) for default content, saturated pastel candy for accent moments. There are no drop shadows; depth is translucency plus rounded form.

**Density: medium-high inside cards, generous between cards.** Cards can hold matrices, dense step grids, and lengthy quotes, but the canvas leaves air around them — 80px outer padding, 28–36px gaps, cream field showing through. A slide is broken if cards are crammed with no breathing field, or so sparse the paper reads as empty rather than a deliberate margin. If a layout needs to be denser, increase card content rather than shrinking the field.

## Colors

- **Paper** (`{colors.paper}` #F2EEDF): default background on every standard slide. **Paper Alt** (`{colors.paper-2}` #ECE6D2): slightly cooler cream for adjacent-surface separation; sparing, many decks never use it.
- **Ink** (`{colors.ink}` #2A241B): warm near-black, primary text on every surface, never pure black. **Ink Soft** (`{colors.ink-soft}` #5C5345): secondary text — captions, leads, descriptions, page markers, sign-offs.
- **Pink** (`{colors.pink}` #E1A4C2): dusty rose, most-used accent; cover swatches, step cards, full-bleed closer. **Lemon** (`{colors.lemon}` #D6DD63): chartreuse, brightest; hero numeral cards, action bars. **Blush** (`{colors.blush}` #E8C9B6): soft peach, most neutral pastel; warm-neutral slots. **Sage** (`{colors.sage}` #B7C7A8): muted green for cool variety, process diagrams, secondary step cards. **Lilac** (`{colors.lilac}` #C9BEDC): soft violet-grey, the fifth slot in five-up grids and five-step flows.
- **Card Fill** (`{colors.card-fill}` rgba(255,255,255,0.55)): default card background. **Rule Soft / Rule Medium** (rgba(42,36,27,0.18) / 0.35): dashed internal hairlines / heavier major dividers.

Defaults: background paper, primary text ink, secondary ink-soft, card fill translucent white, headline and eyebrow ink, footer ink-soft. **Text is never inverted to white on pastel fills.** Pastels are interchangeable card fills with no fixed semantic meaning — lemon is not "warning," pink is not "error" — and three or four often share a slide. The one convention is inside matrices: lemon = yes, blush = partial, pink = no (a source-template convention new decks may follow or ignore). Pastels never fill the slide background except the full-bleed closer, which may take a full pink field for one moment; use it sparingly or it diminishes the cream identity. The five-pastel palette is closed — a sixth color breaks the system.

## Typography

Two families, strictly separated. **Cormorant Garamond** carries every headline at every scale, every numeral, quote, kicker, ornamental marker, page numeral, footer, and drop cap. **Work Sans** is only for body paragraphs, eyebrows, card sub-labels, attributions, and the small uppercase swatch-label; it never carries a headline and never renders italic. Crossing those rails breaks the editorial calm. No third typeface, no mono.

The signature is **mixed weight inside one headline**: roman Cormorant at weight 500 carries an `<em>` in italic at weight 400 — a gentle softening, not bold emphasis. This is non-optional whenever a headline has an emphasized phrase. Italic is generous, not reserved: kickers, markers, page numerals, footers, step numerals, sign-offs, opener paragraphs, headline `<em>` phrases. Ornamental small text is never roman.

Line-height is tight at display scale (0.9–0.98) and opens to 1.4–1.55 on body; letter-spacing is slightly negative at the largest sizes (−0.01 to −0.02em) and near zero on body. The 11px Work Sans swatch-label (0.06em tracking) is the only uppercase element; everything else is sentence case. Token sizes, weights, and tracking are in the frontmatter; what each token is for is in the detail file.

Defaults when choosing: section headline 96px (`{typography.section-headline}`) is the workhorse for a slide's primary moment; 124px panel-headline when it fills one panel of a two-up; cover/chapter 188px title to 232px display; body 26px on the open slide, 24px inside cards; kicker 38px, marker 32px; featured numeral 200px, 320px hero only when one stat dominates; step numeral 92px, smaller item numeral 64px. Don't bold inside body — use italic serif, or rarely a Work Sans weight-500 strong.

## Layout and Chrome

Fixed 1920×1080 canvas; elements are absolutely positioned in pixels from the slide edges, no viewport-relative units. Spacing tokens are in the frontmatter: pad-outer 80px (left/right inset), pad-top 60px and pad-bottom 50px (chrome insets), card padding 64px 48px spacious / 48px 52px medium / 28px 30px compact, gaps 28px between cards, 36px between major panels and stacked text. Card padding is a compact/medium/spacious choice, not a strict scale.

Every standard slide carries three chrome elements at fixed, non-negotiable positions:

- **Eyebrow** — section name, top-left at 60px/80px, plain Work Sans 28px in ink; not italic, not uppercase. The only sans chrome element.
- **Pagedot** — page numeral, top-right at 60px/80px, italic Cormorant 26px in ink-soft; never sans, uppercase, or bold.
- **Footer** — bottom at 50px, 80px from each side, italic Cormorant 26px in ink-soft; date left, publication name right.

The cover swaps the pagedot for a row of 3–5 circular 56px pastel swatch discs at top-right — the palette's visual signature; preserve it on cover slides. Full-bleed accent slides keep chrome positions with dark ink on the colored field.

## Depth, Shapes, and Elements

No drop shadows and no second elevation tier: translucent white cards let the paper bleed through, pastel cards sit at full opacity, and cards do not stack on cards. Hierarchy comes from size and color, not z-stacking. Standard cards have no solid border; definition is background plus rounded form. Internal hairlines are 1px dashed rule-soft (table cells, matrix dividers, source lines); major dividers 1.5px solid rule-medium (matrix head-row underlines, column rules); 1px solid low-opacity ink only on chart plot edges and some note pills.

Border radius: 999px pills; 36px large insight/closer cards; 32px method step cards; 28px item cards, process nodes, chart frames; 24px default panels, consult columns, tiles, action bars; 22px larger system tiles; 18px decorative timeline bar; 16px swatch tiles; 14px smallest decorative chips; 6px legend bars; 50% cover swatch dots. **No square corners anywhere** — minimum 14px, cards 22–36px.

Elements (component values in the frontmatter):

- **Soft card** — default container, translucent white, 24–36px radius. **Color card** — pastel fill, 22–36px radius, for stats, steps, insights; text stays ink/ink-soft.
- **Status pill** — 999px, pastel-filled (lemon/blush/pink) or translucent white with a 1px ink border for "note", mixed serif/sans contents; a sub-headline emphasis unit, not chrome.
- **Action bar** — full-width lemon card near the top of a slide, 24px radius, tag separator plus serif headline, for callouts/CTAs.
- **Drop cap** — first letter of a long-form opener at 132px Cormorant weight 500, line-height 0.85, float left, padding `8px 14px 0 0`. This exact spec is the editorial signature.
- **Step numeral** — italic lowercase Roman numeral (i., ii., iii., iv., v.) at 64–92px atop a step card; never arabic, never uppercase.
- **Quote mark** — single italic `"` at 220px in blush above a centered pull-quote; soft peach, not ink.
- **Legend bar** — 28×12px rounded bar in a chart accent color, paired with a label. **Source line** — dashed-top-rule italic serif attribution/sign-off under a column or panel. **Swatch tile** — 1/1.2 rounded paint chip for palette displays.

## Known Gaps

Scaling and navigation depend on the external `deck-stage.js`; fonts load from Google Fonts; the drop cap relies on `:first-letter` metrics; translucent card-fill assumes the paper surface beneath it. Full gaps, CJK pairing, and presenter/print behavior are in the detail file.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/soft-editorial-detail.md` — type-token use table, scaling/presenter/print behavior, full CJK & international content guidance (LXGW WenKai / Noto Serif SC pairing, loading, adjustments, gaps), and the full Known Gaps list. Open it with `muse.read` when a deck uses Chinese/CJK content, when wiring presenter or print export, when checking a token's purpose, or when a build hits a gap.
