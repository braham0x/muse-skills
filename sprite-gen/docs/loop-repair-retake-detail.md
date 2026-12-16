# Alignment retake, foot strike and cache detail

> Detail for [loop-repair.md](loop-repair.md). Open for retake records, foot naming margins, `cells_from`/`origin`, or `--between-cache` identity. Summary: [loop-repair.md](loop-repair.md) section 4 (section numbers below are that document's).

The alignment's remaining rules, continuing section 4's list:

- **What `auto` costs**: a frame replaced shows the nearer source frame, so the motion there
  steps as filmed, up to half a frame off its time, and the loop shows fewer distinct drawings a
  second than `rife` (but no melted one). A clip drawn on twos has a long step between drawings
  everywhere, so it is replaced most; the frames that land on a small step stay RIFE's. The legs are
  read for the beat only where a frame stands off its own time, costing nothing when every frame
  stands on time. For each frame given way in a loop whose beat broke, the engine tries every other
  fraction of `align.RETIME_T` (0.15 to 0.85 in steps of 0.05, fifteen fractions; the frame's own is
  not made again) whose place stands within `BEAT_JOLT` = 0.25 beat of the frame's own time, nearest
  its own fraction first, and makes each of those with RIFE. How many that is depends on how far the
  legs move between the two source frames against one beat: about ten where the pair's step is about
  one beat long, all fourteen others where it is much shorter than a beat. Fractions standing further
  off are not made. Where a spread is taken, frames beside a run are moved off their own times and
  made by RIFE. `--between-cache` keeps and reuses them like any made frame. The result: where the
  beat breaks, the alignment runs RIFE several times over for each frame given way, and takes longer;
  elsewhere it costs nothing more.
- **Held drawings — a take to film again** (`retake`, reason `held-drawings`): a loop whose
  clip shows each drawing for two or three frames has a gap between drawings two or three frames
  wide. Played at its own rate that is limited animation, 12 or 8 drawings a second. Made longer,
  or merely resampled, the frames in each gap are made across a step two or three times as long
  as an every-frame clip's, and where the legs swap places inside it — the near leg passing behind
  — no interpolator draws them: a flow model blends the two drawings into a ghost or a melted
  shape, which `auto` replaces with the nearer source frame, and that drawing is held a frame
  longer: the loop halts there. A better interpolator is not the fix; a take drawn every frame is.
  - **The hold is the cut's**: `video-loop` measures it on the clip's steps as keyed, before any
    anchor moves a frame, twice, and writes both into `strip.json` ([video
    pipeline](video-pipeline.md) section 4): over the cut (`cycle_drawings`: `start`, `length`,
    `steps`, `hold`, `drawings_per_second`, `contrast`, and a `why` where it was not read) and over
    the whole clip (`drawings`: `hold`, `drawings_per_second`, `contrast`, `frames`). The alignment
    reads the cut's (`source: "span"`, the cycle's drawings its frames at the cut's rate, the
    clip's reading beside it under `clip`): a clip held for part of its length and drawn every
    frame for the rest is held where it was cut, so a cycle cut from its every-frame part is not
    named because the clip reads as held, and one cut from its held part is not passed because the
    clip reads as drawn every frame. The cut's steps run from its first frame into the frame after
    its last, which the cycle returns to, so a cut that starts mid-pair reads as the pairs it holds.
    A cut of fewer than 12 steps (`held.SPAN_MIN_STEPS`, one window of the clip's reading) is not
    read on its own: the clip's reading stands (`source: "clip"`), and the row's `span_why` says
    why — as it does for a loop cut before the cut's record. Both are kept through a rebuild. The
    cut frames themselves are not read while a record exists: `--anchor motion-auto` shifts each,
    so a pair's repeat may no longer read as one; only a loop cut before either record is measured
    on its own cycle, read as a ring (`source: "cycle"`).
  - **The rule**: a loop is named when its cut is held (`hold` 2 or 3), the set's length leaves
    it under **13 drawings a second** (`align.RETAKE_DRAWINGS_MIN`), and **one or more** frames
    between its drawings were not made (`align.RETAKE_UNMADE_MIN`) — taken from the nearer source
    frame (`auto`'s replacements, a made ghost's among them, every made time under `nearest`) or
    made with a fault and kept (`rife`); a filmed ghost given way at a whole time is no frame
    between drawings left unmade, and is named in `ghost_at` instead. Each loop row carries `drawings` and `retake` (the record, or `null`): `reason`,
    `hold`, `source`, `drawings` (in the cycle), `drawings_per_second_filmed`,
    `drawings_per_second` (at the set's length), `frames_per_drawing` (the gap, in frames of the
    aligned loop), `unmade`, and the `limits`. The report's `retake` lists every such loop (`dir`,
    `name` and the same numbers), a warning line names it ("film this direction again
    (held-drawings) — …", by its directory where two loops share a strip name), and `video-set`
    carries both into its record.
  - **A filmed ghost with no clean frame beside it** (reason `filmed-ghost`): a ghost the screen
    names at a time whose source frames on both sides are ghosts too (three in a row at a whole
    time, two at a time between them) is delivered as filmed — no frame of the take shows the
    drawing there, and nothing but a new take fixes it. A loop with **one or more** such cells
    (`ghost_at` `kept: "no-clean-frame"`, `align.RETAKE_GHOST_KEPT_MIN`) is named whatever its
    hold; a ghost `--between rife` kept beside a clean frame (`between-rife`) is the choice of
    whoever aligned it and is not counted. Its numbers are under `ghost`: the cells `kept`, their
    frames of `cycle.source/` (`sources`), the highest reading (`ghost_max`) and the screen's
    `limit`, with `limits.ghost_kept_min`. Its line: "film this direction again (filmed-ghost) —
    frame(s) 5 show source frame(s) 10 of cycle.source/, filmed ghosts (…), and the source frames
    beside each are filmed ghosts too …".
  - **One record per loop**: `retake` is one object (or `null`). `reason` is the first reason that
    applies (order of reasons: `held-drawings`, `filmed-ghost`, `filmed-jump`, `seam-jump`,
    `broken-beat`, `same-foot`), and `reasons` lists every one; the held-drawings numbers (`hold`,
    `source`, `drawings`, `drawings_per_second_filmed`, `drawings_per_second`, `frames_per_drawing`,
    `unmade`) stand at the top level of the `retake` record, as before (only where `held-drawings`
    applies), details stand under each reason's snake_case key (`ghost` only where `filmed-ghost` does;
    `filmed_jump` with `steps`, `at`, `whole`, `legs`, `remedy`; `seam_jump` with `steps`, `at`, `whole`,
    `legs`, `remedy`; `broken_beat` with `jolt`, `gap`, `over`, `named`, `remedy`; `same_foot` with
    `order`, `twice`, `clip`, `remedy`), and `limits` carries each one's (`screen_jump`, `screen_alone`,
    `screen_rows` for `filmed-jump` and `seam-jump`; `beat_jolt` for `broken-beat`; `lift_min`,
    `lift_cells`, `down_max` for `same-foot`). `remedy` says what is likely to fix it: "retake" (film the
    direction again) where every cut of the clip that reads steps the same foot twice; "recut" (cut the
    loop again from the same clip) where some cut alternates; "recut-or-retake" for `seam-jump` (another
    cut of the clip may close on a pose it holds; a new take may not need the cut to close there), for
    `filmed-jump` (where the clip films another cycle without the jump, a cut of the same clip from there
    removes it; where it does not, a new take does), for a broken beat (another cut may land its times on
    frames RIFE can make; a new take may not need them made) and for the same foot where the clip's cuts
    were not read. Under `--between nearest` a broken beat is recorded in `beat` but is no reason (that
    choice takes the nearer frame on purpose). Each reason has one warning line, which replaces the
    earlier separate beat and same-foot lines, and the report's `retake` list carries these loops like
    the others. A held loop that also keeps a ghost reads `reason: "held-drawings"` with `filmed-ghost`
    among its `reasons`, with a line for each reason, one new take fixing both. Python callers:
    `align.retake(..., beat=None, feet=None, screen=None)`, `align.RETAKE_JUMP_REASON`,
    `align.RETAKE_SEAM_REASON`, `align.RETAKE_BEAT_REASON`, `align.RETAKE_FEET_REASON`, `align.REMEDIES`.
  - **Not named**: a held loop at its own length (nothing is made: on twos it plays at 12 a
    second, as filmed), a held loop whose made frames all kept their outline, a held loop squeezed
    to 13 drawings a second or more (its drawings come closer than on twos), a loop drawn every
    frame with a replaced frame whose beat does not break (one soft step, not a gap the take cannot
    fill; if replaced frames break the beat under `--between auto`, it is now named `broken-beat`),
    and under `--between nearest` a broken beat (recorded in `beat`, but no reason).
  - **Exit code and words** (both reasons): the set is still aligned and written (`applied: true`, exit 0) — the
    loop is the best this take allows, and the caller decides: a pipeline with a retake budget
    films that direction again and aligns the set anew; one without delivers it with the warning.
    Nothing passes quietly: the line is on stderr and in `warnings`, and `retake` is the
    machine-readable reason.
  - **Why 13**: a clip on twos shows 12 drawings a second. At that rate or slower each frame not
    made is a drawing held a frame longer at the moment the legs cross, which reads as a halt; a
    line a little above 12 keeps a cut that is not all pairs, or a cycle made a frame or two
    longer, on the same side. The lines are references, not measured optima, and a loop near them
    is worth a look either way.
