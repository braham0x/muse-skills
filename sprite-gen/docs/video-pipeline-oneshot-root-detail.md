# One-shot, outputs and root motion — detail

> One-shot/pinned/once cuts, refusal cleanup, strip/GIF/WebP outputs and cell resampling, root motion and air retime. Main contract: [video-pipeline.md](video-pipeline.md).

### One-shot actions — `--cycle auto|periodic|one-shot`

A video model asked to jump "over and over" sometimes jumps once and stands for the
rest of the clip. That is not a period, and the periodicity gate says so. For states
that *are* single actions by nature (`jump`, `attack`, unknown states; never `walk`,
`run`, `idle`) `auto` then runs a second, different detector instead of failing.

The failover is explicit: `cycle.kind = "one-shot"` and `periodic_attempt` preserve
both decisions. The strip sidecar carries `kind` and `loop: false`, so scene loaders
play it once on a trigger. GIF/WebP previews still loop, and the same seam and
animation gates apply. `--cycle periodic` refuses a weak periodic candidate;
`--cycle one-shot` forces return detection. Stationary clips, jitter and actions
without an observed return fail loud. A walk or run refused by the
`--anchor motion-auto` search names the windows it measured and refused, best first
([loop review](loop-review.md), "The gait fallback"). `--cycle fixed --start N --length L` skips detection and cuts exactly
those frames — for a clip that holds too few repeats for the periodicity gate but whose
cycle is known. It is an explicit
instruction, not a failover: the report says `kind = "fixed"`, and the seam gate still
applies.

Every `video-loop` refusal that writes `status = "failed"` (selection, the motion anchor, the
jump repair, the jolt gate, the pin gate, the seam gate, a strip with no body to crop, and a
GIF or WebP that could not be written or failed its verification) now removes what an earlier
cut handed over in the output folder: `cycle/`, `<name>.strip.png`, `<name>.strip.json`,
`<name>.gif`, `<name>.webp`, `cycle.source/` (kept beside them by `video-loop` for a filled loop, or by a later alignment), and `follow.source.png` (kept beside them by a later follow-through). A cut the
refused run had already written (a strip with no body, the pin and seam gates, the GIF and
WebP) is kept as `cycle.refused/`, to look at. The next cut that passes removes it; a refusal that comes before
the cut removes an earlier one. An argument error touches nothing.

`--cycle pinned` is for a clip pinned to end on its first frame (`video --last-frame` set to
the start image). The cycle is every frame but the last, which re-renders the first, so the
wrap plays like the step into that last frame. Where the pinned frame redraws the first, `--wrap-blend auto` (the default) takes the first frame's drawing back over the last half second, a redraw only, recorded as `wrap_blend`. Passing `--wrap-blend off` cuts as filmed, but [the seam bridge](loop-repair.md#the-seam-bridge-a-loop-that-is-not-a-walk-whose-wrap-jumps) can still make frames round the wrap of a loop that is not a walk or run; for such a loop, pass `--repair off --wrap-blend off` for the earlier bytes. See [loop repair](loop-repair.md#6-the-redrawn-wrap-a-pinned-clip-whose-last-frame-the-model-drew-again) for the gating and blending rules.

