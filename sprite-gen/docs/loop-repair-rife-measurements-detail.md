# RIFE measurements detail — where, setting, model, torch comparison

> Detail for [loop-repair-rife-detail.md](loop-repair-rife-detail.md). Open when changing the model, augmentation, backend, or a bound these numbers justify, or when quoting a timing or cost. The choices themselves and their current costs are in the main document; this file is the evidence behind them, with dates.

## Where — measured 2026-10-03

One real pair: two frames of a Lite side walk two apart (545 x 544, premultiplied), the frame
between them as the truth. Time per RIFE call, wall clock, process start included.

| Where | How | Time per call | Mean abs error vs the true middle frame |
|---|---|---|---|
| Local Mac, M4 Max | Apple GPU through MoltenVK (`-g` auto) | 0.33–0.41 s | 3.32 (the frame either side: 7.77) |
| Local Mac, M4 Max | ncnn CPU path (`-g -1`) | 0.28–0.39 s | **39.3 — wrong output** |
| Modal, Linux, default reservation (as `run_job`) | Mesa llvmpipe software Vulkan (`-g` auto) | 2.8–3.0 s (first call 6.9 s) | 3.32 |
| Modal, Linux, `cpu=2` | llvmpipe | 1.6–3.0 s over two runs (first 4.3–7.4 s) | 3.32 |
| Modal, Linux, `cpu=8` | llvmpipe | 2.7 s (first 6.6 s) | 3.32 |
| Modal, Linux, `cpu=2` | ncnn CPU path (`-g -1`) | 0.72–0.85 s | **39.3 — wrong output** |

Read:

- **llvmpipe gives the same frame as the Apple GPU**, to the third decimal of the error. It is
  the CPU route on Linux. The binary's own CPU path (`-g -1`) is fast and wrong on both
  platforms with this model; the engine never passes it.
- The first call in a fresh container compiles llvmpipe's shaders (4–7 s); later calls in the
  same container do not.
- More cores barely help (8 cores: 2.7 s against 2.8–3.0 s), so the default reservation is
  the right size.

## Which setting — measured 2026-10-15

What there is to choose (read 2026-10-15):

