# Jump repair core detail — ghost rounds, unfixed, seam gate, no RIFE

> Detail for [loop-repair.md](loop-repair.md) §2. Exact ghost/report/warning/seam-gate rules for §2 core stage. Summary and stage map: [jump detail](loop-repair-jump-detail.md).

## 2. Jump frames — `video-loop --repair auto`

A walk or run loop (`--state walk|run`) is read, after it is cut and anchored, as it will play:
cyclic, the last frame followed by the first, inside the union box of the body over the loop
(the strip cells' own crop). Drawings off the flow are taken out and made again by RIFE between
the frames either side ([flow reading](loop-repair-jump-flow-detail.md)); the other stages and
their order are in the [jump detail](loop-repair-jump-detail.md) stage map.

| Rule | Value | Why |
|---|---|---|
| A frame off the flow | an `off` of at least **3.0** (`FLOW_LIMIT`): that many of its region's usual steps off the line between its neighbours | an ordinary walk reads at most 1.65, a part flung 5 % of the body height against its sway 2.8 to 4.1 (flow detail) |
| What is taken out | a group of one or two drawings in a row (`FLOW_SPAN`), worst first (`repair.flow_targets`; choice in flow detail); on twos or threes a drawing is every frame that shows it | the drawings off the flow, not the frames beside them that read off only because a neighbour is |
| What it is made from | the frames either side of the group — the first frame of the drawing before it and of the drawing after it (`neighbours`) | the video's own frames, never a frame made |
| When each made frame stands | each drawing at its own time between the two: t = (its first frame − the frame before) / (the frame after − the frame before), counted in play order across the wrap (`repair.between_time`) — a half for one frame, a third and two thirds for two in a row, and a half for a drawing on twos whose neighbours show from two frames before it and two after | the loop keeps its length and every frame its time; a drawing made is shown on every frame the drawing was, so a loop held on twos stays held |
| How | one RIFE call a drawing; the group is taken only when none of its made frames has an interpolation fault (fault policy in this file) | a refused group keeps every frame it would take, as filmed; every other frame stays the video's own |
| How many | at most **3 calls** (`MAX_REPAIRS`), refused groups included, worst group first; a group the calls left cannot pay for stops the stage (`left`) | a loop that needs more is jolting everywhere, not jumping once |
| Never | made from or beside a frame already made, given way or refused | two made frames side by side are made from each other and melt the legs; the frames beside a refused group read off only because it does, and an in-between there would smooth toward it |

Re-making every frame (an offset of half a frame) is not offered: it softens the frames that
were fine, and it was judged "not corrected" (2026-10-03).

**A filmed ghost is a target of the same stage, first.** A walk filmed in one direction is
delivered as cut — it never meets the cycle alignment, which takes a clean frame beside a ghost
(section 4) — so the cut gives its filmed ghosts way itself. The ghost screen reads the cut as
filmed, before the repair (`ghost_screen` in the report); each frame it names is a round of its
own (`why: "ghost"`), in frame order, before the jumps are read:

| A filmed ghost at frame j | Taken there | `taken` |
|---|---|---|
| both frames beside it clean, and RIFE's frame half way between them has no fault (`ghost` included, per fault policy in this file) | RIFE's frame | `"rife"` |
| RIFE's frame has a fault, a frame beside it is a filmed ghost too, or no RIFE is installed | the clean frame beside it: the one after, else the one before (`interpolation_quality.clean_beside`, the alignment's own choice at a time on a ghost) | `{"source": k}` |
| both frames beside it are filmed ghosts too | nothing: the ghost is kept, named, and the direction is to be filmed again | `null` |

Ghost rounds are outside the three-call budget, which is the flow groups'. A cell given way is in
`replaced` like a frame made for the flow, so the rule "never made from or beside a frame already
made" holds around it too, and the flow is then read on the loop as the ghosts left it. A cell given way to the
frame beside it is that frame shown twice in a row — a step of nothing and a step of two — and the
jolt index (section 3) measures it as it plays; the GIF and WebP hold it as one frame of twice the
delay, and are checked for one frame per run of identical cells. The seam gate reads it as filmed
(seam gate in this file). A loop the screen does not read (drawn part-covered, `reads: false`) has no ghost round.

