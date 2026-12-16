# Sway core, --read-on, frames, breath and inspect — detail

> Sway layer core, regions read on the cut, stretch floor, full frames, breath drive, flat regions, gain-across, and inspecting a sway. Main contract: [video-pipeline.md](video-pipeline.md).

## 6. The Sway layer — `video-sway`

A clip model draws a walk's body moving, but a soft part hanging off it (a chest, a belly, a pouch on a strap) mostly moves with the body as one piece, even when the prompt asks it to bounce. The Sway layer puts that sway back on a cut loop: a soft part of a looping body sways with the body's own motion, moving an ellipse of the strip as a damped mass on the body's bob, after `video-cycle-align`.

`video-sway` replaces `video-follow` (in Python: `sprite_gen.video.sway`, `sway_loop`, `sway_offsets`). The old names (`video-follow`, `video-follow-inspect`, `sprite_gen.video.follow`, `follow_loop`, `follow_offsets`, `sprite_gen.video.follow_inspect`) still run, produce the same files, and print their old name in messages. The loop's record of a sway is read under the key `sway` or `follow`. This release still writes it under `follow`, the strip as cut is still `follow.source.png`, and inspection still writes `follow-inspect.json`, `follow-inspect.source.png`, and `follow-inspect.moved.png` with the same keys, so tools that read those names keep working. Moving written names to `sway` is a later change made together with the tools that read them.

```bash
sprite-gen video-sway --loop-dir set/front-walk/loop --region 136,164,60,50 [--region ...] \
  [--gain 2.5] [--on-fold refuse|lower] [--freq 2.4] [--zeta 0.6] [--board follow.png] \
  [--read-on <sha256> [--read-on-cut STRIP]] [--stretch-floor D] [--gain-across G] \
  [--band PX|auto] [--band-margin PX|auto] [--band-up FLAT[,PX|auto]] [--hold-mask MASK.png|DIR] \
  [--region-mask MASK.png|DIR [--region-rim SCALE] [--region-shrink PX] [--region-crease] \
   [--region-over [--region-over-solid] [--region-rim-round] [--region-membrane N [--region-membrane-unpin] \
    [--region-clear-alpha A] [--region-floor-beside N] [--region-own-outline G]] [--hold-mask MASK.png|DIR]] \
   [--region-shear S]]
sprite-gen video-sway --frames set/front-idle/loop/cycle --out swayed --region cx,cy,rx,ry[,flat] [--fps F] \
  [--breathe breathed/breathe.json [--lag 0.15]] [--reference FRAME.png] [--gain G] [--gain-across G] [--on-fold ...] [--stretch-floor D] \
  [--band PX|auto] [--band-margin PX|auto] [--band-up FLAT[,PX|auto]] [--hold-mask MASK.png|DIR] \
  [--region-mask MASK.png|DIR [--region-rim SCALE] [--region-shrink PX] [--region-crease] \
   [--region-over [--region-over-solid] [--region-rim-round] [--region-membrane N [--region-membrane-unpin] \
    [--region-clear-alpha A] [--region-floor-beside N] [--region-own-outline G]] [--hold-mask MASK.png|DIR]] \
   [--region-shear S]]
```

- **The region** is an ellipse over the part in the strip's first cell, in cell pixels
  (`cx,cy,rx,ry`; repeatable). It is carried with the body's bob from cell to cell. Somebody has
  to say where it is — the engine does not find it: look at the first cell (or ask a vision model
  for the four numbers once per direction; a mirrored direction takes the mirror's region).
- **The motion** is the body's own: how far each cell's body lies from the first cell's, up and
  down and side to side. `--freq` (2.4 Hz) and `--zeta`
  (0.6) set the part; `--gain` (2.5) scales the physical answer and nothing else. On a front
  walk with a 12 px bob in a 600 px body that is a move of about ±5 px; `--gain 1` is the mass as
  measured, `0` gives back the strip as it was.
- **Only the region moves.** Inside it every pixel is moved by the offset times a weight that is 1
  at the centre and 0 at the rim (cos²), sampled as premultiplied bilinear colour; outside it no
  pixel changes. A move so large that the weight's slope folds the picture over
  (offset × π / (2 · radius) ≥ 1) is refused: lower `--gain` or give the region larger radii.
  A cell in which every region's offset is 0 is copied byte for byte, including colour under clear pixels; this holds for every sway, including `--gain 0`. A move clears that colour.
- **`--on-fold lower`** lowers the gain for you instead of refusing, region by region. No region goes under 1, the
  mass as measured: one that would have to is **held** — it does not move at all, so a
  follow-through is never quietly weaker than the motion it answers — and named, on stderr and in
  the record. The default stays `refuse`; a strip that does not fold is the same under either.
- **What it writes**: the strip, GIF and WebP over the loop's own (both animations re-opened and
  checked as `video-loop` checks them).
  `cycle/` is left as cut. The strip as it was is kept as `follow.source.png`; running
  `video-sway` again reads from it, so a second run never moves a moved strip. `--board` writes the cells before and after where the part
  sits lowest and highest, on white.
