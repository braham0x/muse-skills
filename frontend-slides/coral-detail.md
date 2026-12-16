# Coral — Detail

Companion to `~/workspace/custom-skills/frontend-slides/bold-template-pack/templates/coral/design.md`. Open this file when the deck uses Chinese or other CJK content, when wiring presenter/print behavior, or when a build hits one of the known gaps below. The main design doc holds the palette, type tokens, components, and rules needed for an ordinary Latin-script deck, including the fixed 1920×1080 stage policy that overrides the source-template responsive behavior recorded here.

## Type Token Use

Sizes, weights, line-heights, and tracking are in the main doc's frontmatter; this table records what each token is for.

| Token | Use |
|---|---|
| `{typography.giant-mark}` | Oversized decorative quote mark or feature character inside a coral region |
| `{typography.jumbo-feature}` | Single dominant word filling a feature region |
| `{typography.background-numeral}` | Decorative wallpaper numeral inside a coral region at 12% opacity |
| `{typography.hero-title}` | Largest cover title — 3-line title cap-and-line-broken |
| `{typography.display-statement}` | Big declarative statement on a cream surface |
| `{typography.stat-numeral}` | Hero stat figure |
| `{typography.section-headline}` | Primary section headline |
| `{typography.column-title}` | Column or panel title inside a region |
| `{typography.card-stat}` | Per-card stat figure |
| `{typography.bar-title}` | Info-bar title |
| `{typography.sidebar-value}` | Sidebar tile value |
| `{typography.card-title}` | Card or column-card title |
| `{typography.meta-figure}` | Cover meta value (location, date, brand) |
| `{typography.meta-date}` | Cover date variant |
| `{typography.body-light}` | Pull-quote body (lighter weight against Bebas dominance) |
| `{typography.body}` | Standard paragraph body |
| `{typography.item-text}` | Item body on ink surfaces |
| `{typography.card-text}` | Card body copy |
| `{typography.body-sm}` | Compact body |
| `{typography.section-label}` | Section eyebrow above a headline, 4px letter-spacing |
| `{typography.item-label}` | Item eyebrow in a list, 3px letter-spacing |
| `{typography.meta-label}` | Cover meta label, 3px letter-spacing |
| `{typography.quote-attribution}` | Author name below a pull quote, 3px letter-spacing |
| `{typography.bar-meta}` | Info-bar meta-text, 2px letter-spacing |
| `{typography.sidebar-label}` | Sidebar tile label, 1px letter-spacing |
| `{typography.quote-role}` | Author role below quote attribution, 1px letter-spacing |

## Source-Template Responsive, Presenter, and Print Behavior

Source history only: the main doc's fixed-stage policy overrides this for `frontend-slides` generation — a fixed 1920×1080 stage scaled uniformly, letterboxed or pillarboxed, never reflowed for mobile. The original template was viewport-fluid: canvas `100vw × 100vh` with hidden overflow, each `.slide` absolutely positioned to fill the viewport, one slide `.active` (opacity 1, visibility visible) at a time, transitions 0.6s opacity + visibility fades. Sizing used `clamp()`, `min()`, and viewport-relative units throughout, with no explicit responsive breakpoints — every dimension scaled between minimum and maximum bounds. Treat those values as design proportions to translate into 1920×1080 stage coordinates, not as live responsive rules.

### Scaling Behavior
- Hero title scales via `min(120px, 9vw, 13vh)` — capped by both width and height so the 3-line title cannot overflow a short laptop screen.
- Jumbo feature scales from 80px at minimum viewport to 200px at maximum.
- Body text scales from 15px to 20px.
- Padding scales via `clamp` per-region.
- Borders, icon squares (48px), nav dots (10px), nav arrows (44px), and timeline dots (20px) are fixed and do not scale.

### Presenter Behavior
- Slides advance via `ArrowRight` or `Space`; reverse via `ArrowLeft`.
- Nav-dots float at right edge; nav-arrows at bottom-left; slide counter at bottom-right. All three carry `.dark` variants for cream surfaces (ink-translucent fills) and standard variants for coral/ink surfaces (white-translucent fills).
- Active nav-dot fills with `{colors.coral}` regardless of surface; nav-arrow hover fills with coral.

### Print / Export
Not explicitly handled. Each slide is a 100vw × 100vh block; export workflows should snapshot each slide at 1920×1080. The 45° hatch overlays should render correctly in PDF capture.

## CJK & International Content

### Recommended Chinese Pairing

| Role | Latin font | Recommended Chinese pairing | Source |
|---|---|---|---|
| Display / Headline (Bebas Neue uppercase 400) | Bebas Neue | 站酷小薇体 ZCOOL XiaoWei | Google Fonts |
| Body / Label (Inter 300–700) | Inter | 悠哉字体 Yozai | cn-fontsource CDN |

