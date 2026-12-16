# Video → sprite pipeline (engine SSoT)

> Owns: Pipeline B engine contract: state canvas, keyed frames, true-period and one-shot cycles, strip/GIF/WebP, a single play's root motion and its air retimed, obstacle plate painted and erased (--prop-plate), the batch, a set's sheet, a walk or run's stop · Index: [docs/README.md](README.md)

One still becomes a motion set: padded to a state's canvas, animated in place,
keyed, one cycle cut as strip/GIF/WebP — every stage measured, nothing
recovered silently. Detail files hold the measured
rules/records/refusals; open the stage's first.

```
still ──video-canvas──▶ canvas ──video──▶ clip ──video-frames──▶ keyed/ ──video-loop──▶ strip·gif·webp ──video-cycle-align──▶ one cycle length
  └──video-prompt──▶ your agent's video MCP (ZCRE)        video-set runs all four per (direction, state), then aligns gaits
```

| Verb (`sprite-gen …`) | Module (`sprite_gen/…`) | In → out |
|---|---|---|
| `video-canvas` | `video/canvas.py` | still → padded still + report |
| `video` | `gen/video.py` ([gen](video.md)) | still + prompt → mp4 + report |
| `video-prompt` | `video/clip_prompt.py` | (direction, state) → `video-set`'s prompt ([ZCRE](#a-clip-from-a-video-mcp-on-your-agent--zcre)) |
| `video-frames` | `video/frames.py` | mp4 → `raw/`, `keyed/` (`keyed.refused/` when refused) + report |
| `video-loop` | `video/loop.py` | keyed frames → `cycle/`, strip + sidecar, GIF, WebP + report |
| `video-set` | `video/batch.py` | bases × states → folder per item, `set.report.json`, `table.md` |
| `video-cycle-align` | `video/align.py` | gait loop dirs → one length, foot-strike start ([loop repair](loop-repair.md) §4) |
| `video-sway` | `video/sway.py` | loop dir + ellipse → strip/GIF/WebP swaying (old `video-follow`) |
| `video-sway-inspect` | `video/sway_inspect.py` | loop dir + ellipses → record + boards, read-only |
| `video-set-sheet` | `video/set_sheet.py` | a set's loop dirs + `--view`s → one sheet, read-only |
| `video-stop` | `video/stop.py` | keyed frames + loop → one-shot stop strip/GIF/WebP/report |
| `video-chain` | `video/chain.py` | pieces of keyed clips as one move → `keyed/`, `chain.report.json` |


## 1. Canvas — the input frame decides the output frame

Grok Imagine keeps the input framing and **ignores `aspect_ratio` on
image-to-video**, so canvas is a property of the state (`STATE_CANVAS`).
Crown-cropped still: `--headroom 0.26`+ for an overhead swing. `--shape
tall|wide|square` overrides the row; `--headroom/--lead/--trail` tune room
(`--trail`: empty fraction behind, for a weapon drawn back); `--facing left`
mirrors wide. Non-flat corners are refused.

**Side walk/run keeps room (`GAIT_ROOM`)**: only view `side` reads the still's
empty columns front/behind the silhouette in the row's square, as fractions of
silhouette height — keep 0.15 front (stride), 0.25 behind (stride + trailing
part); a short side gains its lacking pixels, square grows the same rows above,
still never scaled, roomy still byte-identical. Not 16:9 `GAIT_WIDE` (0.28/0.20,
subject ~2/3 height). Report `room` records box/front/behind/need/short/added;
`video-set` passes view and copies it, `video-canvas` reads it only with
`--view side`. `--shape square|wide` as named; `--fit tight` adds no room
(low-resolution fixed body height; pair `--allow-subject-edge-contact`).

**Key normalization**: green/magenta corners at any brightness (`--key auto`;
`green|magenta` insists) are repainted to the exact declared key, padding the
same; a corner surviving the matte fails loud. `--key white`: no chroma key,
padding is the corner colour. Detail: [canvas](video-pipeline-canvas-detail.md).

### Prop plate: `--prop-plate`

