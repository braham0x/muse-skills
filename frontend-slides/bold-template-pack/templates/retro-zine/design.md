---
version: alpha
name: Retro Zine
description: "A risograph-zine editorial system on warm khaki paper with a deep forest-green accent and ink-black structure. Display type runs in Bebas Neue (condensed industrial sans, uppercase, generously tracked); body type runs in Space Grotesk at weight 300–500; handwritten emphasis runs in Caveat. A subtle SVG grain overlay sits over every slide, reinforcing the printed-paper feel. The aesthetic borrows from independent press, mid-century activist posters, and DIY zine culture: slightly rotated stamp marks, masking-tape pieces in collage layouts, drop caps, and offset paper-on-paper shadows. The effect is hand-printed editorial — warm but disciplined, confident but tactile."

colors:
  bg: "#C8B99A"
  bg-dark: "#B8A98A"
  green: "#008F4D"
  green-light: "#00A85D"
  black: "#1A1A1A"
  white: "#F4EFE6"

color-aliases:
  line: black

typography:
  display-hero:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "clamp(56px, 10vw, 160px)"
    fontWeight: 400
    lineHeight: 0.85
    letterSpacing: 0.04em
    textTransform: uppercase
  display-cover:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "clamp(48px, 10vw, 140px)"
    fontWeight: 400
    lineHeight: 0.88
    letterSpacing: 0.04em
    textTransform: uppercase
  display:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "clamp(48px, 8vw, 120px)"
    fontWeight: 400
    lineHeight: 0.9
    letterSpacing: 0.04em
    textTransform: uppercase
  headline:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "clamp(42px, 6vw, 90px)"
    fontWeight: 400
    lineHeight: 0.95
    letterSpacing: 0.03em
    textTransform: uppercase
  headline-md:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "clamp(36px, 5vw, 72px)"
    fontWeight: 400
    lineHeight: 0.95
    letterSpacing: 0.03em
    textTransform: uppercase
  statement:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "clamp(36px, 6vw, 90px)"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: 0.02em
    textTransform: uppercase
  title:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "clamp(24px, 3vw, 42px)"
    fontWeight: 400
    lineHeight: 1.1
    letterSpacing: 0.04em
    textTransform: uppercase
  number-hero:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "clamp(80px, 12vw, 160px)"
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: 0.02em
  number-md:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "clamp(44px, 6vw, 80px)"
    fontWeight: 400
    lineHeight: 1.0
    letterSpacing: 0.02em
  drop-cap:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "clamp(48px, 6vw, 80px)"
    fontWeight: 400
    lineHeight: 0.8
    letterSpacing: 0.02em
  body:
    fontFamily: "'Space Grotesk', sans-serif"
    fontSize: "clamp(13px, 1.2vw, 16px)"
    fontWeight: 400
    lineHeight: 1.7
  body-md:
    fontFamily: "'Space Grotesk', sans-serif"
    fontSize: "clamp(14px, 1.3vw, 18px)"
    fontWeight: 400
    lineHeight: 1.6
  label-eyebrow:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "14–18px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0.2em
    textTransform: uppercase
  label-spaced:
    fontFamily: "'Space Grotesk', sans-serif"
    fontSize: "12–14px"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.25em
    textTransform: uppercase
  caption-feature:
    fontFamily: "'Bebas Neue', sans-serif"
    fontSize: "13–15px"
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0.2em
    textTransform: uppercase
  hand-script:
    fontFamily: "'Caveat', cursive"
    fontSize: "clamp(22px, 3vw, 36px)"
    fontWeight: 600
    lineHeight: 1.3
  hand-script-sm:
    fontFamily: "'Caveat', cursive"
    fontSize: "clamp(16px, 2vw, 22px)"
    fontWeight: 400
    lineHeight: 1.3
  hand-script-lg:
    fontFamily: "'Caveat', cursive"
    fontSize: "clamp(24px, 3vw, 36px)"
    fontWeight: 600
    lineHeight: 1.3

spacing:
  slide-pad: 60px
  slide-pad-wide: "60px 80px"
  card-pad-lg: 48px
  card-pad-md: 32px
  card-pad-sm: 24px
  gap-lg: 60px
  gap-md: 40px
  gap-sm: 24px

canvas:
  width: 100vw
  height: 100vh

