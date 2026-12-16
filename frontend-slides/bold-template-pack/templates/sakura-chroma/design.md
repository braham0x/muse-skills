---
version: alpha
name: Sakura Chroma
description: "A cassette-package editorial system on warm cream paper with a six-color primary palette and warm-brown ink. Display type runs in Big Shoulders Display (condensed industrial display sans at weight 900); body in Albert Sans; tabular and tag content in JetBrains Mono; occasional Japanese accents in Noto Sans JP. The aesthetic borrows from 1970s consumer cassette packaging, Japanese print catalogues, and lo-fi product zines: petal-cluster blob clusters, diagonal multi-color ribbon bands, 32-point starburst seals, red rectangular stamps, and tracked uppercase micro-labels. Hand-curated industrial editorial — warm but disciplined, playful but tightly typeset, with the cassette as its visual metaphor."

colors:
  paper: "#F1E6CB"
  paper-dk: "#E5D6B0"
  ink: "#3A2516"
  red: "#E5392A"
  pink: "#E54489"
  orange: "#F09131"
  green: "#3D9F47"
  blue: "#3F8BC4"
  yellow: "#F0BC2A"

color-aliases:
  line: ink

spacing:
  frame-inset: "clamp(36px, 3.6vw, 72px)"
  frame-inset-bottom: "clamp(72px, 7vh, 110px)"
  topbar-gap: "clamp(12px, 1.4vh, 22px)"
  card-pad-x: "clamp(14px, 1.4vw, 20px)"
  card-pad-y: "clamp(16px, 1.7vw, 24px)"
  grid-gap: "clamp(16px, 1.6vw, 26px)"
  col-gap: "clamp(28px, 3vw, 56px)"
  pagenum-inset: "clamp(20px, 2.2vh, 36px) clamp(24px, 2.2vw, 44px)"
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. The deck should preserve a 16:9 slide canvas on every screen, including phones; it may letterbox or pillarbox, but it should not reflow slide content for mobile.

This policy has higher priority than any source-template responsive behavior. If a section or the detail file describes the original template as viewport-fluid (`100vw`, `100vh`, `vw`, `vh`, `clamp()`), treat that as source history only, and those values as design proportions to translate into 1920×1080 stage coordinates, not as live responsive rules in the generated deck.

Use `deck-stage.js` or an equivalent inline stage scaler for final output: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for both text overflow and panel overlap.

## Overview

Sakura Chroma treats every slide as a printed product page from a small Japanese audio-products catalogue — the back-page spread of a 1970s consumer-audio brochure. The visual metaphor is total: petal-cluster blob marks, diagonal multi-color ribbon bands, 32-point starburst seals, red rectangular stamps, mono-font spec rows, color-coded chips, and equalizer-style bar charts. Warm, hand-curated, industrially typeset.

**Density: medium-high.** The catalogue register depends on visual richness: product-card grids with 4 stacked cards each holding name + description + spec rows, ledger tables with 7+ rows, dashboards combining hero stats + equalizer charts, cover spreads stacking brand lockup + petals + ribbons + hero numeral + spec checklist + footer. A single centered headline is a deliberate manifesto moment; every other slide should feel like a packed catalogue page where every region does concurrent work — topbar with title + meta-label, body with primary visual + secondary panels, a chip / stamp / seal as decorative punctuation.

## Colors

- **Paper** `#F1E6CB` — warm cream canvas, default surface for every slide; darker and warmer than typical off-white.
- **Paper Dark** `#E5D6B0` — tonal sibling for layered surfaces and half-region backgrounds sitting beneath another paper region.
- **Ink** `#3A2516` — deep warm-brown structure: all body text, borders, dividers, hard-shadow color, seal fills, topbar rules. Warm ink on warm paper, never pure black.
- **Red** `#E5392A` — primary emphasis and stamp color: inline `em` in display headlines, red stamps, first card's topstrip, hero numerals, first ribbon color.
- **Pink** `#E54489` — cover lockup-bar background, ribbon band, second card-topstrip variant, chip background.
- **Orange** `#F09131` — petal, ribbon band, third card-topstrip variant, chip.
- **Yellow** `#F0BC2A` — petal and ribbon band; categorical accent.
- **Green** `#3D9F47` — petal, ribbon band, chip, equalizer bar.
- **Blue** `#3F8BC4` — petal, ribbon band, fourth card-topstrip variant, chip, and the paired second hero statistic when red needs a counterpart.

