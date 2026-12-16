# Line Chart

**Best for:** continuous trends over time or a sequential index — signups over weeks, revenue by month, latency over releases. Use when the direction and rate of change between points is the primary message.

Four variants share this file's house rules but each has its own full spec in a detail file (see Detail Files): **slopegraph** (exactly two states), **ridgeline** (one distribution per series), **streamgraph** (total and composition over many periods), **bump chart** (rank movement across snapshots). Pick from the chooser below, then open that variant's detail file before drawing — the layout constants, honest-data rule, and label bindings there are not optional detail.

## Layout conventions

- **Plot area margins:** left 80px, bottom 60px, top 40px, right 40px — inside `0 0 1000 500` viewBox.
- **Points:** 4–12 data points. Fewer → consider a summary stat; more → aggregate into periods.
- **X-axis:** evenly spaced time/index labels below the plot. Use the `arrow-label` role at 8px, centered on each point x.
- **Y-axis gridlines:** 4–6 horizontals at regular intervals. Same faint treatment as bar chart.
- **Lines:** `<polyline>` with `fill="none"`. Focal series `stroke-width="1.8"`, others `"1.2"`.
- **Vertex dots:** only on the focal series (`r=4`, filled). Other series: line only.
- **Area fill (optional):** `<polygon>` closing back to `y=420` (x-axis baseline) at 0.08 opacity. Use for the focal series only when the area meaning is important.
- **Multi-series:** up to 5 series. Focal = `accent`. Others = `series-1`, `series-2`, `series-3`, `series-4` from style-guide.md. Apply series palette in order — don't skip.
- **Legend:** horizontal strip at the bottom, one entry per series. Key = a 24px line, plus its dot on the focal series (as `assets/example-line.html` ships) — the key must show stroke weight. Streamgraph alone uses 16×8 rects, because its marks are area fills.

### Polyline pattern

```svg
<!-- Focal series -->
<polyline points="x0,y0 x1,y1 x2,y2 ..."
          fill="none" stroke="{accent}" stroke-width="1.8" stroke-linejoin="round"/>
<!-- Dots at each point (focal only) -->
<circle cx="x0" cy="y0" r="4" fill="{accent}"/>

<!-- Non-focal series -->
<polyline points="x0,y0 x1,y1 ..."
          fill="none" stroke="{series-1}" stroke-width="1.2" stroke-linejoin="round"/>
```

## Anti-patterns

- More than 5 series (visual mush — reduce or split).
- Lines that don't start at a shared zero baseline unless explicitly annotated.
- Smoothed/spline curves when the underlying data is sampled — polyline is honest.
- Dots on every series when there are 4+ series (only focal gets dots).
- Y-axis that doesn't include zero when the absolute magnitude matters.
- Connecting discontinuous data segments without a visual gap.

## Variants

- **Slopegraph:** change between exactly **two** comparable states across 4–10 series; read direction, steepness, and crossings, with every endpoint value printed. Both axes must carry the same scale, units, origin, and transform — if they differ, every angle is fiction. The shared quantitative scale must be finite and nonzero; a flat value axis cannot encode distinct values. A tight (non-zero) domain is fine if both axes share it and the source line states the bounds; log-scaling is out. Never move an endpoint to make room for its label, never interpolate a missing endpoint (drop the series and say so), and never read an intermediate value off the connector. Not for 3+ states (line or bump), a single series (write the sentence), one-moment ranking (bar), or unlike units (scatter).
- **Ridgeline:** one **distribution** per series, 3–12 ridges stacked at a fixed pitch with deliberate overlap on one shared x-scale and **one shared amplitude** stated in the source line; per-ridge normalisation is the type's one unforgivable error. Height is share of each series' own count, not volume — say so. Straight segments between 8–40 bins, first and last bins zero, no smoothing. Not for a single distribution (histogram), unlike units or x-ranges, time series, or near-identical shapes (percentile table).
- **Streamgraph:** how a total and its composition breathe across 3–24 periods with 2–6 layers; the symmetric envelope's height at any period *is* the total. Zero-sum baseline (`−total/2`, derived, never drawn), one shared scale, fixed stack order with largest totals innermost, Catmull-Rom boundaries with vertices on true values. Zero periods pinch to zero thickness and stay — never bridge or drop them. Numbers live in the legend as per-layer totals; no y-axis ticks. Not for exact per-period values (bar or table), 2–3 periods, a single series, or ranking stories.
- **Bump chart:** rank movement across **3–6 ordered snapshots**, 4–8 series, position only — a flat line means nothing displaced it, not that nothing changed. Every snapshot's ranks are a permutation of 1..N; state the ranking key and tie-break in the source line. Straight segments, dots at every vertex, labels at first and last appearance. Not for exactly two snapshots (slopegraph), magnitude stories (line), or a measure whose definition changed between snapshots (invalid outright).

### Shared variant rules

The variants depart from the parent chart in the same ways, for the same reasons:

- **One accent plus an `ink` opacity ramp, never the series palette.** Every variant names its series in labels or the legend, so hue would re-encode what the words already carry and spend the one-accent rule for nothing. (The parent chart keeps the palette because hue is the only way to follow a series across its x-positions.) Slopegraph, ridgeline, and bump run the ramp 0.80 → 0.62 with a hard floor of 0.53 (3.03:1 on light paper; 0.52 measures 2.95:1) because every line is data. Streamgraph fills run 0.78 → 0.30; hairline-bounded areas with no text on them are exempt from the stroke floor.
- **The accent marks the editorially focal series, not the best, biggest, or winning one** — in the shipped examples it marks the service that got worse, the oddly shaped ridge, and the package that fell.
- **In slopegraph, ridgeline, and bump, focus is carried by stroke weight, 2.4px against 1.2px, not tone** (streamgraph's focal mark is its accent layer). The default accent measures 4.71:1 on light paper and 5.21:1 on dark — less contrast than the top of the ink ramp — so weight is the cue that survives both skins and greyscale. A heavier stroke does not raise a contrast ratio; the focal series also clears the bar by redundancy (position, endpoint labels, legend wording), and nothing rests on the accent alone. Accent contrast belongs to the skin's token; style-guide.md holds every skin to the contract.
- **Labels stay `ink` (names) and `muted` (values/ranges) on every series, including the focal one** (streamgraph legend entries are `muted`). An onboarded accent often fails AA as text, and a focal value label in accent is the common way to fail contrast while looking deliberate. Never text in `soft` (3.48:1 on paper).
- **Legend wording is skin-neutral: "strongest tone", never "darkest" or "darker".** The ramp is ink-at-opacity, so its top is darkest on light paper and lightest on dark; a "darker is higher" legend ships false in one skin while rendering perfectly in both.
- **Every visible string that carries meaning is bound to an attribute stating the same thing** (`data-from`/`data-to`, `data-bins`, `data-values`, `data-ranks`, `data-state`, and the label bindings each detail file specifies). Each unbound string is a place the figure can lie while every geometric check stays green. Each variant takes its own attribute vocabulary so no two checkers claim the same file.
- **No `transform` on verified geometry, a bound label, an ancestor `<g>`, or in CSS.** The checkers read raw coordinates, so a transform moves the rendered mark away from the number that was verified. Bake offsets into coordinates. The rotated axis caption is exempt — it is neither verified geometry nor a bound label.
- **House rhythm:** legend rule at `y=462`, `LEGEND` at `478`, keys at ~`492` with text at `496`, as bar, line, scatter, and treemap share. The 4px grid applies to designed constants; data-scaled `y` values are exempt (bump vertices are the exception — rank is ordinal, so every vertex lands exactly on grid). The off-grid 462/478 constants stay: matching the house rhythm beats matching the grid.
- **Checker scripts:** each detail file names its gate (`scripts/verify-slopegraph.py`, `verify-ridgeline.py`, `verify-streamgraph.py`, `verify-bump.py`, plus tests for ridgeline and bump). None of those files is present in `scripts/` as of 2026-12-15, so treat the rules they name as a contract to check by hand, not as gates that will run.

## Examples

- `assets/example-line.html` — minimal light
- `assets/example-line-dark.html` — minimal dark
- `assets/example-line-full.html` — full editorial
- `assets/example-slopegraph.html` — slopegraph, minimal light
- `assets/example-slopegraph-dark.html` — slopegraph, minimal dark
- `assets/example-slopegraph-full.html` — slopegraph, full editorial
- `assets/example-ridgeline.html` — ridgeline, minimal light
- `assets/example-ridgeline-dark.html` — ridgeline, minimal dark
- `assets/example-ridgeline-full.html` — ridgeline, full editorial
- `assets/example-streamgraph.html` — streamgraph, minimal light
- `assets/example-streamgraph-dark.html` — streamgraph, minimal dark
- `assets/example-streamgraph-full.html` — streamgraph, full editorial
- `assets/example-bump.html` — bump chart, minimal light
- `assets/example-bump-dark.html` — bump chart, minimal dark
- `assets/example-bump-full.html` — bump chart, full editorial

## Detail Files

- `references/type-line-slopegraph.md` — full slopegraph spec: axis/gutter constants, ramp ordering and contrast floors, honest-data rule, `data-from`/`data-to` binding contract with SVG pattern, anti-patterns. Open with `muse.read` before drawing any two-state slopegraph.
- `references/type-line-ridgeline.md` — full ridgeline spec: pitch/bin constants, fills, one-amplitude rule, `data-bins`/`data-baseline` binding contract with SVG pattern, anti-patterns. Open with `muse.read` before drawing any stacked-distribution figure.
- `references/type-line-streamgraph.md` — full streamgraph spec: symmetric baseline, smoothing and stack order, `data-layer`/`data-values` binding contract with SVG pattern, anti-patterns. Open with `muse.read` before drawing any total-and-composition flow.
- `references/type-line-bump.md` — full bump spec: rank-row grid, label placement on both axes, permutation rule, `data-ranks` binding contract with SVG pattern. Open with `muse.read` before drawing any rank-movement figure.
