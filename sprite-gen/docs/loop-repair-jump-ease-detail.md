# Eased retime detail — a part that rushes

> Detail for [loop-repair.md](loop-repair.md) §2. Exact rush/stretch/times/torso/refusals, synthetic tables and report fields. Summary: [jump detail](loop-repair-jump-detail.md).

## The eased retime — a part that rushes on its way

The flow reading names a frame that leaves the way a part is going. A part can keep its way and
still jump: a tail that runs short of the cycle — swinging on a beat of its own, as a generated
clip's tail can — rushes on at the wrap, covering in one step what it covers in eight elsewhere.
Each frame there lies near enough the line between its neighbours that the flow reading lets it
pass, or takes the frame at the wrap out and leaves the rush over two steps, half as fast and still
far faster than the steps around it. `repair.surges` reads the speed itself, and a stage after the
flow groups makes the frames either side of the rush again, at times that spread it.

**The rush.** On the flow reading's own path, windows and usual steps, on the loop as the ghost and
flow rounds left it: a run of one or two steps (`SURGE_SPAN`) whose mean step in a window is at
least **3.0** usual steps (`SURGE_LIMIT`) and **3.0** times the mean of the three steps either side
of it (`SURGE_RATIO`, `SURGE_AROUND`), and through which the part goes on the way it came — no
drawing from the run's first to its last turns back (the flow reading's `turn` at least 0; a step
that turns back is a frame flung, the flow repair's). Rushes are taken worst first by that ratio,
none sharing a step. On the synthetic walker of the tests (measured 2026-10-17):

| Loop | Largest step, usual steps | Largest run over 2 against the steps either side | Read |
|---|---|---|---|
| ordinary — drawn every frame, at 24 frames, on twos | 2.1 to 2.4 | 1.9 to 2.2 | no rush |
| a frame flung 5 % of the body height against the sway | 5.0 | 3.9 | not a rush: it turns back (the flow repair takes it) |
| the tail 5 % of a cycle short | 3.8 at the wrap | 3.2 | a rush |
| 8 % short | 4.9 | 4.4 | a rush |
| a tenth short — the flow reading's 2.6, under its limit | 5.8 | 5.8 | a rush |
| a quarter short — the flow repair makes a frame at the wrap, and two steps of 5.8 are left | 10.6 (7.2 after the flow repair) | 13.2 (6.6) | a rush |

**The stretch.** Three or four drawings either side of the rush (`EASE_WIDTHS`), between the two
drawings at its ends, which are kept: three a side for a one-step rush is six frames, four a side
for a two-step one nine. It is made from the frames as filmed: a drawing the flow repair made
inside it is made again (`supersedes`), never made from, and a stretch never ends on one. A stretch
never holds a frame given way, refused, or read off the flow turning back. Four a side is taken
only where it eases the part more than three by over 2 % (`EASE_SLACK`); one stretch a loop, the
worst rush that has one. With the frames the ghost and flow rounds replaced, a stretch makes at
most half the loop (`MADE_SHARE`): `video-loop-compare` reads no more than that back as the
repair's (its source restoration, [loop comparison](loop-comparison.md)).

**The times.** How far the part has gone is the path of its coverage's centre inside each window
that reads the rush, in px, through the frames as filmed: a centre moves as far as the part does,
where the distance between two blurred states stops growing once they no longer overlap, and a
rush split by it would come out faster in the middle than the search reckoned. Every frame of the
stretch is given a time, on a grid of a twentieth of a step (`EASE_GRID`); of the timings that go
forward and keep, in every step,

- each body measure — the foot line's centre (`loop.foot_centre`) and the torso (next paragraph), x, and the
  lowest solid row, y, the ground it stands on (`repair.drift_points`) — within the stretch's largest
  step as it played, and half a pixel (`DRIFT_PIXEL` − `EASE_MARGIN`), drawn between the frames as
  filmed, and
- every other window of the flow reading — the rest of the body — within its own largest step in
  the stretch, read on the line between the states of the frames as filmed: no leg or arm hurried
  past what it did there (read again on the frames made),

`repair.ease_times` takes the one whose largest change of the part's step from one step to the next,
from the step into the stretch to the step out of it, is least (`accel`): the part speeds up and
slows down as gradually as the body lets it, from the speed it came in with to the speed it goes on
with — an ease in and out whose ends are its own. Of the timings within 2 % of that, the one nearest
the frames' own times, so a frame the part does not need moved keeps its time.