Asked in words, a model draws a black slab keying leaves. So
`video-canvas --prop-plate` (needs green key + `--report`; refused for `effect`
and past the facing edge) paints a flat magenta plate (255, 0, 255) in front, on
the foot row: height 0.49, thickness 0.20, gap 0.84 of subject height. Report
`prop_plate.box` + `rgb` are the single painting/erasing values.
`video-frames --prop-plate <canvas report>` refinds it per frame (pan, turn,
shaded side/top of a drawn box) and erases it within 4 px on a pass; refused
runs keep it in `keyed.refused/`; the edge pass learns palette without it. Read
its three warnings: not-found frames keep what they show; plate/side meeting
the subject — look at that edge. Rules/tests: [canvas](video-pipeline-canvas-detail.md).

## 2. Clip — `sprite-gen video`

Loops prompt **in-place, evenly paced, returns-to-start** on flat chroma;
`video-set` templates (`MOTION_TEXT`/`VIEW_TEXT`) describe gait "for this body
type", never name limbs. `front_diagonal`/`back_diagonal` turn right (turned
over, left; one-sided items may need left-drawn, see handedness). A caller's
`build_prompt(motion=...)` replaces the state sentence only; attack keeps
`HOLD_TEXT` after it once, walk/run gets `GAIT_HOLD_TEXT` (treadmill, keeps
facing). **Front/back walk starts mid-step**: `video-set` redraws the base
(`--walk-start redraw` default, `walk-start.png` reused while prompt+base
match; no chroma key → refused with `--walk-start as-given`).

**`--body-plan`** (`video-set`, `video-prompt`, `gen --direction`, `prepare`,
prompt builders): `biped` (default), `quadruped`, `legless`, or
`<figure>=<plan>` each. Other bodies get any-body attack/hold sentences naming
no absent part (striking part not guessed — `--motion` says it); only biped
sentences are clip-measured. Same plan to still and clip; `prepare` records
`body_plan`, never rewrites a request's `action`.

### A clip from a video MCP on your agent — ZCRE

sprite-gen never calls a video MCP. With ZCRE (`https://mcp.zcre.ai/mcp`, your
account/credits) your agent makes the clip, sprite-gen the rest:
`video-canvas --view …`, `video-prompt --no-last-frame --json`, agent MCP tools
(upload, quote approved by user, generate, save mp4), `video-frames --spill
auto --reference canvas.png`, `video-loop`, `video-cycle-align` for 2+
directions. Only a PNG, prompt and mp4 cross; `video-set` is not run. Cut
walk/run `--anchor motion-auto`, `--fps` from the frames report, `--view` for
crossings; jump takes no `--anchor`. Alignment: `--loop-dir`+`--view` per
direction in order, same own foot landing first; RIFE between-frames
(`--between nearest` none); `unnamed_feet` → look, rerun `--foot <loop>=left|right`;
rows record `beat`; back views read for `same_foot` (`--same-foot refuse` stops
first). `video-set` alignment leaves out `start-stop`/`cycle-unwitnessed`/
`cycle-four-steps` loops under `left_out`. ZCRE: `grok-imagine-video-1.5` only
(no Lite), no end frame (`--no-last-frame` refuses pinned idle/attack/diagonal
gait; `--unpinned` films warned, searched, may not close), 480/720/1080p at
canvas ratio, facing unchecked. Commands: [clip](video-pipeline-clip-detail.md).

### Handedness — an item on one side

Mirroring is default (5 views, 8 directions); an item that must stay put is
drawn, side said once: `--handed "<item>=<left|right> [part]"`. `gen
--direction --handed` sentences beat attached pictures; side/diagonal needs
`--facing`, front/back none; mirror fix/fallback refused. Never attach an
opposite-side picture — `handed-check` first. Far-arm gait item: side still
mid-stride, both arms visible, pose in prompt (`still_needs`); arms swing,
other arm said bare. Drawn left views need a still per facing, never turned
over. `handed-check --marker` (+strap/zone/board), exit 1 on failure. Detail:
[clip](video-pipeline-clip-detail.md).

## 3. Frames — extract, key, check the edges

`ffmpeg` extracts every frame; real fps recorded, never assumed. Key away from
subject hues ([chroma-alpha.md](chroma-alpha.md)). **Edge contact** (after
specks): opaque pixels in top/left/right 4 px bands, classified by raw colour
and piece — key-hue alone is `residual` (normalize base, regenerate), else
`subject` (too tight, bigger canvas); both named; small residual beside subject
is still framing. `--allow-edge-contact` off; `--allow-subject-edge-contact`
accepts subject clipping, still fails key alone. Prop plate erased before
handover.