Defaults: surface `paper`; headline, body, border, and mono text all `ink` (mono key labels occasionally at `opacity: 0.7` for hierarchy). Red appears in headlines only as inline `em` emphasis — `red` on body/catalogue spreads, `blue` on quote spreads when the color story already includes red. Hero numerals are `red`, paired with `blue` for a second statistic. Stamps are `red` with `paper` text; seals are `ink` with `paper` text. Text on any saturated primary or on `ink` is `paper` cream — the only inversion in the system. Chip palette order for categorical tags: red → pink → orange → blue → green.

Reds and pinks dominate as emphasis colors; the orange / yellow / green / blue ladder is the categorical accent set. The six primaries have **no fixed semantic meaning** (red is not "danger," green is not "success") — pick whichever suits the composition. The exception is red's "attention" register: reserve it for inline `em` and the most-emphasized hero numerals. Never introduce a seventh primary color.

## Typography

- **Big Shoulders Display** (700, 900) — every display moment: headlines, statements, hero numerals, brand lockups, card names, seal and stamp text, ledger row titles. Always negative letter-spacing (-0.012em to -0.025em); its tall condensed forms are the system's identity. Default weight 900; 700 is reserved for `ttl-row`, the only sub-display moment.
- **Albert Sans** (400, 500, 600, 700) — body paragraphs and descriptions (400), emphasis body (600–700), tracked-caps micro-labels (700).
- **JetBrains Mono** (400, 500) — spec rows, ledger dates, page numbers, equalizer ticks, chip text, nav hints, meta tags.
- **Noto Sans JP** (500, 700) — sparing Japanese accents in cover footers and brand marks (限定版, 漢字, 平仮名); the Matsumoto-workshop register.

Italic and underline do not exist. Emphasis is inline `<em>` (color shift to red or blue, no italic style), weight (Albert 400 → 700), or switching face. Never set body paragraphs in Big Shoulders or display moments in Albert Sans, and never substitute either display or mono face.

### Type Scale

Display tokens are Big Shoulders Display 900 unless noted; micro tokens are Albert Sans 700 uppercase; mono tokens are JetBrains Mono 400.