- **Order**: after `video-cycle-align`. An alignment rebuilds the strip from the cut, removes
  `follow.source.png` and the `follow` record, and says so (`follow_cleared` in its loop row); a
  new cut with `video-loop` removes them too. Run `video-sway` again after either — with
  `--read-on` where the regions were read on the cut (below).
- A one-shot (`kind: one-shot`) is refused: the follow-through is a loop's steady state.

#### Regions read on the cut, followed on the aligned loop — `--read-on`

The regions are where somebody looked: in the first cell of the strip they were read on. An
alignment turns a loop to start on a foot strike, so its first cell is another; given the same
regions, `video-sway` reads the motion again from that cell 0 and the regions land on another
place of the body, and a stretched loop moves them by a motion read anew. `--read-on <sha256>`
names the strip they were read on — its file's sha256, as cut, before any follow-through (64
lowercase hexadecimal digits; anything else is refused before anything is read):

- **`recut`**: the regions were read on another cut of this loop's own source clip, given by
  `--read-on-cut STRIP`. It pairs the cuts when both records name the same source in `source_cut`
  (its `source`) and this loop's cut holds the source frame of the cut's cell 0, at its cell j.
  The report `video-loop` wrote beside a cut is no longer looked for or read for `--read-on-cut`,
  and need not be beside the strip. Each cut is now read by its record of its cells alone.
  `video-loop` writes it in the strip's record (`<name>.strip.json`, not the report) under
  `cell_record`, bound to the strip by `cell_record.strip_sha256`, the sha256 of the strip PNG it
  describes. `cell_record.cells` holds one entry per cell of the strip, in order: `source_frame`,
  the source frame the cell is (a whole number); `anchor_move_px`, where the cut's anchor moved
  that frame before the crop, across and down, in whole px (nothing (`[0, 0]`) at `--anchor none`,
  round(`wrap_dx_px` x k / L) across at `--anchor body` for frame k of a cut L frames long, and the
  left and top of `padding_ltrb` plus that frame's entry of `shifts_xy` at `--anchor motion` and
  `--anchor motion-auto`); `scale`, the factor each step that holds a clip's frames to one size
  scaled the frame by about its feet before the cut, `size_hold` (the size hold) and `gait_fallback`
  (the gait fallback), 1 where the step did not hold the clip's frames; and `as_filmed`, true where
  the cell is that frame as filmed but for its anchor's move. Its pixels at the end of the cut are
  its pixels anchored, before any repair (the receipt `video-loop` writes in its report,
  `source_projection.before_repair_pixels_sha256`), and no step held the clip's frames to one size.
  A cell the jump repair, the seam bridge, the overlapped wrap or the wrap blend made again, gave
  way or redrew is not as filmed by its pixels; no list of those steps is read. In a cut at
  `--out-fps` (cells each made at a time of their own, more cells than the cut has frames),
  `cell_record` still holds one entry per cell, and now reads a retimed cut the same way as a cut
  at `--out-fps`: each cell's `source_frame` is the frame the cell is, and for a cell made between
  two frames the cut's frame at or before its time (the frame the seam reads it as), with that
  frame's `anchor_move_px` and `scale`. `as_filmed` is true only where the cell's pixels are that
  frame's pixels anchored before any repair, so a cell that repeats a frame unchanged is as filmed,
  and a cell made between two frames, a cell moved onto the parabola or along, and every cell of a
  cut the retime laid on a larger canvas are not as filmed, and `video-sway --read-on-cut` does not
  pair them. The cells before the take-off that the retime neither moved nor laid on a larger canvas
  stay as filmed. `video-loop` now
  writes that receipt (`source_projection`) in the report of every cut but `--anchor feet` and a
  lifetime cut, so also at `--anchor motion` and `motion-auto` (`recipe`
  `motion-anchor-correction-v1` there). On a loop aligned from its cut (`cycle_align`), the aligned
  strip is another strip, so `video-cycle-align` does not carry `cell_record` over to it. Its first
  alignment keeps the cut's own strip record, byte for byte, beside the cut's frames as filmed
  (`cycle.source/<name>.strip.json`), and later alignments keep it. There the cut's record is read
  from that file, bound to the strip the alignment's origin names
  (`cycle_align.origin.strip_sha256`); the regions sit on the aligned cell that is cut cell j and
  are carried as `transported` carries them. On an unaligned loop they are read on cell j and
  carried from there. The regions' centres, a `--region-mask` PNG, and a single `--hold-mask` PNG
  are moved pixel for pixel onto cell j by the whole pixel shift the two crops and cell sizes set
  that frame apart, each crop taken on the frame as filmed: its `source_rect` less the cell's
  `anchor_move_px`. A pixel may lie at most `RECUT_DRIFT` (1.0 px) off that shift anywhere in the
  cell. The pair's policy is now `same-clip/source-frame/whole-px-shift/2`. Then the two cells are
  compared: the cut's cell 0 laid on this loop's cell j at the shift must be the same pixels (RGBA)
  wherever they overlap. A record changed to call a cell the frame as filmed is held to that
  frame's pixels this way. Before crops are read, the run is refused no-match and the loop left as
  it was, saying which and naming the field: a cut with no `cell_record` (a cut `video-loop` made
  before it wrote one: every cut made by 3.5.0 or before), on the cut `--read-on-cut` names or on
  this loop's ("it holds no record of them (cell_record), as a cut video-loop made before it wrote
  one does"); a record of another strip (`cell_record.strip_sha256` is not the strip's sha256); a
  record that does not give its cells as `video-loop` writes it, naming the field, for instance
  `cell_record.cells[2].source_frame` (`cell_record` not an object, `cells` not one entry per cell of
  the strip, a cell's entry not an object, `source_frame` not a whole number, `anchor_move_px` not
  two whole px, a `scale` factor missing or not a positive number, `as_filmed` not true or false);
  a loop aligned from its cut whose cut's record is not kept beside its frames as filmed
  (`cycle.source/<name>.strip.json`); a record that names no clip it is cut from (`source_cut`),
  two cuts of different clips, or a source frame this loop's cut does not hold. Every cell's entry
  is read this way, not only the cell paired. Refusal no-match also occurs if either cell paired was
  scaled by a hold (its `scale.size_hold` or `scale.gait_fallback` not 1: no whole px shift undoes a
  scale), or is not as filmed (`as_filmed` false). Only the two cells paired are read for this; a
  cell elsewhere in either cut that a hold scaled or a repair made leaves the pair as it is.
  Refusal no-match also occurs if the two cells are not the same pixels where they overlap at the
  shift, saying how many of how many px differ, or if the strip `--read-on-cut` names is a loop
  aligned from its cut (`cycle_align`), whose cells are not the cut's frames in order. A run is
  refused uncertain if a cut records no crop, if crops, scales and anchors set a pixel more than 1 px
  off one whole shift, or if an aligned loop holds no cell for cut cell j. `STRIP` is that cut's
  strip PNG, whose bytes must have the sha256 `--read-on` names, with its record beside it as
  `video-loop` writes one using the same file name ending `.json` instead of `.png`, refusing with
  "--read-on-cut names the strip --read-on names by its sha256; it needs --read-on" when `--read-on`
  is not given and "wants the strip's PNG and its record beside it" when either file is missing.
  Masks are moved by the shift alone with no polygon grown and no scaling, while a mask pixel that
  would leave the cell refuses the run, and a folder of masks (one per cell) is refused under
  `--read-on-cut` with "regions read on another cut (--read-on-cut) are drawn on its cell 0 alone:
  give one PNG". `video-sway` takes `--read-on-cut` on `--loop-dir` only, and `video-sway-inspect`
  does not take it.
