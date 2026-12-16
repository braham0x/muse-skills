# Step count synthetic outcomes — walkers, step gate, screen

> Detail for [loop-repair-step-count-detail.md](loop-repair-step-count-detail.md). Open for what the
> synthetic walkers in tests/video/test_walk_steps.py and tests/video/test_one_step_cut.py
> actually do under the cycles witness, the cut witness, the step gate, and the step screen.
> Rules and thresholds are in the main step-count detail; this file is the measured outcomes.

## Cycles and cut witnesses on the synthetic walkers

On the synthetic walkers of `tests/video/test_walk_steps.py` (bodies rising and falling 3 px either way once a
step on legs whose soles stay on the ground unless held still or drawn carried whole; the walkers that
are cut one cycle swing their arms within the body's sides: each arm 8 px either way of the body's middle
(`ARMS_IN` in the tests), the body's sides 28 px apart, so every band of the upper body a zoom would move
holds still on the beat; the other walkers of the passage swing them 16 px either way, past the body's
sides), a walker seen from behind whose far foot hides behind the near one (feet together over half the
interval) has a cycle of 20 frames drawn on twos, 24 on threes, and 17.5 and 18.5 frames on ones: its top
line rises and falls twice an interval; cut one cycle (within a frame of it), `cycles` true, `steps` 2;
with no view no cue is read. The same walker with its far leg drawn as the near one (legs alike), with no
view and with `--view back_diagonal`, is still cut one cycle (the view's cue says `"alike"`, which does not refuse, and the bob witnesses). A front-diagonal walker whose near foot steps out toward the
camera and passes the far one apart (feet together under half the interval), cycle 16 and 18 frames: with
`--view front_diagonal` cut one cycle (16, 18 frames); its foot cue moves over the floor and does not
turn over one interval on (`says` null), and its top line rises and falls twice an interval; without a
view it is not asked and is cut two cycles (32, 36 frames). The walker seen from behind (17.5
on ones; no view and `--view back_diagonal`) and the front-diagonal walker (16, `--view front_diagonal`)
with their bodies held still have their top line not rising and falling (the line left (less its flow)
ranges under `BOB_FLOOR` of the body's height and under `BOB_ROWS` rows): two intervals (two cycles),
`cycles` false, `unwitnessed` true, and the warning naming the cut. The walker seen from behind whose far
foot hides (17.5 on ones, no view) and the front-diagonal walker whose near foot steps out (16,
`--view front_diagonal`), rising and falling 3 px on their legs once a step, their arms swinging 16 px
either way of the body's middle, past its sides (the upper body widens and narrows twice an interval across
the bands the arms swing over), are cut one cycle: the bob says `"cycles"`, its `body.scale` is under
`0.6`, its largest band `reads` is over `0.4`, and its `body.depth.ratio` is at least `BOB_RIGID` and its
`body.depth.moved` at least `STRIP_FLOOR`. The walkers the tests witness, or whose cut the cut's witness
reads one step, drawn instead with their arms swinging 16 px either way of the body's middle, past its
sides (nineteen forms, `PAST_ITS_SIDES`), read as the walkers with their arms within their sides do: none
is a silent half cycle. A walk whose feet meet once a cycle (the walker whose far foot hides, 18.5 frames on
ones, 20 on twos and 24 on threes; the same with its legs drawn alike, 17.5 and 20, with no view and with
`--view back_diagonal`; the front-diagonal walker whose near foot steps out, 18, `--view front_diagonal`;
the walker whose far foot hides, legs alike, carried along the arc and the cubic; the same walker turned 15
degrees about its feet over the clip) is cut one cycle. The wide walker with its far leg four tones off
(`--view side` and `--view front_diagonal`) stands at 46 frames, witnessed, nothing named. Held as chosen,
named (`cut_witness.held`, the warning): 23 frames on the word `one step` for the sliding foot, 30 frames
on the word `one step` for the limp, 23 with no word for the walker held still over a shadow on a picture
shaken twice a step, and a cycle with no word for the walks on a picture swaying once a cycle or slower. A
side walker whose two steps are one silhouette (46-frame cycle, near and far a tone or four apart), passes
brief, is not asked with no view or with `--view side`, and is cut two steps (46 frames),
witnessed, nothing named. The same 46-frame walker filmed as a front diagonal, its far leg four tones off
the near one, is asked with `--view front_diagonal`: the picture passes, but the foot cue turns over one
interval on (`says: "steps"`): two steps, 46 frames, witnessed, nothing named. The
same 46-frame walker with its legs drawn alike (arms still four tones apart), asked with `--view` set to
`front`, `front_diagonal`, `back` and `back_diagonal`: the picture passes, the cue says `"alike"`, and
its top line rises and falls once an interval (a step), so its `half` correlation is negative: nothing
witnesses, two steps, 46 frames, `unwitnessed`, and the warning. The same with its legs drawn alike and
each leg twice as wide (10 px either side of its line instead of 5), so the feet are seen together over
half the interval at each pass and a pass could hide: asked with no view and with `--view` set to `side`,
`front_diagonal` and `back`: two steps, 46 frames, `unwitnessed`, warning; with a view the cue says
`"alike"`, with no view no cue is read. The wide alike walker lit by a light fixed on the screen, lighter
to the right (up to 12 tones across the feet), asked with no view and with `--view` set to `side`,
`front_diagonal` and `back_diagonal`: the shade of the feet moves with how far apart they are drawn and
turns over half an interval on; nothing witnesses: two steps, 46 frames, warning. The alike walker (legs
5 px) with the leg swinging forward lifted 6 px at its pass and a light fixed on the screen varying top
to bottom (12 tones), asked with `--view` set to `front`, `front_diagonal`, `back` and `back_diagonal`:
the cue moves with the swing whichever leg swings and turns over half an interval on; nothing witnesses:
46 frames, warning. The wide walker with its far leg four tones off the near one (a pass can hide): with
`--view side` or `front_diagonal` the cue turns over one interval on (`"steps"`): two steps, 46 frames,
no warning; with no view no cue is read and nothing witnesses: 46 frames, `unwitnessed`, warning. The
wide legs-alike side walker (46-frame cycle, crossings every 23 frames, a pass can hide), carried up and
down with the whole picture along a smooth arc 24 px deep, and, with its body held still, along the same
arc, along a sway 12 px either way, four intervals long (92 frames), and down a ramp 24 px over the clip,
a row every three frames: each is cut two steps, 46 frames, with `unwitnessed` and the warning. For the
bobbing walker its `half` is `-0.28` or less (less its flow its line rises and falls once an interval);
for the still one its `rows` is under `BOB_ROWS`. The walker seen from behind whose far foot hides behind the
near one (cycle 17.5 frames on ones, legs drawn alike), carried along the arc and the cubic: cut one
cycle; the bob says `"cycles"` with its `quarter` at `-0.28` or less. The walker seen from behind whose
far foot hides behind the near one (a cycle of 20 frames drawn on twos, 24 on threes, and 17.5 and 18.5
frames on ones) also has `body.share` at least `0.3`, `body.scale` at least `0.6`, `edge` 0, every band
seen holds still on the beat (`body.still_bands` equals the number of bands seen), and its `why` names
the body's own. The walker seen from behind whose far foot hides (cycle 17.5 frames on ones, no view) and
the front-diagonal walker whose near foot steps out (cycle 16, `--view front_diagonal`), their bodies
rising and falling twice an interval carried whole, feet and all: cut two intervals, `unwitnessed`, the
warning; the bob's `half` is `0.28` or more and its `quarter` `-0.28` or less (the top line alone rises
and falls twice an interval), its `body.share` is under `0.3`, and its `why` says its lowest row rises
and falls with it. The wide legs-alike side walker (46-frame cycle, its crossings its steps every 23
frames, a pass can hide), held still or rising and falling on its legs once a step, on a picture shaken
up and down 3 px twice an interval (dy = round(3 sin(4 pi k / 23))): two steps, 46 frames, `unwitnessed`,
the warning; held still, its bob's `half` is `0.28` or more and `quarter` `-0.28` or less, and its `why`
says its lowest row rises and falls with it. The walker seen from behind (17.5, rising and falling twice
an interval on its legs), its frames cut at the soles' row so the lowest row is each frame's last: two
intervals, `unwitnessed`, the warning, `edge` over 0 and a `why` naming the frame's last row. Read off
drawn frames with `legs.strike_signals` and `legs.body_signals`, five walkers that do not rise and fall
twice an interval on their legs (the wide legs-alike side walker, interval 23, held still, carried whole
bobbing once a step, or rising and falling on its legs once a step; the walker seen from behind, legs
alike, interval 17.5, held still or carried whole rising and falling twice an interval), each moved up
and down with the whole picture 3, 6 or 12 px either way every d/4, d/2, d or 2d frames (d its interval)
at four phases: none is witnessed. Three of them (the side walker held still and on its legs, the walker
from behind held still) zoomed in and out 0.5, 1, 2 or 4 % either way every d/4, d/2 or d frames about
the feet, the middle or the head, at two phases: none is witnessed. The walker with its head drawn flat,
round, pointed or with ears (held still or rising and falling on its legs once a step), zoomed in and out
4 % either way with the picture about its feet, middle or head every quarter, half or whole cycle (11.5,
23 or 46 frames): none is witnessed two steps an interval of a step (23 frames), nor a cut of a step said
to be a cycle or two, nor a cut of two cycles (92) said to be one. The wide walker held still on its
legs, zoomed in and out 4 % either way with the picture about its feet twice a step (every 11.5 frames),
its head drawn narrower as the picture zooms in (so the bands across its head hold still on the screen)
and the body under it swinging on the beat: either its torso, whose half width swings 4 px either way a
quarter of the beat off the zoom, in step with it, or against it; or a crown 13 rows deep drawn narrower
as the picture zooms in, over a cape widening and narrowing 4 px either way a quarter of the beat before
the zoom. Through the loop nothing witnesses it (`unwitnessed`, the warning), and it is never cut 23
frames (half a cycle) as two steps unnamed; read off its frames at an interval of 23 frames, its top line
rises and falls twice an interval (`half` `0.28` or more, `quarter` `-0.28` or less), at least one band
holds still on the beat, and nothing is witnessed, the `why` naming the upper body's width. Read off
drawn frames (128 frames) at an interval of 16 frames: a column 20 px wide on feet planted at row 140,
its top rising and falling 3 rows either way twice an interval, its crown (11 rows) and the column under
its shoulders holding still, its shoulders (the 41 rows under the crown) widening and narrowing 2 px
either way a quarter of the beat on: five bands are seen, one holds still on the beat and four move on
it; nothing is witnessed, the `why` naming the upper body's width. The side walker rising and falling on
its legs once a step (its crossings its steps), running: both soles lifted up to 1, 2, 3 or 6 px off the
ground while the body is high; still or on a picture moved 6 px either way every d/2 (two phases) or
every d frames: never witnessed. The side walker drawn as a view from behind or a diagonal draws feet,
each sole up to 6, 12 or 24 px lower the further back its foot is, the foot moving forward lifted 8 px
(the lowest row is the planted foot, sliding down the screen through its step); still, or on a picture
moved 3, 6 (four phases) or 12 px either way every d/2 frames, or 6 px every d: never witnessed.

