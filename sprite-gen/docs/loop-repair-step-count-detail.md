# Step count detail — crossings, cycles witness, cut witness, step gate and screen

> Detail for [loop-repair.md](loop-repair.md) section 3: counting steps, crossings marking cycles,
> choosing/witnessing the cut, step gate/screen. Exact readings, `why` strings, records, gate
> lines, and walker outcomes: detail files at the end.

### The step count — two steps, read off the clip's crossings

A walk cycle is two steps: the left foot forward once and the right once. Seen from the side or a
diagonal, left foot forward and right foot forward are nearly the same silhouette, so a cut chosen by
shape match at the wrap can be one step (one foot goes forward) or three (the wrap puts the nearer foot
back: a stomp in place), and a walk whose cycle the search window cannot hold, or whose tail repeats on
its own beat, is cut one step long or not at all. Pixels cannot count the steps. The feet can: each
step they pass each other once, a **crossing**, and a cut covering two crossings, joined at the wrap
where the walk itself goes on, is one cycle (`crossings.py`). `--anchor motion-auto` reads the
crossings of the frames it searched and records them (`cycle.step_count`), whatever it cuts:

| Field | What |
|---|---|
| `mode` | `gap`: feet apart (widest gap `legs.FEET_APART`, ≥⅕ frames); `sign`: foot-band lean says which foot is nearer |
| `crossings` | where feet pass (`read_from` after lead-in); a pair bounds a crossing middle not shown |
| `unconfirmed` | frames no reading confirms (cut-off feet-together run, before first side, ending change) |
| `step_range` | median crossing interval; a step must lie within √2 either way |
| `readable`, `alternation` | ≥3 crossings; sign mode lean correlation a step on ≤ **−0.7** (`crossings.ALTERNATION_MAX`) |
| `cut`, `search` | cut taken / search's cut (or why none): `verdict`, `code`, `k`, `phase`, `ring` |
| `cycles` | `asked`, `interval`, `overlap`, `half`, `one`, `two`, `slack`, `cue`, `bob`, `order`, `cycles`, `unwitnessed`, `why`; absent unasked |
| `stands`, `run_limit` | gap mode feet-together runs over `run_limit` (√2× median whole run); only where one |
| `chosen_by`, `declined` | `search`/`two steps`/`searched_again`; best unclosed two-step cut (`cut`, `phase`, `gated`, `seam`) |

**Counting a cut.** Only crossings the clip shows whole count. A cut s/L plays s…s+L−1 then s again
where the clip plays s+L; the wrap joins frames never filmed side by side, so nothing across it counts
as a step. Every step played, both sides of the wrap, lies in the step range (stall, stand, stomp
fail: `step-long`, `step-short`, `stand`, `head-stall`, `tail-stall`); phase (crossings so far plus
how far into the step) advances k steps over the cut, and the wrap joins two points of a step that far
apart, within [1/√2 − 1, √2 − 1] of a step (`seam`). What the clip does not show — a bounded
crossing's middle, an open step's other end — is tried across its bound, verdict the one every value
gives (`bounds`, `open-count`). A **two** is k = 2 that way with the loop as played showing exactly two
crossings (`ring`); **refuted** is k steps each seen (`one step`, `three steps`); anything else is
**uncertain**, never taken as two. `phase` is how far the wrap is from joining the same point of the
walk, in frames, worst over the bounds.

**Crossings that mark cycles.** In gap mode a crossing is read where the feet meet on screen, one
interval taken as one step. That is wrong where the feet do not meet at every pass: the far foot hidden
behind the near one (behind, on a diagonal), or a foot stepping toward/away from the camera passing
apart (front diagonal, front). There the feet meet once a cycle, and counting intervals as steps makes
a loop twice the cycle, playing at half speed beside the rest of a set. Before any cut is judged,
`local_cycle.read_cycles(reading, distances, view=None, cue=None, cue_step=None, signals=None)` asks
whether crossings mark cycles. Asked only in gap mode, on a readable reading, and only where a pass can
hide (`reading.overlap` > `crossings.HIDE_SHARE`, 0.5: feet together over half the interval at a pass)
or `--view front|back|side|front_diagonal|back_diagonal` is given and is not `side`. A side clip, or a
no-view clip, with brief passes is not asked: from the side the legs a step on are one silhouette, as
near as a cycle on, and the picture cannot tell. `repeat_at(distances, span)` is the mean distance of
every frame to the one a lag on, over the mean frame-to-frame step, nearer whole lag about `span`
(none where the clip holds under half a lag past it), read at half/one/two intervals (`half`, `one`,
`two`). The picture passes where `one < half` and `one <= two + CYCLE_SLACK` (0.5 of the mean step).

