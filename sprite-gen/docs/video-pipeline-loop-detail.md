# Loop cut — detail

> Held cells, fundamental period, gait floor and two lengths, size hold, lead-in, gates, held drawings, clip feet. Body turn is in [video-pipeline-body-turn-detail.md](video-pipeline-body-turn-detail.md). Main contract: [video-pipeline.md](video-pipeline.md).

## 4. Loop — period first, seam second, then the gait floor

`--min-len/--max-len` override the window — on every path that
sets a cut's length, the gait fallback, `--steps` and the one-shot failover included; a cut outside
them fails rather than being written.

See [loop review](loop-review.md)
for the visual review contract and manual overrides.

**Held cells: found, filled, repaired, read again: the default step of every cut.** A cut whose neighbour cells show the same picture (a frame shown twice or three times: a model that stalls, a rate carried to another by repeating frames) stops on it as it plays. `video-loop` reads each cut it makes for them (loop, one-shot, once, once-return, so every cut of `video-set` and of a clip from `video`) and by default makes each run of them again with RIFE's frames between the pose before and the pose after (`--fill-held auto`), the cut's length, beat and first cell kept, a part standing still in both kept still. A loop is read as a ring: a run that ends on its last cell is made again toward its first cell, and a last cell that shows the first cell's picture (a cut one cell too long) is made again too, the first cell never changed. A run longer than three cells, a run joined across the wrap longer than three cells, the ends of a cut played once and a cut drawn on twos or threes (limited animation, `held_fill.drawn`) stay as filmed, and so does a run no frame between is taken for (a fault, or a frame that shows the picture beside it again), named in a warning; a hold the motion means is listed in the strip's `holds` (`{from, to, kind, reason}`). Then the repairs run and the cut is read again for a run they left, made again the same way (`held_fill.again`). The report and the strip metadata record the held runs (first cell, how many, `keep` on a kept one) and the poses over the cells (`held_fill`); tell the person that one line: `poses/cells`, e.g. `24/27` before and `27/27` after. With no RIFE the cells are delivered as filmed and a warning names the motion and the install line; `--fill-held off` cuts as before, with no read again. The walks and runs a set aligns (`video-set --align-cycles auto`, `video-cycle-align`) are aligned from frames as filmed, never from frames the fill made, and filled at the end, each loop as aligned read and filled as `video-loop` fills a loop, the cut as filmed kept as `cycle.source/`. In `video-set --align-cycles auto`, the walks and runs it aligns are cut as filmed (`--fill-held off`), so its loops are never filled before the alignment; when someone instead runs `video-loop` with its default fill and aligns the loops afterwards with `video-cycle-align` (not through `video-set`), `video-loop` has already filled those loops. When `video-loop` makes held cells again in a loop at the clip's rate (no `--out-fps`), once the filled cut has passed every gate and its GIF and WebP are written it cuts the clip's frames a second time with `--fill-held off` and keeps that cut beside it as `cycle.source/` (`cycle_source` in the report), so `video-cycle-align` aligns from `cycle.source/` without needing the clip's frames (carry `cycle.source/` when aligning elsewhere; only where it is missing does `video-cycle-align` cut again from the clip's frames). A cut asked for above its clip's rate (`--out-fps 60` on a 24 fps clip; `video-cycle-align --out-fps` for an aligned set) is made of frames between, never frames shown again ([loop repair](loop-repair.md) section 7).

**The fundamental period: recorded, never cut on the pixels' word.** A motion that repeats every
P frames repeats every 2P as well, and 2P can be the better repeat: a clip drawn on twos (a new
drawing every other frame) whose cycle is an odd number of frames shows each cycle half a drawing
off the one before, so the profile dips deeper two cycles on than one, and the minimum taken above
is two cycles. Played alone that loop is clean; resampled to the length of a set whose other loops
hold one cycle ([loop repair](loop-repair.md) section 4) it walks at twice their speed.

The engine does not cut it shorter. Half a gait cycle on, the legs are back in place with near and
far swapped; where the two legs are drawn alike (one colour of trousers, white fur) that one step
and a true cycle half a drawing late are **the same picture**. So
`video-loop` cuts the period it always cut, and only **records** what a half or a third of it shows
(`cycle.fundamental`, `sprite_gen/video/period.py`).