## Step gate measurements

On synthetic frames, a walk going away from the camera has a step where the feet rise a whole crop row that measures 2.5 to 3.6 times the mean as drawn, black or grey. Its move is one pixel, the step taken back is at most 1.3 times the mean, and the loop passes. A frame of a walk cut 400 px tall moved 2 px and back moves 6 cell pixels, or 2.0 pixels of the frames as filmed, and fails in every colour. Measured instead as a mean RGBA difference, that jump reads 0.057 in colour, 0.025 in a grey near the backdrop and 0.021 in black.

## Step screen and --steps on the synthetic walker

The synthetic walker
of `tests/video/test_one_step_cut.py` — a 42-frame cycle, legs drawn alike and arms shaded apart, 73
frames, its feet read as unseen — is cut at 21 (`ratio` 0.48, a suspect); the same drawing on a
25-frame cycle is cut at 25 (`ratio` 1.53), and on 23.5 frames at 24 (`ratio` 0.66: a suspect that is a
cycle), each written exactly as with no screen at all. With its feet read, the 42-frame walker is cut
two steps long, 42 frames, on the count.

On the synthetic walker `--steps 1` cuts 15/42, the arm's wrap 0 where the one-step cut's was 7.6 times
its largest step inside the loop; at 50 frames the counted window 8/42 (coverage 0.19) is cut and
warned about.
