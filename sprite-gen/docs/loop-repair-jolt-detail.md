# Jolt, seam pop and held side detail

> Detail for [loop-repair.md](loop-repair.md). Open for the 46-take evidence, seam-pop gate order, or held-side candidate rules. Summary: [loop-repair.md](loop-repair.md) section 3.

## 3. The jolt index — reported on every walk, a gate only when asked

A loop whose steps change unevenly jolts even when no single step is a jump. Every walk or run
loop's report carries `jolt`, measured on the loop as it will play (after section 2's repair):

| Field | What |
|---|---|
| `index` | the **jolt index**: for every step, how far its coverage change strays from the mean of its two neighbours' changes; the mean of that over the median step. 0 for even steps; alternating big and small steps read high |
| `hair_index` | the same inside the hair box |
| `step_max_over_median` | the largest step over the median (what section 2 repairs) |
| `head.x`, `head.y` | the head's place frame by frame in % of the body's height over the loop: x (sideways) the coverage centroid of the top fifth, y (up and down) the body's top line. Each: `step_max_pct` (largest move in one frame), `step_median_pct`, `max_over_median`, `range_pct`, `worst_into_frame` |
| `reference`, `warnings` | the reference bounds (jolt index **0.43**, head sideways step **0.75** % of the body height) and what exceeds them, in words |
| `seam_pop` | the top band's jump into the loop's first frame over the loop's median step ("The seam pop" below); a pop over `--seam-pop-max` refuses the loop, the gate's word in `seam_pop_gate` ("The seam pop gate" below). |
| `gate`, `gated`, `over`, `passed` | the bounds the caller passed, whether they were enforced, what exceeded them |
| `measured` | `after the jump repair` or `as filmed` |

**By default nothing fails on the jolt.** A loop beyond a reference bound is kept, its report
lists the reason under `warnings`, and `video-loop` prints a
`video-loop: warning: … (reference bound; the loop is kept …)` line on stderr. The aim is fewer
refilms — section 2 repairs what it can without a new clip — and the reference bounds rest on
too few judged takes to refilm on (below). The seam pop is the exception: it is a gate by default
("The seam pop gate" below).

**A gate only when asked.** `--jolt-max` and/or `--head-step-max` turn the bound passed into a
gate on the repaired loop: beyond it the loop fails with
`video-loop: loop jolts — … regenerate the clip`, which a caller that buys a new clip can match.
Only the bounds passed are checked. With `--repair off` the loop is cut and reported as filmed,
never gated. A frame the head cannot be tracked in is named rather than read as smooth.

### Where the reference bounds come from — 46 takes, 2026-10-03

Eight-direction SD set, five generated views, Pro and Lite, four filming rounds (46 loops cut by
`video-loop --anchor motion-auto`), measured on the strip cells before and after section 2's
repair. Eleven of them were judged by the maintainer: nine kept for the final sets, two
refused for how they move — a Lite side walk whose every step alternated (its sibling take was
"completely natural"), and a Lite back-diagonal walk whose head "jumps".

| After the repair | min | p25 | median | p75 | p90 | max | the 9 kept reach | the 2 refused |
|---|---|---|---|---|---|---|---|---|
| jolt index | 0.055 | 0.178 | 0.212 | 0.243 | 0.260 | 0.414 | 0.414 (Pro back diagonal) | 0.237 (side), 0.196 (back diagonal) |
| head sideways step, % | 0.18 | 0.43 | 0.68 | 0.83 | 1.07 | 1.71 | 0.68 | 0.27 (side), **0.82** (back diagonal) |
| head top-line step, % | 0.49 | 0.98 | 1.24 | 1.71 | 2.47 | 3.17 | 2.42 (Lite back view) | 0.75, 1.71 |

Before the repair the jolt index's median was 0.258 (max 0.456) and the head sideways step's
0.70 % (max 2.88 %): the repair lowers both.

Read:

- **The head's sideways step is the only measure that separates the judged takes**: every kept
  take stays at or under 0.68 %, the back-diagonal take refused for its head moves 0.82 %. The
  reference 0.75 sits between them.
- **The jolt index does not separate them.** The refused side walk (0.237) sits inside the kept
  range, and a kept Pro back-diagonal walk reads 0.414 here — 0.4225 on the full-size cut frames
  `video-loop` itself reads (section 5). Any bound under that would flag a kept take, so the
  reference (0.43) sits at the kept takes' edge and flags nothing in this set. An alternating jolt
  like that side walk's is a known miss of this index.
- **The top line is reported, not bounded**: a walk seen from behind bobs more (the kept Lite
  back view reaches 2.42 %), so one bound would flag kept back views or pass the refused one Only its
  step into the first frame is weighed, against the loop's own steps (below).