| Token | Size (clamp) | LH | Tracking | Use |
|---|---|---|---|---|
| `disp-hero` | clamp(120px, min(14vw, 22vh), 280px) | 0.84 | -0.025em | Hero numeral on a cover spread |
| `disp-title` | clamp(80px, min(9vw, 14vh), 180px) | 0.86 | -0.022em | Oversized title, colophon / closing |
| `disp-statement` | clamp(70px, min(8.4vw, 14vh), 168px) | 0.86 | -0.022em | Manifesto / single-statement spread |
| `disp-lockup` | clamp(56px, min(7vw, 11vh), 130px) | 0.9 | -0.015em | Brand lockup bar on cover |
| `disp-quote-lg` | clamp(56px, min(6.4vw, 10.5vh), 130px) | 0.9 | -0.018em | Large pulled quote |
| `disp-section` | clamp(52px, min(5.6vw, 9vh), 100px) | 0.9 | -0.018em | Section topbar title |
| `disp-quote` | clamp(48px, min(5.4vw, 9vh), 110px) | 0.92 | -0.018em | Standard pulled quote |
| `disp-brand` | clamp(32px, min(3.4vw, 5.4vh), 56px) | 0.92 | -0.02em | Brand sub-mark or wordmark |
| `disp-card-name` | clamp(28px, min(2.6vw, 4.6vh), 48px) | 0.94 | -0.012em | Product card name |
| `num-hero` | clamp(110px, min(11vw, 18vh), 240px) | 0.86 | -0.025em | Primary hero statistic, in red |
| `num-md` | clamp(70px, min(7vw, 11vh), 150px) | 0.86 | -0.02em | Secondary statistic |
| `ttl-row` | clamp(22px, 1.7vw, 30px), weight 700 | 1.1 | -0.005em | Ledger row title |
| `stamp-text` | clamp(20px, 1.6vw, 28px) | 1.0 | 0.02em | Red stamp text, uppercase |
| `seal-text` | clamp(22px, 2vw, 38px) | 0.9 | -0.01em | Starburst seal text |
| `body-emphasis` | clamp(15px, 1.1vw, 20px), Albert 600 | 1.4 | — | Lead paragraph |
| `body` | clamp(14px, 1vw, 17px), Albert 400 | 1.5 | — | Standard paragraph |
| `body-md` | clamp(14px, 0.95vw, 15px), Albert 400 | 1.4 | — | Compact body inside cards |
| `micro-spec` | clamp(14px, 1.1vw, 20px) | 1.2 | 0.04em | Spec-checklist label |
| `micro-xl` | clamp(12px, 0.92vw, 14px) | 1.2 | 0.32em | Loosest tracked-caps label |
| `micro-lg` | clamp(12px, 0.9vw, 14px) | 1.2 | 0.2em | Eyebrow label |
| `micro` | clamp(12px, 0.9vw, 14px) | 1.2 | 0.16em | Standard micro-label (default) |
| `mono-md` | clamp(14px, 0.95vw, 16px) | 1.3 | 0.02em | Tabular date or value |
| `mono-tag` | clamp(12px, 0.85vw, 14px) | 1.0 | 0.04em | Chip tag text |
| `mono` | clamp(11px, 0.78vw, 12px) | 1.3 | 0.02em | Spec row, page number, eq tick |
| `jp` | inherit, Noto Sans JP 500 | inherit | — | Japanese character accent |

Defaults: section headline `disp-section` in ink; manifesto `disp-statement`; body `body`; micro-label `micro`; hero statistic `num-hero` in red; tabular value `mono-md`; page number `mono`. Between `disp-section` and `disp-statement` for the dominant text: section if the slide carries a topbar/body grid, statement if it is a single centered statement.

Signature treatments, non-optional whenever the element type is used: negative tracking on every Big Shoulders element (default tracking reads untreated); uppercase + tracking on every micro-label (0.16em standard, 0.18em or 0.2em eyebrows, 0.32em loosest kicker — without them it reads as a body fragment); JetBrains Mono page numbers in `NN / TT` format at bottom-right on every content slide; `<em>` color shift in display headlines, never italic; JetBrains Mono for every spec row (Albert reads as a sentence, not catalogue data); the 32-point starburst polygon for every seal (simplifying the point count breaks recognition); red stamps always red ground, cream text, Big Shoulders 900 uppercase at 0.02em tracking.

Rhythm comes from face contrast — display (loud, condensed) → body (quiet, sentence case) → mono (mechanical, tabular) → Japanese punctuation. One face alone reads flat; Big Shoulders + Albert + JetBrains Mono together reads catalogue-correct. Line-height: tight on display (0.84–0.94), generous on body (1.4–1.5), tight on micro/mono (1.0–1.3). Inverting these breaks the rhythm.

## Layout, Depth, and Shape

Most content slides use a frame inset: `.frame` sits `clamp(36px, 3.6vw, 72px)` from top/left/right and `clamp(72px, 7vh, 110px)` from the bottom to clear the page number. Inside, a topbar (title + meta-label + 1.5px ink rule) sits above the body. Cover, manifesto, and quote spreads break the frame — petals, ribbons, hero numerals, and lockups layer freely across the canvas.

Other spacing tokens (topbar gap, card padding, grid and column gaps, page-number inset) are in the frontmatter `spacing:` block.

