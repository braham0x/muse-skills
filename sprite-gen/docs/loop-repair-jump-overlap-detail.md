# Overlapped wrap detail — a part on its own beat

> Detail for [loop-repair.md](loop-repair.md) §2. Exact weights/refusals/torn/synthetic tables/report/cost. Summary: [jump detail](loop-repair-jump-detail.md).

## The overlapped wrap — a part on its own beat that no cut of two steps closes

A walk cut two steps long by the clip's crossings ([the step
count](loop-repair-step-count-detail.md#the-step-count--two-steps-read-off-the-clips-crossings), section 3) closes for the legs. A
part on a beat of its own — a tail swinging round every 41 frames on a walk of 26 — closes on no cut
of two steps: the cut's last frame and its first show it in two places the clip never filmed side by
side, and the seam gate refuses every one. Cutting again does not help, and the eased retime does not
reach it: where the part turns back at the wrap, the frames there read off the flow against the way,
which the retime never eases over.

The clip goes on past the cut. Its frame a cycle after one of the cut's shows the legs at the same
point of the walk, and the part where the clip carried it. `video-loop --anchor motion-auto` makes the
frames beside the wrap again between the two (`repair.overlap_wrap`), before the jump repair: the wrap
then plays a step the clip filmed, and the part goes over from the clip's way to the cut's over those
frames.

| Rule | Value | Why |
|---|---|---|
| When | `--repair auto` or `on`, and `--overlap-wrap on` (the default); a cut whose two steps the clip's crossings show (`cycle.steps.by: crossings`) and whose wrap the gate reads over `--seam-max` on its frames as corrected (`loop.wrap_on_cells`) | the legs close; what does not is a part on its own beat. A cut whose steps are not counted keeps the gate's word |
| The frames a cycle apart | the clip's frame a cycle after each of the cut's first frames (`after`), or before each of its last (`before`), one past the widest run, as far as the clip after its lead-in holds them; each moved by the analysis translation between the two — the drift the clip walks over a cycle — and corrected as its cut frame was (`loop.cycle_apart`) | placed where the cut frame is, the in-between moves the part, not the body |
| How many | four frames, then six, eight, ten and twelve (`OVERLAP_WIDTHS`), never past half the loop (`MADE_SHARE`), on the side whose frames a cycle apart differ least from the cut's over the run | the fewer made, the more of the loop is the clip's own; a longer run where a shorter one rushes the part or leaves the body no room, its weights going over in smaller steps |
| Each frame | made by RIFE between its two frames of one time — the late (the clip's frame a cycle after, or the loop's own before the wrap) and the early (the loop's own, or the clip's frame a cycle before) — at the weight of the early the search chooses (`repair.overlap_weights`), and read with RIFE's sixteen single passes for a part torn (`rife.Rife.read`, `repair.overlap_frame`); a weight of 0 or 1 shows that frame whole, no call, and a frame at one weight is made once, whatever the run | each frame at its own time, the legs where they were on both; next to the wrap near the frame that continues the clip across it |
| The weights | in play order, from 0 at the frame before the run to 1 at the frame after it, never going back, on a grid of a twentieth: of those that keep every window of the rest of the body within its own largest step over the stretch as the loop plays it and every body measure within the stretch's largest step and half a pixel, read on the line between the two frames' states, the one nearest the ease in and out x²(3 − 2x), x = p/(width + 1) at the run's p-th frame (`repair.overlap_weight`) | the part goes over in an ease in and out, held off it only in the steps where the body has no room: a window that closes all but a step still moves by what it differs a cycle apart, and a weight that moves there pushes it past its own step |

The stretch runs from the frame before the run to the frame after it, the wrap inside, and the body is
held to it as the loop plays it — the eased retime's bound, on the same torso ([ease detail](loop-repair-jump-ease-detail.md)), never on the clip's frames a cycle
apart. A made frame next to the wrap stands near the clip's frame a cycle on: the part going over
pulls the body's mass, which is the move the run is made for, reported and not held
(`drift.body_mass`); a torso the clip's frame a cycle on shows elsewhere — the clip walked on over the
cycle — would slide, and the bound holds such a frame toward the cut's own, the wrap then closing only
as far as that lets it. The run is taken only where, on the frames made:

| Read on the frames made | Refused for (`rejected_for`) |
|---|---|
| no made frame carries an interpolation fault (section 4), a part torn among them (`torn`, next section); the frames are made the weight nearest a half first, and the first with a fault ends the run, the rest of it not made (`unmade`) | `fault` |
| the seam gate's reading passes | `seam` |
| the loop, played round three times, still covers two steps: the crossings read on it, its middle turn judged `two` (`loop.ring_steps`) | `steps` |
| no body measure (`repair.drift_points`: the foot line, the torso, the ground) moves in a step more than a pixel past the largest step of the stretch as the loop plays it | `drift` |
| the part — the windows of the flow reading where the frames a cycle apart differ by a usual step or more somewhere in the run (`OVERLAP_APART`) — steps no further than it did over the stretch as the loop played it | `no gain` |
| no rush the loop did not have is read across the stretch (`repair.surges`) | `a new rush` |
| no window of the rest of the body steps further than its own largest step over the stretch as the loop plays it | `the rest faster` |
| no frame of the stretch is read further off the flow than before and at or over its limit | `off the flow` |

The first run taken ends the search; where none is, the cut is kept as filmed and the gate refuses it
as before. The jump repair after it makes nothing from, beside or again over a frame it made
(`jump_repair.overlapped`); a filmed ghost beside one gives way to the filmed frame on its other side.
A loop drawn on twos or threes is not overlapped: a frame made beside the wrap would split a drawing.

**A part torn.** A frame made between two frames a cycle apart bridges the part's whole move in one.
Where the part swings over a smaller one — a tail across a hand — RIFE's flow drags the small part apart
with it, and on art painted without a line no other reading sees it (section 4, "A part torn"). So each
frame the run makes is read with RIFE's sixteen single passes as well, and a frame they disagree on over
a part is refused (`torn`). The frame nearest a half is made first, where the part's move is bridged
furthest; the first frame refused ends the run. A clip whose part crosses another on every run is
refused the overlapped wrap and kept as filmed, for the gate to refuse: a torn hand is not delivered.
On the overlap tests' third walker — painted without a line, seen from behind, 480 × 640, its big tail swung
from 48 to −8 degrees across its hand between two frames a cycle apart — `rife-v4.6`'s frames at
weights 0.5 and 0.7 read 0.44 and 0.26, over the 0.21 that names a part torn, with no other fault;
swung 10 degrees past no hand, its frames at 0.3, 0.5 and 0.7 read 0.04 at most. `rife-v4.25`'s frame
at 0.5 drags the hand apart too and reads 1.0; at 0.7 it keeps the hand whole, its fingers their own
colour, and reads 0.12 (measured 2026-11-01). Its tail there fades over the legs, which no reading
refuses.

On the walker of `tests/video/test_loop_overlap.py` — seen from the front, 26 frames a cycle, its
tail swinging round on a beat of 41 frames, 73 frames, with the stand-in in-between (measured
2026-10-18):

| The cut 29/26 | Seam gate (2.0) | Jolt index | The loop played round |
|---|---|---|---|
| as filmed; every cut of two steps the gate was asked reads 6.0 to 6.2 | 6.23 | 0.71 | two steps |
| the jump repair alone: the flow repair takes the frame at the wrap, and the tail turns back there (turn −0.91), so the retime eases nothing | 3.17 | 0.44 | two steps |
| overlapped: four frames after the wrap refused (`a new rush`), six taken at the ease (weights 0.05, 0.2, 0.4, 0.6, 0.8, 0.95) | 1.04 | 0.30 | two steps |

The tests' second walker tells the part from the torso: a tuft of 30 px on a short tail bobs up and
down on the loop, the walker in its place, and drops at the wrap (3.41 at the gate); a cycle on, the
clip carries the tuft on its bob and 8 px aside a frame.

| The second walker | The run | Seam gate (2.0) | Torso, largest step (stretch → made) | Body's mass (stretch → made) |
|---|---|---|---|---|
| the tuft alone carried over | four frames at the ease (0.1, 0.35, 0.65, 0.9) taken, 4 calls | 3.41 → 1.53 | 0.03 → 0.05 | 0.71 → 3.95, reported |
| the whole walker also 3 px aside a cycle on (its torso slides) | every run of four to twelve held at 0.85 of the cut's own frame next to the wrap, all refused (`seam`), 15 calls | 3.41 → 3.04 to 3.15 | 0.03 → 0.05 at most | 0.71 → 1.96 to 3.91 |

The report's `wrap_overlap` carries `seam` (the reading that asked for it), `seam_max`, `widths`,
`calls` (the frames made), and each try in `tries` — `side`, `width`, `frames`, `stretch`, `part`
(`windows`, `apart`), `eased` and `off_ease` (the ease and how far the weights left it), `weights` (those
the search chose), `made` (per frame made, in play order: `frame`, its weight `t`, `proposal` with its
`torn`, `faults`, `look`) and `made_order` (the frames in the order made); where a fault ended the run,
`unmade` (the frames it did not make), `faults`, `look`, `outcome` and `rejected_for` (`fault`); where the
run was made whole, `shown` (the frames shown otherwise than as cut), `seam`, `steps`, the part's
`step_max_before` and `step_max_after`, `rest` (`windows`, `step_max_bound`, `step_max_after`, `faster`),
`drift`, `off_max`, `rushes`, `faults`, `look`, `outcome` and `rejected_for` (`no weighting keeps the
body in bound` where the search found none and nothing was made); where a run was taken, `side`,
`width`, `frames` (those shown otherwise than as cut) and `seam_after`; `interpolator`, with the binary's
calls (`binary_calls`) where RIFE was located for it; and `skipped` where none was tried (drawn on twos, a loop too short
for a run that leaves half of it filmed, the clip holds no frames a cycle from the cut's beside the wrap,
no interpolator, turned off by `--overlap-wrap off`). The summary names it; a `warning:` line names the frame that ended each run refused for
a fault ("fault (torn at frame 3, the rest not made)"). A made frame
that cross-fades two drawings inside its outline is kept and named in a `warning:` line, as for the
jump repair. Without RIFE the wrap is cut as filmed with a warning line (`why`: "RIFE not installed —
the wrap cut as filmed"), and `--repair on` refuses. Each frame made costs the binary 34 calls (the frame
as every call makes it, and its sixteen passes in colour and coverage), a frame at one weight made once,
whatever the run; a run ends at its first fault, the frames past it not made, so a wrap whose every run
is refused for a part torn costs the frames each run makes up to its first torn one, and one whose every
run is made whole and refused for something else at most forty frames, outside the jump repair's — the
first walker takes ten frames, the second four where it is taken and fifteen where its torso slides.

**Turned off.** Where RIFE runs on a CPU, those calls take minutes a frame: on two CPU cores with the
augmentation off (`rife-v4.6`, `SPRITE_GEN_RIFE_TTA=`), a frame of a 960 × 960 synthetic walker took 160 to 174 s, its
sixteen passes nearly all of it — so a wrap refused for a part torn at its first frame costs minutes a run,
and one made whole up to forty frames. A caller that stops the loop at a deadline would stop it there, and
the loop would not fail on its own seam. `video-loop --overlap-wrap off` turns the overlapped wrap off
alone: nothing is read or made for it, `wrap_overlap` says so (`skipped`: "turned off (--overlap-wrap
off)", no `tries`, `calls` 0) with the `warning:` line every skipped wrap has, and the gate refuses the cut
as filmed, the loop failing on its seam as where every run is refused. The jump repair, the eased retime and
the gate are as with it on; `--repair off` turns it off with the rest.