- **Why no gate by default**: at the reference bounds, 18 of the 46 takes exceed one — 16 of 30
  Lite, 2 of 16 Pro, none of the nine kept. Lite's head sways about three times as far as Pro's,
  so as a default gate it would refilm about every other Lite walk: the opposite of the aim, on
  the strength of two refusals. The bounds stay a reference until more takes are judged.

### The seam pop — a part held above the head, swinging on its own beat

A staff, a flag or a raised spear can sway on a beat of its own, slower than the steps. A cut one
step long then ends with it somewhere else: the body closes at the wrap and the held part jumps.
The seam ratio does not see it — it is an area measure, and a thin rod moved many times its usual
step changes few pixels — and the head's sideways bound above sees it only when the jump is large
in absolute terms. What sees it is the top band of `head.x`/`head.y`: on a body holding something
higher than its head, that band is the tip of what it holds.

Every walk and run loop's `jolt` carries `seam_pop` (`repair.seam_pop`), measured on the loop as it
plays:

| Field | What |
|---|---|
| `x`, `y` | per axis of the top band: `wrap_pct` (its step from the last frame into the first, % of the body height), `step_median_pct` (the loop's median step), `wrap_over_median` (the wrap over the median, the median a pixel at least: a step under a pixel is the tracker's rounding) and `wrap_is_largest` |
| `pop` | the larger `wrap_over_median` of the axes whose largest step is the wrap; 0 when neither's is |
| `reference`, `pops` | the bound (**10**, `repair.SEAM_POP_REFERENCE`) and whether `pop` exceeds it |

- **Only the wrap, and only when it is the largest step.** The question is whether the cut closes,
  not whether the top moves: a walk seen from behind bobs, and hair redrawn every frame jumps
  inside the loop as much as at the wrap — for either the wrap is ordinary, and `pop` stays 0.
- **`--anchor motion-auto` chooses again.** The search measures the same thing on the frames it
  chooses from (moved by the analysis translation, `loop.wrap_pop_on`), for its first choice only.
  If that pops, every candidate is measured, and among those that do not pop it takes the scores
  within the usual 15 % of the best and the smallest pop (`cycle.seam_pop`: `first_choice`,
  `applied`, `measured`, `unread`, `chosen`). A first choice that does not pop is kept, and nothing past it
  is measured, so a loop without such a part is cut exactly as before. If every candidate read pops,
  the first choice is kept (`why`), and the gate then reads it as every motion-auto cut is read before
  it is cut ("The seam pop gate" below). Once the first choice pops, the held
  part is read below its top too, and the cut may come out two steps long ("The held side" below).
- **A cut whose top cannot be read is not one that closes.** A frame with nothing in the top band
  (a tip flung far above the rest in one frame) leaves the cut without a jump to read: it is
  recorded `skipped` (why) in place of `pop` — `first_choice.skipped`, or on a candidate row
  `seam_pop: null` with `seam_pop_skipped` — and counted under `unread`, apart from `measured`.
  It is never chosen on; a first choice that cannot be read is kept, nothing past it is measured,
  and `jolt.warnings` says the head could not be tracked.
- **A pop over the bound fails the loop:** a walk or run loop whose pop is over the bound is refused
  ("The seam pop gate" below). When the gate refuses, the pop is not also printed as a warning line
  and is not in `jolt.warnings`: the refusal says it. With the gate off, a pop over 10 is the warning
  line `video-loop: warning: the top of the silhouette jumps into the loop's first frame up or down …
  (over 10x): a part held above the head swings on its own beat and does not close at this cut` in
  `jolt.warnings`, as before. A sideways jump into frame 0 that the head bound already names is not
  said twice. A fixed or `--cycle periodic` cut is not chosen again, and the gate refuses it.
- **The bound** sits between walks holding a staff that swings on its own beat and walks without
  one, both on the cut as it plays and on the source frames the cut is chosen from. The synthetic
  walker of `tests/video/test_loop_prop_seam.py` — steps every 24 frames, a staff above its head swaying every 61 — reads 12 to 18 at the cuts the area
  measure alone chose, and 0 at the cuts chosen again.
- **What it does not see**: a held part that never reaches the top band (a spear held level, a
  sword at the hip). The lower end of a staff whose top closes while the shaft still swings about the
  hand is read by the held side below, behind this pop.

### The seam pop gate