components:
  grain-overlay:
    backgroundImage: "SVG fractal-noise filter, base 200×200 tile"
    opacity: 0.07
    zIndex: 9999
    description: "Fixed, full-viewport SVG grain overlay sitting above all content. Imitates the print-grain texture of a risograph or letterpress page. Pointer-events disabled. Required on every slide."
  line-box:
    border: "3px solid {colors.black}"
    description: "Generic outlined card with 3px solid black border on khaki background. The system's default content container."
  line-divider:
    border: "3px solid {colors.black}"
    description: "Strict 3px black rule used as a region divider. May be top, bottom, left, or right of a region; meets adjacent borders without gap."
  line-thin:
    border: "2px solid {colors.black}"
    description: "2px black rule used inside a section for sub-region division (editorial column rule, ed-header bottom rule)."
  line-fine:
    border: "1.5px solid {colors.black}"
    description: "1.5px black rule used inside grid containers for cell separation (sub-cells inside a 3px-bordered grid)."
  stamp:
    transform: "rotate(-8deg) or rotate(6deg)"
    display: inline-block
    description: "Any element may be rotated -8deg (stamp) or 6deg (stamp-alt) to read as a hand-pressed ink stamp or applied label. Reserve for badges, callouts, and decorative overlays."
  stamp-mark:
    background: "{colors.black}"
    color: "{colors.green}"
    fontFamily: "'Bebas Neue', sans-serif"
    padding: "10px 24px"
    border: "2px solid {colors.green}"
    transform: "rotate(-8deg)"
    fontSize: 18px
    letterSpacing: 0.1em
    description: "Approval / status stamp — black background, green text, green 2px border, rotated -8deg. Used as a 'stamp of authenticity' callout."
  ribbon-bar:
    background: "{colors.green}"
    color: "{colors.white}"
    padding: "4–8px 12–20px"
    description: "Solid green color-block that contains light cream text — used as section labels, accent strips, and inline highlight bars."
  inline-highlight:
    background: "{colors.black}"
    color: "{colors.bg}"
    padding: "2px 8px"
    fontWeight: 600
    description: "Black-on-khaki marker highlight applied inline inside body paragraphs to lift a phrase. The print equivalent of a marker pen swipe."
  drop-cap:
    float: left
    fontSize: "clamp(48px, 6vw, 80px)"
    fontFamily: "'Bebas Neue', sans-serif"
    color: "{colors.green}"
    lineHeight: 0.8
    marginRight: 12px
    description: "Oversized green initial cap at the start of an editorial paragraph. Bebas Neue, line-height 0.8, floated left so body text wraps around."
  card-offset:
    background: "{colors.white}"
    border: "3px solid {colors.black}"
    positionBefore:
      offset: "12px down, 12px right"
      background: "{colors.green}"
      zIndex: -1
    description: "Card with a paper-on-paper offset effect — a solid green slab sits 12px behind the card, offset down-and-right. Reads as a colored shadow without using box-shadow."
  collage-piece:
    border: "3px solid {colors.black}"
    padding: 24px
    position: absolute
    transform: "rotate(-5deg to 5deg)"
    description: "Free-positioned collage panel with a 3px black border and small rotation. Backgrounds vary across pieces — white, khaki-dark, green, or black-with-inversion. Used in scatter-on-page compositions."
  tape:
    width: 80px
    height: 24px
    background: "rgba(255,255,255,0.4)"
    border: "1px solid rgba(0,0,0,0.1)"
    transform: "rotate(-40deg to 35deg)"
    description: "Translucent masking-tape rectangle layered at random angles over a collage to suggest physically taped-down pieces. Positioned absolutely; 1px hairline border. Always semi-transparent white."
  divider-stub:
    width: 60–80px
    height: 4px
    background: "{colors.white} or {colors.green}"
    description: "Short solid horizontal rule used as a centered visual breath above/below a statement or closing title. 4px tall."
  rsvp-field:
    borderBottom: "2px solid {colors.black}"
    paddingBottom: 8px
    description: "Form-field row pattern: small Bebas Neue green label, hand-script value drawn over a 2px black underline. Mimics a written form."
  ledger-row:
    borderBottom: "1.5px solid {colors.black} (header) or 1px solid rgba(black, 0.22) (body)"
    padding: "10–18px 0"
    description: "Horizontal data row pattern: date | title | edition | track | nr. Header row has stronger bottom border; body rows have hairline dividers."
  chip:
    padding: "4px 10px"
    fontFamily: "'JetBrains Mono', ui-monospace, monospace"
    fontSize: "11–12px"
    color: "{colors.white}"
    textTransform: uppercase
    letterSpacing: 0.06em
    description: "Mono-font color chip used inline in tabular ledger rows to tag a row's category. Fill pulls from green / red-stamp / orange / pink / blue as a categorical palette extension."
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; letterbox or pillarbox, but do not reflow slide content for mobile.

This outranks source-template responsive behavior. Source `100vw`/`100vh`/`vw`/`vh`/`clamp()` values — including frontmatter `canvas` and type sizes — are proportions to translate into stage coordinates, not live rules. Use `deck-stage.js` or equivalent: render at 1920×1080, scale with one transform, verify screenshots for overflow and overlap.

## Overview