Persistent chrome: the page number (JetBrains Mono `clamp(11px, 0.82vw, 13px)`, 0.06em tracking, `NN / TT`, bottom-right, part of each slide's composition, never omitted on a content slide) and a global nav hint at fixed bottom-left (JetBrains Mono 10–12px, `← / → · space`, 0.36 opacity).

Depth: the only shadow is the hard offset `8px 8px 0 ink` (zero blur) on the quote callout and other paper-on-ribbons elements that must lift off a busy composition — rare, reserved for the moment that earns it. No blurred `box-shadow`, no `drop-shadow` filters, no rgba shadow tints; a soft modern shadow breaks the print register. Most cards and panels get definition from 1.5px ink borders alone, and from layered colored regions (ribbons behind numerals, petals behind lockups, topstrip tabs on cards, stamps over ribbons) projecting against the cream backdrop.

Shape: border-radius 0 on everything except petals (50%, perfect circles) and the starburst seal (32-point polygon clip-path). No other rounded corners exist. Border weights: 1.5px solid ink standard (cards, topbar rules, ledger headers, qbody-box, cover frame/footer rules); 2px solid ink on spec-checklist checkboxes; 1px solid ink inside the equalizer ticks/labels separator; 1px solid rgba(58,37,22,0.22) for hairline ledger dividers and eq off-state borders; 1px dashed ink separating a card's description from its mono spec rows. Borders are always ink — colored borders do not exist (a chip's background is its only border).

## Components

- **Paper texture** (required, every slide): `background-image: radial-gradient(circle at 1px 1px, rgba(58,37,22,0.55) 1px, transparent 1.6px); background-size: 4px 4px; opacity: 0.16; z-index: 1`. The halftone-dot grain anchors every flat color block in the print register; removing it makes the deck look like a flat web template.
- **Petal / petal cluster**: a petal is a perfect circle (`aspect-ratio: 1/1; border-radius: 50%`, never an ellipse) in one primary color, used in clusters and as scattered blobs. The cluster — the signature decorative element — is a bounded container of 4–5 overlapping petals positioned by percentage offsets, colors rotating across the palette, never all the same. Brand-mark anchor in slide corners, ornament on quote spreads.
- **Ribbon band**: 5 stacked solid bars (pink, orange, yellow, green, blue), each 16–18% tall in a stack with its own top/bottom percentage so they read as parallel rays, the bundle `clamp(40px, 6vh, 96px)` tall, 160% wide, rotated -22° or +22° to sweep diagonally, anchored to one edge and bleeding off the opposite. The cassette-label color-stripe motif; atmospheric layering for cover, closing, and stripe spreads — not a routine slide element.
- **Rosette seal**: `clamp(60px, 6vw, 110px)` square, 32-point starburst clip-path, ink fill, cream text, carrying a 1–4 character glyph (number, two-letter abbreviation, short word — "26", "VOL 26") in Big Shoulders 900. Authority/volume mark on covers and colophons; reserve it, overuse degrades it.
- **Red stamp**: red ground, cream Big Shoulders 900 uppercase text, padding `clamp(8px, 1vh, 14px) clamp(12px, 1.4vw, 22px)`, optionally rotated -3°. Status badges (COMPLETE, AS SEEN ON, LIMITED) and product callouts.
- **Product card**: 1.5px ink border, paper ground, `overflow: hidden`; a colored topstrip (`clamp(18px, 2vh, 32px)` tall, red/pink/orange/blue by variant, reads as a Pantone tab) over a stacked body: name in Big Shoulders 900 → description in Albert 400 → extras → dashed rule → mono spec rows. The catalogue grid's primary unit.
- **Spec checklist**: column of rows, each a 14–20px square ink-bordered box (`clamp(14px, 1.1vw, 20px)`, 2px border; checked = ink fill with a centered cream `×` in Big Shoulders 900, not a checkmark) plus a tracked-caps label (COLOR, LO-FI, STEREO, LP). Also used in the cover footer.
- **Equalizer bar chart**: 8-column grid, each column a stack of 6 equal-height tiles; `column-reverse` stacking puts "on" segments at the bottom like a VU meter. On-segment color is per column (any primary); off-segments are translucent ink `rgba(58,37,22,0.10)` with `rgba(58,37,22,0.22)` borders.
- **Ledger row**: 5-column grid `96px 1.4fr 0.9fr 0.6fr 64px` (date in mono | title in Big Shoulders 700 | edition in Albert Sans | chip | nr indicator in square boxes), padding-y `clamp(10px, 1.2vh, 18px)`; header underlined 1.5px ink, body rows divided by 1px hairline ink-alpha.
- **Chip**: mono uppercase tag, padding `4px 10px`, 11–12px, 0.06em tracking, cream text on a primary-palette background (red, pink, orange, blue, green).
- **Topbar rule**: display title on the left, tracked-caps meta-label on the right, `align-items: end`, separated from the body by a 1.5px ink rule with `clamp(12px, 1.4vh, 22px)` padding-bottom. Title may carry a red `em`.
- **Qbody-box**: paper ground, 1.5px ink border, `8px 8px 0 ink` hard shadow, padding `clamp(20px, 2.4vh, 40px) clamp(28px, 2.6vw, 48px)`. Quote callout sitting on diagonal ribbons.
- **Brand lockup**: Big Shoulders 900 wordmark over Albert Sans 600 sub-mark, positioned absolutely near the cover petals.

