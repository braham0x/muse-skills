# Hole pairing search and synthetic figures — detail

> Detail for [loop-repair-faults-detail.md](loop-repair-faults-detail.md) (`hole`). Open when changing the pairing search, its step cap, or checking a synthetic figure. Definitions/constants are in the parent document; bounds/blind spots in [hole bounds](loop-repair-faults-hole-bounds-detail.md).

## Pairing search

Of all sets of pairs that
can be taken together, the set taken pairs the most holes; of those, the one with the least
summed cost. The same frames always give the same set. The cost of a pair is the sum of: the
logarithm of how far the made frame's hole's area is out of the range of the two source frames'
holes' areas, its distance from the point at `t` over what it may be, how far its shape is out,
the colour differences of the made frame's hole and of the two source frames' holes each over
0.12, and the two source frames' holes' distance over what it may be. So alike holes moving
together each keep their own two holes, however near their ways run. Pairs that share a hole,
directly or through other pairs, form a group, searched apart. First an exact depth first search
asks whether one set pairs every hole of the group: from the hole with the fewest pairs still
free, it tries each of that hole's free pairs, cheapest first, and leaves no hole unpaired; it
cuts a branch where a hole left has no free pair, or where the holes left cannot each keep a
hole of a, or a hole of b, of its own among the holes their free pairs hold (a bipartite
matching, checked for each source frame). Where it finds such a set, every hole of the group is
paired. Where that search ends without such a set, a second exact depth first search finds the
set pairing the most: from the hole with the fewest pairs still free, it tries each free pair
cheapest first and then leaving the hole unpaired; it cuts branches that cannot pair more holes
than the best set found, or as many at no less cost, and stops at a set pairing every hole. Each
search takes at most 5000 steps per group (`rife.HOLE_PAIR_STEPS`, 5000). Where the first runs
past them, the second runs; a group whose second search runs past them pairs none of its holes,
and the frame gives way to the nearer source frame. Where every hole of a row or grid of alike
holes pairs, the first search takes one step per hole and one more (a grid of 196 holes, 197
steps). On the synthetic frames no group runs past 5000 steps; the most taken is 258, by the
second search, on a grid of 36 holes 24 px apart one of whose holes a source frame shuts (that
frame gives way in any case). On random groups of 8 to 96 alike holes, each with its own two
holes and up to five more pairs within three places of its own, at random costs, the second
search alone runs past 5000 steps before finding a set pairing all of them on 651 of 4000
groups, and such a frame would give way though every hole has its own two; with the first search before it, on 17. That remaining case is a named bound of the reading.

## Synthetic figures (`tests/video/test_inbetween_hole.py`)