- **`no-match`**, refused: neither — another clip, another cut no record pairs with this one
  (`--read-on-cut` names the cut that one does), a strip nothing here was cut or aligned from.
  Locate the regions again on this strip.

#### A least area each move leaves — `--stretch-floor D`

The fold rule keeps a region from folding, and so lets the region's steepest pixel take nearly
nothing of the source: a line there is drawn across many pixels. `--stretch-floor D` (0 to under
1) asks every region's move to leave each pixel at least D of its area. On a loop aligned from the
cut, give `--read-on` too: the floor is then read on the cut's motion, so a turned loop is lowered,
held or refused as the cut is.

#### A cycle's frames at their own size: `--frames <folder> --out <new folder>`

A loop's strip holds at most 64 cells and 32,000 px across, so a cycle of large frames is cut down to fit it. The strip stays the delivery format; `video-sway --frames <folder> --out <new folder> [--fps F]` sways the full cycle before that cut.

- **The frames** are PNGs in name order, all one size, from a `video-loop` `cycle/` folder or the output of `sprite-gen breathe`. Regions are given in frame pixels. `--frames` and `--loop-dir` are alternatives, and one is required.
- **The output** contains the moved frames under their original names, with `sway.json` beside them. The output must be new or empty, and may not be equal to, inside, or containing the frames folder (compared as real paths); unequal frame sizes are refused before anything is made. A failed run leaves nothing, and the frames folder is only read.
- **The time** comes from `--fps` or, for a whole `video-loop` `cycle/`, from the loop's strip meta. A conflicting `--fps` is refused. Other frames folders need `--fps` unless `--breathe` supplies the drive. `--read-on` and `--read-on-cut` are refused with `--frames`; `--frames` requires `--out`; `--out` and `--fps` are refused with `--loop-dir`.
- **The record** in `sway.json` has `frames`, `frame_ms` (null on the breath), and the same record as the loop's `follow`, with `source` naming the frames folder. Body motion is read at the frames' full size: frames reduced first give other offsets, and on large frames reading can take minutes. The old name `video-follow --frames ...` writes the same bytes.