**Drawing cut by its own frame**: `edge_policy: "border"` (default) reads
border sides on frame 1 — subject on the outermost row/column covering ≥2% of
the side (`BORDER_MIN_FRACTION`, `frames.extract.own_border`, shared with
Breathe `pixel`). Subject contact there is accepted every frame; elsewhere
refused, numbers counting non-border only. Residual refused except a rim piece
on a border side, subject reaching that band, <8 px whole, within 10 px of body
(corner: both sides). Stderr names border sides (`edge_border`). Limit: a hand
newly leaving on a border side is accepted.

**Refused run** leaves no `keyed/` (earlier one removed at start): keyed aside,
`keyed/` on pass, `keyed.refused/` on refusal; report either way; argument
error touches nothing. **Spill** `--spill small|full|auto`: key painted into
subject — small clusters only / any size colour-only / `full` iff `--reference`
interior key-hued share ≤0.5%. `video-set` passes `auto`+canvas; `small` to
keep tiny key-coloured accents. **Decontam** `--decontam auto` (default)
re-explains edge pixels as key + subject's own colours at observed luma; cannot
run (white key, interior ≤6 px, brightness alpha) → as keyed, reason recorded,
one-line warning; `off` keeps matte. **Shape**: `cheer/wave/celebrate` wide;
`video-set --shape wide` batch-wide for costumes; side gait widened by room.
**Terminal gate**: canvas → prompt → `video --image/--last-frame` → frames →
`--cycle once`, fps from report; `--end-frame ITEM=PATH`; nonloop `--anchor
none --fit state`; changed end pin rejects cache until `--force`; inspect pose
visually. Detail: [frames](video-pipeline-frames-detail.md).

## 4. Loop — period first, seam second, then the gait floor

`--min-len/--max-len` bound every cut-length path; outside fails unwritten.
Review: [loop-review.md](loop-review.md); repair: [loop-repair.md](loop-repair.md).

**Held cells** (`--fill-held auto`, every cut): repeated-picture neighbours
remade with RIFE between poses either side, length/beat/first cell kept, loops
as rings. >3 runs, once ends, twos/threes, unjudgeable, meant holds (strip
`holds`) stay, warned; re-read and refill after repairs. Tell the person
`poses/cells` before/after. No RIFE: as filmed + install warning; `off`: as
before. Aligned gaits align as filmed, fill last, as-filmed kept `cycle.source/`
(carry it); above-rate cuts are between-frames, never repeats.

**Fundamental period recorded, never cut on pixels**: alike legs make one step
and a cycle the same picture (`cycle.fundamental`). **Gait floor** walk 0.6 s /
run 0.35 s: an uncounted periodic cut under it is one step — under `motion-auto`
cut two lengths where the clip holds two (2L−1..2L+1, ratio ≤0.85, seam/pop
pass), else kept as named half step; `--steps 1` forces two. **Size hold auto**:
`motion-auto` auto-cuts and fixed cuts held at first-frame size (≥1% scaled
about feet, feet shifted ≥1%) before search/cut; other anchors/states/`pinned`
not; `off` keeps pixels (fallback still scales ≥3%). **Lead-in** reframing left
out of gait search; report numbers stay clip frames; `fixed/pinned` are caller's.

**Body turn** (`torso-side-v2`): walk/run under `motion-auto` read against
frame 1; no turn-holding window (≥4 frames under 0) taken while another holds
a cycle. Square still/walk not read (warned); unread cuts as search alone. No
turn-free cycle: `--body-turn warn` (default) keeps earlier cut warned,
`refuse` fails `video-loop: the body turns in the walk`. Reports carry
`body_turn`. Bounds/blind spots: [body-turn](video-pipeline-body-turn-detail.md).

**Gates fail loud**: no period; seam >`--seam-max` 2.0; GIF/WebP reopened;
step gate ≤2.5 (jitter ≤1.5 px); seam-pop ≤`--seam-pop-max` 10 (`off` warns,
seam-max does not lift). Held drawings and `clip_feet` recorded every loop.
Detail: [loop](video-pipeline-loop-detail.md).

### One-shot actions — `--cycle auto|periodic|one-shot`