Figure 1 (rectangles outlined
in black, legs filled darker than 70/255, one source frame with legs side by side and the other
with a gap between them) has the frame between with a band 8 px wide and 40 px tall through its
far leg read `outline_loss` 0, `outline_shift` 11.3 %, `ghost` 0, and `hole` 2.69 % (its own 320
pixels as a share of the body); the whole figure's motion is 0, so neither of the first two
readings shows a gap where the band lay; the only enclosed hole both source frames have is the
gap between the arm and the body (320 pixels), which the made frame keeps where it was, so the
in-place reading gives the made frame's arm gap to the source frames, and it takes no pair; the
band is left by the first two readings, and its only possible pair, the two source frames' arm
gaps, does not fit: the band lies 25 times farther from the point at t 0.5 between those gaps
than its way lets through, and the colour round it differs from theirs 6 times as much as is let
through, so the band has no pair and is read whole. The drawn frame, the arm gap moved 3 px, a
pinhole 3 px wide, and an empty frame read `hole` 0. In figure 2 (a 120 by 180 px body with an 8
by 40 px gap, moved 0 to 32 px across and diagonally), the gap from 24 px on lies 5 px and more
from where either source frame has it in place (1.50 % in place alone), but whole figure motion
carries it: `hole` 0. In figure 3 (a body 90 px wide on legs in boots closing the gap below), a
half-open gap when moving 30 px lies 8 px and more beside where the parted frame has it (300 px
in place), but whole figure motion carries it: `hole` 0; with an 8 by 40 px band cut through the
moving body it reads `hole` 2.88 % (320 pixels) and `faults: ["outline", "hole"]`. In figure 4
(a 200 by 180 px still body with a 40 px square part and 14 px square hole moving 32 px), the
whole figure's motion is 0, so the first two readings leave the hole; it is one hole of each
source frame, alike and on its way 32 px between theirs, so it is paired: `hole` 0. In figure 5
(a body that stays, patterned, with a part on it and a hole through the part's middle, the part
moved from one source frame to the next, each frame between drawn exactly at its place): (i) the
checkpoint validator's frame: a body 200 by 180 px with stripes 3 px wide every 6 px (a lighter
colour by 40 levels), on a 260 by 220 px canvas, a part 24 px square with a hole 10 px square,
moved 32 px across: the whole figure's motion is 0 and the in-place reading leaves the hole
whole, 100 pixels or 0.28 % of the body (a motion read over the box round the hole would take
one that lays the stripes on themselves); the hole is one hole of each source frame, alike and
on its way, so it is paired: `hole` 0, and both made cells are kept as made, byte for byte. (ii)
A body 240 by 260 px on a 300 by 300 px canvas in five patterns (stripes 3, 2 and 6 px wide
every 6, 4 and 12 px running up and down; stripes 3 px wide every 6 px running across; checks 4
px square) at contrasts 15, 40 and 120, parts 24, 40 and 60 px square with holes 10, 17 and 25
px square: moved 32 and 48 px across and diagonally at `t` 0.5, and moved 16, 32 and 48 px
across and diagonally at `t` 0.25 and 0.75 over the 3 px stripes at contrast 40, every one of
these frames reads `hole` 0 (the moves listed in the test are those where a motion read over the
box round the hole takes the body's stillness, or the stripes laid on themselves, on some
pattern). Resampled to eight frames (`t` 0.25, 0.5 and 0.75 each way), parts of 24, 40 and 60 px
moved 32 px diagonally and the 24 px part moved 48 px over stripes at contrast 120 keep every
made frame, byte for byte. In figure 6 (a torso 120 by 260 px that stays, patterned in blocks 4
px square each lighter by its own whole number up to 200 levels, with an arm beside its right
edge: the upper arm and the forearm lie along that edge and are joined by the arm's outer side,
so the gap between arm and torso, 16 by 12 px, has the torso's edge on its left and the arm on
its other three sides; the arm reaches 48 px above and 52 px below the gap and moves 40 px down
from one source frame to the next), the gap lies where the arm covers it in the other source
frame, so the in-place reading leaves it, and the whole figure's motion is 0 (a motion read over
the box round it would take the torso's stillness); it is one gap of each source frame, alike
and on the arm's way, so it is paired: `hole` 0 at `t` 0.25, 0.5 and 0.75, and resampled to
eight every made frame is kept, byte for byte. The boundary, pinned by a test: a part 30 px
square moving 32 px across a body that stays, a hole 14 px square open through it in one source
frame and closed in the other, 8 px square in the frame between (half open): over a plain body
and over the 3 px stripes alike it reads `hole` 0.10 % (its 64 pixels) and both made cells are
given way to the nearer source frame, with `faults: ["hole"]`; the second source frame has no
hole on the part to pair it with. In figure 7 (a body 240 by 260 px on a 300 by 300 px canvas
that stays, in stripes 3 px wide every 6 px (a lighter colour by 40 levels) or plain, with a
plate on it (|u| < 24 and |v| < 28 px in its own axes) and a gap through the plate (|u| < 6, |v|
< 16, so 11 by 31 px on whole pixels); each frame between drawn exactly at its place in one
motion from one source frame to the next: the plate's centre moves across, and the plate turns,
grows or is sheared about it, or the plate swings from a point 100 px above its centre), (i) the
third checkpoint validator's frame: the plate turns 60 degrees as it moves 48 px over the
stripes. No motion of the whole figure carries the turned gap, and the in-place reading leaves
it whole, 0.55 % of the body; it is one hole of each source frame, alike and on its way, so it
is paired: `hole` 0, and resampled to four, and to eight (`t` 0.25, 0.5 and 0.75 each way),
every made frame is kept, byte for byte. The plate turned 90 degrees, grown 2 times and sheared
by 0.6 as it moves 48 px, and swung 45 degrees (its centre moving 76.5 px, within sqrt(2) times
52 plus 4, or 77.5 px, on this body), are kept the same way over the stripes; over the plain
body each reads `hole` 0 (plain, the plate swung 45 degrees is given way for `smear`, a reading
of its own). (ii) The plate turned 0 to 90 degrees, grown 1.1 to 2 times, or sheared by 0.15 to
0.6 as it moves 0, 24 or 48 px, or swung 10 to 45 degrees, over the stripes and over the plain
body at `t` 0.5, and turned as it moves over the stripes at `t` 0.25: all 125 frames read `hole`
0. (iii) The boundaries, over either body: the plate moving 48 px, drawn with its gap 16 by 40
px (1.9 times their area, where a quarter more is let through) it reads `hole` 1.04 %; with its
gap 18 by 18 px (its larger moment 2.8 times smaller over its area, where 1.3 times is let
through), 0.52 %; the plate drawn 12 px across its way, 0.55 %; the plate drawn where it is at
`t` 0.8 in a frame made at `t` 0.5 (14.4 px along its way, where 8.8 px is let through), 0.30 %;
the plate growing 2.2 times as it moves 48 px (the source frames' gaps more than 4 times apart
in area, where 4 times is let through), 0.55 %; the plate moving 80 px (its centre 80 px from
one source frame to the next, where 77.5 px is let through on this body), 0.55 %; and the plate
swung 60 degrees, its centre moving 100 px, 0.55 %. Each frame gives way to the nearer source
frame, with `hole` among its faults. In figure 8 (the same body with a plate 120 by 40 px on it
and a row of four holes 8 px square through the plate, 24 px apart, the plate moving 32 px down
from one source frame to the next), the frame between drawn exactly reads `hole` 0 and is kept
as made; so is the frame between with the row drawn a pixel taller, where a hole of one source
frame and the next but one of the other have their midpoint as near each of the made frame's
holes as its own two: the pairing takes the set that pairs the most holes, so each hole keeps
its own two. Drawn with one hole more, midway between two of the row's holes, or between the
last two, or past the row's end, or with one of the row's holes moved 12 px to a midway, the
frame between reads `hole` 0.10 % (the 64 pixels of one hole) and gives way to the nearer source
frame: each source frame's hole explains one hole of the made frame. Standing still, with the
row drawn a pixel taller in the frame between, the in-place reading gives the row's holes to the
source frames, and the frame between reads `hole` 0 and is kept as made; the frame with one hole
more midway is described with figure 12. In figure 9 (the same body with a plate on it and a row
of two, three or four holes 8 px square through the plate, 12 px apart, moving on a curved way
from one source frame (t 0) to the next (t 1): int(40 t + 20 t (1 - t)) px across and int(32 t)
px down at time t, the plate moving with the holes, or staying while the holes move through it;
with two holes it is the fourth checkpoint validator's frame), the frame between is drawn
exactly, at t 0.5: each of its holes lies 5 px beside the midpoint of where the two source
frames have that hole; 4 px and 0.1 of their distance (51 px), 9.1 px in all, are let through.
The first hole lies 1 px from the midpoint of the second hole in the first source frame and the
first hole in the second source frame: that pair of source holes is the cheaper for it, and
taken, it would leave the second hole with nothing to pair with. The set of pairs taken pairs
the most holes, so each hole keeps its own two: the frame between reads `hole` 0, and resampled
to four frames, both made cells are kept, byte for byte. This holds for two, three and four
holes, the plate moving or staying (with three and four holes, each hole but the last is
likewise cheaper with the next one's hole in the first source frame). Boundaries, pinned by a
test, with two and four holes, the plate moving or staying: with one hole more before the row,
on the first hole's way (it could take the first hole's two, but then the first and the second
cannot both keep theirs: each source frame's holes pair as many of the made frame's holes as
they number, and no more), the frame between reads `hole` 0.10 % (the 64 pixels of one hole) and
gives way to the nearer source frame; with the row's last hole shut in the second source frame
(it has nothing there to pair with), it reads 0.10 % and gives way. With both searches limited
to one step (`rife.HOLE_PAIR_STEPS` set to 1), neither finds a set within it, so neither hole of
figure 9's two-hole frame is paired: it reads `hole` 0.21 % (both holes, 128 pixels) and gives
way. In figure 10 (the same body with a plate 40 by 90 px on it and a column of three holes 8 px
square through the plate, 24 px apart, the plate moving 32 px down from one source frame to the
next; the middle hole shut in the second source frame), the frame between is drawn exactly at t
0.5, its holes 16 px down. Each of its holes lies against the next hole down in the first source
frame and the hole before it in the second: the in-place reading gives the frame between's first
and middle holes to the source frames (of the first it leaves only a strip 4 px high, thinner
than 5 px, which does not count; the middle one lies against the first source frame's last hole
and the second source frame's first hole), and leaves the last hole whole, which lies against
nothing in the second source frame, where the middle hole is shut. Those two take no pair; the
last hole pairs with its own two holes (the last hole of each source frame), and the frame
between reads `hole` 0 and is kept as made. The middle hole is one hole more than the second
source frame has, which the in-place reading takes for theirs because it lies within 4 px of
their holes: what the reading does not tell (see figure 12 and [bounds](loop-repair-faults-hole-bounds-detail.md)), pinned by a test. In figure 11 (the same body with a plate 105 px square on it; through
the plate a hole 8 px square that the first source frame and the frame between have in place and
the second source frame shuts, and beside it a hole 8 px square moving from (100, 100) to (152,
148), 52 px across and 48 px down; it is the fifth checkpoint validator's frame), the frame
between is drawn at t 0.5, the moving hole at its exact midpoint, 10 px from the hole in place:
within the moving hole's way (4 px and 0.1 of its 70.8 px, 11.1 px in all). The in-place reading
gives the hole in place to the source frames, so it takes no pair, and the moving hole pairs
with its own two; the frame between reads `hole` 0, and resampled to four frames both made cells
are kept, byte for byte; so are they with the hole in place kept by the second source frame
instead (open in the frame between and the second source frame, shut in the first). Figure 12 (a
body 200 by 260 px outlined in black on a 400 by 400 px canvas, moving whole from one source
frame to the next, with holes through it) pins what the reading does not tell: with a row of
four holes 8 px square, 24 px apart, the body moving 32 px down, and one hole more midway
between the middle two in the frame between, the second reading carries the row's holes to the
source frames without pairs, and the hole more pairs with one source frame's hole and the
other's next one, whose midpoint it is, reading `hole` 0 and kept as made (so is figure 8's row
standing still, drawn a pixel taller, with one hole more midway, where the in-place reading
gives the row to the source frames and the hole more pairs the same way, and figure 10's
column); with a gap 5 by 30 px, moving 48 px across and 48 px down (67.9 px), and an alike gap
10 px beside it in the frame between (5 px of the body between them), the second reading carries
the gap, while the gap more lies 10 px from the point at t 0.5 between the source gaps, within 4
px and 0.1 of their 67.9 px (10.8 px), pairing to read `hole` 0 either way, though outline
readings give this frame way to the nearer source frame; a gap more 11 px beside is off that
way, reading `hole` 0.29 % and giving way with `hole` among its faults, as does an 8 px wide gap
with its twin 13 px beside it (5 px of the body between them again), at 0.45 %. In the test on
triples alone (no frame), twenty alike holes, each with its own two holes and up to five more
pairs with holes of the source frames within three places of its own at seeded random costs,
have one set pairing every hole: each group of pairs sharing a hole is searched first for a set
pairing every hole, then, where there is none, for the set pairing the most, each search at most
5000 steps (`rife.HOLE_PAIR_STEPS`); the search for the set pairing the most, cheapest first,
runs past 5000 steps and would pair none, whereas the search for a set pairing every hole finds
one in 29 steps, pairing all twenty; where that search too runs past the steps, the other
answers, and here pairs none.
