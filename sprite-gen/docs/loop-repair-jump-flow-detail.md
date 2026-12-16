# Flow reading detail — off the walk's way

> Detail for [loop-repair.md](loop-repair.md) §2. Exact flow path, drawings, target choice, limit measurements and methods weighed. Summary: [jump detail](loop-repair-jump-detail.md).

## The flow reading — a frame off the walk's way, not a large step

The size reading (core detail, end) counts how much a step changes. A walk's own steps change by very different
amounts — a leg swung through moves far in one frame, a planted foot not at all — so on an ordinary
walk the size reading names fast swings as jumps (on the synthetic walks in the limit measurements, five to eighteen
steps of a loop that has none), and a frame that pops against the way a part is going reads no
larger than a swing. `repair.flow_scores` and `repair.flow_targets` read the same loop by direction
and speed instead, and `--repair auto` takes out the frames `flow_targets` names (core detail).

**What is read.** Each frame is a point of the loop's path: its coverage and its shading (luma
times coverage) inside the union box, averaged down to a grid a third of the blur's size and
blurred with a sigma of 3 % of the body height (`FLOW_BLUR`) — a shape moved an ordinary step still
overlaps where it was, so a step is a short move along the path, not a jump to an unrelated
picture. The box is read in nine windows, each half its width and half its height, at a stride of a
quarter (`FLOW_GRID` 4), so a tail, a hand or a foot is whole in at least one window.

| Per frame t, per window | What |
|---|---|
| off the path | \|x(t+1) − 2 x(t) + x(t−1)\| / 2: how far the frame lies from the straight line between its two neighbours — the second difference, the acceleration of pose-from-video papers, and the error a straight in-between of the neighbours would make there |
| usual step | the window's median step over the loop, and no less than the median of those over the windows (a window where little moves is not read on its noise) |
| `off` | off the path over the usual step; a frame's `off` is its worst window's |
| `turn` | there, the cosine between the step into the frame and the step out of it: below 0 the part goes back the way it came (1 where either step is still) |
| `into`, `out` | there, the step into the frame and the step out of it, in the window's usual steps: a lurch is one far larger than the other |

Off the path is direction and speed at once: |out − in|² = |in|² + |out|² − 2 |in| |out| cos θ.
A part that moves on the way it was going, slow or fast, keeps it small; one that turns back, or
lurches, makes it large. A part that slows to a stop and swings back (a leg at the end of its swing)
turns back over small steps, and stays small.

**On its drawings.** A clip filmed on twos or threes shows each drawing for two or three frames
(`sprite_gen/video/held.py`; section 4, "Held drawings — a take to film again"): a step of nothing, then a step of two, at every drawing — a lurch at
every drawing, read frame by frame, and a median step that falls between the two kinds. The path is
read on the drawings instead (`flow_drawings`): the hold is `held.measure`'s, read on the path's own
steps as a ring, a frame whose step from the frame before it is under its boundary repeats that
drawing, and every frame that shows a drawing reads the drawing's values. A loop drawn every frame is
a drawing a frame. A loop whose only large steps are the steps into and out of a few jumps can read
as held to `held.measure` — its ordinary steps the repeats, its jumps the drawings; on those drawings
its jumps would read as ordinary steps, and a drawing made again would stand for every frame of a
run of five. Its runs are not its hold, so a hold is taken only where at least three in four runs
(`HELD_RUNS`) show their drawing for the hold, a frame more or less (a slip); the loop is otherwise
read a drawing a frame. A held loop's runs are its hold by construction.