Single-action states (`jump`, `attack`, unknown; never walk/run/idle): `auto`
failing periodicity runs return detection, explicitly (`kind: "one-shot"`,
`periodic_attempt` kept, `loop: false`; previews loop, gates apply).
`periodic` refuses weak, `one-shot` forces, `fixed --start/--length` exact
(seam gate applies), `pinned` whole-but-last (`--wrap-blend auto` restores
first drawing over redrawn wrap; `--repair off --wrap-blend off` earlier
bytes), `once --start/--length` a range once, `once-return` every frame.
Stationary/jitter/no-return fail loud. Acceptance: ends return ≤0.25 of
departure plus moved/active/rest rules; a canvas-crossing jump's refusal names
the closest return — cut `--cycle once` from it. Failed runs remove earlier
handover, keep written cut `cycle.refused/`; argument errors touch nothing.
Outputs: `cycle/`; strip (8 clear columns/side, no bottom pad, ≤64 cells,
≤32,000 px, ≤520 tall; scale by `body_h`); GIF/WebP.
Detail: [one-shot/root](video-pipeline-oneshot-root-detail.md).

### Root motion — a cut played once: where the body is, what it stands on, its air

Once cuts with a body (`once`, `once-return`, `one-shot`) carry `root_motion`
by default, cells unchanged: `root` (mass centre/cell — draw cell k with it on
the body's place), `ground_y`, `contacts` (ground, or `--contact hand=12:20`
for undrawn), `air` (takeoff/landing/seconds/apex), metres with
`--meters-per-px`. Tell each air in one line (`air 0.42 s, apex 0.21 m`).
`--air-retime gravity=G,air=T,speed=V` redraws complete airs on that parabola
(RIFE between-frames, contacts/takeoff/landing as filmed, rest shifted along;
no air/loop/RIFE → as filmed, said why). Ledge landing reads as air — name a
contact; in-place `speed=` goes `--facing` way. Detail: [one-shot/root](video-pipeline-oneshot-root-detail.md).

## 5. Set — the batch

`video-set`: canvas → video → frames → loop per (direction, state), then gait
alignment. xAI 2 req/s (`--start-gap 2`); state durations (3 s, attack 2 s)
unless `--duration`; attack/idle pinned. `--body-height` one height. Reuse
unless `--force`; failure stops only its item, exit non-zero if any failed.

### Play modes

`--play`+`--motion` film unnamed motions (`video/play.py`): `loop`,
`once-return` (pinned, first pose both ends), `once-hold` (last held),
`lifetime` (effect, black pin, `blend: add`). `STATE=…` all views, `ITEM=…`
wins. Presets play only their mode (`effect` lifetime; death/fall/land/cast/
hurt_hold/transform once-hold; cyclic loop); other motions take own names. A
requested `loop` never fails over to one play. `video-prompt --play` follows
(no end frame: once-return `--unpinned` searched, lifetime refused).
Own-motion sentences unmeasured. Table: [set](video-pipeline-set-detail.md).

## 6. The Sway layer — `video-sway`

