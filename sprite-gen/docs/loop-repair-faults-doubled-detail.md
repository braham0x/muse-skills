# Doubled synthetic numbers — detail

> Detail for [loop-repair-faults-detail.md](loop-repair-faults-detail.md) (`doubled`). Open when tuning `DOUBLED_WARN` or checking a synthetic bound. Definition, constants and bounds are in the parent document.

A figure on a 200 by 260 px canvas,
a coat over two legs in boots, outlined **3 px** in near-black, a hand beside the coat; the near
boot lifted 18 px in the first source frame and planted in the second. The boot's line is 0.69
darker than the boot's fill. The frame drawn between, with the first source frame's near-boot
lines laid over it at 0.45 of their strength: `outline_loss` 0, `outline_shift` 0, `ghost` 0,
`hole` 0, `crossfade` 0, no fault before; `doubled` 0.102 (the run's own length is the boot's
width). Resampled from two frames to four under `auto`, both made cells (1 and 3) take the
nearer source frame; under `rife` they are kept, named. The same with both source frames' lines
at half, and the frame whose colour is the plain blend of the two inside the drawing's coverage,
read over the line too. A crease the first source frame draws across the still near boot and the
second does not: left at 0.3, 0.45 or 0.6 of its contrast it reads `doubled` and gives way; left
at 0.25 it is lighter than 50/255 under the boot and reads 0; the frame that draws it, and the
frame that does not, read 0 and keep their bytes. Read 0 and delivered as the very frame made:
the drawing between; the same blurred (radius 1.5 px) or smeared along the step; a hand moving
60 px over the coat, drawn, blurred or smeared along its way (t 0.35 to 0.65); boots both source
frames draw with a second line; a hem both draw with two lines, softened to 60 % in the frame
between; a light crease one source frame draws, carried at its own strength. The bounds, where
each turns: left at 0.28 of its contrast the made frame there is 0.1960 darker than the boot,
just under 50/255, which is 0.1961, and reads 0; at 0.30 it is 0.2076 darker and is read; at
0.80 it reads, at 0.82 it is the source frame's own line and reads 0; with the boot moved 8 px,
the pixels of its old line that the reading keeps are too thin to hold a 3 px square, so the
opening by 3 px removes them and it reads 0; moved 9 px they hold one and it reads (0.092); a
dark patch 10 px square one source frame draws is no line, a stroke **3 px** wide is; left over
6 columns the run is 0.0294 of the body, under the line, over 7 columns 0.0343, over it. What it
does not tell: the hand smeared along its way from t 0.3 to 0.7 of its 60 px move reaches back
over the line the first source frame draws there and reads 0.063. The walker of
`tests/video/test_crossfade.py`, legs closing from 16 to 3 degrees: its drawing between, which
the cross-fade reading reads over its line in grey (the reason that reading is no fault), reads
`doubled` 0 in grey and in black outlines and keeps its bytes; its colour blended inside the
drawing's coverage reads 0.098 in grey and 0.37 in black and gives way. Legs closing from 10 to
5 degrees, the cross-fade's lines left inside all three silhouettes run 0.0195 of the body (the
rest of its doubled edge lies on the silhouette, where one source frame is not solid): under the
line, kept.