Passing is not enough: legs drawn alike look the same a step on as a cycle on, and a foot cue turning
half an interval on proves nothing — a screen-fixed light shades the feet by how far apart they are
drawn, whichever leg leads, and a cue that merely moves says nothing about which leg leads. Cycles are
marked only where a witness that reads no leg says the interval holds two steps, in this order:

1. **Foot cue refuses** (view only): `cue_word` on `legs.shade_cue`/`legs.depth_cue`; range under
   `CUE_FLOOR` (0.5) of its step: `"alike"`; correlation one interval on ≤ `CUE_SWAPPED` (−0.2):
   `"steps"`, `cycles` false, no warning. Never `"cycles"`.
2. **Body's bob witnesses:** one line (top line or first solid row) rising/falling twice an interval
   on screen and over feet, same line both — body rises once a step, so two rises are two steps.
   `bob_word` (line less flow, `off_flow`): range ≥ `BOB_FLOOR` (0.005 height) and `BOB_ROWS` (2),
   `half` ≥ `BOB_TWICE` (0.28), `quarter` ≤ −0.28, lowest row never the frame's last, rise the body's
   own (`own_beat`: ≥ `BOB_OWN` 0.3 left against lowest row, a band a zoom would move ≥ `BAND_FLOOR`
   1 px, middle rows rising whole `ratio` ≥ `BOB_RIGID` 1.0 or bands still with ≥ `BOB_SCALE` 0.6
   left). Shake and zoom do not witness.
3. **Foot order witnesses** (below): nearer foot changing sides twice an interval.