The report's `jump_repair` carries `reading` (`flow`), `limit`, `span` and `max_frames`; `facing`,
recorded for the jump guard of `video-loop-compare`, which reads the size (size reading at end of this file; the repair reads
the flow whichever way the body faces); `hold` and `drawings`, the flow reading's of the loop as the
ghosts left it; `replaced` (cycle frame indices, ghost and flow rounds alike), `refused` (the frames
of the groups refused), `attempts` (the flow rounds' calls), `unfixed` and `left`; and each round's
`why` (`ghost` or `flow`) and `outcome`. A flow round carries its group as `flow_targets` names it —
`frames`, `drawings`, `neighbours`, `t`, `off`, `turn`, `into`, `out`, `window`, `move` and `off_after`
(the reading the straight in-between brings it to) — and `made`, per drawing: its `frames`, `t`,
`original` and `proposal` measurements (with each one's `ghost`, and the proposal's `crossfade`),
`faults` and `look`. The round's own `faults` and `look` are its drawings' together, its `outcome`
`accepted` or `rejected`. A ghost round carries its target, `original` and `proposal`, `faults`,
`look`, `neighbours`, `taken` and `outcome` (`accepted` for RIFE's frame, `given-way` for the frame
beside it, `kept`), and `no_proposal` where no frame was made ("a frame beside it is a filmed ghost
too", "no interpolator"); its `original.ghost` is the screen's reading. The report and its summary also carry `ghost_given_way` (`frame`, `ghost`,
`taken`) and `ghost_kept` (`frame`, `ghost`), and the strip metadata carries each where it is not
empty: `cycle/` is what `video-cycle-align` reads as `cycle.source/`, and its screen no longer
sees a ghost given way, so the strip says what the cut gave way, in frames of the cut. A
`warning:` line names each: "frame 10 of the cut carries a part-covered band … a filmed ghost;
given way to RIFE's frame between frames 9 and 11", "given way to frame 11 beside it, shown twice
in a row", or "kept … — film this direction again". A cell given way is a cell the jump repair
made for the source projection and for restoration, which never restores it ([the ghost
guard](loop-comparison.md#the-ghost-guard)). `--repair off` gives nothing way: the cut's ghosts are
delivered as filmed, named (section 4).

Under `--repair auto` (the default) or `on`, jump repair takes out a group of one or two drawings that lie 3.0 or more usual steps off the line between neighbours (`repair.FLOW_LIMIT`) and has RIFE make them again. A group whose made frames have a fault is refused and keeps its frames as filmed in `refused`. When the loop as it plays still reads a drawing of a refused group at or over the limit, that drawing is in `jump_repair.unfixed` too: `frames`, `off`, `turn`, `into`, `out`, `window` (read on the playing loop) and `refused`. Every drawing in `unfixed` prints the warning line `video-loop: warning: frame <frame> of the loop lies <off>x its window's usual step off the walk's flow after the jump repair: the group that would bring it back was refused (<faults>), so it plays as filmed — a jump played as filmed; --unfixed refuse refuses such a loop (docs/loop-repair.md section 2)`. Flag `--unfixed warn|refuse` (default `warn`) can refuse such a loop with `video-loop: loop frames left off the flow — ` followed by those words, the cut, and `; the motion does not play smoothly — regenerate the clip`. The `--unfixed` flag is caller choice and is not lifted by `--seam-max`. The flag also covers a loop recorded `retake` reason `part-pop`: under `refuse`, the loop fails, whatever `--repair` says ([the part pop](loop-repair-jump-part-pop-detail.md#the-part-pop-a-hand-or-a-foot-that-jumps-at-the-wrap)).

The flow is read again after each group, on the union box of the loop as filmed; a refused group is
never tried again in that run, and nothing is made from or beside it. The circular last/first
adjacency rule and the call budget hold across the wrap. The shared `interpolation_quality` policy
is the same one used by cycle alignment: `dark_excess > 0.001`, or `outline_loss` and
`outline_shift` both over 0.05 (an outline lost by the dark line and lighter than the neighbours'
edge rank by rank, read between outlined neighbours; between neighbours painted without a line,
`outline_loss` alone, section 4), rejects a proposal, and so does a proposal that is a ghost on its own
coverage (`ghost` over 0.003, read where the loop's ghost screen reads it, section 4). An empty
proposal is also rejected. One made frame at fault refuses its whole group. A proposal that
cross-fades two drawings inside its silhouette (`crossfade` over 0.015, section 4) is taken all the
same and named: its round's `look` says so, and a `warning:` line names the frames.
A refused group keeps its frames as filmed, not a duplicate of a neighbour.

`jump_repair` also records `off_max_before` (the flow reading of the cut as filmed) /
`off_max_after` (of the loop as it now plays), why it stopped (`stopped`: "no frame off the flow",
the frames left `unfixed`, the calls used, or no interpolator), and which interpolator made the
proposals. Rejection is not overall quality failure
or success: original drawing changes and normal gait motion can remain.
When a frame was made — RIFE's, for a jump or for a filmed ghost — the seam gate measures the
rendered cells (`seam_measurement: rendered-cells`), because the source frames no longer say what
plays. A cell given way to the frame beside it is read as filmed (`seam_as_filmed`, frames of the
cut). The gate asks whether the cut closes, and that frame shown twice in a row is a step of nothing
and a step of two wherever the ghost was: at the wrap — a ghost at the cut's first frame given way
to its second, or at its last given way to its first — the step of two read as a cut that does not
close (a walk whose wrap is an ordinary step read twice its mean step and was refused), and the
step of nothing as one that closes whatever the cut. On the source frames the cell is the frame as
filmed; on the rendered cells, the cell of the strip the cut makes with that frame as filmed. A loop
that only gave its ghosts way to the frames beside them is gated on its source frames, as filmed.
`--anchor body` reads its `seam_ratio_after_anchor` the same way.
Where the source frames refuse the wrap, the body anchor moved the cells (`wrap_dx_px` not 0), and
no frame was made, the gate reads the cells that play again. Where the repair made a frame, the gate
reads the wrap alone, but here the cut passes on them (`seam_measurement: rendered-cells`) when the
wrap and the largest step of the loop, each against the mean step, are both within `--seam-max`
(default 2.0); otherwise the refusal is the source frames' own. See
[loop review](loop-review.md#the-body-anchor-and-the-seam-gate).

To compare an active result with a final candidate after all processing, use
[`video-loop-compare`](loop-comparison.md); a seam pass alone is not an improvement.
A replaced cell restored later from its source frame is compared with the
size reading around it (`repair.jump_scores`, the change of coverage over the whole box and the hair
behind the body, with the recorded `facing`): a restoration that brings
the jump back is not an improvement ([the jump guard](loop-comparison.md#the-jump-guard)).

RIFE is located only when a frame is to be made. A loop with a jump and no RIFE is cut as filmed
with a warning under `--repair auto`, and fails under `--repair on` (section 1, "Without RIFE");
so does a filmed ghost between two clean frames under `--repair on`. Under `--repair auto` each
filmed ghost then gives way to the clean frame beside it (`no_proposal: "no interpolator"`), and
only a jump left (`unmade`: the `frames`, `neighbours` and `off` of the group the search stopped at)
sets `why`, `rife` and `install`.
`--repair off` cuts the loop as filmed and records `jump_repair: {"applied": false, "why": "--repair off"}`. A loop of another state has its wrap read ([seam bridge](loop-repair-jump-seam-bridge-detail.md)); a cut played once is not touched (`"why": "not a gait state (...)"`).

Until the flow reading picked the frames, the size reading did: a step whose change of coverage,
over the whole box or the hair behind the body, was at least 1.4 times the loop's median remade
the frame after it, half way between its neighbours. Checked on the 2026-10-03 takes with it
(`retime.py` in the experiment folder is the reference), that engine replaced the same frames as the experiment on every take tried — Lite side E1
[0, 16, 8] (score 1.75 → 1.42), Lite back-diagonal NE2 [13, 0] (1.60 → 1.43), Pro side E1
[3, 15, 19], Pro back-diagonal NE2 [9], Lite front S2 [0, 11, 14], and nothing in the smooth
Lite side E2. About 0.7 s a replaced frame on the Mac's GPU. Those takes have not been read with
the flow reading.
