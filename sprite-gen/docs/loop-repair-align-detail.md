# Cycle alignment detail — suspects, length, beat, same foot, screen jumps

> Detail for [loop-repair.md](loop-repair.md). Open for suspect/beat/same-foot/screen report fields and exact warnings. Summary: [loop-repair.md](loop-repair.md) section 4.

## 4. One cycle for a direction set — `video-cycle-align`, `video-set --align-cycles auto`

Each direction of a walk is filmed on its own and comes out its own length (one Lite set:
16, 19, 21, 25 and 27 frames). A game that turns a character mid-stride wants every direction the
same number of frames, starting on the same step.

```bash
sprite-gen video-cycle-align --loop-dir set/front-walk/loop --loop-dir set/side-walk/loop \
  --loop-dir set/back-walk/loop [--view front --view side@right --view back] [--start-foot right] \
  [--between auto|rife|nearest] [--length N] [--cycles back-walk=2] [--multi-cycle fail|warn] \
  [--foot side-walk=left] [--state walk] [--between-cache DIR] [--same-foot warn|refuse] \
  [--report set/walk.cycle-align.json]
```

- **A loop whose steps are counted is one cycle.** A cut two steps long — taken so a held part
  closes (section 3, "The held side") or cut again on a count (`video-loop --steps`, "The step
  screen") — says `steps: 2` in `strip.json`. It returns half way, at its second step, and that
  return is no second cycle: the suspect it makes is recorded with `status: "steps"` (its `steps`,
  its `candidates`) and does not stop the set, and the loop is resampled to the set's length like
  every other. A `--cycles` count given for it is still the last word: `--cycles <loop>=2` takes one
  half out of it (one step — its `steps` is dropped from `strip.json`), `=1` aligns it as it is.
- **A loop that may be one step is stopped too.** Nothing in the loop shows it — its next step is not
  in it — so the screen is the one `video-loop --anchor motion-auto` ran over the whole clip
  (section 3, "The step screen"). The alignment reads it from the cut's report beside the loop
  (`align.cut_report`: a `sprite-gen-video-loop-report`, passed, in the loop's directory or the one
  above it — a `video-set` item keeps it there — whose strip is the loop's and whose cut is the one
  `strip.json` records in `cycle_drawings`). A loop whose cut was suspected, and whose steps nobody
  counted, is a suspect the same way (`one_step`: `length`, `lag`, `seconds`, `ratio`, `depth`,
  `pairs`, `coverage`, `leg_peaks`, `why`, `report`): stopped under `--multi-cycle fail`, aligned and
  named in the warnings under `warn` (`plays one step where the rest play two, if it is one`). The
  alignment cannot settle it — the next step is not in the loop: count its steps, and if it is one,
  cut it again with `video-loop … --steps 1` (the arguments are in its report) and align the set
  anew; if it is two, `--cycles <loop>=1` aligns it as it is. A loop with no report beside it is not
  screened this way.
  In `video-set`, a walk whose cut its cut witness held is left out of the alignment
  (`cycle-unwitnessed`) before it is screened, and where its step screen suspects one step, its
  warning gives the same advice (cut it again with `video-loop --steps 1` if it is one).
  `video-cycle-align` run on its own reads the cut report beside each loop through
  `align.held_cut(loop_dir, meta_path, meta)` (using `align.cut_report` in the loop's directory or
  the directory above it, matching the strip metadata). When nothing witnessed the cut whole cycles
  (`local_cycle.unwitnessed`, reason `cycle-unwitnessed`) or a loop with two strip steps was cut two
  cycles long (`local_cycle.four_steps`, reason `cycle-four-steps`), `held` records `{reason,
  report}`. Under `--multi-cycle fail` (the default), the command stops before anything is rewritten,
  adding "and nothing witnessed some of the cuts whole cycles". A loop counted two steps whose cut is
  held receives no `steps` status and its return half way is not read as its second step; `settle`
  offers `--cycles <loop>=1` to align it as one cycle and `--cycles <loop>=2` to take one cycle out
  of two, and a held loop that may be one step is cut again with `video-loop ... --steps 1`. Under
  `--multi-cycle warn`, it is aligned and warned that "at the set's length it plays half or twice as
  fast as the rest, if it is not one cycle" where no return was found, bringing standalone alignment
  into agreement with `video-set` instead of aligning held loops as one cycle without a word.
- **Two cycles in one loop are stopped, and counted by whoever looks**: one length for the set is
  one beat only if every loop holds one cycle. A loop that holds two strides, resampled to the
  set's length, walks twice as fast as the rest, arms and legs alike — and pixels cannot tell it
  from a loop of one stride whose two steps look alike ([video pipeline](video-pipeline.md)
  section 4, "The fundamental period"). So before anything is resampled each loop is screened as a
  ring (`align.cycle_screen`, the rule `video-loop` records by, `period.verdict`): a half or a
  third of it that repeats and is no shorter than the state's gait floor makes the loop a
  **suspect** — whatever its pose, which is recorded as evidence. A run set stops nearly every
  time. The state is the one `video-loop` writes in
  `strip.json` (`state`); `--state` gives it for loops cut before.
  - A set with a suspect is **stopped before anything is rewritten** (`--multi-cycle fail`, the
    default): the message and the report name each loop, where it returns (frames and seconds),
    the evidence (`pose`, `steps`), the arguments that settle it, and the command to run once
    they are counted (`command`: the same alignment with `--cycles <loop>=<1|2>` for each, to
    fill in). With no vision call to ask, the agent looks at the loop's frames and gives the count. The report is written with
    `applied: false`, `refused: "cycle-suspects"` and `suspects` (per loop: `dir`, `name`,
    `length`, `status`, `candidates`, `settle`); `align.CycleSuspects` carries the same list.
  - **`--cycles <loop>=k`** is the count that comes back (repeatable; `<loop>` is the
    `--loop-dir`, its strip's name, its directory's name, or for a `video-set` item's `loop`
    directory the item's name). `1`: it holds one cycle, aligned as it is. `2` or `3`: one cycle is
    taken out of the loop as filmed (`cycle.source/`) — round(L/k) frames, from the start whose
    frame one cycle on is the most like it, read as a ring (`align.take_cycle`) — and that is what
    is resampled; the loop row records `cycles_given` and `cycle_taken` (`from`, `start`,
    `length`, `exact`, `repeat_over_step`, `seam_ratio`). `video-loop` is not run again, and a
    later alignment reads the same filmed frames. A count given where the screen found nothing at
    1/k is still honoured, with a warning.
  - Nothing else changes how many cycles a loop holds: without `--cycles` every loop is resampled
    from all its filmed frames.
  - `--multi-cycle warn` aligns a suspect set as it is, a warning per suspect.
  - Who counts: a person looking at the loop, or a vision call asked how often each foot lands.
    A loop counted once is not remembered — the next alignment needs the same `--cycles`.

- **Length**: the median of the set's own lengths (`--length` overrides). The median is the
  length that needs the fewest made frames across the set; a loop already that long is not
  resampled — every frame is its own, and only the ghost screen (below) may give one way.
- **Resample, offset 0**: frame k of a loop of L frames resampled to L* is the source at time
  k·L/L*, cyclic. A time within 0.03 of a source frame takes that frame as filmed; only a time
  between two frames is made, by RIFE at that fraction (section 1). An offset of half a frame,
  which would remake every frame, is not offered (section 2).
- **Between two source frames** (`--between`): `auto` (default) makes the frame with RIFE,
  measures it (below) and keeps it unless it has a fault, where the nearer source frame is taken
  instead and named (the other one beside it where the nearer is a filmed ghost, below); under `auto`
  a frame given way is kept on the loop's beat (the next bullets), so the nearer source frame is no
  longer always what is taken; `rife` keeps every made frame and names the faulty ones; `nearest` takes
  the nearer source frame every time (the other where the nearer is a filmed ghost), so nothing is made
  and no RIFE is needed, and the motion keeps the filmed frames at up to half a frame off their time
  (a loop stretched longer shows a frame twice, which the GIF and WebP hold as one frame of twice the
  delay). Under `nearest` the beat is recorded and not warned. `video-set` passes `--align-between`.
  `auto` runs RIFE for every frame between two source frames, as `rife` does, and needs it installed the
  same way.
- **The beat, read on every aligned loop**: the cycle's source frames (`cycle.source/`, as aligned)
  are read where the feet are: the lowest `LEG_PATH_BAND` = 0.10 of the box every frame's figure fits
  in (union of solid pixels, alpha 128 and up). Each 8 x 8 px block (`BLOCK`) holding a part of the
  figure there (a quarter of its pixels solid in this frame or the next) is looked for in the next
  frame within 12 px (`SEARCH`), with a small bias toward no shift so a flat block does not wander;
  the step from frame i to i + 1 is the blocks' mean shift length, in % of the box's height. A block
  that matches nowhere (mean |RGBA| difference over `MATCH_BAD` = 40 of 255) changed shape, a sole
  turning, and counts its residual (scaled to px) instead. Read at a scale where the first frame's
  figure ends at most 410 px down (`READ_HEIGHT`): a cut's frames are drawn about twice a strip's
  size, so a block and the search reach the same part of the figure as on a strip. A cape or tail
  held still over the band adds no shift, where a brightness difference would add its whole change.
  Summed from frame 0 the steps give each source frame a place M(i) on the path, and the cycle its
  length P = M(n). A frame made at fraction t between source frames i and i + 1 stands at
  M(i) + t (M(i + 1) - M(i)). A cycle of n source frames resampled to L frames asks frame k for the
  time k n / L (offset 0); standing there it would be at e_k = M(k n / L). beat = P / L. For every
  gap k to k + 1 (the last to the first): jolt_k = ((p_(k+1) - p_k) mod P - (e_(k+1) - e_k) mod P) /
  beat, in beats, where p_k is where frame k actually stands. It measures how much more (or less) the
  legs move from frame k to k + 1 than the even resample would move them. `BEAT_JOLT` = 0.25 beat: a
  jolt of 0.25 or more (absolute) is a broken beat, a skip into a frame and a halt out of it (or the
  other way). Why 0.25: an aligned frame may then move the legs into it or out of it by up to a quarter
  of a beat more than its own time would, so two even gaps beside it stay within 5 to 3 of each other.
  For example, a cut drawn on threes resampled so a frame falls half way between two drawings leaves
  the nearer source frame as the next drawing, two thirds of a beat early, a jolt of 0.67. Recorded on
  every aligned loop as `cycle_align.beat` in `strip.json` and in the report row's `beat`, as frames of
  the turned loop: `jolt` (largest, 3 decimals), `gap` ([k, k + 1] where it is), `over` (every gap at
  `BEAT_JOLT` or more), `jolts` (every gap's), `limit` (0.25), `band` (0.1), and `path`. `path` is
  `read`; or `on-time` where every frame stands at its own time (jolt 0, the legs not read at all, no
  cost); or `unread` (with `why`) where the legs do not move on the band (a path of no length has no
  beat; the frames given way are then left as before). Only what the alignment moved off its time
  counts: the cut's own rhythm does not, so drawings held two or three frames or one step quicker than
  the next give every jolt 0 when every frame is at its own time. Under `--between nearest` the beat is
  recorded, not warned, and under `rife` every made frame is at its own time.
- **A frame given way, kept on the beat** (`--between auto`): a loop whose frames given way keep the
  beat, and a loop with no frame given way, is delivered byte for byte as before (strip, GIF, WebP,
  every cycle frame; only its `beat` record and, where its `--view` is back or back_diagonal, its
  `same_foot` record are new). Otherwise the loop is kept on the beat in this order:
  - 1. The loop as before (every frame with a fault given way to the nearer source frame, or to the
    other frame beside its time where the nearer is a filmed ghost) is read for its beat. Where no
    gap jolts `BEAT_JOLT` = 0.25 beat or more, it is delivered as before, byte for byte (strip, GIF,
    WebP, every cycle frame; gaining the `beat` record and, where its `--view` is back or
    back_diagonal, the `same_foot` record).
  - 2. Otherwise the frames given way are taken in runs of neighbouring frames (a run across the last
    frame and the first is one run). Each frame of a run has these choices: the nearer source frame as
    before; or the same two source frames made again at another fraction from `align.RETIME_T` = 0.15,
    0.20, ... 0.85 (step 0.05; the frame's own fraction is not made again), tried nearest its own
    fraction first, kept only where the frame made has no fault (the same readings and `faults()` as
    every made frame) and stands within `BEAT_JOLT` = 0.25 beat of its own time on the leg path
    (fractions further off are not made at all). Over the run, the engine takes the choice that keeps
    every gap from the frame before the run to the frame after it under `BEAT_JOLT`: the fewest
    frames made again, then those nearest their own fractions. Why the run and not each frame: two
    frames side by side each made again nearest its own fraction can each stand within `BEAT_JOLT` of
    its time and still jolt the gap between them past it. For example, one frame made again an eighth
    of a beat late (+0.125) and the next a fifth early (-0.2) jolt the gap between them -0.325, over
    the limit; the first made at another clean fraction instead (-0.175) keeps every gap under it.
    So the gaps are judged with the same definition over the choice, and the whole loop's beat is
    read again after it.
  - 3. A run no such choice keeps has its jolt spread over the frames beside it (`align._widen`,
    widths `align.WIDEN` = 2, then 3, frames on each side). The frames beside it must all stand at
    their own time and not be given way. The run takes, of the same choices (the nearer source frame
    however far off its time, or a fraction made again), the one whose largest jolt is least: inside
    the run, and the jolt from the frame width + 1 away on each side shared evenly over the width
    frames between. Each frame beside the run is moved off its own time by its share (a third and a
    sixth of the run's offset at width 2), to the time nearest its own where the leg path puts that
    place, and made there by RIFE (or taken where that time falls within 0.03 of a source frame). It
    is refused where that least jolt is `BEAT_JOLT` = 0.25 beat or more, a frame beside it would be a
    filmed ghost or is made with a fault, or the loop it leaves still jolts `BEAT_JOLT` or more
    anywhere between the two frames held. Why two or three frames and not one: moving one frame each
    side halves the jolt at best and moves that frame far toward the hard pair, where RIFE often loses
    its outline; two or three share it in smaller steps. For example, a frame whose pair breaks at
    every fraction within `BEAT_JOLT`, the nearer source frame half a beat late: two frames each side
    moved a third and a sixth of a beat late: every gap jolts a sixth of a beat. Recorded as
    `beat.widened`: each `run`, its `width`, and the frames `moved` (`at`, `off` in beats, and the
    source frame or the pair and fraction it now comes from). A moved frame's `smear` row is
    `method: "moved"` with `moved` (its new source or pair and fraction, its off, the new frame's
    measures); it counts in `made_at` when made.
  - 4. A run no choice keeps stays on the nearer source frame and is named: `beat.named` lists it
    (frames of the turned loop). Under `--between auto`, where the loop's beat still has gaps at
    `BEAT_JOLT` or more after the alignment kept what it could, `retake` carries the reason
    `broken-beat` (details `broken_beat`: `jolt`, `gap`, `over`, `named` for the frames that kept
    the nearer source frame, `remedy` "recut-or-retake"; limit `beat_jolt`); under `--between nearest`
    a broken beat is recorded in `beat` but is no reason (that choice takes the nearer frame on
    purpose). Each reason has one warning line, which replaces the earlier separate beat and same-foot
    lines: "<loop>: cut it again or film this direction again (broken-beat): its beat breaks, the legs
    jolt ...", giving the largest jolt, between which frames, every gap over, the frames that took
    the nearer source frame, and the remedy (another cut may land its times on frames RIFE can make;
    a new take may not need them made). The report's `retake` list carries these loops like the others;
    so a loop drawn every frame whose replaced frames break the beat is now named (`broken-beat`),
    where before only held loops and kept filmed ghosts were.
  Report fields: a frame made again has `smear` `method: "retimed"` (beside `rife` kept and
  `nearest` given way), keeps its first frame's measures and `faults` (why it was given way), and
  gains `retimed`: `t` (the fraction it was made at), `from_t` (its own), `off` (how far off its
  time, beats), the new frame's every measure, `faults: []`, `look`. Every frame given way in a loop
  whose beat broke gains `retime`: `between` (its pair of source frames), `tried` (each fraction made
  again, its `off`, its `faults`), `off_nearest` (the nearer source frame's off its time). It counts
  in `made_at` and `made_by_rife`, not `nearest_at` or `replaced`; the report's new `retimed` counts
  such frames over the set. `beat.retimed` lists them per loop. A warning line for it says RIFE's
  frame at its own fraction had these faults, "so the same two source frames were made again at <t>,
  the legs <off> of a beat off its time, where the nearer source frame broke the beat
  (--between auto)".
- **Same foot twice: named, refused when asked** (`--same-foot warn|refuse`): read only where the feet
  stand side by side and the stepping foot is drawn higher: `STEP_VIEWS` = back, back_diagonal (any
  facing). Seen from behind, the picture's left foot is the character's own left. Other views are a
  named gap (`read: false` with `why`): front is not read because the foot stepping toward the viewer
  is drawn lower, so the higher half is not the lifted foot (the same rule the engine's `strike_foot`
  uses), and a front walk whose feet cross one line reads the same half lifting twice when it
  alternates; side and front_diagonal are not read because the feet overlap one in front of the other,
  so a half is not a foot. It is also not read where only one half steps or neither does. Readings
  considered and not used: splitting the feet frame by frame at the middle of each frame's own foot
  band (a tail or a skirt over the band counts as a foot), lift against the loop's lowest row (a body
  that bobs reads its planted foot as lifted), and counting stride or reach peaks (the count is not
  steady from one view to another). The feet split at the middle of the solid columns of the box's
  lowest `FOOT_ROWS` = 0.03 over the loop. For each frame and half, its lift is how far the half's
  lowest solid row ends above the frame's own lowest row, as a fraction of the box's height. A step is
  a run of `LIFT_CELLS` = 2 or more frames (round the ring) lifted `LIFT_MIN` = 0.010 (1 %) or more. Two
  runs of one half are two steps only where its lift comes down to `DOWN_MAX` = 0.006 (0.6 %) or under
  between them (a foot that only dips is one step). Read only where both halves step; the steps in ring
  order by their highest frame; same foot twice where two neighbours on the ring (the last and the
  first among them) are one half. `video-cycle-align` reads it on every aligned loop whose `--view` is
  back or back_diagonal: report row and `cycle_align.same_foot` record `read`, `order` (for example
  "RRL", picture halves L and R), `steps` (each: `half`, `frames`, `peak`, `lift`), `twice` (pairs of
  neighbouring steps of one foot, by their highest frames), and `clip`. `video-loop` reads every cut of
  the cut's length the clip holds (after any lead-in), each as the loop it would make, on the keyed
  frames of every walk or run it cuts, and records it as `clip_feet` in `strip.json` and its report:
  `length`, `cuts`, `same_foot` (how many step the same foot twice), `alternate`, `unread`,
  `seam_in_step`, and `same_foot_at` (the first clip frame of each that does). A cut whose seam falls
  inside a step, one half lifted at both its last and its first frame, is counted apart, neither as
  alternating nor as stepping the same foot twice, and is not in `same_foot_at`; looped, it joins two
  lifts across its seam into one, so where the take lifts one foot twice it hides the second lift in a
  seam that jumps mid-step and reads as alternating; `same_foot`, `alternate` and `unread` count the
  other cuts. Recorded whatever the view; the alignment reads it where its view reads the feet. Under
  the default `--same-foot warn`, the warning says: "<loop>: film this direction again (same-foot):
  steps the same foot twice in a row: its own right foot lifts at frames a and b, no step of the other
  foot between (RRL round the loop ...); the alignment does not change the steps a take shows" (with
  "cut it again (same-foot)" where the remedy is recut, and "cut it again or film this direction
  again (same-foot)" where it is recut-or-retake) and then, from `clip`: every cut of its clip N frames
  long that reads steps so (S of C; J more with their seam inside a step, which hides the second lift
  in the seam): the take steps that foot twice every cycle, so cutting it again does not help, film this
  direction again (the part after the semicolon only when J is not 0); or: m of n cuts alternate, a cut
  elsewhere in the clip may alternate; or: the clip's cuts were not read (cut before video-loop recorded
  clip_feet), so whether another cut alternates is not known. Under `--same-foot refuse`, such a loop
  stops the set before anything is rewritten; the message names each
  loop as above plus "Stopped before anything was rewritten (--same-foot refuse)", and the report is
  written with `applied: false`, `refused: "same-foot"`, and `same_foot` (each loop's dir, name and
  reading). The default does not refuse because the app does not know this refusal yet and will turn it
  on with its retake rule. The report's `same_foot` key names the mode.
- **A take that jumps: named** (`cadence.screen_steps`, `cadence.screen_record`): for each step of the
  cut's own frames (`cycle.source/`, step `i` from frame `i` to `i + 1`, the last step from the last
  frame to the first, which is the cut's seam), `cadence.screen_steps(frames)` reads the mean absolute
  luminance difference over white (0 to 255) of the box every frame's figure fits in (`whole`) and of its
  lowest `cadence.SCREEN_ROWS` = 0.30 (`legs`; a strip cell's lowest 125 of its 406 px), read at
  `READ_HEIGHT` 410 px. Why: the beat reads only the leg path where the feet go (the lowest 10 % of the
  box); two drawings filmed a pose apart (legs wide apart in one, crossed in the next, the tail up) move
  the feet little and change the picture much, so the beat passes them, while the screen sees them. Jump
  rule (`cadence.screen_record`): a step is a jump when, over the box or on its leg rows, it is at least
  `cadence.SCREEN_JUMP` = 2.0 times the cycle's typical step and at least `cadence.SCREEN_ALONE` = 1.3
  times every other step of the cycle. The typical step is the upper quartile of the cycle's steps: on
  ones every step is a drawing change, on twos or threes most steps change nothing and the upper quartile
  is a drawing change. A cycle whose drawing changes are all alike names none; so does a cycle with two
  steps alike however large (neither is 1.3 times the other). Read where: on the cut's own frames, not on
  the aligned frames: an aligned frame spans two or three of the cut's frames, which spreads a jump over
  the drawing changes beside it and hides it. Read on every aligned loop, whatever its view and whatever
  `--between`. Record: each loop row and `strip.json` `cycle_align` gain `screen`: `whole` and `legs`
  (every step), `typical` (per region), `jumps` (each: `step` [i, i + 1] as frames of `cycle.source/`,
  `seam` true for the last step, `whole` and `legs` each [change, times the typical step, times the next
  largest step], `at` the gaps [k, k + 1] of the aligned (turned) loop that show it), and `limits`
  (`jump`, `alone`, `rows`). Reasons in `retake`: a jump inside the cut gives the reason `filmed-jump`
  (details `filmed_jump`: `steps`, `at`, `whole`, `legs`, `remedy` "recut-or-retake"): the take jumps
  between two poses there, and the alignment does not change the poses a take shows; where the clip films
  another cycle without the jump, a cut of the same clip from there removes it, and where it does not, a
  new take does. A jump at the seam gives `seam-jump` (details `seam_jump`, same keys, `remedy`
  "recut-or-retake"): another cut of the clip may close on a pose it holds; a new take may not need the
  cut to close there. Limits `screen_jump`, `screen_alone`, `screen_rows`. Order of reasons now:
  `held-drawings`, `filmed-ghost`, `filmed-jump`, `seam-jump`, `broken-beat`, `same-foot`. Warning lines:
  "<loop>: cut it again or film this direction again (filmed-jump): the take jumps between two of its
  frames, from frame 30 to 31 of cycle.source/ the picture changes 22 of 255 over the figure's box and 36
  on its legs, 2.10 and 2.50 times the cut's typical step and 1.50 and 1.80 times any other step (the
  loop's frames 13 to 14); the alignment does not change the poses a take shows. Where the clip films
  another cycle without the jump, a cut there fixes it; where it does not, a new take does". Seam:
  "<loop>: cut it again or film this direction again (seam-jump): the cut's seam jumps, from frame ... ;
  another cut of the clip may close on a pose it holds, a new take may not need the cut to close there".
  Python callers: `cadence.screen_steps`, `cadence.screen_record`, `cadence.SCREEN_ROWS` (0.30),
  `cadence.SCREEN_JUMP` (2.0), `cadence.SCREEN_ALONE` (1.3), `align.RETAKE_JUMP_REASON` ("filmed-jump"),
  `align.RETAKE_SEAM_REASON` ("seam-jump"), `align.retake(..., beat=None, feet=None, screen=None)`.

Made-frame faults (`cycle_align.smear` rows) continue in [loop-repair-faults-detail.md](loop-repair-faults-detail.md).