The seam pop gate refuses any walk or run loop whose seam pop exceeds `--seam-pop-max BOUND|off` (default 10, the existing constant `repair.SEAM_POP_REFERENCE`). The metric `jolt.seam_pop` measures how far the top band of the silhouette (the head, or a part held above it such as a staff, a flag, or a raised spear) jumps from the loop's last frame into its first, over the loop's median step (`pop`), read on the loop as it plays, after jump repair. A pop exactly at the bound passes. The gate applies to every walk or run loop whose cut is gated by its seam ratio, whatever chose the cut (`--cycle fixed`, a periodic search, `--anchor motion-auto`) and whether or not the repair ran (`--repair off` included). When the gate refuses, the failure line is `video-loop: loop seam pop <pop> exceeds <bound> (<kind> length <L> frames from <start>): the top of the silhouette jumps into the loop's first frame up or down <percent> % of the body height, <ratio>x its median step — the loop does not close at its top; cut it where it does, or regenerate the clip`. It names the pop, the bound, the cut (kind, length, first frame) and, in words, how far and how many times its median step the top jumps, up or down and/or sideways: each axis whose largest step is the wrap and whose wrap is over the bound. The pop is not also printed as a warning line and is omitted from `jolt.warnings`.

The report gains `seam_pop_gate` on every walk or run loop, printed in the CLI summary and retained in failed reports:

| Field | What |
|---|---|
| `verdict` | `passed`, `refused`, `unreadable`, `off`, or `not-applicable` |
| `max` | The bound, or `null` when off |
| `pop` | The pop read, or `null` when unreadable |
| `why` | Explains why the top band could not be read for `unreadable`, or `a pinned cut is gated by its pin` for `not-applicable` |

- **Check order:** The seam pop gate is checked after the seam gate and the step gate. A cut those refuse is refused by them, with the same line as before.
- **Unreadable top band:** A loop whose top band cannot be read (a frame with nothing in the top band, for example `a loop frame has no head to track`) is not refused: `seam_pop_gate.verdict` is `unreadable` with `why`, and the existing warning line that the head could not be tracked is still printed. It is never passed quietly.
- **Pinned clips:** A pinned clip (`--cycle pinned`) is not gated by it: its gate is its pin, as for the seam ratio. Its verdict is `not-applicable`, with `why` set to `a pinned cut is gated by its pin`.
- **Disabling and `--seam-max`:** `--seam-pop-max off` turns the gate off: the pop is reported, and a pop over 10 is the warning line `video-loop: warning: the top of the silhouette jumps into the loop's first frame up or down … (over 10x): a part held above the head swings on its own beat and does not close at this cut` as before. The flag `--seam-max` does not lift this gate. A `--seam-max` past 2.5 lifts the step gate and the fixed cut's step count refusal because those read the same distance the seam ratio reads; the seam pop reads the place of the top band, a measure in the family of `--jolt-max` and `--head-step-max`.
- **Pre-cut checks under `--anchor motion-auto`:** Before a cut is taken, candidate cuts are read as the gate reads the loop, their frames corrected as the cut will be (`loop.corrected_cut`, one correction a cut for the seam and the pop: `loop.CutOnCells`) and checked for wrap jump (`repair.seam_pop_of`), short of jump repair. First, the search cut, after the top band has chosen again where it popped, is read; where the gate would refuse it, the next candidate in search order (equivalent cuts earliest first, then the rest best first) is read, taking the first of up to four cuts (`local_cycle.SEAM_TRIES`) the gate does not refuse. Where the gate would refuse all four, the first choice stays and the gate refuses it on the loop. This is recorded in `cycle.seam_pop_gate` (`max`, `tried`, `applied`, `why`). Second, among cuts of two steps chosen by foot crossings, cuts passing the seam gate are read for pop; the first of four cuts passing both gates is taken, adding `pop`, `pop_gate`, and `pop_skipped` to `step_count.seam_gate.tried` and `step_count.search`. Every motion-auto run corrects the search cut once before cutting it.
- **Byte for byte identity and synthetic results:** With the gate off, or wherever the gate passes, the gate changes no cut and no file: loop files are byte for byte what the previous engine gives, save an `--anchor motion-auto` cut taken in place of a first choice the gate would have refused before the cut. In synthetic tests on a standing rod walk, a fixed cut whose tip drops 11 px reads a pop of 11.0 and is refused, while a 9 px drop reads 9.0 and passes. Under `--anchor motion-auto`, the pop read before the cut equals the loop's own reading (6.0 drawn a frame each, 5.0 on twos), allowing a bound of 3 to drop that cut for the next candidate with pop 0.0.

### The held side — a staff that closes at the top and swings below the hand

A staff turns about the hand as the arm that holds it swings: once a cycle, two steps. One step on
it is back in the same place at the top band, moving the other way. Where the legs are drawn alike
the search reads that step as the cycle (the legs are back in place, near and far swapped), and a
cut one step long taken there closes the top — `seam_pop` reads nothing — while the shaft under the
hand swings back at the wrap. No cut one step long closes such a staff; a cut two steps long — the
cycle — does.