| Source | Newest | What it offers |
|---|---|---|
| [nihui/rife-ncnn-vulkan](https://github.com/nihui/rife-ncnn-vulkan/releases) | release 20221029, 3.14.0's and before | models up to `rife-v4.6`; `-x`, spatial test-time augmentation (the pair run as its eight flips and transposes, the results averaged); `-z`, temporal (the pair run both ways in time as well); `-u`, a mode for 4K frames |
| [TNTwise/rife-ncnn-vulkan](https://github.com/TNTwise/rife-ncnn-vulkan/releases) (a fork) | release 20250112 (an 830 MB zip), the one the main document pins since 2026-11-01 | adds `rife-v4.25`, `rife-v4.25-lite` and `rife-v4.26` (and `-v4.25-heavy`, `-v4.26-large`, which Practical-RIFE does not list); its README marks `-x` and `-z` "deprecated with rife-v4.25" |
| [hzwer/Practical-RIFE](https://github.com/hzwer/Practical-RIFE) (the weights) | 4.26 (2024-09-21) and 4.25.lite (2024-10-20); no model since | "recommended to choose 4.25 by default for most scenes" |

Chosen then, and still how `rife-v4.6` runs: **`rife-v4.6` with `-x -z`**: the pair is run as its eight
flips and transposes and both ways in time, and the results are averaged, so a frame made from a to b is
the one made from b to a. The fork's models were not used until `rife-v4.25` was measured on real cuts
([Which model](#which-model--measured-2026-11-01) below).

What each setting makes of the synthetic pairs of `tests/video/test_rife.py`: every setting through
the engine's own `rife.between`, named by `SPRITE_GEN_RIFE_TTA`, read with its own measures
(`rife.smear`, `rife.ghost`, `interpolation_quality.faults`), on a Radeon Pro 570 (an Apple M4 Max
gives the same within three percentage points):

| `rife-v4.6` with | legs crossing far (`_walker` 20/−20 and −5/5, t 0.5): outline lost a→b, b→a; ghost | a short step (10/−10 and 4/−4, t 0.5): outline lost, worse way | legs walking through each other (`_legs`): dark added at t 0.25 / 0.5 / 0.75 |
|---|---|---|---|
| nothing | 29 %, 24 %; 0.0096 a→b (a ghost) | 3.6 % | −1.0 / −2.0 / −0.9 % |
| `-x` | 28 %, 25 %; none | **5.3 %** (over the 5 % bar) | −2.6 / −2.3 / +1.4 % |
| `-z` | 29 %, the same both ways; 0.021 (a ghost) | 4.0 % | −1.4 / −2.6 / +0.4 % |
| **`-x -z`** | **26 %, the same both ways; none** | **1.7 %** | +1.3 / −2.2 / +2.1 % |

Only `-x -z` makes the frame between legs that cross far the same both ways and leaves no ghost
there, and it loses the least of a short step's outline: `-x` alone is not symmetric and loses 5.3 %
of the short step's outline one way, over the 5 % bar, and `-z` alone leaves a ghost band where legs
cross far. Where the legs cross (t 0.5) none adds dark. Either side, the flips keep the near leg's
outline whole over the far one — a line each neighbour draws in another place, not the black fill
2.24 left (6 % of the body at t 0.5, `test_real_rife_between_crossing_legs_adds_no_black`).

Time per frame made (two calls, wall clock, process start included; the CPU seconds, all cores,
after it), on the walker of those pairs — legs crossing far and the short step, t 0.5 — drawn
280 × 520, and drawn 520 × 900 on a 960 × 960 frame (the size of a 720p clip's frame):

| `rife-v4.6` with | Mac M4 Max, GPU, 280 × 520 / 960 × 960 | Modal `cpu=2` (`run_job`), 280 × 520 | Modal `cpu=2`, 960 × 960 | Modal default request (`run_align`), 960 × 960 |
|---|---|---|---|---|
| nothing | 0.64 / 1.06 s | 2.2–3.7 s (8–24 CPU s) | 4.3–6.2 s (32–46) | 4.6–4.8 s (33–35) |
| `-x` | 0.70 / 1.29 s | 7.1–15.8 s (59–184) | 22.7–31.4 s (296–436) | 26.3–26.5 s (327–328) |
| `-z` | 0.65 / 1.08 s | 2.7–5.4 s (17–47) | 7.3–10.3 s (76–111) | 8.0–8.5 s (80–84) |
| **`-x -z`** | **0.76 / 1.59 s** | **11.7–29.8 s (120–366)** | **44.0–60.5 s (596–874)** | **49.2–50.6 s (635–650)** |

On the Mac's GPU the augmentation adds a tenth of a second a frame at 280 × 520 and half a second at
960 × 960: the process start is most of a call. On Modal's CPU it is 15 to 19 times the plain call's
CPU. Each Modal range is two runs, and hosts differ: the same 280 × 520 frame took 11.7 s on one and
29.8 s on the other. llvmpipe gives the Mac's frame there as before (a mean difference of 0.006 to
0.76 of 255 a byte, every setting; the outline reading within two percentage points). The first
frame in a container takes longer (llvmpipe compiles its shaders).

## Which model — measured 2026-11-01

Chosen: **`rife-v4.25`, padded to 128, with no augmentation**, through TNTwise's 20250112 binary, the
model Practical-RIFE recommends "by default for most scenes". It was chosen on five loop cuts filled
24 → 60 fps by `held_fill.upsample` (section 7), each read for the poses that come out
(`held_fill.reading`): three public cuts drawn with thick lines, kept as `tests/fixtures/rife-cuts`
(`tests/video/test_rife_cuts.py`), and two drawn with thin lines, which are private and measured outside
this repository. On the public three, through the binary on an Apple M4 Max GPU and through
Practical-RIFE 4.25's own code in PyTorch (its published float32 weights, on the same GPU), each padded
to 128:

| Cut (frames filled, 24 → 60 fps) | `rife-v4.6`, `-x -z`: poses, frames taken | `rife-v4.25`, binary: poses, taken | `rife-v4.25`, PyTorch: poses, taken |
|---|---|---|---|
| knight's walk (26 frames, 65 cells) | 42, 17 | **40**, 15 | 41, 16 |
| Pip's run (26 frames, 65 cells) | 40, 20 | **39**, 19 | 39, 19 |
| Pip's jump (29 frames, 72 cells) | 67, 52 | **67**, 53 | 67, 53 |

- **The binary and PyTorch take the same frames** on Pip's run and Pip's jump. On the knight's walk
  PyTorch takes one more, cell 6 at t 0.2, a frame on the bar (below, "Known limits"). The tests hold the
  binary's numbers: the knight's walk at least 40, Pip's run and jump within one of 39 and 67, and Pip's
  jump the very frames PyTorch took.
- **Padded to 128, not 64.** The binary pads `rife-v4.25` only to 64 itself; handed Pip's jump so, it took
  64 poses from 48 frames. Padded to 128 by the engine, as Practical-RIFE pads it at scale 1, it takes 67
  from 53, PyTorch's. `rife-v4.6` is handed each image as before, and its frames do not change.
- **The feet hold.** Where a planted pair's feet stand still, the frame made between them was dragged
  2 px sideways and 2 px up over the feet band, and read by `held_fill.still_kept`'s windows: on the
  knight's walk (88 such frames) and Pip's jump (91) every one the windows caught for `rife-v4.6` they
  catch for `rife-v4.25` (knight's walk 43 sideways and 77 up, Pip's jump 86 and 42, both models alike);
  Pip's run has no still feet to drag.
- **`rife-v4.6` is 3.14.0's to the byte.** This binary with `-x -z` made 20221029's frames on all three
  cuts, every cell; a cut with no held cell runs no RIFE and is the same bytes whichever model is named
  (`test_a_cut_with_no_held_cell_runs_no_rife_and_is_the_same_bytes_whichever_model`).

Time: a cut took 5 to 7 minutes of the binary on the Apple GPU with `rife-v4.25` (300 to 400 s of RIFE,
225 to 275 frames tried). On the synthetic pairs of `tests/video/test_rife.py`, where legs walk through
each other (`_legs`), `rife-v4.25` adds dark of +0.4, +0.4 and +1.8 % at t 0.25, 0.5 and 0.75, against
`rife-v4.6`'s +1.3, −2.2 and +2.1 %: under the 3 % bound either way, though where the legs cross (t 0.5)
it adds a little where `rife-v4.6` adds none.

### Known limits

- **The knight's walk takes two poses fewer than with `rife-v4.6`** (40 against 42). Cells 2, 34 and 36,
  which `rife-v4.6` filled, are refused for `rife-v4.25` by the binary and by Practical-RIFE's PyTorch
  alike. Cell 6, asked at t 0.4, is refused by the binary: its frames at t 0.25 to 0.55 by the outline and
  ghost readings (with contact or a doubled limb), and its frame at t 0.2, which no fault refuses, because
  made off its time its ghost band reads 0.00602 in its worst window, over `align.RETIME_WINDOW_MAX`
  (0.006). Practical-RIFE's own PyTorch read it under the bar and took it; the torch backend, on the
  binary's float16 weights, reads 0.00602 too. A thick line that sits on a bar tips one way or the other
  with the weights and arithmetic that make the frame: a threshold that wobbles, left to the plan that next
  tunes the judge.
- On small synthetic sprites `rife-v4.25` sometimes makes the frame between held cells show a neighbour's
  picture again; it is refused (`held`), tried at another time and the cells kept as filmed, with a
  warning (the once-return punch of `tests/video/test_play.py`, the application's walk of
  `tests/video/test_ghost_given_way.py`).
- Where a tail swings across a hand (`tests/video/test_loop_overlap.py`'s third walker), `rife-v4.25`'s
  frame at weight 0.7 keeps the hand whole but fades the tail over the legs, and no reading refuses that
  (section 2, "A part torn").

## Torch backend against the binary — measured 2026-10-21 and 2026-11-01

Measured on synthetic walkers with `rife-v4.6`, 2026-10-21, and with `rife-v4.25`, 2026-11-01, the pick
run again on the same ten candidates by the same rule:

- **The same verdicts.** The seven pairs of `tests/fixtures/rife-walkers` picked for `rife-v4.6` (clean
  steps, an outline lost where legs cross far, a ghost band, parts torn, a cross-fade to look at) get the
  same faults and looks from the binary on an Apple GPU, the binary on llvmpipe and the torch backend on
  a CPU, each reading at least a tenth of its bound away from it (of ten candidate pairs, two more met
  the rule and were not added, and near50 was left out for a torn reading 8 % from its bound on
  llvmpipe); run again for `rife-v4.6`, the pick gave the same seven. With `rife-v4.25` nine of the ten
  meet the rule, and six are recorded for it: near25, far50, mid50, cross50, bnear50 and bfar33 (near50,
  far25 and swap50 met the rule and were not added; near50 and far25 are near25's and far50's pairs at
  another t with the same verdict). bfar50 does not meet it: its verdicts differ on llvmpipe, where the
  binary reads a cross-fade look over its bound (0.01645 against 0.015) and the torch backend on that
  CPU does not (0.01198), the faults the same, and its least margin there is 0.097 of the bound; on the
  Apple GPU the binary reads it under (0.0113). With `rife-v4.25` no candidate reads a cross-fade look
  clear of its bound, so no `rife-v4.25` pair checks the look; `rife-v4.6`'s bfar50 still does. The tests
  keep it: the torch backend judges `rife-v4.6`'s seven as the binary did, from the binary's recorded
  `rife-v4.6` frames, on a machine with no binary, and where both run the binary and the torch backend
  judge each model's pairs alike, listed in `tests/fixtures/rife-walkers/walkers.json` under `alike`
  (`rife-v4.6`, run by name, on its seven; `rife-v4.25` on its six).
- **Frames as close as two GPUs'.** Against the binary's frame on the Apple GPU, the torch backend's
  lies 0.005 to 0.052 of 255 apart on average and 11 at most (premultiplied RGBA in the box either
  covers), and the binary's own frame on llvmpipe 0.007 to 0.25 apart and 76 at most: closer on six of
  the seven pairs, the seventh 7 % further.
- **Time** (a 960 × 960 frame of the walker drawn 512 × 768, legs crossing far and the short step, t
  0.5, after a warm call):

| | `-x -z` frame | plain frame | read (`-x -z` frame and sixteen passes) |
|---|---|---|---|
| binary, Apple M4 Max GPU | 1.27 to 1.37 s | 0.77 to 0.82 s | 12.6 to 13.2 s |
| torch backend, Apple M4 Max CPU (12 threads) | 3.3 to 3.6 s | 0.38 to 0.40 s | 8.8 to 9.0 s |
| binary, Modal `cpu=2` (llvmpipe), one cold call each | 127.7 to 131.5 s | 9.3 to 9.5 s | not run |
| torch backend, the same Modal container, 2 threads | 22.6 to 28.5 s | 1.5 to 1.7 s | 45.1 to 46.1 s |
| torch backend, Modal NVIDIA T4 (CUDA), in its process | 1.36 to 1.41 s | 0.32 to 0.36 s | 3.9 to 4.1 s |
| torch backend on that T4, from a `cpu=2` host without PyTorch (`SPRITE_GEN_RIFE_EXECUTOR`, a Modal call each) | 1.49 to 1.52 s | 0.46 to 0.49 s | 4.0 to 4.1 s |

On the T4 (driver 610.57.04, PyTorch 2.13.0 for CUDA 13.0, cuDNN 9.20, 2026-10-22) the frames made
through the executor, from another container of the same image, are the bytes made in the T4's own
process: both walkers' frames, plain frames, and reads with their disagreement. The executor adds 0.1 to
0.2 s to a frame, a read takes as long as in the process, and the probe, a T4 container's cold start,
took 8.4 s.
