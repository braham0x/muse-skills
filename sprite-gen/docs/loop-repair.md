# Loop repair — RIFE in-betweens for jump frames, the jolt index, one cycle per set

> Owns: RIFE (model, backends, install, without it), jump repair, flow reading, eased retime, part pop, seam bridge, jolt/gates, step counting, cycle alignment, redrawn wrap (`--wrap-blend`), held cells/`--out-fps` · Index: [docs/README.md](README.md)

A walk loop can hitch though every still looks right: the model redraws hair each frame and a ponytail lands elsewhere. Here RIFE only makes frames between neighbours of the *same* walk (motion changes, appearance does not) — not [frame-interpolation.md](frame-interpolation.md) (generative; RIFE smears changed appearance) or [seamless-video-loop.md](seamless-video-loop.md). Exact report fields, warnings, measurements: detail files at the end.

## 1. RIFE — what runs, where, and what it costs

Default: TNTwise [rife-ncnn-vulkan](https://github.com/TNTwise/rife-ncnn-vulkan) **20250112**, model **`rife-v4.25`**, no augmentation, external binary. Images zero-padded top-left to a multiple of 128, result cropped (binary alone pads to 64, took fewer frames). `rife-v4.6` (≤3.14.0, same zip) only when named (`SPRITE_GEN_RIFE_MODEL_NAME`/`_MODEL`), as it ran: `-x -z`, images as-is, byte-identical to 3.14.0. `SPRITE_GEN_RIFE_TTA` is v4.6-only; augmentation for v4.25, unknown model, misnamed model directory, name/directory disagreement: refused. SHA-256 pins: [rife detail](loop-repair-rife-detail.md).

**Torch** (`SPRITE_GEN_RIFE_BACKEND=torch`): same model in PyTorch for a GPU the binary cannot use (CUDA, no Vulkan); weights from the binary's model files after SHA check; v4.25 pads 128, v4.6 pads 32 and reproduces `-x -z`. Nothing falls back — torch chosen, binary neither sought nor run; device `cuda` (default)/`cpu` never traded, `mps` refused. Missing PyTorch/model = not installed; wrong backend/device, unpinned files, device failure = RIFE that fails. CUDA deterministic (no TF32); full identity (backend, model bytes, code, PyTorch, GPU/driver/CUDA/cuDNN or CPU ISA) keys `--between-cache`. Reports: `interpolator.kind`/`model`, `binary_calls` or `runs`.

**Executor** (`SPRITE_GEN_RIFE_EXECUTOR=module:attr`, torch only): GPU-less host sends to `rife_torch.serve` elsewhere; no device named here. Probe once, hold identity; changed executor fails naming what differs. One GPU type, same sprite-gen/model both sides, no redeploy mid-run; errors fail, never retry. ≤53 calls/`video-loop`.

**Install:** `sprite-gen rife install` once per machine (macOS universal; Linux/Windows x86-64): verifies zip SHA, keeps binary+both models+licence/readme (~45/830 MB), staged rename into install root, model check, check frame (`--no-check`/`--force`/`--zip`/`--dir`). Lookup `SPRITE_GEN_RIFE` → `PATH` → install root, model beside binary; a 20221029 binary lacks v4.25 (not installed until install/v4.6 named). Torch: `pip install "sprite-gen[torch]"` (≥2.13) + `rife install --backend torch`, model from install root.

**Without RIFE:** located only when a frame is to be made. `auto` never fails silently — jump/seam wrap cut as filmed + warning (`why`/`rife`/`install`/`unmade`), ghosts give way to clean neighbour, alignment skipped with loops at own lengths. Named (`--repair on`, `video-cycle-align`) fails with install line. Found-then-failing RIFE is an error in every mode.

A frame is two runs (colour, coverage grey; coverage <2/255 dropped), colour bled from 0.8% body height inside the solid edge so disagreement reads as fill, never black smear; unfollowable limbs pale, far-apart drawings melt to fill. Runs start ≤2 at once, byte-identical; folder mode unused (fractions inexact); implicit Vulkan layers left out (caller's `VK_LOADER_LAYERS_DISABLE` wins). llvmpipe is the Linux CPU route (same frame as Apple GPU); `-g -1` CPU path is wrong, never passed; call timeout 600 s. **Decision: RIFE runs where the engine runs** (Mac GPU; Modal CPU/llvmpipe); torch only where binary cannot. v4.25 limit: no augmentation, a→b≠b→a. Evidence/licences (MIT/BSD, nothing vendored): [rife detail](loop-repair-rife-detail.md).

## 2. Jump frames — `video-loop --repair auto`

Walk/run read cyclically as played. Order: overlapped wrap, ghost rounds, flow groups, eased retime; part pop named, never repaired; non-gait: seam bridge only. Remaking every frame is not offered (softens fine frames; "not corrected", 2026-10-03).

**Flow groups:** drawings ≥**3.0** usual steps off the neighbour line (`FLOW_LIMIT`), groups of 1–2 drawings (twos/threes: all frames showing it), remade from filmed neighbours at each drawing's own `t`. ≤**3 calls** incl. refused; never from/beside made, given-way or refused frames. One faulty made frame (§4) refuses the group (kept as filmed); crossfade >0.015 taken+named. Re-read after each group; refused never retried. Still-off refused drawings are `unfixed`, warned; `--unfixed refuse` (default `warn`) refuses loop, also for `part-pop`; `--seam-max` does not lift it. `--repair off`: as filmed. Played-once: untouched.

**Ghosts first** (outside 3-call budget): screen reads cut as filmed. Clean neighbours + fault-free midpoint → RIFE frame; fault/ghost neighbour/no RIFE → clean neighbour (after, else before) shown twice; both neighbours ghosts → kept, film again. Given-way counts replaced; seam gate reads it as filmed, a made frame makes it read rendered cells. `--repair off`: ghosts delivered named.

**Flow reading:** coverage+luma×coverage, blur σ3% height, nine half-box windows; `off`=distance from neighbour line ÷ usual step (median, floored), plus `turn`/`into`/`out`. Read on drawings (hold only if ≥3/4 runs match). Group taken: in-between brings all drawings under limit and moves them furthest. Ordinary ≤1.65; flung 5% height reads 2.8–4.1. Old size reading (≥1.4× median) superseded — named ordinary swings.

**Eased retime:** part rushing on its way (`repair.surges`: 1–2 steps ≥3.0 usual and ≥3.0× mean of 3 either side, no turn-back). Stretch 3–4 drawings/side, ≤half loop made, retimed (1/20 grid) spreading rush within body/rest-window step bounds, least part acceleration. Refused whole for fault/drift/no-gain/off-flow/new-rush/rest-faster/body-off-beat (>¼ usual step). Beat bound refuses every synthetic stretch — whole frames cannot give the part time without stopping legs — loop keeps flow repair, `surge_after` names rush. ≤9 calls. No RIFE: as filmed+warning; `--repair on` refuses.

**Overlapped wrap:** two-step cut whose wrap exceeds `--seam-max` (legs close, own-beat part does not): frames beside wrap remade between cut frames and clip frames a cycle apart (`--overlap-wrap on`, motion-auto). Runs 4/6/8/10/12 (≤half loop), weights easing 0→1 within body bounds; each frame torn-read (16 passes), first fault ends run. Taken only if fault-free, seam passes, still two steps, no drift/no-gain/new-rush/rest-faster/off-flow. Nothing later made from/beside/over it; twos/threes excluded. 34 calls/frame, ≤40 frames — `--overlap-wrap off` for CPU deadlines.

**Part pop:** hand/foot part jumping at wrap, tracked directly (8%-height squares, dropped if step doesn't read back; <8 drawings unread). Pop needs step ≥2% height, jerk ≥3.0 usual, ≥5.0× curve-predicted, ≥2.0× largest jerk elsewhere. Cut kept byte-for-byte, no other cut taken; `retake: part-pop` (remedy `retake`/`recut-or-retake` if cut given), combines with `start-stop`; `--unfixed refuse` refuses. Gaps: unfollowed parts, <8% detail, jump riding fast motion. Strikes/attacks not read.

### The seam bridge: a loop that is not a walk, whose wrap jumps

Non-gait: wrap only (blink leaves flow line too). Looping cut (not once/lifetime, not gate-refused pin), wrap ratio >`--seam-max` (2.0), step >0.005, not twos/threes, ≥12 frames: runs of 1/2/4 frames centred on wrap, RIFE between anchors at own times; rejected for jumping straight line, fault (crossfade kept+named), or stretch still over bound; first taken wins, ≤7 calls, else filmed stands for gate. Limits: torn not read, mouth-only reads as step, motion inside made frames lost, >4 needed not bridged. Fields/warnings: [jump detail](loop-repair-jump-detail.md).

## 3. The jolt index — reported on every walk, a gate only when asked

`jolt` on loop as played (index, hair, step max/median, head steps, seam pop). References jolt **0.43**, head sideways **0.75%** height warn only — 46 takes (2026-10-03): head step separated judged takes, jolt did not; gating refilms ~half of Lite. `--jolt-max`/`--head-step-max` gate only bound passed; `--repair off` never gated; untrackable head named.

**Seam pop:** top band (head/staff tip) into frame 0; `pop`=larger wrap/median where wrap is largest step, else 0; bound **10**. Motion-auto re-chooses non-popping candidates (15% score band, smallest pop); unreadable top never chosen/closing. Gate `--seam-pop-max` (10/`off`) refuses seam-gated walk/run whatever chose cut, after seam+step gates; pinned `not-applicable`; unreadable reported not refused; `--seam-max` doesn't lift. Pre-cut tries ≤4 candidates.

**Held side** (only behind a pop): held-side row edges close <**1.2**. Closing candidates taken (15%, smallest seam), else doubled windows 2L−1…2L+1 closing+non-popping (explicit `--max-len` is ceiling; records `steps:2`), else top choice + warning.

### The step count — two steps, read off the clip's crossings

Feet passing count steps; pixels cannot. `cycle.step_count` always recorded (motion-auto): `gap`/`sign` mode, crossings, step range median±√2, readable ≥3 crossings (+sign alternation ≤−0.7). **Two** only if phase +2, all steps in range, wrap joins within [1/√2−1,√2−1] step, loop shows exactly two crossings; odd seen count **refuted**; else **uncertain**, never two. Search cut kept if two within 1.5-frame phase; else two-step cuts ranked (phase, calm top, seam, flow <3, closure), first of 4 gate-passing taken. Unrefuted closing search cut yields only to a closing two-step cut (`declined` else). Records `steps:2`.

**Crossings may mark cycles** (pass can hide, or `--view`≠side): one interval = two steps only with a no-leg witness — body line rising/falling twice/interval of body's own (vs lowest row/bands/middle rows; shake/zoom don't witness) or foot-order changes — foot cue can only refuse. Unwitnessed: crossings stay steps, held+named `cycle-unwitnessed`. **Cut witness** then holds every motion-auto cut to body's word/order at L/L/2/2L: two/four steps stand; else held unwitnessed, kept as chosen, left out of alignment (align alone: fail default/warn); never resizes; `--cycles <loop>=1` settles. Constants/`why`/outcomes: [step-count detail](loop-repair-step-count-detail.md).

**Step gate:** largest between-drawings step/mean others ≤**2.5** (pixel-jitter exempt: move ≤1.5 px, moved-back within bound); fixed odd count refused, four not; `--seam-max`>2.5 lifts both with warnings. **Step screen:** repeat near 2× cut (ratio ≤0.85, depth ≥0.15) only names suspect; `--steps 1` recuts 2L±1 closure-chosen, `--steps 2` keeps; coverage <0.25 warns. Explicit `--min/max-len` honoured everywhere; count/window with no common length fails.

## 4. One cycle for a direction set — `video-cycle-align`, `video-set --align-cycles auto`

`video-cycle-align --loop-dir … [--view …] [--start-foot right] [--between auto|rife|nearest] [--length N] [--cycles loop=k] [--multi-cycle fail|warn] [--foot loop=left|right] [--between-cache DIR] [--same-foot warn|refuse]`

Screen first: `steps:2` = one cycle; may-be-one-step, may-hold-two-cycles, held/four-steps loops are suspects — default `fail` stops before rewriting, naming settling args; `warn` aligns+warns. `--cycles k` from whoever looks (2/3 takes one cycle from `cycle.source/`); counts/`--foot` not remembered. Length = median (`--length` overrides); already-that-long not resampled. Resample offset 0, snap within 0.03 to source frame. `--between auto`: RIFE, faulty→nearer source (other if nearer ghost), kept on beat; `rife`: keep all, name faults; `nearest`: nearer always, no RIFE, beat recorded only.

**Beat:** leg-path jolt ≥**0.25 beat** is broken. Given-way frames retried at `RETIME_T` 0.15–0.85 (within 0.25 beat, fault-free, ghost-window <0.006), per run fewest-then-nearest; else spread over 2–3 frames/side; else nearer stands + `broken-beat` retake (not `nearest`). **Named only:** same-foot-twice (back/back_diagonal; `--same-foot refuse` stops set), screen jumps ≥2.0× typical & ≥1.3× others (`filmed-jump`/`seam-jump`). Reason order: held-drawings, filmed-ghost, filmed-jump, seam-jump, broken-beat, same-foot.

**Faults** (shared policy; definitions [faults detail](loop-repair-faults-detail.md)): `smear` dark_excess >0.001; `outline` loss+shift both >0.05 (outlined neighbours; loss alone otherwise); `ghost` >0.003; `ghost_window` >0.014 (align-made; retime bar 0.006); `hole` >0, `doubled` >0.03 height (align-made); `torn` >0.21 (overlap only); empty = fault; `crossfade` >0.015 named, **not fault**, kept. Ghost screen reads every delivered frame; part-covered loops (`reads:false`) unjudged. Thresholds are eye-set references.

**Retake:** one record/loop, first reason + all `reasons`, remedy retake/recut/recut-or-retake; set still written, exit 0. `held-drawings`: twos/threes + <13 drawings/s at set length + ≥1 unmade between-frame. **Foot:** turn to heel strike (stride/reach/body_low by view); same own foot via depth/shade cue only past margins (0.025 luma/1% height) else `unnamed_feet` + `--foot` settles that loop. **Rebuilt in place** from `cycle.source/` (cut as filmed; never filled/resampled frames), all resampled before any rewrite; `cells_from`, `origin` recorded. `--between-cache` reuses only identical inputs+full interpolator identity (dir 0700/files 0600, never deleted, counts recorded). Refused: mixed fps, pre-`cell_height_cap` loop, missing strip as cut. `video-set` aligns ≥2-direction walk/run states; failure/suspects/no-RIFE skip state; `--align-foot` settles feet; recut clears `cycle.source/`; alignment clears follow-through.

## 5. Regression — the 2026-10-03 eight-direction set through this engine

Historical 2.17 size-reading engine reproduced experiment cuts/lengths (Pro 24, Lite 21)/RIFE counts; only warning refused Lite back-diagonal head 0.82%. Flow reading not run on it. Table: [wrap/held detail](loop-repair-wrap-held-detail.md).

## 6. The redrawn wrap: a pinned clip whose last frame the model drew again

`--wrap-blend auto`: pinned + `--anchor none` + pin passes only. Adds residual (first−pinned, premultiplied) ramped over last K=min(0.5s×fps, L/4) cells — poses stay, drawing becomes first cell's; mixing toward first cell (ghost copies) not done. Residual ≤`--seam-max`: nothing, bytes as `off`. Gate holds structures ends hold apart (≥2 px moves, presence, black+white) and unsettled ramp cells; held widened 3 px/feathered, weight-0 byte-identical. After-check: ramp steps within max(cut's largest, seam-max×median) and wrap shrinks, else filmed+warning; still over bound: kept+warned. `--wrap-blend off` + `--repair off` for earlier bytes (seam bridge otherwise). Runs after anchor/projection, before repairs; `wrap_blend` reported on pinned cuts only.

## 7. Held cells: a picture shown again, and a cut at a higher rate

`--fill-held auto` default: no picture shown again. Same picture ≤0.5% subject pixels change >0.1 on thumbnail *and* frame, read pre-anchor and on delivered cells; loops as ring (first cell never changed). Run cells made at own times, judged faults + `contact` (still outline ≥0.8/window) + `held` (not neighbour's picture); retries nearer fractions (ghost-window <0.006, `held` only away from shown picture); run made whole or kept whole+warning. Kept in `holds`: >3 cells, twos/threes, once-cut ends. Fill → repairs → read again (`again`). No RIFE: as filmed+warning, never failure. Report poses/cells to user. Alignment aligns as filmed (`cycle.source/` fill-off cut; carry it — missing and unrecuttable stops alignment naming why), fills at end; effect lifetime/Grok/face-bake warned not filled; `video-stop` fills stalls; scene layer at scene times.

`--out-fps F` above clip rate (else refused): cells at own times, made+judged, never repeats; untaken cell shows nearer, listed+warned; no RIFE → own rate+warning. Align `--out-fps`: all loops F, equal cells; set routes aligned items there. Align/stop refuse already-above-rate loops.

## Related

- [video-pipeline.md](video-pipeline.md) · [loop-review.md](loop-review.md) · [loop-comparison.md](loop-comparison.md)

## Detail Files

- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-rife-detail.md` — SHA pins, torch/executor protocol, install roots, measurements, costs, licences. Open with `muse.read` for downloads/executor/model choice.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-jump-detail.md` — §2 full rules, report fields, exact warnings, tables. Open implementing/debugging a stage.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-jolt-detail.md` — jolt evidence, seam-pop gate, held side. Open changing a bound/candidate choice.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-step-count-detail.md` — crossings/witness constants, `why` strings, synthetic outcomes. Open when step count disputed.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-align-detail.md` — suspects, beat, same-foot, screen jumps. Open for fields/warnings.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-faults-detail.md` — fault definitions, constants, bounds, synthetic numbers. Open tuning/explaining a fault.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-retake-detail.md` — retake records, foot naming, provenance, cache identity. Open settling retake/foot/cache.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-wrap-held-detail.md` — regression, wrap-blend cases/limits, held records/provenance. Open for §5–7 detail.