Nothing that reads the whole silhouette sees it on its own. On a walk without a held part the
silhouette's outer edges are hair, an arm or a foot, and a local jump at the wrap — read per tile,
per row edge, on thin parts only, or as a repeat one cycle on against two — reads as high on some
walks without a staff as on a staff that does not close. So the held side is read **only behind
the seam pop**: on a search whose first choice popped at the top, where the top band has found that
something is held, and on which side of the body.

`repair.held_edge`, on the frames the search chooses from (moved by the analysis translation,
`loop.HeldEdge`):

| Step | What |
|---|---|
| side | the side of the body's centre the top band sits on, for the popping first choice (`repair.held_side`) |
| edge | per row of the silhouette, its outermost column on that side (`repair.side_edges`) |
| per row | a loop closes where its last frame is the clip's frame before its first, and its first the clip's frame after its last: those two places, and the steps into and out of each against the clip's own steps there (a part back in its place but moving the other way swings back at the wrap), their mean over the row's median step inside the loop — a floor of 0.5 % of the body height, a pixel at least |
| `seam` | the 80th percentile over the rows; the held side `closes` under **1.2** (`repair.HELD_EDGE_REFERENCE`) |

A cut with fewer than two clip frames on either side has nothing to read its wrap against: it is
`skipped` (why), counted under `unread`, and never chosen.

`--anchor motion-auto`, once its first choice pops (`cycle.seam_pop.held_edge`: `side`, `reference`,
`measured`, `unread`, `doubled`, `chosen`, and `two_step` when it looked there):

1. Among the candidates whose top does not pop, those whose held side closes: the scores within the
   usual 15 % of the best, then the smallest held seam (`doubled: false`). A candidate row carries
   `held_edge` (`null` with `held_edge_skipped` where it could not be read).
2. If no candidate closes it: **windows twice a candidate's length** (every length 2L − 1 to 2L + 1
   for a candidate length L, at every start the clip holds). The candidate was one step; such a
   window is two — **one cycle** — of a repeat the search confirmed, not itself seen repeating: a
   three-second clip cannot show a window that long twice. One whose held side closes and whose top
   does not pop (a top that cannot be read is not taken) is cut, the smallest held seam first
   (`doubled: true`). The report says what it is: `cycle.steps` is `{"count": 2, "by": "held-edge",
   "step_lengths": [...]}` — the candidate lengths it is two of, each one step — `cycle.period_local`
   is its own length (it is screened as the one cycle it is), `cycle.coverage` says how much of a
   second cycle the clip holds past it ("The step screen" below), `cycle.seam_pop.chosen.steps` is 2
   and `strip.json` says `steps: 2`, which the set alignment reads (section 4). `two_step` records
   the lengths tried and how many were `measured`, `unread`, `top_pops` and `closing`. An explicit
   `--max-len` is the caller's ceiling on the cut and stays one: a window two lengths long over it is
   not read (`two_step_capped`: `max_len`, `lengths_over`), and where every such length is over it,
   nothing two lengths long is read at all. The state's default window is no ceiling here: without
   `--max-len` every length is read.
3. If no window one or two lengths long closes it, the top band's choice stands (as above),
   `held_edge.chosen` records its seam, and `jolt.warnings` and stderr gain
   `video-loop: warning: the held part does not close at the wrap on the right side of the
   silhouette, below its top: 5.50x its rows' median step (over 1.2); no window one or two lengths
   long closes it — it swings on a beat of its own`. Where `--max-len` kept windows two lengths long
   from being read, the line ends `no window one length long closes it, and windows two lengths long
   (47-49 frames) are over --max-len 25, so they were not read` instead; where the steps were counted
   (`--steps`, below), `no window of the counted length closes it`. A side that could not be read is
   said as well.

A first choice whose top does not pop reads nothing here: a walk without a part held above its head
is cut, written and warned about exactly as before.

The bound sits between cuts that close a held staff and cuts where it swings back at the wrap. The
synthetic walker of `tests/video/test_loop_prop_seam_held.py` — legs back every 24 frames, a staff
turning about the hand every 48 — reads 2.0 to 5.2 at every cut one step long whose top closes and
0 at the window two steps long taken; with the staff swinging every step instead it reads 0 to 0.5,
and the cut stays one step long. Below a staff on a beat neither one step nor two closes (every 37
frames) every cut one step long whose top closes reads 4.25 or more and no window two steps long
closes: the top band's cut stands, and it is warned about.

- **What it does not see**: a held part on the other side of the body from the top band (the top
  band names the side), and a held part whose cut needs more than two steps. A window two steps long
  needs the clip to hold it with two frames either side: a three-second clip of 30-frame steps has
  few starts for one. A one-step cut without a held part above the head is the step screen's
  (below). `--cycle fixed` cuts any window ([loop review](loop-review.md)); a two-step cut made that
  way carries no `steps`, and the set alignment asks for its count.