#### On the breath: `--breathe <breathe.json>`

On a breathing idle the body moves only a pixel or two while the head stays still; the outline turns that into whole-pixel steps, and the damped mass answers those steps, so the part barely moves at its default settings or sways to the steps when pushed further. `--breathe <breathe.json>` drives the part from the Breathe layer's breath instead.

- **The record** is the `breathe.json` written beside breathed frames; it supplies config, phases and `resolved.anatomy`. Its config's `inhale` is the in-breath share; a record without it reads as the default 0.40. Its config's `start_cell` and `loop_cells` say which cells of which loop the frames are; a record without them reads as the loop itself from its first cell. Only `mode: smooth` is accepted; a pixel breath is refused because its travelling wave moves the first cell. The config must pass the Breathe layer's checks, the phases are recomputed at the record's share, start cell and loop cells and must match the record (so `breath_peaks` phases written at another share are accepted when they match), and `frames`, the phase count and the swayed cell count must agree. A hand-written record is checked the same way and can state the in-breath share of a breath made elsewhere.
- **The drive** uses the Breathe layer's own breath curve at the record's in-breath share. The part follows the chest's rise late, by `--lag` of a breath, and is moved by `gain` times the gap between the chest's lift and that late lift, against the chest's rise in the record's `chest_dir`; 0 points straight up, so that offset points straight down.
- **The rest**: the first cell, rests between breaths and the close have zero offset. Each cell's ellipse is still carried by the body's outline.
- **The lag** is a share of one breath, above 0 and below `1/π`; default 0.15. A longer lag reaches further and peaks later; reach depends on lag rather than breath length.
- **A stretch of a loop** is a breathed row whose record carries `loop_cells` and `start_cell`: a way out of the loop or a way in, breathed on the loop's beat. The stretch's cell i is offset exactly as the loop's cell (start_cell + i) mod loop_cells is, from the stretch's first cell on. The fold rule (`--on-fold`) and `--stretch-floor` read the loop's whole breath, every phase of the loop, not only the phases the stretch carries, so a stretch moves by the same gain as its loop and the seams between them do not jump. The record's `reach_px`, its `fold` block and the floor's `least_cell` are then the loop's; `least_cell` is a cell of the loop.
- **The reference frame**: `--reference FRAME.png` names the frame the regions were read on when it is not the first of the frames, normally the loop set's first cell; the regions are carried from it, as on the loop's own cells. `body_px` and `body_worn_px` come from it, `body_bob_px` spans it too, and `sway.json` records `reference` with the file's `path` and `sha256`. A frame of another size than the frames is refused. Without it the regions are read on the first frame.
- **The settings and record** use a default `--gain` of 1 on the breath, against 2.5 on body motion. `--freq` and `--zeta` are refused with `--breathe`; `--fps` is refused with `--breathe --frames`; `--lag` requires `--breathe`; `--reference` is refused with `--loop-dir`. The record's `drive` carries `kind: breath`, `breathe_sha256`, `lag`, `lift_px`, `heading_deg`, `inhale`, `start_cell`, `loop_cells`, and `breaths` or `breath_peaks` in place of `freq_hz`, `zeta` and `harmonics`. Its way is `common-lay/breath-late/cos2-bilinear/1`. `--loop-dir` also accepts this drive when its strip has one cell per phase.