`--cycle once --start S --length L` plays exactly those frames once, a move cut out of a longer motion that settles
on no pose ([root motion](#root-motion--a-cut-played-once-where-the-body-is-what-it-stands-on-its-air)).

A one-shot cut is accepted only where its two end frames return: the distance between the end frames is at most a quarter
of how far the body departs between them, bounded by `ONE_SHOT_RETURN_MAX` (0.25). Other existing rules then apply to what
lies between (contrast or moved mass over `ONE_SHOT_MIN_MOVED` 0.4, at least four active frames, a departure at least
three times the steps between frames, and rest frames on both sides). A jump whose body crosses the canvas lands where it
did not stand, so no two frames return and the one-shot cut refuses it. Where no pair returns, the refusal line names the
closest return: `the clip does not come back to a pose it left: the closest return, frames A-B, is R of its departure away, over 0.25 (moved M, need 0.4)`.
The report written with `--report` gains `cycle.closest_return` with keys `pair`, `ratio`, `seam`, `departure` and `moved`.

Such a jump is cut with `video-loop --cycle once --start S --length L`, starting from the closest return's frames: pass
`--start A` and `L` = B - A + 1, then move either end. Where a pair does return but what lies between is not an action
(too little contrast or moved, fewer than four active frames, or a departure under three times the steps between its
frames), or where no pair departs at all, the refusal gives the 3.12.0 line as before:
`the clip never leaves its rest pose and returns with observed endpoints (moved M, need 0.4)`.

`--cycle once-return` is for a clip pinned to end on its first frame that plays once (`video-set
--play once-return`, [play modes](#play-modes)). It keeps every frame, the last too, so the strip
starts and ends on the first pose and a game plays it once and goes on from the pose it started in.

Outputs:

- `cycle/frame-NNN.png` — the cycle frames, RGB under alpha 0 scrubbed, detached specks
  below 1 % of the body erased.
- `<name>.strip.png` + `<name>.strip.json` — a horizontal strip (union-cropped with 8 transparent
  columns on each side even where the subject reaches the frame's side edge, **no bottom
  pad** so feet meet the floor, bottom-aligned, ≤ 64 cells **and ≤ 32 000 px wide** because
  Chrome refuses images near 32 767 px — the cap is on pixels, so a 650 px cell allows 49
  cells and the meta says `subsampled`; ≤ 520 px tall) with `frames · w · h · body_h · delay_ms ·
  cycle_frames · cycle_seconds`. `body_h` is the **standing height** — the tallest frame whose feet touch the floor. Scale a jump strip — whose cells include
  air room — by `body_h`, not `h`, and it reads the same size as a walk strip;
  `--body-height N` does that scaling in the pipeline so every state comes out at the same
  character size (`--strip-height` stays the cap). `delay_ms = cycle_seconds / frames`, so a
  24 fps clip yields 41.67 ms cells; render at 24 fps to keep one cell per frame
  (a 30 fps render of 24 fps cells is a 5:4 pulldown and judders).
- **Cells** are scaled with their coverage and their colour taken apart (`resize_cell`; a cell
  at its own size is copied as it is). Coverage keeps LANCZOS's edge, held between the least and
  the most coverage of the source pixels the colour mixes from, so nothing spills outside the
  silhouette and nothing opens inside it. Colour is a Hamming mix of premultiplied colour, a
  filter with no negative lobe, so every pixel's colour is a mix of the colours under it. Each
  channel therefore stays within the colours under it, but the key hue's excess (green:
  `G - max(R, B)`) does not: a colour led by red mixed with one led by blue is led by neither as
  far, so a cell can carry a little more key hue than any source pixel under it. Every filter
  that mixes colours does this, in a cell and again wherever the cell is scaled later; the
  resample knows no key and caps nothing (`tests/video/test_strip_resample.py`). The one
  operation that compares a cell with the key bar, source restoration, handles it itself
  ([loop-comparison.md](loop-comparison.md#what-a-restored-cell-is)). The
  GIF and WebP are cut from these cells. The function lives in `sprite_gen/util/resample.py`
  and is the resample of every place that scaled a keyed picture with LANCZOS: a row frame fitted to its cell and the twin
  beside a pixel-unfake frame (`extract`), a sliced sheet's figures (`slice-sheet`) and a
  scene's layers (`scene-render`) go through it too. Its twin for an affine map,
  `transform_cell`, does the same for the places that moved, scaled, rotated or sheared a keyed
  picture with BICUBIC: the gait fallback's scaled-back frames (`video-loop`, "The gait
  fallback" in [loop-review.md](loop-review.md)) and a curated transform on a smooth row
  (`curation.apply_transform`). Coverage keeps BICUBIC's edge, held to the coverage of the
  2 x 2 source pixels the colour mixes from, and colour is a BILINEAR mix of premultiplied
  colour. A pixel row's curated transform samples NEAREST
  and is untouched. The scene GIF's ffmpeg downscale stays LANCZOS: it scales opaque composited
  frames, where nothing is divided by a low coverage.
- `<name>.gif` — `n_out` frames evenly across the cycle, 1-bit alpha, disposal 2, `loop=0`. `--n-out` and
  `--gif-fps` still override; `--strip-height` caps the cell/strip/GIF height. Scaling up
  requires an explicit `--body-height` target and still respects that cap.
- `<name>.webp` — same frames, lossless, `img2webp -exact`.

### Root motion — a cut played once: where the body is, what it stands on, its air

A cut played once with a body (`once`, `once-return`, `one-shot`: a jump, a vault, a strike; not an effect's
lifetime) carries its root motion in the strip sidecar, `root_motion`, by default. The cells are the cut's as
before (`sprite_gen/video/root_motion.py`). Everything is read on the strip's cells, at their times as they play:

- `root` — each cell's root, in cell px from the cell's top-left: the subject's mass centre (the mean of its pixels,
  alpha over 0, as `inspect-motion` reads a frame's `centroid_px`). **A game draws cell k with that point on the
  body's place.** Moving the body by the roots' steps plays the cut as filmed; moving it by the game's own physics
  plays the same cells on the game's path. The cells keep the clip's pixels (a jump rises inside its cell), so a game
  that draws every cell at one place gets the motion as filmed without reading the key.
- `ground_y` — the floor's row, cell px: the lowest row any frame of the clip reaches. A cell stands on it where its
  lowest body row is within 4 source px of it (`nonloop.on_floor`, the frames the strip's standing height reads).
- `contacts` — each run of cells on the ground (`by: ground`) or in a contact the caller names over frames of the
  clip, in `inspect-motion`'s spans (`--contact hand=12:20`): a hand on a wall the clip does not draw, which no floor
  shows.
- `air` — each run of cells touching nothing: `takeoff` and `landing` (the cells before and after), `seconds` between
  them, `apex_px` (how far the root rises over the take-off's, cell px) and `apex_cell`. An air whose take-off or
  landing is not in the cut has `seconds: null`.
- With `--meters-per-px M` (the metres a pixel of the clip as filmed holds: the standing height in metres over the
  strip's `body_src_h`): `meters_per_px` (a cell px's), `root_m` (each root from the first cell's, metres, up
  positive) and each air's `apex_m`.

Tell the person each air in one line, its seconds and its apex (`air 0.42 s, apex 0.21 m`: the summary's `air`, a
`video-set` item's `loop.air`).

The root is the mass centre (the centre of mass), not a body part: in the air it is the point that falls on a parabola
under gravity whatever the arms and legs do. On a synthetic jump whose mass centre flies under a known gravity it is
read within 0.46 px (0.47 % of the body's standing height, `tests/video/test_root_motion.py`). As the legs tuck and
stretch it moves inside the body, by several percent of the body's height on a hard tuck, so a game that pins a body
part to its path reads that part itself.

**A move cut out of a longer motion — `--cycle once --start S --length L`.** A vault in a run settles on no pose,
so `once` finds no end and `one-shot` no return. Given both, `once` plays exactly those frames of the clip once
(`terminal.kind: given`), its end pose not read.

**The air given its own length, gravity and speed — `--air-retime gravity=G,air=T,speed=V`.** Each air with its
take-off and its landing in the cut is given `T` seconds, a gravity of `G` m/s² and a speed along of `V` m/s, any of
them, each the clip's own where not given (its gravity read off the root's rise over the line from take-off to
landing). `G` and `V` need `--meters-per-px`. The cut is made again at its rate (`--out-fps`, or the clip's): the
cells up to the take-off and from the landing at the clip's pace, the air's spread evenly over its new seconds, each
showing the clip's pose at the same share of its air, made with RIFE between the two frames it falls between where
it falls between them (`held_fill.at_times`, the frames between [the held cells](loop-repair.md) get), never a
frame shown again. Each air cell is then moved whole, by whole pixels, until its root stands on the parabola from the
take-off's root to the landing's; the landing and every cell after it are moved along by as much further as the air
now carries the body, so a planted foot stays planted. The take-off, the landing and the cells before the take-off are
the frames as filmed. The strip sidecar's `air_retime` says what was asked and, for each air, `seconds_before` and
`seconds`, `apex_before_px` and `apex_px` (`apex_m`), the gravity and speed used, `moved_along_px`; and the cells made,
the cells shown again, the poses over the cells; `root_motion` is read on the retimed cells. A cut with no such air,
or a loop, is cut as filmed and says why. With no RIFE installed and a frame to make, the air is cut as filmed and a
warning names the motion, its air cells and the install line; an air given its own seconds at the clip's rate (every
cell a frame) needs none. `video-set --air-retime --meters-per-px` hands both to every cut.

A vault cut out of a run, its hand on a wall the clip does not draw: `--cycle once --start 10 --length 40
--contact hand=12:20 --meters-per-px 0.005 --air-retime gravity=9.81,air=0.6,speed=4` gives the flight from the
hand leaving the wall to the landing 0.6 s at 9.81 m/s² and 4 m/s, its seconds held to whole cells (14 cells at 24
fps, 0.583 s), and says its seconds and apex.

What it takes from sprite-gen, and what it writes new:

| Question | Answered by |
|---|---|
| Where is the body in a frame | `qa.motion.centroid`, `inspect-motion`'s `centroid_px`, taken out of `analyze_motion` |
| Does a frame stand on the floor | `nonloop.on_floor`, the strip's standing-height rule, taken out of `loop.build_strip` |
| Which frames does a named contact span | `qa.motion.contact_spans`, `inspect-motion --contacts` |
| A cell at a time between two frames, judged, never a frame shown again | `held_fill.at_times`, taken out of `held_fill.upsample`, with RIFE located once a frame is to be made (`loop._located`) |
| The poses over the cells | `held_fill.same_steps`, `held_fill.reading` |
| The air, its seconds and apex; the clip's gravity; the cells' times and places on the parabola | new (`root_motion.read`, `retime`): no engine function read an air or a gravity |

A jump in place given `speed=` goes the `--facing` way. A landing on something higher than the clip's floor (a box,
a ledge) reads as air until the body comes down to the floor: name it with `--contact`.