A soft part moves with the body as one piece even when prompted to bounce;
sway moves its ellipse as a damped mass on the body's bob, after alignment.
Old `video-follow` names run identically; record read `sway`/`follow`, still
written `follow` + `follow.source.png` (rename later, with its readers).
Region `cx,cy,rx,ry` in cell 0 (repeatable, carried with bob; engine does
not find it, mirror takes mirror's).
`--freq` 2.4, `--zeta` 0.6, `--gain` 2.5 scales answer only (12 px bob/600 px
body ≈ ±5 px; 1 as measured, 0 as was). Only region moves (cos² weight,
premultiplied bilinear); fold refused (lower gain/widen); zero cells byte-copy;
`--on-fold lower` lowers per region, never under 1 — would-be-under is held
unmoved, named. Writes strip/GIF/WebP over loop's (checked), `cycle/` as cut,
original kept `follow.source.png` for reruns; `--board` lowest/highest.
Alignment/new cut removes sway, says so — rerun after. One-shot refused.

Options (off = byte-identical; records in detail):
`--read-on/--read-on-cut`, `--stretch-floor`, `--frames/--out`, `--breathe`,
flat/`--gain-across` ([sway-regions](video-pipeline-sway-regions-detail.md));
`--band` family, `--hold-mask` ([sway-band](video-pipeline-sway-band-detail.md));
`--region-mask`, `--region-over` ([sway-region-mask](video-pipeline-sway-region-mask-detail.md));
`--region-shear/-over-solid/-rim-round/-membrane` + keys
([sway-rim-membrane](video-pipeline-sway-rim-membrane-detail.md)). Inspect takes
none of band/hold-mask/region-mask options.

### Inspecting a sway — `video-sway-inspect`

Ellipses carry into unlooked-at cells; sway reads no ownership. Inspect moves nothing: `ownership: "unknown"` every cell,
`follow-inspect.source.png` as cut, `.moved.png` as sway would write.
Takes `--breathe/--lag/--gain-across`/flat, `--out-dir` (+`--scale/--columns`);
loop dir only. Who holds the part alone is for a looker + second reader;
sway takes no such list, moves every cell. `solid_px`: alpha ≥128.

## 7. One sheet for a set — `video-set-sheet`

One row per direction, compass order **S, SW, W, NW, N, NE, E, SE** regardless
of given order; `--view` as align takes it (front S, back N, side@right E,
side@left W, diagonals SE/SW/NE/NW; turned-over is a direction). Duplicate,
front/back-with-side, view-count mismatch refused pre-write. `--center`
transparent still (opaque, or rows lacking `body_h`: refused). Unequal lengths:
frame a column, short rows empty-tailed, `same_length: false` + warning.
Detail: [sheet/stop/chain](video-pipeline-sheet-stop-chain-detail.md).

## 8. A walk or run that stops — `video-stop`

Never RIFE a running frame to a drawn standing picture (smears, legs merge):
the clip's stand → set-off start, backwards from where it reaches the loop, is
the stop, ending on frame 1. Strip/sidecar (`loop: false`, `hold_last: true`)/
GIF/WebP/report; backwards cape/foot is a cost to look at. `--speed 2` every
other frame, `--max-frames N`≥2 even spacing, fps from loop `source_cut` else
24, >32,000 px refused. Held cells fill as once cuts; `--fill-held off` as
filmed, warned. Detail: [sheet/stop/chain](video-pipeline-sheet-stop-chain-detail.md).

## 9. Pieces of clips played as one move: `video-chain`

Caller owns joins (path, not pose) and timing; engine judges
between-frames, repeats no picture. `--piece NAME=DIR:FROM:TO`, one
canvas/key/rate or exit 2 (reports' `key_read` or `--key/--fps`; opaque
refused). `--bridge K`; time = rate/`--out-fps`/`--places`. Unlisted held runs
remade; still-repeating fails exit 1. `--refuse` faults (default all; held/
retime/final always). No RIFE: nearer warned, `--gate` fails. Exits 0/1/2. Detail: [sheet/stop/chain](video-pipeline-sheet-stop-chain-detail.md).

## Detail Files

Open (`muse.read`) when changing that stage:

- [video-pipeline-canvas-detail.md](video-pipeline-canvas-detail.md) — canvas/gait room/key/prop plate.
- [video-pipeline-clip-detail.md](video-pipeline-clip-detail.md) — prompts/body plan/ZCRE/handedness.
- [video-pipeline-frames-detail.md](video-pipeline-frames-detail.md) — edge/border/spill/decontam/terminal.
- [video-pipeline-loop-detail.md](video-pipeline-loop-detail.md) — held cells/period/gait floor/gates.
- [video-pipeline-body-turn-detail.md](video-pipeline-body-turn-detail.md) — torso-side-v2 bounds/blind spots.
- [video-pipeline-oneshot-root-detail.md](video-pipeline-oneshot-root-detail.md) — one-shot/outputs/root/air.
- [video-pipeline-set-detail.md](video-pipeline-set-detail.md) — batch/play modes.
- [video-pipeline-sway-regions-detail.md](video-pipeline-sway-regions-detail.md) — sway core/read-on/frames/breathe/inspect.
- [video-pipeline-sway-band-detail.md](video-pipeline-sway-band-detail.md) — band/hold-mask.
- [video-pipeline-sway-region-mask-detail.md](video-pipeline-sway-region-mask-detail.md) — region-mask/over.
- [video-pipeline-sway-rim-membrane-detail.md](video-pipeline-sway-rim-membrane-detail.md) — shear/rim-round/membrane.
- [video-pipeline-sheet-stop-chain-detail.md](video-pipeline-sheet-stop-chain-detail.md) — sheet/stop/chain in full.
- [README.md](README.md) index, [loop-repair.md](loop-repair.md), [loop-review.md](loop-review.md), [chroma-alpha.md](chroma-alpha.md).