### Mixed-Content Strategy

Use **Strategy A — single-font-stack with fallback**: declare ZCOOL XiaoWei *after* Bebas Neue and Yozai *after* Inter in the same `font-family` stack so Latin glyphs render in Bebas / Inter and CJK glyphs fall through to the Chinese face automatically. One CSS rule per role, no manual class switching.

### Loading

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Inter:wght@300..700&family=ZCOOL+XiaoWei&display=swap" rel="stylesheet">
<link href="https://cdn.jsdelivr.net/npm/cn-fontsource-yozai-regular/font.css" rel="stylesheet">
```

```css
:root {
  --font-display: "Bebas Neue", "ZCOOL XiaoWei", sans-serif;
  --font-body: "Inter", "Yozai", sans-serif;
}
```

### Universal CJK Adjustments

- **Line-height**: bump CJK body line-height to ~1.8 (from 1.7) — Hanzi need more vertical breathing than Latin lowercase, and Coral's body already favors generous leading.
- **Letter-spacing**: zero out `letter-spacing` on Hanzi runs (the 1–12px Bebas tracking and 1–4px Inter tracking shatter Hanzi cadence). Keep heavy tracking only on Latin spans.
- **Text-transform**: drop `text-transform: uppercase` on any label/eyebrow/meta when content is Hanzi — Chinese has no case; forcing uppercase does nothing for Hanzi but breaks the rendering of any mixed Latin acronyms inside.
- **Punctuation**: use Chinese full-width punctuation (，。：；「」) for Chinese sentences, half-width (`,.:;""`) for Latin. Never mix half-width punctuation into a Chinese sentence.
- **No period on headlines**: Chinese headline convention omits the terminal 。 — strip it from display strings.
- **Pangu spacing**: insert a thin space (or a regular space) between adjacent Hanzi and Latin/digit runs (e.g. `2026 年`, `AI 产品`). Improves readability of mixed runs.
- **One font per sentence**: don't switch CJK families mid-sentence. Pick ZCOOL XiaoWei *or* Yozai for a given text run based on its role, never both inside one phrase.

### Aesthetic Notes

ZCOOL XiaoWei carries the magazine-poster voice that Bebas Neue provides for Latin — its tall narrow Hanzi forms have a similar architectural-display register, and at the 80–200px sizes Coral uses for jumbo features, ZCOOL XiaoWei holds shape without crumbling the way a system Hanzi face would. Critically, Bebas Neue's "uppercase only with heavy tracking" rule is meaningless for Hanzi (no case, no tracking), so the system's most foundational typographic rule simply doesn't apply to CJK — drop the tracking, drop the uppercase, and let ZCOOL XiaoWei stand on size alone. Yozai pairs with Inter for body and labels: its rounded humanist forms match Inter's warmth and stay legible inside coral / cream / ink surfaces. The three-surface region splits, 45° diagonal hatch, decorative oversized numerals (which can stay Latin — 01, 02, 03 work perfectly as wallpaper behind a Chinese column title), and 5px coral top borders are all content-agnostic and work identically in any language.

### Known CJK Gap

ZCOOL XiaoWei is a single-weight display face with limited glyph coverage compared to Noto family — exotic or technical Hanzi (rare surnames, classical characters, simplified-only variants outside GB2312) may fall back to system font. For Traditional Chinese decks, swap Yozai for `LXGW WenKai TC` (Google Fonts) which has fuller TC coverage. Bebas Neue's narrow condensed proportion has no exact Chinese equivalent — ZCOOL XiaoWei is medium-condensed at best, so Chinese hero titles will occupy ~20% more horizontal space than Latin equivalents. Adjust line-breaks (typically a 2-line Chinese title fills the same area as a 3-line English hero-title) and consider increasing the hero-title `min()` cap when a Chinese title runs long.

## Known Gaps

- The Chart.js library is loaded via CDN; chart styling is configured inline in JS rather than reading from CSS variables — restyling requires editing JS.
- The 45° diagonal hatch stride values (20px/40px standard; 30px/60px variant; 60px/62px vertical) are hardcoded per usage; there is no parameterized hatch component.
- Decorative oversized numerals are placed as inline content with hardcoded values; there is no generative ordinal system.
- The cover composition's SVG zigzag-layer is an inline SVG embedded in the source — adjusting the zigzag pattern requires editing SVG markup.
- The timeline-line's dashed effect is rendered via a `::after` repeating-linear-gradient overlay rather than `border-style: dashed` — this gives precise control over dash dimensions but is unusual.
- The cover composition uses `min(120px, 9vw, 13vh)` triple-cap sizing to prevent the 3-line title from overflowing on short laptops; new cover variants should follow the same multi-axis cap pattern.
- The nav-dot and nav-arrow `.dark` variant must be manually applied on cream-surface slides to maintain visibility — there is no automatic surface detection.
