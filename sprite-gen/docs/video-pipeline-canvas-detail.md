# Canvas and prop plate — detail

> State canvas, gait room, key normalization, and the obstacle plate painted and erased. Main contract: [video-pipeline.md](video-pipeline.md).

## 1. Canvas — the input frame decides the output frame

Grok Imagine keeps the input image's framing and **ignores `aspect_ratio` on
image-to-video**. So the canvas
is a property of the motion state, owned by one table (`STATE_CANVAS`).

A still cropped
at the crown gets only the quarter — pass `--headroom 0.26` or more for an overhead swing.

`--shape tall|wide|square` overrides the row; `--headroom` / `--lead` / `--trail` tune the room
(`--trail` is the empty fraction of the width kept behind the subject, for a weapon drawn
back before the strike); `--facing left` mirrors the wide layout. A still whose corners are not one flat colour
is refused — a non-flat background cannot be extended without guessing.

**A walk or run from the side keeps room around its still (`GAIT_ROOM`).** Filmed from the side, the stride
reaches in front of the standing silhouette; behind it, the stride and a part that trails behind the body (a big
tail, a long coat) swing past it, in the picture's plane. When either meets the left or right edge, `video-frames` refuses the
clip ([section 3](#3-frames--extract-key-check-the-edges)). So the `walk` and `run` rows read the still's room
(`canvas.gait_room`) when the view is `side`. The room is the empty columns between the silhouette and the left and right edges of the square the row
makes of the still (`max(w, h)` wide, the still centred, so a still taller than it is wide gains room on either
side). It is counted on two sides: in front of the subject (the way it faces) and behind it, each as a fraction of
the silhouette's height. The silhouette is every pixel of the normalized still that is not the exact key
(`canvas.subject_box`; on a `--key white` base, every pixel more than the corner tolerance off the corner colour).
Each side keeps its `GAIT_ROOM`: 0.15 of the silhouette's height in front, for the stride, and 0.25 behind,
for the stride and whatever trails behind the body. A side that keeps less gains the whole pixels it lacks, and the square grows by the same number of rows, all of them above the still. So the frame stays
square and the still is never scaled. A still that leaves the room on both sides gets the canvas it got before, byte for byte.

The square is widened rather than moved to the 16:9 wide row: a walk is filmed at 1:1, and the wide row
(`GAIT_WIDE`, 0.28 in front and 0.20 behind) films a square still's subject at about two thirds of the height a
1:1 clip gives it. Only the side view is read (`ROOM_VIEWS`): a diagonal walk strides half into the picture, and
a front or back walk wholly into it. A run is read at the walk's bounds.

The report's `room` records the view, the silhouette box on the still, `front_px` / `behind_px` and their
fractions `front` / `behind`, `need` / `need_px` (each side's bound),
`short` (the sides under the bound, front first), `added_px`
(the columns each side gained) and `added_rows` (the rows the square gained above the still). A widened canvas's
`why` says why. `video-set` passes each item's view and copies
`room` into the item's `canvas` (with the `why` when the square was widened). `video-canvas` reads the room only
with `--view side`; without `--view`, the canvas is the state's row as before. `--shape square` keeps the
still's own square whatever its room, `--shape wide` frames a walk or run on `GAIT_WIDE` as before, and
`--fit tight` adds no room.

What the room takes from sprite-gen, and what is new:

| Part | Taken from | Why |
|---|---|---|
| The silhouette on the still | `canvas.subject_box`: the reading `--fit tight` makes of the subject's rows, widened to its columns (`subject_rows` became `subject_box`; tight reads its rows from it, byte for byte) | One reading of where the subject is on a still the canvas normalized |
| The background it is read on | `canvas.normalize_key`: the `cutout` matte's alpha-0 set repainted to the exact key, the pixels `video-frames` erases | The silhouette is what the clip's frames will keep |
| The square it is read in, and the placement | The square row of `pad_canvas` (`max(w, h)`, the still centred and standing on the bottom edge) | The room is counted in the frame the clip is made from |
| The view names | `handedness.VIEWS`, which `video-prompt --direction` and `video-set --base` take | One vocabulary for the view |
| The gate the room keeps the clip off | `video-frames`' edge-contact check (`frames.edge_contact`, `frames.classify_edge_contact`), unchanged | The canvas cannot see the clip; the gate still judges it |
| Written new: `gait_room`, `GAIT_ROOM`, `ROOM_VIEWS` | — | No engine function reads, before a clip exists, the room a motion needs around a still. `frames.extract.safe_area_fit` judges a finished frame's size against a sheet cell's safe area, a centred fit rather than the room on one side of a still. The edge check reads frames once the clip exists. |

**`--fit tight` adds no room.** It is the framing for a fixed body height at a low
clip resolution: the room above makes the subject a small part of the clip, and a
`--body-height` target then has to upscale it. A motion that leaves the frame is clipped: pair it
with `video-frames --allow-subject-edge-contact`.

**The canvas owns key normalization.** Image models paint "`#00FF00`" a little
differently every run and the video model reproduces
the input colour almost exactly. So when
the flat corners are a green/magenta key at *any* brightness (`--key auto`, the
default; `--key green|magenta` to insist, refused when the corners are not that
family), the still's background is repainted to the **exact declared key** and the
padding is that same pure key. A corner that survives the matte fails loud
(the still is not on a key the engine can cut). `--key white` keeps the old behaviour: no
chroma key, the padding is the corner colour.

### Prop plate: `--prop-plate`

A move over an obstacle (a vault, a jump over a low wall) needs something to clear. When asked in words for a wall in the background colour, a video model draws a black slab, and keying leaves that slab in the keyed frames. The obstacle is therefore painted into the still the clip is made from as a flat magenta plate, RGB (255, 0, 255), on the green key, which keying does not take and a later erase pass removes. `video-canvas --prop-plate` (off by default) paints this plate in front of the subject on the side it faces (`--facing`), standing on the subject's foot row (the plate's bottom row is the subject's bottom row). Sized from `canvas.subject_box` on the canvas whose background was normalized to the exact green key, its height is 0.49 of the subject height, its thickness is 0.20, and its near side is 0.84 of the subject height ahead of the subject's front. The flag requires a green key and `--report`. A run writes no canvas and refuses if the key is not green ("--prop-plate paints a magenta plate on a green key"), if `--report` is omitted, for state `effect` ("an effect keeps its source canvas; drop --prop-plate"), or if the plate falls past the canvas edge on the facing side ("frame the subject with room in front (--shape wide, --lead)"). The report records `prop_plate`: `box` (left, top, right, bottom in canvas pixels, right and bottom one past), `rgb`, `subject`, and `of_subject_height` (`height`, `width`, `gap`). This box and colour (`rgb`) are the single values used for painting and erasing; `video-frames` reads them from the report with no second copy, the colour being the one the plate's front, side, and top are found by.

`video-frames --prop-plate <canvas report json>` takes the canvas report path, joining the inputs a run never overwrites. It is checked before frame extraction and refused before keying if the file is not a canvas report or holds no plate ("holds no plate; the canvas was made without --prop-plate").

A video model told to keep the camera still can pan anyway, following the subject, and can turn the plate the subject pushes off, so after the first frames the plate is no longer where the canvas placed it. The plate is therefore found in each frame, on the frame as decoded, by the box and colour (`prop_plate.rgb`) in the canvas report (a report without `rgb` is refused before anything is keyed, with `video-frames: --prop-plate: <path> holds no plate colour (prop_plate.rgb); make the canvas again with video-canvas --prop-plate`). The canvas box is carried onto the frame by the ratio of frame size to canvas size, rounded outward on each axis (`start_box`). Each frame is searched in a window reaching the plate's diagonal (measured on `start_box`) past a box on every side: `start_box` on the first frame, and the box found last on every later frame. A frame where no plate is found leaves the last box as it was. The plate's front pieces are the pixels within 48 of the plate's colour on every channel, joined side by side or at corners, each holding at least 1% of the plate's area on the frame (`PIECE_SHARE`). The front is every pixel of its colour in the box its pieces span, so a plate the subject in front of it cuts in two is found whole.

With the camera following the body, a video model can also draw the flat plate as a box with thickness: a shaded side beside its front and a top above it, the plate's colour darker. After the front is found, the side and top are found in the same window: pixels that are a shade of the plate's colour, meaning the plate's colour times a brightness `k` between 0.4 (`SHADE_LEAST`) and 1 (`k` is the least-squares fit, pixel dot colour over colour dot colour), with each channel within `k` times 48 of `k` times the colour so the tolerance darkens with the colour. They count only when joined to the front side by side or at corners (directly or through other shades), and only in pieces of shades of at least 1% of the plate's area on the frame each (`PIECE_SHARE`, the same floor the front's pieces have). What is not read as a side: a shade the subject holds apart from the plate (not joined to it); the dark magenta a codec mixes where the subject's outline crosses the plate (too thin a piece); and a sliver of side the subject hides all but less than the piece floor of (the 4 px rim takes that sliver). No skin is a shade: of eight skin tones tested, mixed with the plate's colour as a codec blends an edge, the darkest (92, 51, 23) is read as a shade only from 0.47 of the plate's colour and a light one (238, 206, 178) from 0.78; black and the plate's colour at 0.35 of its light are not shades, while at 0.4 it is one. The box the frame reports spans the front and the side and top, and the next frame is searched from it; `tilt` is measured on the front alone.

On a passing run, every keyed frame where the plate was found is erased before handover, within a 4 px rim (`rim`) around the plate's pixels (now the front, side, and top), each way and diagonally. The erasure is evaluated on the frame as decoded, not on what the matte or the edge pass made of it. The plate's found pixels become fully transparent, as does any pixel within the rim where red and blue lead green by more than 35 and are within 90 of each other (the plate, its edge, or a subject edge pixel the codec tinted magenta), or where it is the line the plate's edge blends into the key. The codec's 4:2:0 chroma leaves that line neither colour (a grey, a dark magenta, a pale green), so it is read by where and what it is: within 2 px of a pixel of the key's colour (each channel within 48 of the key), its luma (the Rec. 601 weights) within 40 of the span between the plate's luma and the key's, and its hue on the axis between them (red and blue within 40 plus 0.35 of how far their mean is from green). The codec can also ring a blue grey into that line, which no colour rule tells from denim, or a pale green just past it, which lies past the 4 px rim of the plate's pixels, and a model can draw a box's far edge darker and redder than any shade, neither a shade nor read by the magenta rule, with a grey line beyond it, so what is left after the colour rules goes as well when it lies in a piece (opaque pixels joined side by side or at corners) wholly within 4 px of what the plate's pixels and the colour rules took. The subject in front of the plate keeps its pixels: its skin, cloth, and hair lie off the plate-to-key axis, its dark outline is darker than that luma span, its white is lighter, and a part of the subject reaching past that 4 px reach stays, with the rest of the line where its pixels touch it. Refused runs keep the plate in their refused folder.

The frames report adds `prop_plate`: `canvas_report`, `start_box`, `rim`, `frames`, `frames_changed`, `erased_px`, `not_found` (the frames no plate was found in), `touching` (the frames where opaque pixels stay within the rim: the plate meets the subject), `side_touching` (the frames with `side_touch_px` above 0), and `rows`, one per frame, with `frame`, `found` and, where the plate was found, `box` (frame pixels spanning the front and the side and top, right and bottom one past), `plate_px` (the front's pixels), `side_px` (pixels of the side and top found joined to the front), `tilt` (degrees the front's long axis is turned from upright, clockwise on the frame positive), `erased_px`, `touch_px`, and `side_touch_px` (opaque pixels that stay within 4 px of the side and top). A run encountering such frames prints a warning line for each list, naming the first six frames and counting the rest: `--prop-plate: no plate found in N frame(s) (...)` (nothing was erased there, so any of the plate they show is still in them), `--prop-plate: the plate meets the subject in N frame(s) (...)` (look at those frames), and `--prop-plate: the plate's shaded side or top meets the subject in N frame(s) (...): they went with the plate, and within 4 px of them the subject's pixels stay but for those tinted magenta; look at the subject's edge there`.

The edge pass (`--decontam`, see [Chroma and alpha](chroma-alpha.md#decontam--give-the-edge-the-subjects-own-colour-back)) learns the subject's palette on the first frame it runs on, where the plate stands as opaque as the subject. With `--prop-plate`, the plate's place on that frame (its front, side, and top pixels and the 4 px rim around them) is left out of what the palette is learned from, and out of the interior whose key-hued share decides whether the palette is key-free, so the plate's magenta and its shades are not learned as colours the subject owns. Without `--prop-plate` the pass learns as before. `video-loop` cuts of erased frames carry no plate; `video-set` does not paint or erase a plate.

What the erase leaves to the eye: a grey of the subject's own that lies between the plate and the key, against the plate, goes with the blended line; a piece of the subject the plate cuts off wholly within 4 px of what the plate's pixels and the colour rules took goes with the plate, while the rest of an edge line stays where the subject's pixels touch and reach past it; and a frame no plate was found in (the subject covers all of it, or it moved further than its own diagonal from the last frame) keeps whatever of the plate it shows. The warning lines name those frames. In 28 synthetic tests (a clip whose plate slides 4 px a frame with one frame turned 12 degrees and one frame without it, a fixed plate drawn 1 px off in two frames, a `boxed` clip panning 4 px a frame where from the fifth frame the plate is drawn as a box with a shaded side (178, 0, 166) and top (200, 0, 196) widening 1 px a frame up to 10 px and a dark far-edge line, and a figure crossing in front of the plate and resting a hand on its top by its side in the eighth frame of `boxed`), no pixel of the plate, its side or top, or the line round them, and no magenta, is left in any keyed frame of the three clips, each row's `side_px` lies between the drawn side and top shrunk and grown by 1 px (0 in frames without a side) and `plate_px` stays within 5% of the drawn front where the figure is clear of it, the figure (hand included) loses only edge pixels the codec tinted magenta (at most 2 a frame inside its core; in the hand frame 12 of the arm's 942 pixels go against 9 in 4.2.0, none of its core), and away from each frame's plate the frames are byte-identical to the frames keyed without `--prop-plate` (edge pass off). No other guard, retry, or measurement is added.

```bash
sprite-gen video-canvas --still still.png --out canvas.png --state jump --key green --facing right --prop-plate --report canvas.json
# film canvas.png into clip.mp4 (section 2)
sprite-gen video-frames --clip clip.mp4 --out-dir frames --key green --reference canvas.png --prop-plate canvas.json
sprite-gen video-loop --frames-dir frames/keyed --out-dir loop --fps 24 --state jump
```