Picture passes, nothing witnesses: `cycles` false, `unwitnessed` true, crossings stay on steps, and
warnings (`jolt.warnings`, from `local_cycle.step_verdict`) gain "the clip one interval on is the same
picture, as a walk whose feet meet once a cycle draws it, but nothing that reads no leg witnesses it
(<the bob's why>): its crossings are counted as steps, as from the side" — where feet do meet once a
cycle, each counted step in s/L is a cycle (`cycle-unwitnessed`). Picture fails: `cycles` false,
crossings mark steps, no `cue`/`bob` recorded. Cycles marked: reading holds two steps an interval
(`Reading.mark_cycles`: `per` 2, `step` halved, `step_range` halved), a one-interval cut is two steps
taken as such (`steps: {count: 2, by: crossings}`). Same reading for the search's cut, a fixed cut
(`fixed_count`), and the loop as it plays (`ring_steps`, told the clip's `cycles` — a loop alone is too
short to read two intervals on); `video-set` passes each item's view.

**The order the feet are drawn in.** `legs.feet_order(frame)` gives `ground`, `height`, and where
feet are `apart` (foot band `legs.FOOT_BAND` 0.08 of height, widest empty run ≥ `legs.FEET_APART`
0.02) `depth` (rows lower the right foot is drawn), `left`/`right` contacts, `sway`. Front/back/
diagonal, the nearer foot is drawn lower and changes sides once a step, twice a cycle; changes over an
interval or cut say how many steps it holds. The view label is not trusted — the clip must show its two
sides are its two legs. Frames touching no column anything ever stands on are left out first
(`_off_ground`, tail tips; fewer frames, never more). Gates: apart ≥20% (`FEET_APART_SHARE`); depth
swing ≥ `ORDER_ROWS` (2) and `legs.REACH_MIN` (0.015); lower side at ≥⅛ swing; no sliding contact
across a change; ground travel < `ORDER_TRAVEL` (0.8); sway < `ORDER_SWAY` (0.5) of tilt
(`ORDER_REACH` 0.75); then ≥3 changes, rate within `ORDER_SLACK` (0.2) of 2/4/1, spacing ≤2× mean:
`"two steps"`/`"four steps"`/`"one step"` or null. Not read from the side; screen pass order not read.
After cue and body, order `"two steps"` over the interval marks cycles (`cycles.order`); unwitnessed
`why` adds its reason. Diagonal feet passing on screen are not witnessed; a tail over the foot columns
is held only by slide/travel/sway. Exact gates: cycles-witness detail.

**Choosing the cut.** Steps unreadable: search's cut kept, then cut-witnessed. Search's cut a two
within **1.5** frames of phase (`PHASE_TOLERANCE`): kept as searched. Otherwise among two-step cuts
(any start/length, explicit `--min-len`/`--max-len` only — not state window, half-clip, or gait
ceiling), in-phase cuts are read at the wrap (flow, `repair.seam_pop`, `ratio`); passing cuts (top
calm, `ratio` ≤ **2.0**, seam frames < **3.0** `FLOW_LIMIT`, worse within **0.5** `SEAM_FLOW_BAND` of
smoothest) taken nearest the clip's own way on (`closure`), else ranked in-phase/calm/flow/seam/
smoothest (`observed-two-steps-v1`, `review_recommended`). First of four (`SEAM_TRIES`) passing seam
and pop gates pre-cut (`loop.seam_on_cells`) is taken; each try is a whole correction. Own-beat part
closing on no two-step cut: first cut, still two steps, overlapped wrap where the gate would refuse,
seam gate decides; repeat rule not asked (`step_count.repeat`). A non-refuted search cut whose seam
passes yields only to a closing two-step cut, else kept with `declined` naming the best two-step cut —
never trade a passing loop for a refused one; gate-refused or count-refuted search cuts yield. No
two-step cut: search's cut unless refuted, then re-search refusing refuted windows (listed, refuted
last). Two-step cut: `cycle.steps {"count": 2, "by": "crossings"}`, strip `steps: 2`; screen suspicion
then only `pixel_suspect`. `--steps` given: crossings not asked. Exact ranking: cut-and-gates detail.

**The cut's witness.** In `--anchor motion-auto` (walk/run, `--cycle auto`/`periodic`), after
`loop._by_steps` chooses the cut and before any frame is cut, `loop._witnessed` holds s/L to the body's
word (`local_cycle.body_word`) however chosen — search's cut, two steps by crossings, crossings read or not. Not for `--steps`, a
fixed cut, `--anchor none`, or non-walk/run. Needed because alike legs loop as well on one step as two;
crossings off feet sliding down screen through their step, or off a shadow on a moving picture, count
half/quarter steps; a shadow can leave no feet to read and hand out a one-step cut unnamed. It never
resizes a cut; unwitnessed cuts are kept as chosen and named, never handed out as a cycle unnamed.

`local_cycle.cut_word(signals, length, order=None, declined=None)` reads one body line in both places
(`local_cycle.CUT_LINES` screen/feet): screen line less flow (`bob_word(signals, L)`) and line over feet
(`feet=True`, `local_cycle.over_feet`: less lowest solid `reach` or opaque `sole` row, whichever leaves less).
Screen alone, a head rising twice in a step reads as two steps; feet alone, the feet's heights by turns
read as the body's — one place only is not witnessed (swaying picture hides it on screen; leaning
further on its feet can hide it over feet a frame longer). Read on L, L/2, 2L (`local_cycle._cut_lines`), first it
rises/falls twice on, same line both places: `"two steps"` on L, `"four steps"` on L/2, `"one step"` on
2L, else null. Body saying neither two nor four: foot order read on the cut (none from side or without
a top line) — two/four stands it with `by: ["order"]`, else lines' word stands and order's reason joins
the why. Order counts changes, not closure (a cut ⅙ short still reads two), so on a `declined` search
cut it cannot stand the refused length: `order.says` null, `order.read` keeps its word, cut held
unwitnessed; body's word unchanged. Return shape/`mark` (standing cut whose lowest row beats more than
the line: recorded, holds nothing)/records: cut-witness detail.