- **Foot strike**: each loop is then turned to start as a heel lands (`align.foot_strike`), read
  off one signal smoothed 1-2-1 — never off the frame's top edge, which a long ear, a hat's
  point or an antenna owns and which flops on its own rhythm:
  - `stride` — a side or diagonal walk: the width of the foot band (the lowest 8 % of the frame)
    is widest as the front heel lands.
  - `reach` — a front or back walk, whose feet pass one behind the other: the foot nearer the
    viewer is drawn lowest, and lowest when the feet are furthest apart, so the lowest solid row is.
  - `body_low` — a body with no legs to read: its top line lowest, the top line being the first
    row whose longest solid run is at least half the frame's widest, so a narrow ear or antenna is
    passed over.

  With a view (`--view`, below) the view picks the signal, and the swings only say whether there
  are legs to read: a side or diagonal view turns on `stride` where the foot band swings by 15 %
  of the body's height or the lowest row by 1.5 %; a front or back view turns on `reach` where the
  lowest row swings by 1.5 %. A short-legged figure's swings mislead a threshold either way: from
  the front its foot band widens past 15 % as the foot behind lifts out of the band, mid-step, and
  from the side a short step opens the feet by less than 15 %. Without a view the picture alone
  says: `stride` where the foot band swings by 15 % or more, else `reach` where the lowest row
  swings by 1.5 %, else `body_low` (and the report says no view was given). A loop with a view and
  no legs to read has `foot_why` with both swings.

  A body that hardly bobs still turns on its legs; the body's bob is read only where there are
  no legs. The loop row says which (`turned_on`) and the two swings (`stride_swing`,
  `reach_swing`).
