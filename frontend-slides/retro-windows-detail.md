# Retro Windows — Detail

Companion to `~/workspace/custom-skills/frontend-slides/bold-template-pack/templates/retro-windows/design.md`. Holds source-template behavior, CJK adaptation, and known gaps — material worth keeping but not worth reading on every build. The fixed 1920×1080 stage policy in the main document overrides the source responsive behavior below; treat `100vw`/`100vh`/`vw`/`vh`/`clamp()` values as design proportions to translate into stage coordinates, not live responsive rules.

## Source-Template Responsive, Presenter, and Print Behavior

The source template is viewport-fluid but fixed-pixel: slides are `position: fixed; top: 0; left: 0` at `100vw × 100vh`, only the `.active` slide is `display: flex` (others `display: none`), and the window is `max-width: 1200px`, `max-height: calc(100vh - 68px)` so the desktop gray border stays visible around the chrome. It grows to fill the viewport up to 1200×(100vh−68px), then stops. Font sizes stay fixed integer pixels at any screen size (a 14px label is 14px everywhere), and the CRT scanline overlay's 3px period is constant. One media query at `max-width: 900px` reduces slide padding to 15–20px and collapses 4-column grids to 2-column.

Presenter behavior: `ArrowRight`, `ArrowDown`, or `Space` advance; `ArrowLeft` or `ArrowUp` reverse; `Home` jumps to the first slide, `End` to the last; nav dots are clickable. No touch swipe support by default.

Print: no `@media print` rule is defined; printing renders the active slide only.

Charts use Chart.js 4.4.7 loaded from a CDN, rendered lazily when their slide becomes active. Axis labels are MS Sans Serif 11–12px in `{colors.text-dark}`; gridlines are 1px `{colors.bg-gray}`.

## CJK & International Content

### Recommended Chinese Pairing

| Role | Latin | Chinese | Weight |
|---|---|---|---|
| Title-bar / headlines / metric / section heading | MS Sans Serif → Segoe UI (700) | 思源黑体 Noto Sans SC | 700 |
| Body / caption / list / table cell | MS Sans Serif → Segoe UI (400) | 思源黑体 Noto Sans SC | 400 |
| Pixel display (Press Start 2P) | Press Start 2P | *(no CJK substitute)* | n/a |
| Terminal / nav hint (VT323) | VT323 | *(no CJK substitute)* | n/a |

**Strategy A — single CJK family for all Latin-system roles.** Pair every Latin role with Noto Sans SC: a Win9x application would have rendered its Simplified Chinese localization in a single system CJK face (MS YaHei / SimSun), not a multi-family display + body pairing, and that preserves the "this is software UI" register. Press Start 2P and VT323 are Latin-only by design; never attempt a pixel-font CJK substitute.

Loading:

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500;700&display=swap" rel="stylesheet">
```

Then append `'Noto Sans SC'` to the body font stack:

```css
font-family: 'MS Sans Serif', 'Segoe UI', Tahoma, Geneva, Verdana, 'Noto Sans SC', sans-serif;
```

Universal CJK adjustments: line-height body 1.75–1.85, display 1.15–1.25; letter-spacing 0 on CJK; no uppercase transform on CJK; full-width punctuation; no period on display headlines; Pangu spacing (`使用 Claude`, not `使用Claude`); one font per sentence.

Aesthetic notes for this system:

- **Window title bars are a translation puzzle.** The `FILENAME.EXT` convention is Latin-only. Options: (1) keep filenames in Latin (`METRICS.LOG`, `AGENDA.TXT`) for system-UI nostalgia and let the body carry Chinese — more authentic to the Win9x era; (2) Chinese descriptor + Latin extension (`季度指标.LOG`, `议程.TXT`), reading as a localized application — more readable for Chinese audiences.
- **Drop the 0.5px `title-bar` letter-spacing to 0** when the title bar contains CJK characters.
- **Status badges translate cleanly** to short CJK words (就绪, 在线, 通过, 警告) at weight 700 in the assigned status color; the green/red/yellow/cyan signal carries through.
- **Group-box notched titles work identically in Chinese** (`客户数据`, `销售指标`) — notch masking depends on background painting, not glyph metrics.
- **The CRT scanline overlay is glyph-agnostic** and adds the same nostalgic texture to Chinese type as to Latin.
- **Chart axis labels and chip text** drop to Noto Sans SC 400 at 11–12px; fixed-pixel sizing applies equally to CJK.

Known CJK gap: Press Start 2P and VT323 are fundamentally Latin-only — callbacks to an era when CJK rendering required specialized bitmap fonts with no modern web equivalent. If a deck needs a pixel display moment in Chinese, use Noto Sans SC at large size and let go of the pixel character; do not substitute another "pixel-style" Chinese font (it reads as wrong-era and broken). Reserve Press Start 2P / VT323 for Latin-only moments (a splash `LOADING...`, a footer `ARROW KEYS to navigate`) and let CJK slides use Noto Sans SC throughout.

## Known Gaps

- Press Start 2P and VT323 load from Google Fonts and are optional nostalgic accents; the body stack (MS Sans Serif, Segoe UI, Tahoma, Geneva, Verdana, sans-serif) renders correctly with no external dependency, and the deck stays coherent if both Google fonts fail.
- Chart.js (4.4.7) from a CDN provides the chart engine; if it fails to load, slides still render but chart canvas regions are empty.
- The CRT scanline overlay can read as image noise rather than nostalgic texture on presenter projectors; consider toggling it off when projecting. Removing it is permissible but loses a meaningful slice of the aesthetic.
- The bevel illusion depends on zoom: bevels are 1–2px and can appear as solid borders or disappear at extreme zoom or on very high-DPI displays without browser sub-pixel rendering.
- Hover states are absent by design (the aesthetic predates universal hover); modern audiences may find the deck unresponsive-feeling on mouse interaction.
- The retro-list `>` chevron, retro-check `x`, and tree-view emoji glyphs are character-based, not vector; they render with whatever default font metrics the runtime provides for `>`, `x`, `📁`, `📄`.
- The marquee animation runs continuously and cannot be paused (pause-on-hover is not implemented); some accessibility audits will flag it as a `prefers-reduced-motion` violation.
- The `lib-cabinets` is set in `bgImage`-derived inline SVG noise / hatching patterns inside CSS — inlined data URIs whose rendered look varies slightly across browsers.