**The torso.** Drift is the body sliding or lifting off its line. A part that sways on its own beat
— a tail, the hair's ends — pulls the body's mass along, and moving such a part is what the repair
is for: that is not drift. The body's point is the torso, the head and torso the motion anchor
tracks (`repair.Torso`): `auto_motion.discover` on the loop as cut finds the two regions the anchor
would track — a part swaying on its own beat does not hold still enough to be chosen — and each frame
is matched by the anchor's masked NCC within the anchor's own fine search (`motion_anchor.SEARCH_RADIUS`:
14 px across, 28 down — a walk's bob lifts the head further than it sways) of where the loop's first
frame has them, the two weighted as the anchor weights them (0.7 and 0.3), x to a fraction of a pixel
on the parabola through the costs either side of the best. Where the anchor finds no such regions,
or one of them reaches the edge of that search on a frame of the loop, the body's mass
(`loop.body_centre`) stands in. The round records which (`torso`: `regions`, or
`stand_in` and `why`), and reports the body's mass beside the drift either way, as information
(`drift.body_mass`: its largest step over the stretch as it played, `bound`, and on the frames made,
`moved`). The [overlapped wrap](loop-repair-jump-overlap-detail.md) reads the same torso.

**Made, then read again.** Each drawing not at its own time is made by RIFE between the two frames
as filmed either side of its time, at that fraction of the way between them (in frames), and shown
on every frame the drawing was; a time on a frame as filmed is that frame. One call a drawing made,
at most nine, outside the three of the flow groups (`ease_calls`). The stretch is taken only where,
on the frames made:

| Read on the frames made | Refused for (`rejected_for`) |
|---|---|
| no made frame carries an interpolation fault (section 4) | `fault` |
| no body measure — the foot line, the torso, the ground — moves in a step more than a pixel past the stretch's largest step as it played — the measures are read on whole pixels, the ground on a row (`drift`: `bound`, `moved`, `over`; the body's mass beside it, `body_mass`) | `drift` |
| the part's largest step over the stretch falls (`part`) | `no gain` |
| no frame of the stretch is read further off the flow than before and at or over its limit (`off_max`) | `off the flow` |
| no rush is read in the stretch in a window the part does not rush in: the rest of the body was hurried | `a new rush` |
| no window the part does not rush in steps further than its own largest step over the stretch as it played (`rest`: `windows`, `step_max_before`, `step_max_after`, in the usual steps of the loop the flow groups left, and `faster`) | `the rest faster` |
| every window the part does not rush in steps, in each step of the stretch, as far as it did in that step as the loop played, to within a quarter of its usual step (`EASE_BEAT`; `beat`: `bound`, `off` per step in play order, its largest over the windows, and `off_max`) | `the body off its beat` |

A refused stretch keeps the loop as the flow groups left it; the loop keeps its length and every
frame outside the stretch is as it was.

**The body's beat.** A frame RIFE makes is the whole picture at one time, the legs, the arms and
the head with the part. A time that gives the part's rush more steps gives the body the same: where
the part is given its time the legs slow to a stop, and after it they hurry on. In such a frame the
part's step and the body's are in the ratio they have at that time, so bounding the body's step
below as well as above (the search bounds it only above) leaves the rush to spread by no more than
the share of its own step the body may lose: a body held to three quarters of its step leaves the
part three quarters of its rush. The stretch is
therefore read on the frames made, step by step, against the loop as the flow groups left it: every
window of the rest of the body steps as far as it did there, to within a quarter of its usual step,
the walk's beat as `tests/video/test_loop_ease.py` reads it on a walker's legs (the centres of their
colours, a quarter of their ordinary step). A window of the rest of the body can hold some of the
part as well; a stretch that moved the part alone could be refused there, and the engine makes none —
its frames are made whole. Every stretch the stand-in makes on the synthetic walkers is refused for
it (table in this file); the rush is recorded, `surge_after` names it, and the loop plays as the flow repair left
it, its frames each made at their own time and the legs on their steps as filmed. A part spread
apart from the body would have to be made apart from it, which this stage does not do.