- **The same foot in every view** (`--view`, one per `--loop-dir` in order: `front`, `back`, or
  `side|front_diagonal|back_diagonal@right|left` for the way it faces; `video-set` passes each
  item's own): a walk lands twice a cycle, half a cycle apart. Each loop starts as the same own
  foot lands (`--start-foot`, default right), told apart by how the view draws the feet
  (`align.strike_foot`; which own side is where is `handedness.placement`):
  - front or back (`depth`): the feet are side by side in the picture, the one nearer the viewer
    drawn lower. From the front the landing foot is the one stepping toward the viewer, the
    lower; from the back it is the one stepping away, the higher.
  - side or diagonal (`shade`): the feet are one in front of the other, so the picture cannot
    place them, but the far leg is drawn in shade. At the strike where the front foot is the
    lighter against the back one, the near leg is in front.

  The cue must follow the step — its once-a-cycle swing (first harmonic) at least a quarter of
  its spread over the cycle, or it is the drawing's own flicker — and, averaged over each strike
  frame and its two neighbours, the two strikes must differ by 0.025 in luma (shade,
  `align.SHADE_MARGIN`) or 1 % of the body's height (depth, `align.FOOT_MARGIN`); otherwise the
  foot is not named and `foot_why` starts **`low-margin`** (with the margin and the bar). A view seen
  from behind a diagonal can shade its legs too evenly for this, and is then left unnamed rather than
  guessed. The shade's bar is set from drawn walks whose feet were checked by eye: it lies above the
  margins at which the shade named a foot wrong and under those at which it named one right. A foot
  named wrong turns the loop half a cycle off with nobody asked; a foot left unnamed costs one look
  (a person or a vision call, `unnamed_feet` below), so a margin near the bar is left for the look.
  A loop row carries `view`, `start_foot` and `foot` (the cue, the strikes, their values, the
  margin, the feet); a loop whose foot is not named starts on its larger strike with
  `start_foot: null` and `foot_why`, and the report's `warnings` say so — a set whose loops do
  not all name their foot may not start on one foot. Without `--view` no foot is named and the
  report says that once. A character drawn without shading on the far leg leaves its side and
  diagonal views unnamed; mirroring a loop afterwards (a left view made from a right one) swaps
  its own feet. Every loop row says who named its foot: `start_foot_source` `"engine"` (the view's
  cue), `"given"` (`--foot`, below) or `null` (nobody), and `strikes` — its two strikes as frames of
  the rebuilt `cycle/`, the larger first.
- **A foot the engine cannot name is told, one loop at a time**: each loop whose foot is not named
  — its view's cue does not follow the step, parts the strikes by less than the margin
  (`low-margin`), or there are no legs to read — is listed in the report's **`unnamed_feet`**:
  per loop `dir`, `name`, `view`, `foot_why`,
  `candidates` (the two strikes: `strike` 0 and 1, `frame` in `cycle/`, `path` to that frame; the
  first is the frame the loop now starts on, the second half a cycle on) and `settle` (the two
  `--foot` arguments). Whoever looks — a person, the agent, or a vision call shown the two frames —
  says which own foot lands on the first candidate, and that comes back as
  **`--foot <loop>=left|right`** (repeatable; `<loop>` is named as for `--cycles`: the `--loop-dir`,
  its strip's name, its directory's name, or a `video-set` item's name). That loop alone starts as
  `--start-foot` lands — on the first candidate if it is that foot, half a cycle on if it is the
  other — and every other loop comes out byte for byte as it would have. The row records
  `start_foot_source: "given"`, `foot_given` (the feet at the two strikes) and, where the engine had
  not named it, `foot_unnamed_why`; the report records `feet_given`. A foot given for a loop the
  view did name is still taken, and where it disagrees the row carries `foot_disagrees` (the cue's
  reading) and a warning says so. A `--foot` that names no loop, two loops, or something other than
  `left`/`right` is refused before anything is rewritten. The answer is about the loop as filmed —
  the strikes are read from `cycle.source/` resampled again — so it holds for every later alignment
  at the same length, and like `--cycles` it is not remembered: the next alignment needs the same
  `--foot`. The algorithm that names feet is not changed by it.
- **Rebuilt in place**: `cycle/`, `<name>.strip.png` / `.strip.json`, `.gif`, `.webp` are rewritten at the
  loop's own cell rules (`cell_height_cap`, body-height target, anchor), at the loop's frame rate, so the
  aligned cycle lasts L*/fps seconds. `strip.json` gains `cycle_align` (`from`, `to`, `between`, `taken`,
  `made_by_rife`, `made_at`, `smear` and/or `nearest_at`, `ghost_screen`, `ghost_at`, `drawings`, `beat`,
  `same_foot` (back and back_diagonal views), `screen`, `retake`, `turned_by`, `turned_on`, `view`,
  `start_foot`, `start_foot_source`, `strikes`, the seam ratio of the rebuilt cells, `cells_from`, `origin`,
  and the re-verified GIF/WebP).
- **Where every cell is from**: `cycle_align.cells_from` holds, per cell of the rebuilt strip,
  `{"source": i}` — frame i of `cycle.source/`, taken as filmed (a turn, a snap, or the nearer
  frame), as many times as it is taken — or `{"between": [i, j], "t": t}`, a frame made between
  two. The report's loop rows carry it too.
- **The cut as filmed is kept** in `cycle.source/` by `video-loop` when a loop's held cells were made again at the clip's rate (its cut with `--fill-held off`) and otherwise on the first alignment, so the first alignment of a filled loop (without the clip's frames) and every later alignment read from there: aligning a filled loop, running the alignment again, or running it at another length never resamples frames the fill made or a resampled loop. Every loop of the set is resampled before any is rewritten, so a loop that
  cannot be made leaves the set as it was. The first alignment also records the strip as cut,
  before anything is rewritten (`cycle_align.origin`: its file's sha256 — `follow.source.png`'s
  where a follow-through moved it —, cell size, scale, crop origin, `sample_indices`, each cell's
  pixels by sha256, and the body's motion as `video-sway` reads it there, `reading`), and every
  later alignment keeps it as it is. A loop aligned before this record existed has none, and gets
  none: its cut is no longer there to read. With `cells_from` it lets a follow-through whose
  regions were read on the cut be carried to the aligned loop (`video-sway --read-on`,
  docs/video-pipeline.md section 6). Neither record changes a pixel of the strip, GIF or WebP.
- **Frames between are kept for later passes** (`--between-cache DIR`): every frame RIFE makes between
  two source frames is stored in `DIR`. A later alignment given the same `DIR` takes a kept frame instead
  of making it again, such as when aligning again with `--foot` or after retaking one loop. A frame is
  taken only for identical inputs: it is keyed by the sha256 of the format, both source frames (which
  must be RGBA: mode, size, and pixel bytes; other modes are refused), the exact fraction `t`, and the
  interpolator identity. The identity is read again for every frame asked for, and nothing of it is
  remembered: the RIFE binary file and each file in the model directory, by sha256; the model directory's
  path as given to the binary (the binary reads the model's version from the directory name); the
  augmentation every call asks for at that moment (`rife.tta()`: `SPRITE_GEN_RIFE_TTA`, or the model's own
  when it is not set — none for `rife-v4.25`, `-x -z` for `rife-v4.6`; section 1, "Which setting"), as
  another augmentation makes another frame; so `rife-v4.25` and `rife-v4.6` key their frames apart by their
  files and their directory's name, and a frame made by one is never taken for the other;
  the engine code as loaded, which is the sha256 of `sprite_gen/video/rife.py` read once at import
  (`rife.py` written over on disk during a run changes no code that is running, so a frame made by the
  loaded code is kept under that code, and a later process that loads other code gets another key and
  makes the frames again); the NumPy and Pillow versions; and the host as `os.uname()` reports it at that
  moment (host name, OS release, build, and architecture), with the OS platform. With the torch backend
  (section 1) the binary's and the model's files give way to what the backend loaded and runs on, read
  once when it loads and kept for its life: the sha256 of the model bytes it read, its network code
  (`rife_torch.py`, read at import), PyTorch's version, the device, and on CUDA the GPU's name and
  capability, the driver, CUDA's and cuDNN's versions and the determinism settings as they read back, on
  the CPU its instruction set; the key names the backend either way, so a frame one backend made is never
  taken for the other's. On an executor (section 1, "A GPU elsewhere") that part is what the executor
  answered as the RIFE was made, held for its life, and the executor's name: an executor that changes
  under the RIFE fails it rather than make a frame of another identity. A binary or model file that cannot be read fails the alignment, as a RIFE that
  fails does. Any change in cycle length, `--cycles`, source pixels, binary, model, augmentation, engine
  code, or host makes the frame again. The key does not read the GPU driver or its environment; a caller
  that changes those between passes gives each pass its own directory. Reading the identity hashes 36.5
  MB of binary and model files in about 17 ms on an Apple M1: once for a frame taken, twice for a frame
  made (making a frame with RIFE takes on the order of a second). After a frame is made, its key is read
  again; if anything it is made from changed while it was being made, the frame is handed on but not
  kept, and counted as `not_kept`. Each kept frame is a PNG file named by its key, with its pixel sha256
  in a text chunk, written to a temporary file and renamed into place. A kept file that does not read
  back as that frame is made again, written over, and counted as `unreadable`. A taken frame is a new
  image of exactly the kept pixels, so the aligned loop is the same, byte for byte, as an alignment
  without the directory. Nothing is kept without `--between-cache` (there is no default directory). The
  caller gives each alignment its own directory and removes it when that alignment is done. The engine
  creates `DIR` mode 0700 and files mode 0600, never deletes `DIR`, and records `dir`, `hits`, `misses`,
  `unreadable`, and `not_kept` under `between_cache` in the summary and report.
- Loops at different frame rates are refused (one length in frames would mean different
  durations), and so is a loop cut before `cell_height_cap` was recorded (cut it again). So is a
  loop never aligned whose strip as cut is missing — its `<name>.strip.png`, or `follow.source.png`
  where a follow-through moved it: the first alignment reads `cycle_align.origin` there, and no
  later one could. It is named before any loop of the set is touched, `cycle.source/` included; put
  the strip back or cut the loop again. A loop aligned before keeps the origin it recorded and
  needs no strip.

`video-set` runs this after its loops are cut, once per walk or run state filmed in two or more
directions (`--align-cycles auto`, default; `off` keeps each loop's own length). Its report
carries `cycle_align` per state and `<state>.cycle-align.json`; a failed alignment is listed as
`cycle-align:<state>` and the loops stay as cut. Without RIFE the alignment is skipped, not
failed (section 1, "Without RIFE"); install it and run `video-cycle-align` on the set's loops.
A set stopped on a suspect is skipped the same way (`reason: "cycle-suspects"`, the loops under
`suspects`, a warning naming them): count their cycles and run `video-cycle-align --cycles`.
A state whose loops leave a foot unnamed carries them under `cycle_align.<state>.unnamed_feet`; the
answer goes back as `video-set --align-foot <item>=left|right` (the item's name, e.g. `side-walk`;
only an item of a walk or run filmed in two or more directions is taken, any other is refused before
filming), or as `video-cycle-align --foot` on the set's loops. A foot given for an item that failed,
or whose state was not aligned, is named in that state's `feet_unused` and a warning.
Cutting a loop again with `video-loop` removes its `cycle.source/`, so the next alignment reads
the new cut. An alignment also clears a follow-through (`video-sway`, which moved the old
cells): `follow.source.png` and the strip's `follow` record are removed and the loop's row says
`follow_cleared`; run `video-sway` again after it, with `--read-on` naming the strip the regions
were read on.

How much RIFE that is, on the 2026-10-03 sets (the experiment's `finalize.py`): resampling to
the median made 18 of 21 frames for a Lite side loop of 27, 20 of 21 for a back-diagonal loop of
19, and none for the loop already 21 long; Pro, 22 of 24 for a front-diagonal loop of 34. The
final set showed a Lite back-diagonal walk that jumped; seen at three stages (as filmed, jumps
repaired, aligned), it jumped at all three, so the take — not the resampling — was the cause
(maintainer's judgement, 2026-10-03).

