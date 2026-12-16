# Set sheet, stop and chain — detail

> video-set-sheet, video-stop and video-chain in full. Main contract: [video-pipeline.md](video-pipeline.md).

## 7. One sheet for a set — `video-set-sheet`

Each direction of a set is cut on its own, and a strip is the union of its own cycle's bodies: a side
walk's cell is wider than a front one's, a direction with a long ear taller. Laid side by side as they
are — a 3×3 board, a sheet for a game engine — the directions stand at different heights and the board
shows it as it plays. `video-set-sheet` lays them on one sheet that a board or an engine can place as it
is:

```bash
sprite-gen video-set-sheet --loop-dir S/loop --view front --loop-dir W/loop --view side@left \
  --loop-dir N/loop --view back --loop-dir E/loop --view side@right --center base.png --out-dir walk-set --name walk
```

- **Rows.** One per direction given, in the compass order **S, SW, W, NW, N, NE, E, SE** — clockwise from
  the viewer, the order a character turns in — whatever order the loops are given in. `--view` names the
  row, as `video-cycle-align` takes it: `front` S, `back` N, `side@right` E, `side@left` W,
  `front_diagonal@right` SE, `front_diagonal@left` SW, `back_diagonal@right` NE, `back_diagonal@left` NW
  (`@left` faces the screen's left). A strip turned over to face the other way is a direction like any
  other. A direction given twice, a front or back view with a side (its picture turned over is not a
  compass direction) and a count of `--view` other than the loops' are refused before anything is written.
- **The centre picture** (`--center`): a transparent still — the set's base, the picture a board shows in
  its middle. A
  still with no transparent background is refused (cut it off first: `sprite-gen cutout`), and so are
  rows without `body_h` beside one.
- **Lengths.** Loops of different lengths, in frames or in frame time, are laid all the same, one frame
  a column and the shorter rows' last cells empty; the record says `same_length: false` and a warning line
  names each direction's length. `video-cycle-align` gives a set one cycle length.

## 8. A walk or run that stops — `video-stop`

A game character that stops running jumps from a running frame straight to its standing picture. Frames made between them (RIFE in-betweens) are the wrong tool: as [loop repair](loop-repair.md) notes, RIFE smears a changed appearance, and where two drawings are too far apart for the flow, legs come out as one shape of fill; a running frame and a separately drawn standing picture are both. Every walk or run clip filmed from a still (image to video) already holds a filmed "stand → set off" at its start: the body stands, sets off, and runs into the gait the loop is cut from. Played backwards from the frame where the clip reaches the loop, that start is the body running into the standing still — filmed frames, no frame made between two others, ending on the clip's first frame, the still as filmed. `video-stop` cuts this as a one-shot clip beside the loop: a strip, its sidecar (`loop: false`, `hold_last: true`), a GIF, a WebP and a report. Played backwards, motion runs backwards (a cape, a planted foot), which is a cost to look at. This example cuts a run's stop and plays it twice as fast:

```bash
sprite-gen video-stop --frames-dir run/frames/keyed --loop run/loop/run.strip.json --out-dir run/stop --speed 2
```

- **Speed and the frame cap.** `--speed 2` plays every other frame (still kept last); `--max-frames N` (at least 2) spaces N frames evenly from the first to the still. Each frame is shown one clip tick (`--fps` defaults to the loop's `source_cut` fps, else 24). Strips wider than 32,000 px are refused; pass `--max-frames` or `--speed 2`.
- **Held cells.** A clip that stalls shows one picture on two or three cells in a row. The frames shown are read for this as filmed (`held_fill.same_steps`), and by default (`--fill-held auto`) each such run's cells after its first are made again with RIFE between the run's first cell and the next pose, as `video-loop` makes a cut played once ([loop repair](loop-repair.md) section 7), on the frames at their own size; a cell made stands where the held cell stood. The stop's opening pose and its closing still (the clip's first frame, held) are kept, and so are a run longer than three cells and a clip drawn on twos or threes. A frame between that the judge refuses keeps the run as filmed, and with no RIFE installed every held cell is played as filmed; each prints a `video-stop: warning:` line, the second naming the install command. These are the only frames a stop makes between two others. `--fill-held off` plays every frame as filmed, with a warning line for each held run. The report and the sidecar record `held_fill` as a loop's does (the held runs before and as delivered, the cells made, the poses over the cells), and the sidecar lists the runs kept as the motion means them as `holds` (`from`, `to`, `kind`, `reason`; `held_fill.intended`), which `inspect-holds` and a scene read as holds meant; a stop with no held cell asks for no frame and is the same pictures as before.

The outputs are `<name>.strip.png`, `<name>.strip.json`, `<name>.gif` (plays once), `<name>.webp` (plays once), and `<name>.stop.report.json` (or `--report PATH`).

## 9. Pieces of clips played as one move: `video-chain`

Pieces of keyed clips on one canvas played as one move, at the time the caller gives. A cut joined from several clips is otherwise put together by hand by the user of the engine. The caller says what only the scene knows. Where the pieces join: a pose alike does not tell a join, a body is joined where its path goes on. When each frame shows: the time is read off a camera and an eye. The engine picks neither. It makes the frames between, judges them, shows no picture again and writes the record. This example joins an over clip and a run clip with a one-frame bridge, a place list, and a list of holds meant:

```bash
sprite-gen video-chain --piece over=clips/over:0:45 --piece run=clips/run:12:70 --bridge 1 \
  --places places.json --key green --fps 24 --holds meant.holds.json --refuse ghost,hole,doubled,held --out-dir chain
```

- **The pieces.** `--piece NAME=DIR:FROM:TO`, repeated, gives the pieces in the order they play: frames FROM..TO, both in, counted from 0 in name order, of the keyed PNGs in DIR or DIR/keyed. The pieces are one canvas, one key and one rate, or the chain is refused (exit 2, nothing touched): every frame the same size; every piece keyed the same way; one rate. Each is read from the `frames.report.json` `video-frames` wrote beside `keyed/` (its report now names the key it read, `key_read`, whichever `--key` it was given; a report that says only `auto`, an older one, speaks for no key), or given with `--key` (green, magenta, white, brightness) and `--fps` for a piece no report speaks for. A report that disagrees with `--key` or with another piece refuses the chain. A piece no report and no flag speaks for is refused. A piece whose frames are opaque is refused: a chain is of keyed frames.
- **The chain and bridges.** The chain is the frames of the pieces in turn, numbered from 0. `--bridge K` makes K frames between a join's two frames, at k/(K+1), and they take places on the chain. Once for every join, or once per join in order.
- **The time.** The time is one of three. By default, the chain runs at its own rate. `--out-fps F` resamples it evenly from its first frame to its last (it needs the pieces' rate). `--places FILE` is a JSON list, or an object's `places`, of a place on the chain for each frame delivered; a place off the chain is refused before anything is touched.
- **Frames between.** A place between two frames is made between them with RIFE and judged as `video-loop` judges a frame it makes (`held_fill.judge`), and made again at another fraction of `align.RETIME_T` within half the place's spacing where it is refused. A place no frame made is taken for is the nearer frame, named on a `warning:` line and in the record.
- **No picture shown again.** The frames delivered are read (`held_fill.same_steps`), and each run of frames showing one picture that the list of holds meant does not name is made again between the poses beside it, as `video-loop` makes a cut played once ([loop repair](loop-repair.md) section 7). The same rules keep a run longer than three frames, the chain's opening pose and its closing pose. `--fill-held off` makes none. A piece drawn on twos or threes (`held.measure` on its own frames) is not filled. `--holds FILE` is a list of holds meant in the format `inspect-holds` reads ([asset tools](asset-tools.md#frames-shown-again)), frames counted on the frames delivered: a hold on it stays and is never made away. Then the frames are read as `inspect-holds` reads a delivery (`qa.holds.inspect`): a frame still showing the picture before it, on no list, fails the chain by its number, exit 1, its frames left in `keyed.refused/` and no `keyed/` handed over. List a hold meant, or change the places or the pieces.
- **The faults that refuse a frame.** By default every fault the judge can find refuses a frame: `smear`, `outline`, `ghost`, `torn`, `hole`, `doubled`, `contact`, `held`. `--refuse FAULT,FAULT` names those that refuse. Which faults to leave out is the caller's to decide by looking at the material, as the time of a scene is; the engine does not pick. An example of why: art painted without a line reads as outline loss on every frame RIFE makes, since the dark line judges alone there, where it may be the material's own and no fault in it. The judge and its bars do not change. A name that is no fault is an error, exit 2. Three things refuse whatever `--refuse` says: `held` (a frame that shows a picture beside it is no frame between), the bar a frame made off its own time must stand under (`align.RETIME_WINDOW_MAX`), and the final reading. A fault found and not refused stays on that frame's record (`kept_faults`) and on a `warning:` line naming the frames. The record opens with the faults this run refused for (`refuse`).
- **No RIFE.** With no RIFE installed, a frame to make takes the nearer frame, with a `warning:` line naming the install command, and the record says so (`rife`). `--gate` fails it, exit 1. A chain with nothing to make needs no binary and says nothing. A RIFE that is installed and fails is an error, exit 2.
- **A chain that reads nothing.** A chain that reads nothing is an error, exit 2, never a chain with none shown again: no piece draws a figure, no frame read against the frame before (a chain of one frame), or none of its joins can be read. One join that cannot be read beside others that can is a `warning:` line.
- **Outputs and exit codes.** The outputs are `keyed/` (`frame-0001.png` on, a frame of a piece byte for byte as it came, a chain with nothing to make being copies of its frames), or `keyed.refused/`, and the report. An earlier run's `keyed/` and `keyed.refused/` are removed when the frames are read to be made, so a failed run hands over no old frames. Inputs and outputs that overlap are refused. The exit codes are 0 on success, 1 where a frame shown again is on no list (or `--gate` with no RIFE), and 2 on an error.
- **The record.** The report is `chain.report.json` (or `--report PATH`). It records `refuse`, `key`, `canvas`, `fill_held`, `gate`, and `pieces`. Under `joins`: each join's `from` and `into`, its pose distance `steps` in steps of the two pieces (the median step between their neighbouring frames, on the pose reading `video-stop` uses, `gait_fallback.poses`), and `closer`: the frame pairs within `--near` frames of it (default 6) whose poses are closer, nearest first, at most 5, with `closer_found` counting them all (these are told and never taken; `reads` false with `why` where it cannot be read). Under `chain`: `frames`, each piece's places, and `bridges`. Under `time`: the time settings. Under `frames`: each frame's `frame`, `place`, `source` (`{piece, frame}`, or `{between: [a, b], t}`, with `bridge: true` for a join's), its judged values (`judged`), its refused tries (`refused`), `kept_faults` and `nearer_frame` where they apply. It also records `held_fill`, `interpolator`, `drawn_pieces`, `holds`, `read` (the final reading), `rife`, `status`, `warnings`, and `error`.

### What it takes from sprite-gen

`video-chain` plays pieces of keyed clips as one move, using sprite-gen's existing rules where they answer a question the verb asks. A part that is its own says why.

| Part | Taken from | Owner of the rule |
|---|---|---|
| A frame at a place between two frames, and its tries | `held_fill.at_times`; the fractions and the bar, `align.RETIME_T`, `align.RETIME_WINDOW_MAX` | [loop-repair.md](loop-repair.md) section 7 |
| The judge | `held_fill.judge`, unchanged | [loop-repair.md](loop-repair.md) section 4 for the faults |
| A run made again and what is kept | `loop.fill_cut`, `held_fill.fill`, its lines `loop.fill_lines` | [loop-repair.md](loop-repair.md) section 7 |
| One picture or two | `held_fill.same_steps` | [loop-repair.md](loop-repair.md) section 7 |
| An even resample | `held_fill.times` | [loop-repair.md](loop-repair.md) section 7 |
| The final reading and the hold lists | `qa.holds.inspect`, `alpha_figures`, `read_lists`, `for_scene`, `NothingRead` | [asset-tools.md](asset-tools.md#frames-shown-again) |
| A piece drawn on twos or threes | `held.measure` | [loop-repair.md](loop-repair.md) section 7 |
| Pose distance | `gait_fallback.subject_boxes`, `gait_fallback.poses` | Section 8 of this document (`video-stop`) |
| RIFE located once a frame is asked for, and its install line | `loop._located`, `rife.RifeNotInstalled`, `rife.install_command` | |
| Overlapping inputs and outputs, the refused folder | `runio.refuse_overlap`, `frames.refused_dir` | [run-contract.md](run-contract.md) |
| The report's identities | `evidence.engine_identity`, `evidence.source_identity`; `loop.write_loop_report` | |

| Part | Why it is new |
|---|---|
| Reading a piece and refusing several that differ (`read_piece`, `_one_key`, `_one_rate`, `_canvas_and_box`) | No other verb takes frames from several folders. |
| The join's reading (`read_join`) | `video-stop` reads one distance to a loop, and nothing looks at frame pairs either side of a join. |
| The nearer frame with no RIFE (`_nearest`) | `held_fill.at_times` needs an interpolator. |
| Each place's spacing (`_spacing`) | `held_fill.upsample` has one rate, a list of places has none. |
| Which faults refuse (`held_fill.FAULTS`, the `refuse` argument through `held_fill._made`, `at_times`, `fill` and `loop.fill_cut`) | The judge had no way to hear what a caller knows of a material. None leaves every other verb as it was. |
| `video-frames`' `key_read` (`frames.key_kind`, split out of the function that read it) | A report that said only `auto` did not say what the frames were keyed on. |