**A cut under the gait floor is one step: the clip is asked for two, and the cut is named a half step
where it gives none.** A walk or run loops on an even number of steps — two, one cycle; a loop of one
step plays the same leg leading every time round. The gait floor (`LoopProfile.min_seconds`: walk 0.6 s,
run 0.35 s) is the duration under which a period is one step, and the half-period guard reads it in
whole frames, rounded, to choose among candidates: a run cut 8 frames long at 24 fps (0.33 s) is taken.
Such a periodic cut (`--cycle auto` or `periodic`) whose steps nothing counted — no `cycle.steps`: not
the clip's crossings, `--steps` or the held side's two lengths — is one step.

Under `--anchor motion-auto` it is cut two lengths long where the clip says it holds two
(`loop._two_lengths`). One step on, the legs are back in place with near and far swapped, and where the
two are drawn alike (one colour of trousers) the silhouette repeats; the body's turn, the shading across
the torso and the folds of the clothes come back only two steps on. So each length of [2L − 1, 2L + 1]
(inside an explicit `--min-len`/`--max-len`) is cut as `--steps 1` cuts it, and about each cut's wrap
(two frames either side of its first, `TWO_LENGTHS_AROUND`) the frames as filmed are read two lengths on
over one length on, the same frames (`two_lengths_on`). The nearest at most **0.85**
(`period.STEP_RATIO_MAX`, the step screen's bound for the same ratio, which the screen reads over the
whole clip, where a run that changes its pace does not repeat) is taken where the seam gate and the seam
pop gate pass it as they will the loop; `cycle.steps` is `{"count": 2, "by": "two-lengths", "first_cut",
"window"}` and `cycle.two_lengths` records `first_cut`, `tried` (each length's cut: `near`, `one`,
`ratio`, or why it was not read), `cut` and `taken`. The frames are read as filmed, not on the search's
distances: the analysis canvas moves every frame by the drift it reads, one vertical slope over the clip,
and a slope tilted by frames that open higher moves frames two steps apart further than one step apart
where the body runs in place, so two lengths on read no nearer there. A drift the clip does walk only
makes two lengths on read farther: it keeps a cut one step, never doubles one.
The cut so chosen then goes to the cut's witness like any other (`loop._witnessed`, docs/loop-repair.md
section 3, "The step count").

A cut the clip gives no two — two lengths on no nearer, one length on the same picture, no window to
cut, a gate that would not pass it — and a cut under any other anchor are kept as cut, recorded in
`cycle.half_step` (`rule`, `state`, `seconds`, `gait_floor` in seconds and frames, `why` the steps were
not counted, `two_steps`: twice the cut and whether the clip holds it, `two_lengths`: why the clip gave
none) and named in a warning line (`loop.half_step`, `HALF_STEP_RULE`). `--steps 1` cuts it two lengths
long.

**The size is held before the search or cut** (`--size-hold auto`, the default). A walk or run clip filmed from its first frame only often grows or shrinks as it plays, so the frame one cycle after the first is not the first's size and the loop pops at the wrap. Under `--size-hold auto`, a walk or run cut automatically with `--anchor motion-auto` (before the cycle search) or cut by hand with `--cycle fixed` under any anchor (before the cut is read, over the whole clip) is held at its first frame's size. When a clip's height changes by 1 % or more over the clip, read one cycle on, frames are scaled back to the first frame's size about their feet. Where the size is held and the feet climb or sink by 1 % of the first frame's height or more over the clip, frames are also shifted so their feet stand on the first frame's row. This stops a receding walk's jump at the wrap from moving into place: the motion anchor's fine search corrects a climb within 28 rows over the cut but leaves the cut uncorrected when feet climb further than that, and the body anchor moves frames sideways only.