Two/four steps stand (`cycle.cut_witness {cut: [s, L], ...}`). Four steps still strips as `steps: 2`,
which align reads as one cycle, so `local_cycle.four_steps(cycle)` leaves it out of `video-set` alignment
(`left_out ["cycle-four-steps"]`, `FOUR_STEPS`), loop as cut, warning "its body rises and falls, or its
foot drawn nearer changes sides, four times in its cut (cycle-four-steps)". Anything else is held: kept
as chosen, `held: "unwitnessed"`, warning `cycle-unwitnessed` (`held_verdict` via `step_verdict`),
`unwitnessed(cycle)` true, left out of alignment; warning says it may hold half a cycle or two, adding
`video-loop --steps 1` where the screen suspects one step. Already held by the step count:
`{cut, held: "step count"}`. `"one step"` is held, never recut two lengths long — that comes only from
the earlier picture read (`loop._two_lengths`, video-pipeline.md), and one rise in the cut may be alike
legs' half cycle or a limp/legless bounce's whole cycle. Standalone `video-cycle-align` reads the cut
report (`align.held_cut`): held loops named under `held`, `--multi-cycle fail` stops before rewriting
("and nothing witnessed some of the cuts whole cycles"), `warn` aligns with a warning as `video-set`
does; `--cycles <loop>=1` settles a held one-cycle loop.

**What crossings cannot see**: a hold the step range absorbs (13-frame step held to 17), a still
feet-together run as long as a pass, a wobble reaching the reading's sides at a step's beat; a narrow
step opening feet just past threshold reads at threshold. Side/no-view brief passes are not asked about
cycles — a front diagonal passing apart is then cut two cycles, so give `--view`. Feet meeting once a
cycle without a body line rising twice an interval of the body's own on screen and over feet — held
still, carried whole, picture moved/zoomed with body, no band a zoom would move, band moving where
middle rows do not tell (arms past sides, flat-colour middle), one place only (head twice a step, tail
taking the top line), run feet leaving ground with body, feet at frame's last row, part over head on
its own beat — crossings stay on steps: two cycles long, warned, left out of alignment. Indistinguishable: zoom on the beat with every band drawn against it and plain middle rows reads as body's own
(measured bands within 0.78 px of rising whole); body bobbing twice a step on its own legs reads as two
steps an interval of one — the witness rests on one rise a step. Limp, legless bounce once a cut, and
carried-whole walks are held and named even when whole cycles. Four-legged gaits: one foot band
(`legs.strike_signals`).

### The step gate and fixed cuts

Every walk/run loop playing round (not single-play), after the seam gate: read between drawings
(`repair.flow_drawings`; twos/threes step nothing then 2–3 steps frame-by-frame). Each drawing's first
cell on seam-gate features (`loop._small_features`), steps drawing-to-drawing and last-to-first across
the wrap; largest over mean of others ≤ `STEP_RATIO_MAX` (2.5) (`loop.drawing_steps`). Over 2.5 is
exempt as a pixel's jitter (`loop.step_jitter`) where the least-coverage-difference aligning move
(`stop.register`, alpha only) is ≤ `STEP_JITTER_PX` (1.5) filmed pixels (strip `scale` cell pixels
each, ≥1 cell pixel allowed) and the moved-back step is within 2.5. Gate holds the largest non-jitter
step. Failure, jump-repair reason insertions, and `step_gate` record (`read`, `drawings`, `hold`,
`mean_step`, `largest_ratio/from/into`, `wrap_ratio`, `max`, `jitter`, `lifted`, `kept`; `skipped`
under 3 drawings): cut-and-gates detail; measurements: walkers detail.

