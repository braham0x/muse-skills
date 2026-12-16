# Cycles witness detail — bob reading, foot cue, foot order, and records

> Detail for [loop-repair-step-count-detail.md](loop-repair-step-count-detail.md). Open for the exact
> bob/off_flow/own_beat reading, why strings, legs.body_signals, the foot cue, or the
> cycle.step_count.cycles record shape, and the foot-order gates. The decision order and thresholds in brief are in the main
> step-count detail.

## The bob reading — one line, twice an interval, the body's own

`local_cycle.bob_word(signals, interval, feet=False, line='top')` reads the named body line less its flow
(`off_flow`), not the raw line; the top line is the default. `local_cycle.off_flow(values, interval)` returns `values`
(per frame) less their flow: each frame minus the mean of the interval about it (a moving average one
interval long, its two end frames weighted by the part of a frame the interval covers), kept only over
the frames the interval fits about (the first and last `ceil(interval/2 - 0.5)` frames drop out), and
what is left minus its least-squares straight line. A rise and fall once or twice an interval averages to
nothing over one interval and is left whole. A flow slower than the interval is taken out: wholly where
it bends no more than a cubic (a constant, a straight drift, an arc, a cubic), in part where it is a slow
sway a few intervals long. Its record: `swing` is the range of the line left over the body's median
height; `rows` is that range in pixel rows. Where the clip is under an interval long so nothing is left:
`says` null, `why` says its top line less its flow is not read. Where `swing` is under `BOB_FLOOR`
(`0.005`) or `rows` is under `BOB_ROWS` (`2`): `says` null, `why` says the line's range less its flow is
under 0.5 % of the body's height or 2 rows, so it does not rise and fall; `half` and `quarter` are not
read. The top line is read in whole pixel rows, so a picture drifting up or down makes the line step a
row up and down as it rounds, and that rounding, less its own mean over an interval, stays under 2 rows.
Otherwise it reads the line left's correlation half an interval on (`half`) and a quarter of an interval
on (`quarter`), both with `crossings.correlation_on` (each the larger of the two whole lags about the
span). It says `"cycles"` only where `half` is `BOB_TWICE` (`0.28`) or more and `quarter` is `-BOB_TWICE`
(`-0.28`) or less: the line is as it was half an interval on and turned over a quarter on, which is a
rise and fall twice an interval. Otherwise null, and `why` gives both values. A rise and fall twice an
interval is as it was half an interval on and turned over a quarter on; a step's bob (once an interval)
is turned over half an interval on; any flow left over (slower than the interval) is as it was at both
half and a quarter of an interval on, so it cannot pass the quarter test. A sway of the whole picture as
large as the bob or larger, between about one and three intervals long, can hide a true bob, and then
the crossings stay on steps with the warning (two intervals, named), not one cycle. It next reads `edge`,
the number of frames whose lowest solid row is the frame's last row (`legs.body_signals` `edge`). Where
any frame's is: `says` null, `why`: "its lowest row is the frame's last row in {n} of {N} frames: the
feet may run off the frame, and the picture moving is not read off them". There the lowest row is the
frame's, not the feet's. `local_cycle.twice_an_interval(values, interval)`: `values` (per frame) less
their flow (`off_flow`), then a least-squares fit of a mean, the harmonic twice an interval (cos and sin
of 4 pi k / `interval`) and the harmonic once an interval (cos and sin of 2 pi k / `interval`), k the
frames left counted from the first; it returns the twice-an-interval harmonic as a complex amplitude
(its cos coefficient less i times its sin coefficient), in the values' units: a line rising and falling
a rows either way twice an interval reads a in magnitude. Lines read so over the same frames and
interval subtract as they move. None where fewer than `BEAT_FRAMES` (`8`) frames are left. Where none:
`says` null, `why`: "{name}'s rise and fall twice an interval is not read against its lowest row and
upper body: under 8 frames are left less the flow". `{name}` in each `why` is the line's name, from
`local_cycle.TOP_LINES` = `{'top': 'its top line', 'first_row': 'its first solid row'}`, the `line`
`bob_word(signals, interval, feet=False, line='top')` reads. `local_cycle.own_beat(signals, interval)`
reads the line (`top` or `first_row`), the lowest solid row (`reach`) and the lowest opaque row (`sole`)
with `twice_an_interval`. What is left of the line's rise and fall against the lowest row (`less_lowest`,
the line's less the lowest solid row's or less the lowest opaque row's, whichever leaves less) gives the
zoom that would make it: the median frame zoomed in by 1 + `less_lowest` / the body's median height
(`legs.zoomed`). Each band's `zoom` is how far that moves the band's width, in pixels, measured on the
body as it is drawn, not assumed of its outline: a band whose sides run straight down moves by the zoom's
whole part, a band across a top that widens as it goes down (a pointed head, an ear's tip, a hat's point)
by less, a band under a point by none. A band is seen where its `zoom` is `BAND_FLOOR` or more. Each
band's `beat` is its width's rise and fall twice an interval (`twice_an_interval`), in pixels up and
down. `reads`, for a band seen, is the band's `beat` over its `zoom` (its width's rise and fall twice an
interval, in pixels up and down, over how far the zoom moves its width). It is read whatever its turn:
a zoom moves a band's width in step with the line it lifts, but the band's own parts swinging across it
(arms, a cape) move it too, in step with the line, against it, or a quarter of the beat off, and the
zoom's part is not told from theirs. As much of the zoom as a band reads is taken out whatever its turn,
so a band whose width moves against the line adds nothing to what is left. `less`, for a band seen, is
what is left of the line's rise and fall twice an interval less as much of the zoom as the band reads:
`less_lowest` times (1 - `reads`), and nothing where `reads` is 1 or more. It returns `beat`, `lowest`,
`sole`, `less_lowest`, `bands` (`{rows, width, zoom, beat, reads, less}`, per band: its rows below the
first solid row, its width in the median frame and `zoom`, in pixels, `beat` in pixels, `reads` and
`less` null where the band is not seen), `less_bands` (the least `less`, null where no band is seen),
`still_bands` (the number of bands seen whose `reads` is at most 1 - `BOB_SCALE`, 0.4: they hold still
on the beat), `depth` and `whole`, the reading of the rows down the middle of the body, and `own`,
`less_lowest` where `whole` is True or no band is seen, else the smaller of `less_lowest` and
`less_bands`. None where a line is not read. `depth` is `local_cycle.body_depth(signals, interval)`,
which reads the rows down the middle of the body (`legs.body_signals` `strips`) at the top of the rise
against the bottom: the frames where the rise and fall twice an interval of the line over its lowest row
(`over_feet`) stands a half or more of the way to the top, and those where it stands a half or more of
the way to the bottom, each set's strips in a median. The strip at the bottom, as it stands and zoomed by
`need`, is fit to the one at the top, each fit moved as it fits best, in steps of a twelfth of the most
and at least half a row, at most `STRIP_SHIFT` (0.03) of the body's height either way and at least
`STRIP_SHIFT_MIN` (3) rows. It returns `need` (the zoom those frames' rise would be, of the body's
height), `risen` (in rows), `rigid` (how far the strip at the top lies from the one at the bottom as it
stands), `zoom` (how far from that one zoomed by `need`), `ratio` (`zoom` of `rigid`), `moved` (how far
the zoom moves the strip at the bottom from itself, the most `zoom` could tell) and `frames` (how many
frames stand in each set). None where no strip is read, the rise and fall is none, a set holds under two
frames or the frames at the top are not the taller. `whole` is True where `ratio` is `BOB_RIGID` (1.0)
or more, False under it, and None where it is not read: no `depth`, or `moved` under `STRIP_FLOOR`.
`STRIP_FLOOR` = `CUE_FLOOR` * `legs.TONE`, half the step the colours are drawn in, about 0.00196, as
`CUE_FLOOR` reads a cue: under it the strip is as good as plain to that zoom, which of the two fits
better is the rounding of its colours, and it is not read. A body rising whole carries those rows as
they are; a zoom as far as the rise draws them longer. They read the body's own where that zoom fits
them no better than they fit as they stand. Arms swinging across the bands hardly touch them. The floor
is the larger of `BOB_ROWS` and `BOB_FLOOR` of the body's median height. Where `less_lowest` is under
the larger of `BOB_OWN` (`0.3`) times `beat` and the floor: `says` null, `why`: "its lowest row rises
and falls with it: less the lowest row's, {name}'s rise and fall twice an interval is {x} rows of {beat}
({percent}; at least 30% and {floor} rows): the picture moves with the body, and the body's own is not
told from it". Then where `beat` is under `BOB_OWN` (0.3) times `less_lowest`: `says` null, `why`: "its
lowest row does the rising and falling: {name} does so twice an interval {beat} rows on the screen,
{percent} of the {less_lowest} left against its lowest row (at least 30%), and the body's own is not
told from it": read every four frames, a line on a beat of twelve leaves nothing of it twice an interval
of 24, and still correlates there, and what is left against the lowest row is then all the lowest row's.
Where no band is seen (`less_bands` null): `says` null, `why`: "no band of its upper body would show the
picture zooming: zoomed in as far as {name} rises and falls twice an interval against its lowest row
({less_lowest} rows of {height}), no band's width moves 1 px (at most {largest zoom}): the picture
zooming with the body is not told from the body's own". Then where `whole` is False: `says` null, `why`:
"the rows down the middle of its body fit a zoom as well as they fit standing: at the top of its rise
they lie {zoom} off those at the bottom zoomed {need}, the rise of {risen} rows, and {rigid} off them as
they stand ({ratio} of it, at least 1): the picture may zoom with the body, and the body's own is not
told from it". Then, only where `whole` is None, where `less_bands` is under the largest of `BOB_OWN`
(0.3) times `beat`, the floor, and `BOB_SCALE` (0.6) times `less_lowest`: `says` null, `why`: "its upper
body's width changes with it: less as much of the zoom as its band {a}% to {b}% of its height below its
top reads, {name}'s rise and fall twice an interval is {x} rows of {beat} ({percent}), {ratio} of the
{less_lowest} left against the lowest row (at least 30%, {floor} rows and 0.6), and the rows down the
middle of its body do not tell (a zoom as far as that moves them {moved}, under {STRIP_FLOOR}, or: they
are not read): the picture may zoom with the body, and the body's own is not told from it". Where
`whole` is True the bands are recorded and left out. Where `beat` is under `BEAT_STILL` (`1e-9` rows),
as for a body whose top line holds still on the screen while only its lowest row rises and falls (a body
that does not rise and fall whose foot drawn nearer is drawn lower each step), `{percent}` reads
"{name} holding still" (`local_cycle._share`). The test is against `BEAT_STILL` rather than zero because
a top line that does not rise and fall fits to round-off, which is 0 under one machine's numpy and a tiny
nonzero value under another's. Since every band's `less` is `less_lowest` times (1 - `reads`), this hold catches
every band seen that moves on the beat (its `reads` over 0.4) where the rows down the middle of the body
do not tell: there the body's own is witnessed only where every band seen holds still on the beat and
what is left is still at least 30% of `beat` and over the floor. Otherwise `says` `"cycles"`. A body
rising and falling on its legs leaves its planted foot, the lowest solid row, on the ground, carries its
upper body's bands whole, leaving their widths, and carries the rows down the middle of its body as they
are. The picture moved up and down carries the lowest row with the line by the same rows, so nothing is
left of the line's rise against it. The picture zoomed in and out widens each band as it lifts the line,
as far as the band's outline lets it, and draws the rows down the middle of the body longer. Where no
band would show the zoom, nothing tells the picture zooming from the body's own, and nothing is
witnessed. Where a band that would moves on the beat (arms swinging across it, a cape, or the picture
zooming), the rows down the middle of the body tell the two apart where they are read: a zoom as far as
the rise fits a body rising whole no better than it fits as it stands, and fits a picture zoomed with the
body better. Where they are not read, nothing tells the picture zooming from the body's own, and nothing
is witnessed. One band holding still says only that no zoom shows in that band: a head drawn narrower as
the picture zooms in holds still so. A body rising and falling so little that no band would move a pixel
is not told from a zoom either. Two cases this does not tell apart: (a) a picture zoomed on the beat
with every band seen drawn against the zoom, so that each band holds still, and the rows down its middle
as good as plain to the zoom (a zoom as far as the rise moves them under `STRIP_FLOOR`): its band widths
are those of an upper body rising whole on its legs with no zoom (measured on one such drawing, every
band within 0.78 px of such a body), and it is read as the body's own; (b) a body that rises and falls
twice a step on its own legs: the witness rests on a body rising and falling once a step, and such a
body reads as two steps an interval of one. A walk whose arms swing past its sides on the beat is
witnessed where the rows down its middle read a body rising whole, and is not witnessed where a band
seen moves on the beat (its `reads` over 0.4) and those rows do not tell; a body one flat colour down
its middle has no strip to read, and the bands decide. Where a walk is not witnessed, its crossings stay
on steps, or its cut is held, and either way it is named, never handed out as a cycle unnamed.
`legs.body_signals(frames)`: `bands` (per frame, each band's mean width in alpha, in pixels, read on the same
rows in every frame, those of the clip's median body height), `band_rows`, `median_frame` (the alpha of the
frame whose body height is nearest the clip's median), `edge`, 1 where the lowest solid row is the frame's
last row, else 0, and `sole`, the lowest row with a fully opaque pixel (alpha `legs.OPAQUE` = 255), or the
lowest solid row where a frame has none, because a shadow drawn translucent under the feet is solid to the
legs' reading (alpha 128 or more) and, drawn fixed on the screen, stays while the picture moves, so a
picture shaken twice an interval would otherwise be read as the body's own rise against it; the feet are
drawn opaque and move with the picture. It also returns `first_row` (per frame, the first solid row) and
`strips` (per frame, the rows down the middle of the body: `legs.DEEP` = 0.7 of its median height from the
first solid row, `legs.STRIP` = 0.12 of that height either side of the mean column of the solid pixels among
them, each row's mean premultiplied colour and mean cover, shape frames by rows by 4, values 0..1). Neither
is recorded in any report. `signals` are the frames' `legs.strike_signals` merged with
`legs.body_signals`; the body's median height is the median of `signals["height"]`. Only the step count's
witness reads them: `loop.read_steps` merges them into the signals it passes to `local_cycle.read_cycles`.
The loop report's `gait.silhouette.signals` carries `legs.strike_signals` only.

## The view's foot cue — refuse only

The view's foot cue can only refuse cycles (`local_cycle.cue_word(cue, interval, step=None)`):
`legs.shade_cue` from the side or a diagonal, `legs.depth_cue` from the front or back, per frame. A cue
whose range over the clip is under `CUE_FLOOR` (0.5) of the step it is drawn in (`legs.TONE` of luma, or
one pixel row of the body's median height) does not move: it says `"alike"`, its correlation is not read
(`one` absent), and `why` gives its range and the step. Otherwise its correlation one interval on (`one`)
is read with `crossings.correlation_on` (trend removed): the cue says `"steps"` where it turns over one
interval on (correlation at `CUE_SWAPPED`, `-0.2`, or under: the other leg leads there, so the interval
is a step); and null otherwise (`why`: it does not turn over one interval on). It does not read its
correlation half an interval on and never says `"cycles"`. With no view given, no cue is read at all: the
shade of the feet's two halves is not read.

## Records

Recorded in `cycle.step_count.cycles`:
`{asked, interval, overlap, half, one, two, slack, cue, bob, order, cycles, unwitnessed, why}` (`order`: the foot-order record below, where read);
`cue: {range, floor, swapped, one, says, why}` (only with a view; `one` absent where `says` is `"alike"`;
`says` is `"steps"`, `"alike"` or null); `bob: {swing, rows, floor, twice, half, quarter, edge, body, says,
top_line, feet, why}` (`half`, `quarter`, `edge` (frames whose lowest row is their last) and `body` are absent
under the floors; `body` is also absent where under 8 frames are left; `body` is `{beat, lowest, sole,
less_lowest, less_bands, still_bands, own, bands: {rows, width, zoom, beat, reads, less}, depth, share, scale,
least, scale_least, band_floor}`: `share` = `own` / `beat`, `scale` = `less_bands` / `less_lowest` (`share`
and `scale` read 0.0 where the value they are divided by is under `BEAT_STILL`, null where no band is seen),
`depth` null or `{need, risen, rigid, zoom, moved, ratio, frames}` (`local_cycle.body_depth`'s; `need`,
`rigid`, `zoom` and `moved` rounded to 5 places, `risen` to 2, `ratio` to 3: a measure, recorded as the other
measures are), `least` = `BOB_OWN`, `scale_least` = `BOB_SCALE`, `band_floor` = `BAND_FLOOR`; the other
values rounded to 0.01; `top_line`, the line that said so, only where it says `"cycles"`; `feet`, the same
record read over its feet (with `over`, the row it was read over, `reach` or `sole`), its `says` and
`top_line` the same as the screen's; `why` absent where it says `"cycles"`; `says` is
`"cycles"` or null; no key tells a right hold from a false one); `unwitnessed` true only where nothing
witnessed; absent where not asked. `cue` and
`bob` are recorded only where the picture passes.

## The order the feet are drawn in

`legs.feet_order(frame)` reads the order a frame draws its two feet in.
`ground` records the first and last column of each run of solid pixels within `legs.CONTACT` (0.005 of the body's
height, at least one row) of the frame's lowest row, and `height` records the body height. The feet are seen
`apart` when the foot band (the lowest `legs.FOOT_BAND`, 0.08, of the height) parts at its widest empty run, and
that run spans at least `legs.FEET_APART` (0.02) of the height. Where they are apart, `depth` measures how many
rows lower the right foot's lowest solid row is drawn than the left's, `left` and `right` record each foot's
contact columns within `CONTACT` of its own lowest row, and `sway` records how far right of the middle of that
empty run the mean column of the upper half of the body lies. From the front, the back, or a diagonal, the foot
nearer the viewer is drawn lower, and the nearer foot changes sides once a step, twice a cycle. Counted over a
crossing interval or a cut, those changes say how many steps it holds. The view's label is not taken for it,
because a generated walk's label may be wrong: the clip must show that its two sides of feet are its two legs, or
nothing is witnessed. Before its gates, `local_cycle.order_word(order, span)` leaves out
(`local_cycle._off_ground(order)`) every frame whose feet are read apart but either of whose two sides (its `left` or
`right` contact columns) shares or touches no column of anything standing on the lowest row (`ground`, the runs on
the lowest rows) in any frame of the clip, treating those frames as not seen apart. A foot is drawn over the ground
the walk stands on; a tail whose tip dips into the foot band beside the feet parts the band at its widest gap from
both feet and, read as a foot, puts the foot drawn lower on the side it is not and back again, changes of side that
no foot makes, which could count half a cycle as a whole if only the later gates held it by chance.
A foot lifted over columns where nothing ever stands is left out with those frames; the order then reads fewer
frames, never more.
`local_cycle.order_word(order, span)` tests the frames across a span through a sequence of
gates in order: the feet must be seen apart in at least `legs.FEET_APART_SHARE` (20 %) of the frames; the depth's
swing (10th to 90th percentile) must reach at least `ORDER_ROWS` (2) rows and `legs.REACH_MIN` (0.015) of the
height, or the feet are drawn level; each frame's lower side is read where one foot is at least an eighth of the
swing (at least one row) lower; no change of side may have the lower foot's contact before it and the other
side's contact after it share or touch a column, which marks one foot sliding under the body from one side to the
other as seen from the side; nothing standing on the lowest row may slide along it `ORDER_TRAVEL` (0.8) of the
feet's median distance apart or more (`_travel` follows each run frame to frame while it touches exactly one run
of the next frame, starting afresh where runs meet or part); and the upper body's sway (10th to 90th percentile)
must stay under `ORDER_SWAY` (0.5) of what a tilt about the feet would need to draw one foot that much lower (the
swing times `ORDER_REACH`, 0.75, of the height, over the feet's distance apart), because a picture rocking on its
feet draws one foot lower and then the other. Then at least three changes are required, and their rate over the
span (the span over the mean distance between changes) must fall within `ORDER_SLACK` (0.2) of two, four, or one,
with no two changes more than twice their mean apart (`ORDER_WORDS`), giving `"two steps"`, `"four steps"`, or
`"one step"`, or null with `why`. The record keeps `apart` (the share of frames seen apart after leaving those frames
out), `swing`, `floor`, `changes`, `slides`, `spacing`, `travel`, `sway`, `tilt`, `per`, `says`, `why`, and
`off_ground` (the list of frames left out, present only where any frame is left out).
It is not read from the side (`--view side`,
`local_cycle.SIDE_VIEW`), where the two sides of the feet are the front foot and the back foot rather than two
legs. In `local_cycle.read_cycles(..., order=None)`, `video-loop` passes `order=[legs.feet_order(f) for f in
frames]`. After the foot cue's refusal and the body's word, where the body does not witness two steps an interval
and the order says `"two steps"` over the crossing interval, the crossings mark cycles: `cycles` is true, and
`why` records that the foot drawn nearer changes sides `<per>` times an interval, the clip's two sides of feet
its two legs (none slides from one to the other, the upper body sways `<sway>` px of the `<tilt>` a tilt would
need): two steps an interval, the feet meet once a cycle. The record is kept as `cycle.step_count.cycles.order`.
Where nothing witnesses, `why` adds the order's own reason ("the order of the feet is not read from the side"
from the side). A diagonal walk whose feet pass each other on the screen, one foot always drawn lower and the
other passing it on either side, shows the same changes a side walk does (a planted foot sliding under the body
past the other), and the order does not witness it: its crossings stay on steps or its cut is held, named. A side
walk is never read on the order, and reading which foot passes in front of which on the screen is not done here.
As a named limit, a tail hanging over the columns the feet stand on is still read as a foot; the gates after the
reading (the sliding check, the ground travelled, the upper body's sway) are what hold it.
