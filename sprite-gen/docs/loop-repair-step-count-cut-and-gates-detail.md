# Choosing the cut, step gate, and step screen detail

> Detail for [loop-repair-step-count-detail.md](loop-repair-step-count-detail.md). Open for the exact
> two-step cut ranking and gates, the step gate and fixed-cut lines and records, and the step
> screen / --steps / explicit-window rules. Synthetic measurements are in the walkers detail;
> thresholds in brief are in the main step-count detail.

**Choosing the cut.**

- The clip does not show its steps (no feet seen, a legless body, a lean that does not turn over, under
  three crossings): the search's cut is kept as the search cut it, and then held to the body's word like
  every other cut (the cut's witness, main detail); `cycle.step_count` and `cycle.cut_witness` are recorded.
- The search's cut is a two within **1.5** frames of phase (`crossings.PHASE_TOLERANCE`): kept, every
  image and frame as the search alone cuts it.
- Otherwise the cut is among the cuts that cover two steps — any start, any length the count allows,
  inside an explicit `--min-len`/`--max-len` but not the state's window, half the clip or the gait
  fallback's ceiling (a walk slower than the window is cut two steps long). Those in phase, if any, are
  read at the wrap: the flow off of the cut's last and first frames (section 2, "The flow reading", on
  the clip's own path and box, its frames moved as the cut will be corrected, read once:
  `repair.clip_flow_states`, `repair.ring_scores`), the top band's jump (`repair.seam_pop`, section 2) and the wrap over the cut's step (`ratio`, what the seam gate holds a loop to). The cuts in
  phase whose top does not pop, whose `ratio` is at most the seam gate's **2.0** (`--seam-max`) and whose
  two seam frames are both under **3.0** (`repair.FLOW_LIMIT`), the worse within **0.5** of the smoothest
  such cut's (`local_cycle.SEAM_FLOW_BAND`), are taken nearest the clip's own way on at the wrap
  (`closure`, as for a counted cut); where none passes, in phase first, then a calm top, then the flow
  limit, then the seam gate, then the smoothest seam (`method: observed-two-steps-v1`, `cycle.candidates`
  ranked, `review_recommended` when none passed). Of the first four (`local_cycle.SEAM_TRIES`) the first
  passing both seam and pop gates is taken, read as the gates read it before anything is cut
  (`loop.seam_on_cells`: the cut corrected as it will be, its wrap over its step on the analysis
  thumbnail; `step_count.seam_gate.tried` rows and `step_count.search` gain `pop`, `pop_gate`, and,
  where unreadable, `pop_skipped`); the search's own cut stands only where both pass it. The correction
  of one cut can leave a jump at its wrap that no reading of the clip shows. Each reading is a whole correction, six fine searches of the motion
  anchor, and the cut taken is corrected once more, so a gate that tries all four corrects five cuts;
  the search reads a row of its shifts at once, to the values one patch at a time gives ([loop
  review](loop-review.md#explicit-xy-motion-correction)). A part on a beat of its own — a tail, a staff — that closes on no cut of
  two steps leaves every one with a wrap that jumps: the first is cut, still two steps; where the gate
  would refuse its wrap, the frames beside it are made again from the clip's frames a cycle apart ([the
  overlapped wrap](loop-repair-jump-detail.md#the-overlapped-wrap--a-part-on-its-own-beat-that-no-cut-of-two-steps-closes),
  section 2), and the seam gate says whether it closes, as for any cut.
  The pixel search's repeat rule is not asked: a part off the legs' beat — a tail on its own beat —
  repeats on its own, and its seam is the flow repair's (section 2). `step_count.repeat` records the
  search's word on the cut, and a cut it would refuse, or one that passed no gate, is a warning line.
- A search's cut the count does not refute — a two out of phase, or uncertain — and whose own seam the
  gate passes (`step_count.search.seam`) gives way only to a two-step cut that closes: one of the cuts that
  passed the gates above (in phase, its top calm, its wrap within the seam gate of its step, its seam under
  the flow limit) whose seam the gate passes. Where none does, the search's cut is kept, every image as the
  search alone cuts it (`steps` written where it is a two), and `step_count.declined` names the best
  two-step cut, its phase, whether it passed the gates and its seam, with a warning line. A cut that plays
  a step a clip shows unevenly, or a part on its own beat that closes on no two steps, would otherwise
  trade a loop that passes for one the seam gate refuses. A search's cut the gate refuses as well gives way
  likewise — the two-step cut's wrap may yet be closed by the overlapped wrap (section 2) — and so does
  one the count refutes, one step or three, each seen; the seam gate says whether the loop passes.
- The clip shows its steps but no cut of two: the search's cut, unless the count refutes it — then the
  search runs again refusing what the crossings refute, and a search that finds nothing lists each
  refused window's count (`cycle.candidates[].step_count`), those the crossings refute last.

A cut taken on two steps records `cycle.steps` (`{"count": 2, "by": "crossings"}`) and `strip.json`
says `steps: 2`: `video-cycle-align` reads its return half way as the step it is (section 4). The step
screen then has its word only where the count does not: its pixel suspicion is kept as
`pixel_suspect`, `suspect` false. A count given (`--steps`) is the word on the search's cut, and the
crossings are not asked.

### The step gate: every step between drawings, and a fixed cut's count

On every walk or run loop that plays round (not a single play cut), after the seam gate passes, the strip cells are read between their drawings: a loop drawn on twos or threes shows each drawing for two or three frames (`repair.flow_drawings` finds them), so read frame by frame it steps nothing and then two or three steps at each drawing, making its largest step two or three times its mean even when playing evenly. Each drawing first cell is read on analysis features the seam gate reads (`loop._small_features`), taking the step from each drawing to the next and from the last drawing into the first across the wrap. The largest of these steps, wrap included, over the mean of the others must be at most `STEP_RATIO_MAX` (2.5) (`loop.drawing_steps`). Because a pixel of jitter can look large against a tiny mean step, a step over 2.5 is exempt from the bound when it is a pixel's jitter (`loop.step_jitter`): the move that aligns its drawing with the previous drawing while producing the least coverage difference (`stop.register`, read on alpha so colour has no effect) is at most `STEP_JITTER_PX` (1.5) pixels of the frames as filmed. Each such pixel is the strip's `scale` in cell pixels, and the allowed move is never less than one cell pixel. With that move taken back, the step must also be within 2.5 of the mean. The gate holds the largest step that is not a pixel's jitter to the bound. Past the bound, the loop fails with `video-loop: loop step ratio <ratio> exceeds 2.5 (<kind> length <L> frames from <start>, into frame <frame>, read between its <n> drawings); the loop jumps inside — regenerate the clip`. Where jump repair says why the step jumps, the line says it before ` — regenerate the clip`: `: frame <frame> lies off the walk's flow, and the jump repair's frame there was refused (<faults>), so it plays as filmed`, or `: frame <frame> lies off the walk's flow, and no group of up to 2 drawings brings it back`. The report records `step_gate` on every walk or run loop, passed or failed: `read` (`drawings`), `drawings`, `hold`, `mean_step`, `largest_ratio`, `largest_from` and `largest_into` (the cut frames from and into which the largest step that is not a pixel's jitter runs, each the first frame of its drawing), `wrap_ratio`, `max` (the bound used), `jitter` for steps over 2.5 that are a pixel's jitter (each step's `from` and `into` frames, its `ratio`, its `move` in cell pixels and `ratio_moved_back`, with the larger first), `lifted`, and `kept` when a lifted gate kept a loop over 2.5; a loop with fewer than three drawings records `skipped` instead.

`--cycle fixed --start S --length L` of a walk or run reads clip foot crossings (`crossings.read`) and judges the cut (`Reading.judge`), as `--anchor motion-auto` does for the cut it takes. The report records this as `cycle.step_count` (the reading record, `chosen_by: caller`, and `cut` with `verdict`, `code`, `k`, `phase`, `ring`). A walk loops on two steps; a cut whose crossings count an odd number of steps (one, three) swaps legs at the wrap however close frames look, failing with `video-loop: loop step count refutes the fixed cut <start>/<L> — the clip's crossings count one step, each seen where a walk loops on two, and an odd count swaps the legs at the wrap; cut it again two steps long (about <2 steps> frames)`. An even count of four steps is not refused. The fixed cut's count reads the same cycles reading (`fixed_count`, with the view), so a cut one interval long where the crossings mark cycles counts two steps and is not refused. A fixed cut gets no `steps` field and leaves its strip unchanged.

The step gate stands where the seam gate does. Its bound is the larger of 2.5 and `--seam-max`. Setting `--seam-max` past 2.5 lifts it with the seam: every step bound is then `--seam-max`, a loop whose largest step is over 2.5 is kept with the warning line `video-loop: warning: the loop's largest step between drawings is <ratio>x their mean (into frame <frame>), over 2.5: it jumps inside — kept, as --seam-max <seam-max> lifts the step gate` (and `step_gate.kept`, `step_gate.lifted: true`), and a fixed cut counted an odd number of steps is kept with `video-loop: warning: the clip's crossings count the fixed cut <start>/<L> one step, each seen: a walk loops on two steps, and an odd count swaps the legs at the wrap — kept, as --seam-max <seam-max> lifts the step gate` (and `cycle.step_count.lifted`, which records `seam_max`). A forced delivery with `--seam-max 1000` therefore passes, with these lines.

The seam gate failure line keeps its first words up to `the cycle does not close — `. Where warning lines name a part on a beat of its own (an `--anchor motion-auto` cut two steps long by clip crossings whose wrap the gate refuses while asking for an overlapped wrap, or a step count warning that no two step cut joins the walk within its phase), the rest of the line says so instead of `regenerate with a complete return to the starting pose`, for example: `video-loop: loop seam ratio <ratio> exceeds 2.0 (periodic length <L> frames from <start>); the cycle does not close — the cut covers two steps by the clip's crossings, and a part on a beat of its own (a tail, a held prop) closes on no cut of two steps: the overlapped wrap was not made (turned off (--overlap-wrap off)) — regenerate with that part moving on the walk's beat`. The middle part names what became of the overlapped wrap: not made (and why, as `wrap_overlap.skipped` says), RIFE not installed, refused (each run's reasons, as warning lines give them), or made and still not closing. Elsewhere the line keeps that ending. Every refusal by one of these three readings records `seam_refusal` in the report: `{"reading": "wrap", "ratio", "max", "reason": "own-beat" or null, "overlap_wrap": "made" | "skipped" | "rife not installed" | "refused" | null}`, `{"reading": "steps", "ratio", "max", "into", "reason": "repair-refused" | "unfixed" | null, "frames", "refused"}` (the last two where a reason was found), and `{"reading": "count", "cut", "verdict", "k", "why", "two_steps"}`.

### The step screen — a slow walk cut one step long

The walk window is 0.5 to 1.6 s, and at most half the clip: a cycle has to be seen repeating. A
slow walk can take longer than that a cycle, and then its cycle is outside the window. Where the legs are drawn alike, one step on they are back in place with near and far
swapped, so the search finds the step as the repeat and cuts it. The loop walks on one leg: its arms
— and anything they hold — jump at the wrap, a set aligned with it plays one step where the other
directions play two. The two-cycle screen looks only below the cut ("The
fundamental period", [video pipeline](video-pipeline.md) section 4), and the gait fallback's longer
window runs only when the first search finds nothing.

Where the clip shows its steps the count above settles it, and a walk slower than the window is cut two
steps long. Where it does not (the feet hidden, a lean that does not turn over),
`--anchor motion-auto` screens the cut it takes the other way, over the whole clip rather than the
window (`cycle.step_screen`, `period.step_screen`):

| Field | What |
|---|---|
| `lag` | within 3 frames of twice the cut (`searched`), the lag whose mean distance over the clip is least (at least 4 frame pairs) |
| `pairs`, `ratio` | over every frame with both lags in the clip, the distance `lag` on over the distance one cut on |
| `depth` | how far `lag` dips under the clip's lag profile from half the cut up |
| `coverage` | (n − `lag`) / `lag`: how much of a second cycle the clip holds past one of that length |
| `leg_peaks` | the step signal's peaks over the cut (`legs.step_signal`, read as a ring) — a record only, never decided by |
| `suspect`, `why` | a repeat at `lag` (`depth` at least 0.15, `periodicity_min`) that is better than at the cut (`ratio` at most **0.85**, `period.STEP_RATIO_MAX`) |

A true cycle repeats about as well a cycle on as at its own length (its drift makes the longer lag a
little worse: `ratio` 1.0 and up); a step repeats better two cut lengths on, where the arms come
back too. **Nothing is cut on it.** Pixels cannot tell a step from a cycle on a frame count that is
not whole — a cycle of 23.5 frames cut at 24 repeats better at 47, being whole there — so the screen
only names the cut, and the count comes from whoever looks at the loop (how often each foot lands:
by eye, or a vision call). Its images, `strip.json`, warnings and stderr are unchanged by it; the report's `cycle`, and the summary `video-loop` prints, gain `step_screen`. A twice-the-cut
lag past the clip (fewer than 4 pairs) is not read: `lag` null, not a suspect. A cut under the gait
floor is the exception: it is one step by its length, and the clip is asked whether it holds two about
the doubled cut's wrap, on the frames as filmed — not over the whole clip — and cut two lengths long
where it does ([video pipeline](video-pipeline.md) section 4, "A cut under the gait floor").

**`video-loop --steps 1|2`** is the count coming back, with `--anchor motion-auto`: how many steps
the cut it takes without `--steps` holds.

- **`--steps 1`**: the cut is one step, so the walk is cut again two of its lengths long. The
  window is [2L − 1, 2L + 1] for the cut's length L — not bounded by half the clip, but held inside an
  explicit `--min-len`/`--max-len` (below) — and searched as any window (a repeat seen in the clip, the top band and the held side read again, but
  no window twice that); among the equivalent cuts the one whose wrap the clip itself plays is taken
  (`choice: "closure"`: its last frame against the clip's frame before its first, and the step into
  it, over its playback step), not the earliest. A clip too short to see a window that long repeat is
  cut all the same — the count stands for the repeat — at the window whose wrap the clip plays
  (`method: "counted-window-v1"`, `unseen` saying why the search found none). `cycle.steps` is
  `{"count": 2, "by": "given", "given": 1, "first_cut": {start, length}, "window": [lo, hi]}`, with
  `counted_window` beside `window` where an explicit window left only part of [2L − 1, 2L + 1]. A cut
  under the gait floor that the clip itself gives two steps is cut the same way, one length at a time,
  and recorded `"by": "two-lengths"` without `given`.
- **`--steps 2`**: the cut is a cycle already; it is kept, and recorded `{"count": 2, "by":
  "given", "given": 2}`.

Either way `strip.json` says `steps: 2` and the report records `cycle.coverage`, (n − L) / L. A cut
two steps long whose clip holds under **0.25** of a cycle past it (`loop.COVERAGE_MIN`) is cut and
warned about, not refused: `the cut is two steps long (42 frames, one cycle) and the clip holds 0.19
of a cycle past it (under 0.25): its repeat is barely seen — the seam says whether it closes; a
longer take shows it repeat`. Whether it closes is the seam gate's word, as for any cut.

An explicit `--min-len`/`--max-len` window is the window as given: the half-clip bound holds
only for the state's default window. It is the window on every path
that sets a cut's length — the first search, a window two steps long (the held side), the count
(`--steps 1`), the gait fallback, the one-shot failover — each of which reads its window off one
place (`loop.CutWindow`) and none of which sets a bound of its own; whatever chose the cut, even
`--cycle fixed` or `pinned`, a cut outside an explicit bound fails (`CutWindow.hold`, `the cut is …
frames long (…), outside --max-len N`). A count and a window that leave no length in common are two
instructions that disagree, and neither is followed: `--steps 1` on a 21-frame step with
`--max-len 25` fails with `the cut of 21 frames from 18 is one step, so the cycle is 41-43 frames
long, and --max-len 25 leaves none of that: the count and the window disagree — drop one, or give a
window that holds the cycle` (the failed report's `cycle.steps`: `counted_window`, `window: null`,
`refused`). Where they share part of it, that part is read (`--max-len 42`: [41, 42]).

- **What it does not see**: a walk whose arms are drawn alike as well — then a step is a cycle in
  every pixel and `ratio` reads 1; a cut whose twice is past the clip; and a cut on any path but
  `--anchor motion-auto` (`--steps` needs it). A set loop whose cut's report is not beside it is not
  screened at the set stage (section 4).