**Which frames.** `flow_targets` takes the worst drawing at or over `FLOW_LIMIT` (3.0) first. A
group is one or two drawings in a row (`FLOW_SPAN`) that take it or lie beside it; its in-between is
the straight line of the path from the drawing before the group to the drawing after, each drawing at
its own time (core detail's time rule). Of the groups whose in-between brings every drawing from the one
before them to the one after under the limit, the one taken is the one whose every drawing the
in-between moves furthest (`move`: the least, over the group's drawings, of how far the in-between
moves it in its worst window, in that window's usual steps). Those are the drawings off the flow;
the drawings beside them read off only because a neighbour does, and a drawing the in-between
hardly moves is not off at all. Ties go to the smaller result, then to the fewer drawings. The path
then reads with that in-between and the next worst drawing is read. A group never takes, or is made
from, a drawing a group before it took (two made frames side by side are made from each other), or
one that shows a frame `fixed` names (the repair passes the frames already made, given way or
refused). A drawing no group of up to two brings under the limit is `unfixed`.

| Off the flow | The group taken | Not |
|---|---|---|
| one frame flung | that frame (on twos, the two frames that show it) | two frames with it: the in-between hardly moves the second |
| two frames in a row flung together | both | the frame on either side of the pair: its in-between can bring the reading under the limit by smoothing the pair's edges, and leaves the pair standing — it moves half as far as the pair's own |
| a part that snaps back at a wrap that does not close | the frame on one side of the wrap | two frames, which spread the snap over a frame the in-between moves two thirds as far |
| two frames flung with one frame between them | each its own group, where the frame between reads under the limit once the first is made (flung 8 % of the body height on the synthetic walker) | flung farther (12 %), no group of up to two drawings straightens either while the other stands: the frames around them are `unfixed`, kept and named |

The straight line is a stand-in for the frames RIFE makes there: it says which frames to take out,
not how the made frames will look.

Each group records its `frames` in play order, the `drawings` it takes (the frames that show each),
its `neighbours` and each drawing's time `t`, the worst drawing's `off`, `turn`, `into`, `out` and
`window` (fractions of the box, x0, y0, x1, y1), `move` and `off_after`; an `unfixed` entry its frames,
the same readings and the best `off_after` a group reached. The record has `limit`, `span`, `blur`,
`grid`, `hold`, `drawings`, `off_max_before` and `off_max_after`.

**The limit.** On the synthetic walker of `tests/video/test_loop_flow.py` and its variants (measured
2026-10-15), an ordinary loop reads at most 1.65 — drawn every frame with its quick swing faster or
even, at 24 frames, with a tail swaying twice a cycle, or on twos. A frame whose tail is flung 5 % of
the body height against its sway reads 2.8 to 4.1, by where the sway is; 8 % reads 3.7 to 6.4; 3 %
reads 2.2, under the limit; a tail that runs a quarter of a cycle short snaps back at the wrap at 5.3,
half a cycle short at 4.8. A part flung over the body reads less (1.8 to 2.2 at 5 %, 2.6 to 3.0 at
8 %, where the tail crosses the torso): there the coverage does not change, only the shading. Two
frames in a row flung as far are a plateau, each of its edges half as far off the path (2.2 at 5 %,
3.4 at 8 %). `FLOW_LIMIT` 3.0 sits above every
ordinary loop with room to spare: a frame is taken only where it plainly leaves the way.

**The methods weighed.** The question — which frame of a sequence leaves its motion — has answers
already; they were measured side by side on those synthetic loops, each read in the same windows
of the same blurred path, over the same usual step unless said otherwise.

| Method | Source | On the synthetic loops | Taken? |
|---|---|---|---|
| Size of a step | section 2, core detail | the ordinary walks name 8 to 18 steps over 1.4; a frame flung 3 % reads 2.61, under an ordinary walk's 2.67 | no: it counts size, not direction |
| **Second difference — the acceleration — on the drawings** | Kanazawa et al., "Learning 3D Human Dynamics from Video", CVPR 2019, section 6.1: the acceleration error, and where there is no ground truth "we simply report the acceleration" | ordinary ≤ 1.65; flung 5 % 2.8 to 4.1; flung 3 % 2.2 | **yes**: it is the error of the straight in-between, the repair's own question; Pillow and numpy |
| Interpolation error, with RIFE as the interpolator (the optical-flow warping family) | Baker et al., "A Database and Evaluation Methodology for Optical Flow", IJCV 2011 (interpolation error); Lai et al., "Learning Blind Video Temporal Consistency", ECCV 2018 (temporal warping error) | the same ranks; ordinary up to 2.11, on the quickest swing | no: a RIFE call for every frame (about 3 s each on a CPU in the cloud, section 1), and flow is least sure on large, occluded and flat-coloured motion in 2D animation — AnimeRun (Siyao et al., NeurIPS 2022, table 2) measures RAFT's end-point error at 58 px over motions past 50 px and 35 px on occluded pixels, where a pop is |
| Optical flow itself (Farnebäck; RAFT) | Farnebäck, SCIA 2003; Teed and Deng, ECCV 2020 | not run | no: OpenCV or PyTorch for the engine (a PyTorch RIFE was turned down for the same reason, section 1), and the weakness above |
| A periodic (Fourier) curve fitted to each region's path | gait as a Fourier series: Cunado, Nixon and Carter, CVIU 2003 | ordinary up to 2.94; flung 3 % 2.23 | no: a quick swing and a slow plant need more harmonics than a one-cycle loop has frames to fit them with |
| Constant-velocity prediction (a Kalman predictor) | Kalman, Journal of Basic Engineering, 1960 | ordinary up to 3.29; names the frame after the flung one | no: one-sided — the frame after a flung frame misses most |
| Savitzky–Golay smoothing residual | Savitzky and Golay, Analytical Chemistry, 1964 | the same ranks at half the scale | no: a wider smoothing of the same second difference |
| A Hampel test (median and MAD) of the acceleration | Hampel, JASA 1974; Leys et al., JESP 2013 | ordinary walks up to 10; flung 3 % 20 | no: an even walk's acceleration varies so little that its z has no fixed bound. The median stays, as the usual step |
| Frame deletion and insertion by optical-flow consistency | Chao, Jiang and Sun, IWDW 2012 | not run | no: the same question for edited video, answered on flow (interpolation-error row) |
| Outermost points (each row's outermost column) fitted on a periodic curve | — | not run on these loops | no: the outermost point of a row switches from one part to another (a foot leaving the row), a jump on an ordinary step |