## Do's and Don'ts

Do: keep the paper-grain texture on every slide at 16% opacity; Big Shoulders 900 with negative tracking for every display moment; tracked uppercase on every micro-label; hero statistics in red Big Shoulders 900, paired with blue; `<em>` color shift instead of italics; petal clusters as corner anchors; diagonal ribbon bands behind hero content on cover/closing spreads; a mono page number on every content slide; JetBrains Mono for spec rows, dates, chips, and tabular data; reserve seal and stamp for authority moments.

Don't: round any corner (petals and the starburst are the only non-rectangular shapes); use blurred shadows; substitute the display or mono face; set body in Big Shoulders or display in Albert Sans; italicize for emphasis; add a seventh primary color (no purple, cyan, or other hues); fill a card border with a saturated accent; omit the page number.

## Iteration Guide

1. Every new content slide: paper-grain texture, frame inset (36–72px edges, 72–110px bottom), page number bottom-right.
2. Frame-pattern slides open with a topbar: `disp-section` title left, tracked-caps meta-label right, 1.5px ink rule below.
3. Headlines in Big Shoulders 900, negative tracking: `disp-section` for topbars, `disp-statement` for single statements, `num-hero` in red for hero numerals.
4. Body Albert 400; labels Albert 700 uppercase at 0.16–0.32em; tabular content JetBrains Mono 400.
5. Cards: 1.5px ink border, optional colored topstrip (red/pink/orange/blue), name → Albert body → dashed rule → mono spec rows.
6. Ledger/tabular patterns: 5-column ledger-row grid, 1.5px header underline, hairline body dividers, mono chips on primary backgrounds.
7. Decorative anchors: petal cluster, 4–5 overlapping perfect circles in mixed primaries. Never ellipses.
8. Authority marks: 32-point ink starburst seal (formal) or red rectangular stamp (punchy).
9. Inline headline emphasis: `<em>` to red, or blue when red is overloaded. Never italic.
10. Ribbon bands at -22°/+22° behind hero content only on cover, closing, and stripe-spread moments that earn atmospheric ambition.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/sakura-chroma-detail.md` — CJK/Chinese font pairing (ZCOOL XiaoWei + LXGW WenKai), loading, and script adjustments; source-template responsive, presenter, and print behavior; known implementation gaps (font loading, starburst polygon, eq stacking, hero-stat sub-units). Open with `muse.read` for Chinese or other CJK content, or before modifying seal, ribbon, or equalizer implementation details.