The cut's seam and step count are measured on the held frames. A fixed cut is held only where the cut itself shows the change, comparing each frame of the cut with the frame one cycle of the cut's length later, or, where the clip ends before that frame, with the frame one cycle earlier, and feet are moved only where the cut shows them move. Where the cut does not show the change, it is cut as filmed, and the report says why. The report records `size_hold` with `padding_ltrb`, records `size_hold.feet` when size is held, and also records `size_hold.cut_frames` on a held fixed cut. Fixed cuts with `--anchor motion` record the shifted target boxes in `size_hold.anchor_regions`. Automatic searches under `--anchor body`, `feet`, or `none`, `--cycle pinned`, and cuts of states that are not a walk or run are not held. `video-loop-repair` restores a held fixed cut from its source frames by holding them again by those moves (a report without them, from 3.1.0, is not restored).

Passing `--size-hold off` on a fixed cut keeps the filmed frames pixel for pixel and records `size_hold: {"applied": false, "why": "--size-hold off"}`. Under `--anchor motion-auto`, `--size-hold off` searches the filmed frames first, but if the first search finds no cycle, the gait fallback still scales back a size change of 3 % or more with feet left where filmed and searches again.

**A lead-in is left out of the search** (walk and run, `--cycle auto` or `periodic`). A video
model may reframe a small subject in a clip's first frames: the body grows (or shrinks) by a third
or more in under half a second, then walks at its new size. What it finds, and what it refuses, is said in the clip's own frame numbers:
every `start` and `context_pair_range` in the report's `cycle`, refused candidates too, so a cut
taken again from them (`--cycle fixed --start`) is the frames they name. A cut the caller names (`fixed`, `pinned`) is the caller's frames, lead-in or not.

Body turn, between lead-in and gates in the cut search, is in [video-pipeline-body-turn-detail.md](video-pipeline-body-turn-detail.md).

Gates, all fail loud: no period (profile flat, below the recorded `periodicity_min`), loop seam ratio above `--seam-max` (2.0), GIF/WebP reopened and checked (frame count, `loop=0`, transparent corners, no RGB under alpha 0 in the WebP). On every walk or run loop that plays round, the step gate reads cells between drawings and refuses the loop when its largest step that is not a pixel's jitter, divided by the mean of the other steps, exceeds `STEP_RATIO_MAX` (2.5); a step is a pixel's jitter when aligning its drawing with the previous drawing takes at most `STEP_JITTER_PX` (1.5) pixels of the frames as filmed, measured by coverage so colour has no effect, and the step with that move taken back is within 2.5 of the mean. A fixed cut of a walk or run reads clip foot crossings to judge the cut, refusing an odd step count that would swap legs at the wrap. Both checks are lifted by `--seam-max` past 2.5; see `docs/loop-repair.md` section 3, "The step gate". Every walk or run loop gated by its seam ratio (not a pinned clip) is also refused when the top of its silhouette (the head, or a part held above it) jumps into the loop's first frame more than `--seam-pop-max` times its median step (default 10; `jolt.seam_pop.pop`, read on the loop as it plays); a top that cannot be read is not refused (`seam_pop_gate` says `unreadable`). `--seam-max` does not lift this gate; `--seam-pop-max off` turns it off, leaving a warning line as before; see `docs/loop-repair.md` section 3, "The seam pop gate".

See [loop repair](loop-repair.md).

**Held drawings: recorded on every loop.** A video model may film a walk at 12 drawings a second
inside a 24 fps clip, each drawing shown for two frames ("on twos", or three: "on threes"). Nothing is refused here: played at its own rate a held loop is ordinary
limited animation. It matters when `video-cycle-align` stretches it ([loop repair](loop-repair.md)
section 4, "Held drawings").

**Every cut's feet: recorded on every walk.** `video-loop` reads every cut of the cut's length the
clip holds (after any lead-in), each as the loop it would make, on the keyed frames of every walk or
run it cuts, and records it as `clip_feet` in `strip.json` and its report: `length`, `cuts`,
`same_foot` (how many step the same foot twice), `alternate`, `unread`, `seam_in_step` (cuts whose
seam falls inside a step, counted apart), and `same_foot_at` (the first clip frame of each that
does). This is recorded whatever the view; `video-cycle-align` reads it only where the view reads
the feet (back and back_diagonal; [loop repair](loop-repair.md) section 4, "Same foot twice").
