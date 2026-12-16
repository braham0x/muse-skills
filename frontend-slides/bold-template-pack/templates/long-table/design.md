---
version: alpha
name: Long Table
description: A warm, single-ink editorial system in the register of a supper-club poster, a small-batch zine, or a Risograph-printed program. One ink — warm rust terracotta (#B53D2A) — on buttery cream paper (#FAF1E2), with a subtle 4px radial-dot texture overlay for the "printed paper" quality. Display type is Bricolage Grotesque 700–800 uppercase; body and metadata are Fraunces 400–600, italic by default, optical-size axis engaged.

colors:
  paper: "#FAF1E2"
  paper-d: "#F2E5CF"
  paper-vd: "#E8D7B6"
  ink: "#B53D2A"
  ink-dp: "#8E2D1F"
  rule: "#B53D2A"
  ink-32: "rgba(181, 61, 42, 0.32)"
  ink-78: "rgba(181, 61, 42, 0.78)"
  ink-50: "rgba(181, 61, 42, 0.5)"

typography:
  display-jumbo-numeral:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(180px, min(22vw, 38vh), 480px)"
    fontWeight: 400
    lineHeight: 0.86
    letterSpacing: -0.02em
    fontStyle: italic
  display-cover:
    fontFamily: "'Bricolage Grotesque', sans-serif"
    fontSize: "clamp(82px, min(8.8vw, 15vh), 180px)"
    fontWeight: 800
    lineHeight: 0.92
    letterSpacing: -0.012em
    textTransform: uppercase
  display:
    fontFamily: "'Bricolage Grotesque', sans-serif"
    fontSize: "clamp(72px, min(7.6vw, 13vh), 160px)"
    fontWeight: 800
    lineHeight: 0.9
    letterSpacing: -0.012em
    textTransform: uppercase
  headline-xl:
    fontFamily: "'Bricolage Grotesque', sans-serif"
    fontSize: "clamp(60px, min(6.4vw, 10.5vh), 140px)"
    fontWeight: 800
    lineHeight: 0.9
    letterSpacing: -0.012em
    textTransform: uppercase
  headline:
    fontFamily: "'Bricolage Grotesque', sans-serif"
    fontSize: "clamp(56px, min(6vw, 10vh), 120px)"
    fontWeight: 800
    lineHeight: 0.9
    letterSpacing: -0.012em
    textTransform: uppercase
  headline-md:
    fontFamily: "'Bricolage Grotesque', sans-serif"
    fontSize: "clamp(48px, min(5vw, 8.4vh), 100px)"
    fontWeight: 800
    lineHeight: 0.92
    letterSpacing: -0.012em
    textTransform: uppercase
  quote:
    fontFamily: "'Bricolage Grotesque', sans-serif"
    fontSize: "clamp(40px, min(4.4vw, 7.4vh), 96px)"
    fontWeight: 700
    lineHeight: 0.95
    letterSpacing: -0.012em
    textTransform: uppercase
  card-title:
    fontFamily: "'Bricolage Grotesque', sans-serif"
    fontSize: "clamp(28px, 2.4vw, 44px)"
    fontWeight: 800
    lineHeight: 0.95
    letterSpacing: -0.008em
    textTransform: uppercase
  course-name:
    fontFamily: "'Bricolage Grotesque', sans-serif"
    fontSize: "clamp(20px, 1.5vw, 28px)"
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.005em
    textTransform: uppercase
  info-value:
    fontFamily: "'Bricolage Grotesque', sans-serif"
    fontSize: "clamp(20px, 1.6vw, 28px)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.005em
    textTransform: uppercase
  edition-label-tracked:
    fontFamily: "'Bricolage Grotesque', sans-serif"
    fontSize: "clamp(15px, 1.1vw, 18px)"
    fontWeight: 700
    letterSpacing: 0.18em
    textTransform: uppercase
  who-tag:
    fontFamily: "'Bricolage Grotesque', sans-serif"
    fontSize: "clamp(15px, 1.05vw, 18px)"
    fontWeight: 700
    letterSpacing: -0.005em
    textTransform: uppercase
  body-serif-italic-lg:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(20px, 1.5vw, 28px)"
    fontWeight: 400
    lineHeight: 1.45
    fontStyle: italic
  body-serif-italic:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(17px, 1.2vw, 22px)"
    fontWeight: 400
    lineHeight: 1.5
    fontStyle: italic
  body-roman:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(15px, 1vw, 17px)"
    fontWeight: 400
    lineHeight: 1.45
  edition-label:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(20px, 1.6vw, 30px)"
    fontWeight: 400
    lineHeight: 1
    fontStyle: italic
  tagline:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(18px, 1.4vw, 26px)"
    fontWeight: 400
    lineHeight: 1.35
    fontStyle: italic
  stats:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(17px, 1.2vw, 22px)"
    fontWeight: 400
    lineHeight: 1.4
    fontStyle: italic
  pill-text:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(15px, 1.1vw, 20px)"
    fontWeight: 400
    lineHeight: 1
    fontStyle: italic
  meta-tag:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(14px, 0.95vw, 16px)"
    fontWeight: 400
    lineHeight: 1.4
    fontStyle: italic
  info-key:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(14px, 0.95vw, 16px)"
    fontWeight: 400
    letterSpacing: 0.16em
    textTransform: uppercase
    fontStyle: italic
  pagenum:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(14px, 0.95vw, 16px)"
    fontWeight: 400
    letterSpacing: 0.02em
    fontStyle: italic
  nav-hint:
    fontFamily: "'Fraunces', Georgia, serif"
    fontSize: "clamp(11px, 0.78vw, 13px)"
    fontWeight: 400
    letterSpacing: 0.02em
    fontStyle: italic

spacing:
  slide-pad-h-default: "clamp(60px, 5vw, 110px)"
  slide-pad-h-wide: "clamp(80px, 7vw, 160px)"
  slide-pad-h-narrow: "clamp(120px, 12vw, 280px)"
  slide-pad-top-default: "clamp(96px, 10vh, 160px)"
  slide-pad-top-cover: "clamp(60px, 6vh, 100px)"
  slide-pad-bottom-default: "clamp(110px, 11vh, 170px)"
  slide-pad-bottom-wide: "clamp(150px, 14vh, 220px)"
  gap-section: "clamp(28px, 3vh, 50px)"
  gap-content: "clamp(18px, 2vh, 32px)"
  gap-row: "clamp(14px, 1.6vh, 24px)"
  gap-tight: "clamp(10px, 1.2vh, 18px)"
  border-weight: "1.5px"
  rule-dashed-color: "{colors.ink-32}"

canvas:
  width: 100vw
  height: 100vh

components:
  pill:
    description: "Outlined pill (radius 999px) with short italic Fraunces text; the CTA / action button."
    border: "1.5px solid {colors.ink}"
    borderRadius: "999px"
    padding: "clamp(8px, 1vh, 14px) clamp(20px, 2vw, 32px)"
    typography: "{typography.pill-text}"
  pill-divider:
    typography: "{typography.pill-text}"
    opacity: 0.7
    description: "Small italic Fraunces divider (typically · or /) between adjacent pills."
  ed-badge:
    description: "Circular outlined badge holding one italic Fraunces digit; the edition / chapter ordinal marker, transparent background."
    width: "clamp(34px, 2.6vw, 44px)"
    height: "clamp(34px, 2.6vw, 44px)"
    border: "1.5px solid {colors.ink}"
    borderRadius: "50%"
  rect-tag:
    description: "Outlined sharp-cornered tag with short italic Fraunces text; category / status / metadata chip."
    border: "1.5px solid {colors.ink}"
    padding: "clamp(7px, 0.9vh, 12px) clamp(14px, 1.4vw, 22px)"
    typography: "{typography.pill-text}"
  card-outlined:
    description: "1.5px ink-outlined card: card-top metadata row, Bricolage card title, Fraunces body, bottom meta-row."
    border: "1.5px solid {colors.ink}"
    padding: "clamp(20px, 2vh, 32px) clamp(20px, 1.8vw, 30px)"
    internalDivider-solid: "1px solid {colors.ink-32}"
    internalDivider-dashed: "1px dashed {colors.ink-32}"
  paper-texture:
    description: "Radial-dot texture overlay on every slide, pointer-events disabled; the printed-paper quality."
    backgroundImage: "radial-gradient(circle at 1px 1px, {colors.ink-50} 0.5px, transparent 1px)"
    backgroundSize: "4px 4px"
    opacity: 0.1
  topbar-divider:
    description: "1.5px ink border-bottom under a slide topbar; the universal page-divider device."
    borderBottom: "1.5px solid {colors.ink}"
  pagenum:
    position: "absolute"
    placement: "right: clamp(36px, 3.6vw, 80px); bottom: clamp(40px, 4vh, 64px)"
    typography: "{typography.pagenum}"
    color: "{colors.ink}"
    description: "Italic Fraunces page number at the bottom-right of every slide."
  nav-hint:
    position: "fixed"
    placement: "left: clamp(36px, 3.6vw, 80px); bottom: clamp(40px, 4vh, 64px)"
    typography: "{typography.nav-hint}"
    color: "{colors.ink}"
    opacity: 0.45
    description: "Faint italic Fraunces hint at the bottom-left (e.g. '← → to navigate')."
  ledger-row:
    description: "Ledger row: multi-column grid (typical 80px / 130px / 1.6fr / 0.9fr / auto), 1px @ 32% border-bottom; guestbook / reservation-log pattern."
    rowPad: "clamp(11px, 1.3vh, 18px) 0"
    borderBottom: "1px solid {colors.ink-32}"
---

## Frontend Slides Fixed-Stage Policy

When this design system is used by the `frontend-slides` skill, generate the final deck as a **fixed 1920×1080 stage** that scales uniformly to the browser viewport. Preserve a 16:9 slide canvas on every screen, including phones; it may letterbox or pillarbox, but it should not reflow slide content for mobile.

This policy outranks source-template responsive behavior (see detail file — source history only). Treat source `100vw`/`100vh`/`vw`/`vh`/`clamp()` values as proportions to translate into 1920×1080 stage coordinates, not live responsive rules.

Use `deck-stage.js` or an equivalent inline stage scaler: render each slide at 1920×1080, scale the whole stage with one transform, and verify rendered screenshots for both text overflow and panel overlap.

## Overview

Long Table is a **single-ink editorial system** — supper-club poster, Risograph zine, small-press dinner program. Every visible mark (headline, paragraph, border, rule, pill, page number) is one warm rust terracotta ink, `{colors.ink}` #B53D2A, on buttery cream paper, `{colors.paper}` #FAF1E2. The only variation is opacity: 100% for primary marks, 78% for de-emphasized metadata, 32% for internal dividers, 10% for the paper-texture dots. Adding a second color shatters the register; to stand out, scale the type or use the jumbo numeral.

Depth is **flat and printed**: no shadows, gradients, blur, or glow, and no filled shapes. Elevation comes only from 1.5px solid ink outlines, 1px solid/dashed internal dividers at 32%, opacity layering, and the texture overlay.

**Density: rich-but-curated.** One major Bricolage display moment anchored by 2–4 supporting groups (cards, pills, ledger rows, info pairs) per slide, each region carrying one focused element with breathing room. A headline-only slide reads as missing its program; 8 competing blocks read as broken. E.g. cover: hero title + tagline + pills + stats + edition numeral; index: topbar + three rich cards; menu: five course rows.

## Colors

- **Paper** `{colors.paper}` #FAF1E2 — the only slide background and only background fill; warm cream paper stock, not white or beige. `{colors.paper-d}` #F2E5CF (secondary tonal surface) and `{colors.paper-vd}` #E8D7B6 (accent surface) exist in the tokens but are used sparingly / reserved.
- **Ink** `{colors.ink}` #B53D2A — every text run, border, rule, pill outline, and page number. `{colors.rule}` is an alias for the same hex. `{colors.ink-dp}` #8E2D1F, a deeper rust, is reserved for emphasis and used sparingly.
- **Ink @ 78%** `{colors.ink-78}` — de-emphasized metadata that should recede (pairing notes in menu rows, meta-tags under quotes).
- **Ink @ 50%** `{colors.ink-50}` — inside the paper-texture dot gradient only.
- **Ink @ 32%** `{colors.ink-32}` — internal dividers: 1px solid and 1px dashed lines inside cards, between ledger rows, between course rows.

Defaults: background `{colors.paper}` on every slide, no alternate surface; all text `{colors.ink}`; structural borders 1.5px solid ink, internal dividers 1px ink-32; page number full ink, nav-hint at 45% opacity.

## Typography

Two Google Fonts, both with optical-size axes engaged — the axis is critical (sturdier strokes at 14px metadata, finer detail at the 480px numeral); fallbacks without `opsz` lose this quality:

- **Bricolage Grotesque** (`opsz` 12..96; loaded 400/600/700/800, **only 700 and 800 used**) — every display moment, always **uppercase** with negative tracking (-0.005em to -0.012em). A sentence-case Bricolage headline does not exist here. Weight 800 is the default; 700 is reserved for quote body, course names, info values, edition-label-tracked, and who-tags. Changing any of weight + uppercase + negative tracking reads as a different system.
- **Fraunces** (`opsz` 9..144, roman and italic; weights 400/500/600 loaded; 400 and 600 used) — every body and metadata moment, **italic by default**; the slanted serif is the body voice. Roman is only for tight cases: info-keys in info-rows (the `{typography.info-key}` token itself is italic — see detail file) and the description body inside index cards. Default weight 400; bold inside body is Fraunces 600, never 700/800.

Token uses (exact sizes in the frontmatter; maxima shown): `{typography.display-jumbo-numeral}` 480px italic Fraunces hero edition numeral; `{typography.display-cover}` 180px cover title; `{typography.display}` 160px section-opener/manifesto; `{typography.headline-xl}` 140px featured-edition title; `{typography.headline}` 120px topbar headline (index/calendar) — the routine headline default; `{typography.headline-md}` 100px menu/programme title; `{typography.quote}` 96px pull-quote; `{typography.card-title}` 44px card title; `{typography.course-name}` and `{typography.info-value}` 28px; `{typography.edition-label-tracked}` 18px tracked label beneath a hero numeral; `{typography.who-tag}` 18px quote attribution; `{typography.body-serif-italic-lg}` 28px lead paragraph; `{typography.body-serif-italic}` 22px standard body/lede; `{typography.body-roman}` 17px card description; `{typography.edition-label}` 30px "EDITION N." label; `{typography.tagline}` 26px cover subtitle; `{typography.stats}` 22px stats line ("N seats · M cities · L hours"); `{typography.pill-text}` 20px pill/rect-tag text; `{typography.meta-tag}` 16px card metadata (city/num/seats/date tags); `{typography.info-key}` 16px tracked uppercase key; `{typography.pagenum}` 16px; `{typography.nav-hint}` 13px.

When unsure, use `{typography.headline}` for a routine headline; the 140–180px tier is covers and featured editions, 160px is section openers. No underline, and no color emphasis — the only emphasis mechanisms are scale, Fraunces 400→600, italic↔roman switch, and opacity 100%→78%.

## Layout and Components

Padding (frontmatter tokens, as stage proportions): horizontal default `clamp(60px, 5vw, 110px)`, wide (featured/calendar) `clamp(80px, 7vw, 160px)`, narrow (menu/quote, forces a column) `clamp(120px, 12vw, 280px)`; top default `clamp(96px, 10vh, 160px)`, cover `clamp(60px, 6vh, 100px)`; bottom default `clamp(110px, 11vh, 170px)` (leaves room for page-number chrome), wide `clamp(150px, 14vh, 220px)`. Gaps: section `clamp(28px, 3vh, 50px)`, content `clamp(18px, 2vh, 32px)`, row `clamp(14px, 1.6vh, 24px)`, tight `clamp(10px, 1.2vh, 18px)`.

**Chrome on every slide:** page number bottom-right in italic Fraunces (the system's spine — without it slides feel unanchored) and nav-hint bottom-left at 45% opacity. **Topbar** slides (index, calendar) put a Bricolage headline left and a small italic Fraunces label-tag right, with a 1.5px solid ink rule beneath — the universal section opener.

**Radius:** 999px pills, 50% edition badges, 0 for everything else (cards, rect-tags, info-cards, ledger rows). No medium radii (4/8/12px). **Borders:** 1.5px solid ink structural (incl. who-row top borders); 1px solid ink-32 internal (card-top divider, ledger/course rows); 1px dashed ink-32 internal (card meta-row divider, info-rows). Never thicker than 1.5px, never another color, never dotted — dotted is reserved for the paper texture. The solid-above / dashed-below pairing inside cards is the signature rhythm device.

Component specs are in the frontmatter; composing behavior:

- **Paper texture** (`{components.paper-texture}`): 4px-tile radial dots (0.5px, ink-50) at 10% opacity via `.stage::before`, on every slide, pointer-events disabled. Invisible at conversational distance, visible up close; essential, not optional polish — flat cream without it reads as digital, not paper.
- **Pill** (`{components.pill}`) for actions/CTAs, clustering in action rows; **rect-tag** (`{components.rect-tag}`), its sharp-cornered cousin, for category/status/metadata. Don't conflate them. Adjacent pills are separated by a `{components.pill-divider}` (`·` or `/`, 70% opacity).
- **Edition badge + label** (`{components.ed-badge}`): circular outline holding one italic digit, **always paired** with an italic "EDITION N." Fraunces label — one unit; either alone, or a non-Fraunces label, reads as broken.
- **Outlined card** (`{components.card-outlined}`): card-top metadata row, 1px solid ink-32 divider, Bricolage card title, Fraunces body (roman at card size), 1px dashed ink-32 divider, meta-row. The primary content card.
- **Info-card**: wider outlined card of key/value info-rows separated by 1px dashed ink-32 dividers; a featured-edition supporting panel.
- **Ledger row** (`{components.ledger-row}`): multi-column grid (typical 80px / 130px / 1.6fr / 0.9fr / auto) with 1px ink-32 border-bottom, cells holding tags, labels, pills — calendar/schedule/index, reading as a guestbook or reservation log.
- **Course row**: 64px / 1fr / auto grid, 1px ink-32 border-bottom — Fraunces num-tag, item (Bricolage name + Fraunces description), Fraunces pairing tag. The menu/programme pattern.
- **Jumbo edition numeral**: massive italic Fraunces digit (up to 480px), the hero typographic anchor on cover-class slides, filling the right half in place of an illustration, paired with a small tracked Bricolage label beneath and an italic Fraunces meta line.

## Do's and Don'ts

Do commit to single-ink rendering with opacity for variation; apply the paper texture to every slide; run Bricolage 800 (700 for quote/course/info-value/edition-label-tracked/who-tag) uppercase with negative tracking; run Fraunces italic by default; reach for the jumbo numeral on cover-class slides; pair badge with its label; use the outlined-card solid/dashed pattern; use pill for actions and rect-tag for metadata; put the page number on every slide; keep slides rich-but-curated.

Don't introduce a second ink color; fill any shape (cards, pills, badges, rect-tags are outline-only — filled ink rectangles do not exist); use box-shadow, gradient, blur, or filter; omit the texture; run Bricolage in sentence case; render Fraunces roman by default; use borders over 1.5px or medium border-radius; skip the badge's label; or crowd a slide with 8 small elements.

## Iteration Guide

1. New mark: `{colors.ink}` — full for primary, 78% de-emphasized metadata, 32% internal dividers. No second color.
2. New headline: Bricolage 800 uppercase, negative tracking, size from the ladder (96 / 100 / 120 / 140 / 160 / 180px max) — do not invent a size.
3. New body paragraph: Fraunces italic 400; roman only for info-keys (tracked uppercase) and card-body descriptions. Keep paragraphs short and lyrical.
4. New edition/ordinal marker: `{components.ed-badge}` paired with an italic "EDITION N." label.
5. New action: `{components.pill}`; new metadata tag: `{components.rect-tag}`.
6. New card: `{components.card-outlined}` — 1.5px border, solid divider above content, dashed below.
7. New ledger/schedule row: multi-column grid + 1px ink-32 border-bottom (`{components.ledger-row}`).
8. New section opener: topbar — Bricolage headline, small italic label right, 1.5px rule beneath.
9. New cover-class moment: jumbo italic numeral + tracked Bricolage label beneath + italic meta line.
10. Every slide: paper texture and page-number marker.

## Detail Files

- `~/workspace/custom-skills/frontend-slides/long-table-detail.md` — source-template responsive/presenter/print behavior; full CJK section (Noto Serif SC pairing, Strategy A stacks and loading, universal adjustments, italic-body gap); known gaps (offline/`opsz` fallbacks, unused loaded weights, empty CSS rule blocks, utility classes, jumbo-numeral glyphs, info-key italic/roman note, no print rule). Open with `muse.read` for CJK decks, presenter/print wiring, or when a build hits a gap.