Retro Zine is a **risograph-zine editorial system** on warm khaki paper (`{colors.bg}` #C8B99A), with deep forest green (`{colors.green}` #008F4D) as the meaningful accent and ink black (`{colors.black}` #1A1A1A) as structure. Independent press, mid-century activist posters, DIY zine: rotated stamps, masking-tape collage, drop caps, offset paper blocks, print grain on every slide.

**Density: medium-high.** One centered headline alone reads underdesigned. Aim for one dominant text moment supported by stamps, eyebrows, divider stubs, hand-script attributions, and drop caps — collage, editorial columns, ledgers, angled ribbon bars. Reserve sparseness for the manifesto/statement: one large quote on solid green.

## Colors

Earth + forest. **Green = emphasis** (what to notice), **black = structure** (what holds the page together); reversing them flips the voice.

- **Bg** (`{colors.bg}` #C8B99A) — warm khaki paper, default surface; paper-with-history, warm enough for the green. Also text on black, so inversion reads ink-on-paper.
- **Bg-dark** (`{colors.bg-dark}` #B8A98A) — darker tonal sibling for layered regions: the half of a split that sits behind, collage pieces reading as paper on khaki paper.
- **Green** (`{colors.green}` #008F4D) — accent and emotional voice: hero numerals, drop caps, ribbons, statement backgrounds, progress bar, RSVP labels, offset slab, closing stubs. It activates, stamps approval, marks the brand.
- **Green-light** (`{colors.green-light}` #00A85D) — brighter sibling for hover or a secondary step-up; rarely used in static slides.
- **Black** (`{colors.black}` #1A1A1A) — ink: all borders, body text, dividers, closing-slide background, inverted label fills. Softer than pure black, so it sits as warm ink on warm paper.
- **White/cream** (`{colors.white}` #F4EFE6) — card fills (paper inside paper), text on green, divider stubs on green. Never pure white (#FFFFFF), which reads digital.

Defaults: headline `{colors.green}` for primary/hero moments, `{colors.black}` when paired with body in two-column or split layouts — in doubt, green, the loudest editorial signal. Body black; borders black (the one exception is the stamp-mark's green border). Emphasis surface green with cream text. Eyebrows green in Bebas, black in letter-spaced Space Grotesk. Drop caps always green. Hand-script black on khaki/cream, green on black (with green eyebrow accents lifting the closing inversion). Inline highlights black-on-khaki, never green — green inline reads as a typo, black reads as a marker stripe. No third brand color; the chip palette (red/orange/pink/blue) is categorical tagging inside ledgers only, never a general accent.

## Typography

Three Google Fonts, three emotional roles. Mixing all three in one composition is the rhythm; one face alone reads monotonous. No fourth typeset face (the ledger chip's mono is a tag, not a voice), no italic, no underline — emphasis comes from switching face or color.

- **Bebas Neue** (400 only, reads bold from dense vertical strokes) — display voice for every headline, statement, statistic, numeral, ordinal, and eyebrow. Always uppercase, always tracked 0.02–0.04em (labels 0.2–0.25em); untracked Bebas is cramped, sentence-case Bebas is not in the vocabulary. Substituting another display sans loses the zine voice.
- **Space Grotesk** (300–500 body, 600 tracked caps) — quiet readable counterpoint at small sizes. Body stays 13–16px (`{typography.body}`), lead body 14–18px (`{typography.body-md}`); never over 18px, or the magazine column density is lost.
- **Caveat** (400–700) — hand-script human voice: attributions, side notes, captions on display elements, RSVP form "writing," closing sign-offs. No substitute script (Lobster, Pacifico land elsewhere).

Token use (sizes in frontmatter): `display-cover` cover, `display-hero` closing/oversized, `display` major declarative, `headline` primary section headline (default dominant moment, green), `headline-md` editorial header, `statement` long quote, `title` region/collage subtitle only, `number-hero`/`number-md` statistics in green, `drop-cap` initial, `label-eyebrow` green eyebrow, `label-spaced` secondary label, `caption-feature` callout, `hand-script` byline, `hand-script-sm`/`-lg` small/large handwritten. In doubt between `headline` and `title`, take `headline`.

Line-height: tight display (0.85–1.1), generous body (1.6–1.7), loose hand-script (1.3). Never invert. A quote/statement without a Caveat byline below reads incomplete. An editorial column opener may carry a drop cap — always green Bebas, line-height 0.8, floated left with text wrapping.

## Layout, Depth, and Shape

Spacing tokens: slide padding 60px (`slide-pad`), 60px 80px for editorial spreads (`slide-pad-wide`); card padding 48/32/24px; gaps 60px editorial columns, 40px standard regions, 24px tight inline.

**Border-as-divider.** Grid containers take a 3px solid black outer border; child cells take 1.5px black borders as hairline dividers. Split-screen regions meet a shared 3px black line directly, no gap. Free compositions (collage, hero, manifesto) position pieces absolutely with rotation and overlap; borders sit on the pieces, not a slide grid.

Border weights: **3px** structural (cards, region dividers, grid outers, collage, RSVP, hero callouts); **2px** editorial column rules, RSVP underlines, ed-header bottoms, stamp-mark border; **1.5px** grid sub-cells and ledger headers; **1px rgba(black, 0.22)** ledger row dividers. Borders are black except the stamp-mark's green.

**Depth grammar, complete:** (1) paper-on-paper offset — `{components.card-offset}`, a solid green `::before` slab 12px down-and-right behind a cream 3px-bordered card (`position: relative` on the card, no overflow clipping on the parent, or the slab is cut); (2) rotation — stamps −8°/+6°, collage −5° to +5°, also RSVP labels and overlay callouts; always intentional, only on elements meant as physical artifacts, never past ±8° (tape is the exception, −40° to +35°); (3) grain — `{components.grain-overlay}`, fixed SVG fractal-noise at 0.07 opacity over every slide, pointer-events off; removing it breaks the voice immediately; (4) color-block contrast — a green ribbon projects forward from khaki, a black region recedes behind a cream card. No `box-shadow`, `drop-shadow`, or rgba shadow tints. Border-radius is 0 on everything, chips and stubs included.

Chrome: 4px green progress bar bottom-left; counter bottom-right, Bebas 14px in a 2px-bordered cream chip, khaki ink; nav hint bottom-center, black pill, cream text, hover fade (desktop only).

## Components in Use

Specs are in the frontmatter; this is placement and role.

- **Line box** — default 3px-bordered container on khaki.
- **Card-offset** — signature hero/RSVP/callout card: cream, 3px black border, green slab behind.
- **Stamp / stamp-mark** — rotated approval seal, "CONTACT US" badge, editorial stamp. Stamp-mark is black with green text and green border at −8°. Reserve for moments that earn a stamp; overuse degrades the signal.
- **Collage piece** — free-positioned 3px-bordered panel, small rotation, backgrounds cycling green, cream, bg-dark, black-inverted; pieces overlap and scatter.
- **Tape** — translucent white rectangle at a sharp angle over collage joints, suggesting taped-down paper. Always semi-transparent.
- **Ribbon bar** — solid green block, cream text: eyebrow strips, accent bars, section labels, as if glued on.
- **Drop cap** — oversized green Bebas initial opening an editorial paragraph; the editorial fingerprint.
- **Inline highlight** — black-on-khaki marker swipe inside body text.
- **RSVP field** — green Bebas label, Caveat value over a 2px underline; the filled-by-hand form pattern. (Underscore blanks are character-based and align imperfectly across fonts.)
- **Ledger row + chip** — date | title | edition | track | nr rows, 1.5px header underline, 1px hairline body dividers; mono chips tag category in green or the ledger-only categorical palette.
- **Divider stub** — short 4px rule, 60–80px, centered breath above/below a statement or closing title; cream on green, green on black.
- **Hand-script element** — any Caveat text; the human-voice signal.

## Iteration Guide

1. New slide: khaki ground, grain overlay at 0.07, medium-high density — one dominant moment plus subordinate editorial moves.
2. New headline: Bebas uppercase, 400, 0.02–0.04em tracking; `headline` in green for the primary moment, black when body-paired in splits/columns.
3. New body: Space Grotesk 13–16px (14–18px lead), line-height 1.6–1.7, never over 18px. Inline emphasis is black-on-khaki.
4. New eyebrow: `label-eyebrow` in green; `label-spaced` for secondary labels.
5. New card: 3px black border on cream or khaki; hero callouts get the 12px green offset slab.
6. New editorial column: consider a green drop cap to open it.
7. New statement/quote: Bebas uppercase quote on green, Caveat byline below — not optional.
8. New collage: 3px-bordered pieces at −5° to +5°, cycling backgrounds, tape at sharp angles over the joints.
9. New ledger: 1.5px header underline, 1px hairline rows, mono chips for categories only.
10. New status mark: stamp-mark at −8°, sparingly. Closing slide: black ground, khaki text, green eyebrow/hand-script, green divider stub.

Never: round a corner, blur a shadow, substitute Bebas or Caveat, set Bebas in sentence case, add a third brand color, highlight inline in green, tilt stamps/collage past ±8°, enlarge body past 18px, or use pure white.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/retro-zine-detail.md` — CJK (Chinese) pairing with Noto Serif SC, loading, adjustments and gaps; source-template responsive/presenter/print behavior; known implementation gaps (font CDN, grain rendering, Caveat's non-Latin limits, closing-slide grain). Open with `muse.read` when building CJK content, reproducing source behavior, or checking a limitation.