**The rest of the body, read again.** The search reads each window of the rest of the body on the
line between the states of the frames as filmed. The frames made go the body's own way between
them, and where a part moves far between two frames — a leg through its swing, two legs crossing —
its window steps further than that line says, most where a step is stretched across a frame as
filmed. So the bound is read again on the frames made, on the flow reading's own steps, and a
stretch that goes past it in any window is refused whole: nothing is allowed over. Better readings
from the frames as filmed alone were weighed and none holds. Against the stand-in's frames made at
every time of the search on the 36-frame walker, over the steps a search step can take, a step each
reading allows is made as much as 1.48 times the bound on the line, 1.39 times along the window's
path through the frames, 1.35 times along it with a smoothly changing speed and 1.31 times with each
step lengthened by the circle through its bend; and the stand-in's own speed integrated, the ceiling
of every reading by speed, eases none of those walkers drawn every frame. Searching again with the
frames made added to the frames as filmed does not settle either: after five tries those walkers
were still refused.

| On the synthetic walker (the stand-in in-between of `tests/video/test_loop_ease.py`) | Part's largest step, on the frames made | Frames made | The rest of the body off its beat, at most (`beat`) · the legs off their steps as filmed, ordinary steps |
|---|---|---|---|
| 24 frames a cycle, the tail a quarter short, after the flow repair at the wrap | 5.3 → 3.4, no rush left | 8, at four a side, 8 calls | 1.52 · 2.70: refused |
| 16 frames, 15 % short (under the flow reading's limit) | 3.6 → 1.7, no rush left | 6, at three a side, 5 calls | 1.35 · 2.00: refused |
| 16 frames, a fifth short | 3.1 → 1.5, no rush left | 6, 6 calls | 2.42 · 2.63: refused |
| 14 frames, 15 % short | 3.1 → 1.5, no rush left | 6, 6 calls | 1.60 · 1.50: refused |
| 48 frames on twos, a quarter short, after the flow repair | 5.3 → 3.4 (on its drawings), no rush left | 8 drawings, 16 frames, 8 calls | 1.52 · 2.70: refused |
| 36 frames, 5 % to 30 % short drawn every frame, 10 % to 30 % on twos | refused: the rest of the body 1.5 % to 19 % past its own largest step on the frames made | 6 to 9 calls | refused |
| the flow repair alone, each frame made at its own time | | | the legs 0 off |

Every stretch of the stand-in is refused: the loop keeps the flow repair, `surge_after` names the
rush, and the calls the stretch made are spent. Up to 2.45.0 the first five were taken, and their
legs stopped where the tail was given its time. On a Mac's GPU a call is a
second or so; on Modal's CPU, `rife-v4.6` with `-x -z`, twelve to thirty seconds a
280 × 520 frame (section 1), so a loop that rushes costs two to four and a half minutes more, and a
loop that does not, nothing.

`jump_repair` carries `surge` (the worst rush on the loop the flow groups left: `from`, `to`,
`steps`, `frames`, `windows`, `ratio`, `speed`, `around`), `surge_after` (on the loop as it now
plays, or `null`), and `ease_skipped` where a rush was read and no stretch was made (`no
interpolator`, `the stretch would leave more than half the loop made`, `the frames around it were
given way, refused, or flung against the way`, `no timing keeps the body in bound`). The round `why: ease` carries the
`surge` it eased, `width`, `anchors` (the frames kept at its ends), `frames` and `drawings` (the
stretch in play order), `sources` (the frames as filmed it was made from), `supersedes`, `span`
(frames from anchor to anchor), `made` (per drawing: `frames`, `time` and `own` in frames from the
first anchor, `from`, `t`, `proposal`, `faults`, `look`), `accel` (`before`, `chosen`), `part`
(`windows`, `step_max_before`, `step_max_after`), `rest` (`windows`, `step_max_before`,
`step_max_after`, `faster`), `beat` (`bound`, `off`, `off_max`), `drift`, `off_max`, `calls`, `faults`, `look` and `outcome`, and
`replaced` or `rejected_for`. The record's `replaced` holds the frames it changed, the
seam gate reads the rendered cells, and the summary names them (`eased`). Without RIFE the rush is
cut as filmed with a warning line (`why`: "RIFE not installed — the rush cut as filmed"), and
`--repair on` refuses.