`--cycle fixed --start S --length L` (walk/run) reads crossings (`crossings.read`, `Reading.judge`;
`cycle.step_count`, `chosen_by: caller`). Odd steps (one, three) swap legs at the wrap and fail
("loop step count refutes the fixed cut … cut it again two steps long"); four is not refused; the cycles
reading applies (`fixed_count`), so one interval marking cycles counts two. No `steps` field, strip
unchanged. Gate bound is max(2.5, `--seam-max`); `--seam-max` past 2.5 lifts step and fixed-count
refusals to warnings (`step_gate.kept/lifted`, `step_count.lifted` with `seam_max`) — `--seam-max 1000`
forced delivery passes with those lines. Seam failure lines naming an own-beat part replace the
regenerate tail and name the overlapped wrap's outcome (not made/RIFE absent/refused/made); every
wrap/steps/count refusal records `seam_refusal`. Exact lines/records: cut-and-gates detail.

### The step screen — a slow walk cut one step long

Walk window 0.5–1.6 s, ≤half the clip; a slower alike-leg cycle repeats at one step and is cut
there (arms jump, set plays one step). Readable steps: count settles it. Else motion-auto screens the
cut over the whole clip (`cycle.step_screen`): `lag` near twice the cut (≥4 pairs), `ratio` distance
at `lag` over at one cut, `depth`, `coverage`, `leg_peaks` (record only); `suspect` where `depth` ≥
0.15 and `ratio` ≤ **0.85** (`STEP_RATIO_MAX`). True cycle ratio ~1.0+, step better at two cuts.
**Nothing is cut on it** (23.5-frame cycle cut at 24 repeats better at 47) — it names the cut, count
by footfalls eye/vision; outputs unchanged but `step_screen` recorded; twice past clip: `lag` null.
Under gait floor: cut two lengths where the clip holds them at the doubled wrap.

`--steps 1|2` (with motion-auto) returns the count in the cut taken without it. `1`: recut two lengths,
window [2L−1, 2L+1] (not half-clip bounded, inside explicit `--min-len`/`--max-len`), searched as any
window, equivalent cut whose wrap the clip plays (`choice: "closure"`); too short to see it repeat,
cut anyway (`counted-window-v1`, `unseen`); `cycle.steps {count: 2, by: "given", given: 1, first_cut,
window}` (+`counted_window` where explicit bounds clip it); gait-floor two-lengths records
`by: "two-lengths"`, no `given`. `2`: kept, `{count: 2, by: "given", given: 2}`. Either way strip
`steps: 2`, report `cycle.coverage` (n−L)/L; coverage under **0.25** (`loop.COVERAGE_MIN`) warns, not
refuses. Explicit `--min-len`/`--max-len` is the window as given on every length-setting path (first
search, two-lengths, count, gait fallback, one-shot; one place `loop.CutWindow`); any cut outside it,
even fixed/pinned, fails (`CutWindow.hold`); count and window with no length in common fail naming the
disagreement, partial overlap is read. Screen blind spots: arms alike too (`ratio` 1), twice past the
clip, non-motion-auto paths, set loops without their cut report. Exact lines/records: cut-and-gates
detail; synthetic outcomes: walkers detail.

## Detail Files

- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-step-count-cycles-witness-detail.md` — exact bob reading (`off_flow`, `twice_an_interval`, `own_beat`, `body_depth`, `legs.body_signals`), `why` strings, foot cue, foot-order gates, and `cycles`/`cue`/`bob`/`body`/`depth`/`order` record shapes. Open with `muse.read` when a witness verdict or field is disputed.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-step-count-cut-and-gates-detail.md` — exact two-step cut ranking/gates, step-gate and fixed-cut lines/records, seam-refusal records, step screen, `--steps`, and explicit-window rules. Open with `muse.read` when a cut choice, gate line, or window refusal is disputed.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-step-count-cut-witness-detail.md` — `cut_word` return shape, `mark`, held-on-one-step warning, report/summary `cut_witness` records. Open with `muse.read` when a held/four-step record is disputed.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-step-count-walkers-detail.md` — synthetic-walker outcomes (`test_walk_steps.py`, `test_one_step_cut.py`): witnesses, step-gate measurements, screen/`--steps`. Open with `muse.read` before changing a threshold or bound.