```bash
sprite-gen breathe <cycle> <breathed> --mode smooth --breaths 2
sprite-gen video-sway --frames <breathed> --out <swayed> --breathe <breathed>/breathe.json --region <cx,cy,rx,ry>
sprite-gen breathe way-out/ way-out-breathed/ --mode smooth --breaths 2 --loop-cells 96 --start-cell 40 --reference loop/frame-000.png
sprite-gen video-sway --frames way-out-breathed --out way-out-swayed --breathe way-out-breathed/breathe.json --reference loop/frame-000.png --region <cx,cy,rx,ry>
```

#### A region moved whole, and across apart from down: `cx,cy,rx,ry,flat`, `--gain-across G`

`--region cx,cy,rx,ry[,flat]` gives a region an optional fifth number, `flat`, from 0 to 0.9: the share of the way from centre to rim that moves in full; over the rest of the way the weight falls from 1 to 0 by cos². A large region weighted by cos² alone presses its outer part inward; one flat region can move the part whole instead of laying many small circles over it.

The fold rule and `--stretch-floor` read the radius left after the flat centre, the smaller radius x `(1 - flat)`, and the record's `fold.regions[i].radius_px` is that reduced radius. A `flat` of 0, or one left out, gives the four-number region's strip, record and inspection byte for byte. Values outside the range are refused.

`--gain-across G` sets the gain across on its own, and `--gain` then sets the gain down; without it, across uses `--gain`. When `--on-fold lower` or the floor lowers a region's gain, its across move falls in the same proportion. `--gain 0` with a non-zero `--gain-across` is refused. The record carries `gain_across`, the across gain the strip's `gain` moved by, and carries `gain_across_requested` only when given.

### Inspecting a sway — `video-sway-inspect`

The ellipse is given in the first cell, where somebody looked. Into every other cell it is carried by the body's motion, and there nobody looked: an arm that swings across a chest is inside the chest's ellipse in those cells and moves with it, and so does a sleeve of the chest's own colour, which no count of colours finds. The Sway layer does not read what a pixel belongs to. `video-sway-inspect` (old name `video-follow-inspect`) writes what somebody needs in order to look, and moves nothing:

```bash
sprite-gen video-sway-inspect --loop-dir set/front-run/loop --region 136,164,60,50 [--region …] \
  [--gain 2.5] [--on-fold refuse|lower] [--freq 2.4] [--zeta 0.6] [--read-on <sha256>] [--stretch-floor D] \
  [--breathe <breathe.json> [--lag 0.15]] [--gain-across G] --out-dir inspect/front-run [--scale 2] [--columns 8]
```

- It takes `--breathe`, `--lag`, `--gain-across` and flat regions as `video-sway` does, and stays on a loop directory without `--frames`.
- **What is inside an ellipse is not read.** Every region is written `ownership: "unknown"` in
  every cell, the first included, from its centre to its rim; no cell is marked or held on a
  guess. `solid_px` counts the body's silhouette under the ellipse (alpha ≥ 128), not whose
  pixels they are. Saying which cells hold the part alone is for a person or a model that looks
  at the board of the cells as cut, and for a second reader apart from the first.
  `video-sway` takes no such list: it moves every cell.
- `follow-inspect.source.png` has the cells as cut;
  `follow-inspect.moved.png` has them as `video-sway` would write them, laid and ringed alike.
  They are two files so that whoever says what is inside an ellipse can be given the cells as cut
  alone, without the answer beside them.

