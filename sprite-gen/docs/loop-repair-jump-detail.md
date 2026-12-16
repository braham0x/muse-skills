# Jump repair detail — flow, eased retime, overlapped wrap, part pop, seam bridge

> Detail for [loop-repair.md](loop-repair.md) §2: stage map and deciding rules. Exact
> report fields, warning strings, tables and full refusal rules: detail files at end.

## 2. Jump frames — `video-loop --repair auto`

Walk/run (`--state walk|run`), after cut/anchor, read as it plays: cyclic, union box of
the body (strip cells' crop). Order: **overlapped wrap** (two-step cut left open by an
own-beat part) → **part pop** read (named, cut unchanged) → **filmed ghosts** give way →
**flow repair** (drawings off the line between neighbours remade by RIFE) → **eased
retime** (part rushing on its way). Non-gait instead: **seam bridge**, wrap only.

### Flow groups and filmed ghosts

- **Off flow:** `off` ≥ **3.0** (`FLOW_LIMIT`) usual steps (ordinary ≤1.65; tail flung
  5% of body height 2.8–4.1). Group of 1–2 drawings (`FLOW_SPAN`), worst first
  (`repair.flow_targets`); on twos/threes a drawing is all its frames. Made from first
  frames of drawings either side (`neighbours`), never a made frame, each at its own
  time t=(first frame−before)/(after−before) across the wrap (`repair.between_time`:
  ½ one, ⅓/⅔ two, ½ on twos); shown on all its frames, length/times kept.
- **Budget:** 1 RIFE call/drawing, group taken only fault-free; ≤**3 calls**
  (`MAX_REPAIRS`) incl. refused, worst first; unaffordable group stops stage (`left`).
  Never from/beside made, given-way or refused frames. Re-read after each group on
  filmed union box; refused never retried; adjacency/budget hold across wrap.
  Re-making every frame not offered (softens fine frames; "not corrected", 2026-10-03).
- **Faults** (shared `interpolation_quality`): `dark_excess>0.001`; `outline_loss` and
  `outline_shift` both >0.05 (loss alone between no-line neighbours); `ghost>0.003`
  where screen reads; empty. One fault refuses group (frames stay filmed, no neighbour
  duplicate). `crossfade>0.015` taken+named (`look`+warning) in all stages.
- **Ghosts first:** one-direction walk never meets alignment, so cut gives ghosts way.
  Each screen-named frame (`ghost_screen`) a round (`why:"ghost"`, frame order, outside
  3-call budget): neighbours clean + RIFE halfway fault-free → RIFE (`taken:"rife"`);
  RIFE fault / neighbour ghost / no RIFE → clean neighbour, after else before
  (`clean_beside`, `{"source":k}`); both neighbours ghosts → kept, film again (`null`).
  Given-way cell in `replaced` (never-beside holds); flow read after. Neighbour shown
  twice = step 0 then 2: jolt measures as played, GIF/WebP one frame double delay
  (checked per identical run), seam gate reads as filmed. Screen-unread loop
  (`reads:false`, drawn part-covered): no round. `--repair off`: ghosts filmed, named.
  `ghost_given_way`/`ghost_kept` in report/summary/strip, warning each; restoration
  never restores given-way cell.
- **Unfixed:** refused drawing still ≥limit as played → `jump_repair.unfixed`
  (frames/off/turn/into/out/window/refused) + warning. `--unfixed warn|refuse`
  (default warn, not lifted by `--seam-max`) refuses: `video-loop: loop frames left
  off the flow — …; the motion does not play smoothly — regenerate the clip`; also
  refuses `retake` part-pop whatever `--repair` (not start-stop).
- **Report:** `reading:flow`, limit/span/max_frames, `facing` (compare jump guard;
  repair either facing), hold/drawings after ghosts, replaced/refused/attempts/
  unfixed/left, `off_max_before/after`, `stopped`, interpolator, per-round why/outcome
  + readings + made measurements/faults/look. Rejection ≠ overall verdict.
- **Seam gate:** RIFE-made frame → rendered cells (`seam_measurement:rendered-cells`);
  given-way neighbour read as filmed (`seam_as_filmed`) — at wrap step-2 reads unclosed,
  step-0 always closed. Only given-way → source frames; `--anchor body`
  `seam_ratio_after_anchor` same. Source refuse + `wrap_dx_px≠0` + nothing made →
  re-read playing cells. Made frame: pass on rendered cells iff wrap and largest step
  vs mean both within `--seam-max` (2.0), else source refusal stands. Seam pass ≠
  improvement; use `video-loop-compare`; restoring a jump (`repair.jump_scores`+
  facing) is not one.
- **No RIFE:** sought only when making. Jump/ghost-between-clean: `auto` filmed+warning,
  `on` fails. `auto` ghosts → neighbours (`no_proposal:"no interpolator"`); only jump
  left (`unmade` frames/neighbours/off) sets why/rife/install. `--repair off`:
  `{"applied":false,"why":"--repair off"}`; once cut untouched
  (`"not a gait state (...)"`).

### The flow reading — a frame off the walk's way, not a large step

Step size names fast swings (5–18 false steps synthetic) and misses pops against a
part's way; `repair.flow_scores/flow_targets` read direction+speed.

- **Path:** coverage + shading (luma×coverage), union box, grid ⅓ blur, sigma 3% body
  height (`FLOW_BLUR`); nine half-box windows, quarter stride (`FLOW_GRID` 4), so
  tail/hand/foot whole somewhere. Per window off-path=|x(t+1)−2x(t)+x(t−1)|/2; usual
  step=median, floored at median of windows' medians; `off`=off-path/usual (worst
  window); `turn`=cosine in/out (<0 back, 1 if still); `into/out` in usual steps.
  On-way slow/fast small; turn-back/lurch large; stop-and-swing-back small steps.
- **Drawings:** read on drawings (`flow_drawings`), else twos/threes lurch every
  drawing. Hold from `held.measure` ring; taken only ≥3/4 runs (`HELD_RUNS`) ±1 frame,
  else drawing/frame (jump-only loop would read held, jumps ordinary).
- **Choice:** worst ≥3.0 first; groups 1–2 containing/beside it whose straight
  in-between brings before-to-after under limit; take max `move` (least move over group,
  worst-window usual steps); ties smaller result, fewer. Re-read; never take/from prior
  or `fixed` (made/given/refused); none ≤2 works → `unfixed`. Line chooses only, does
  not predict RIFE. One flung→it; pair→both not edge; wrap snap→one side; two separated
  →each if middle then under (8% body), else unfixed (12%).
- **Evidence** (2026-10-15): ordinary ≤1.65 all variants; flung 5% 2.8–4.1, 8%
  3.7–6.4, 3% 2.2; tail quarter/half short wrap 5.3/4.8; over body 1.8–2.2/2.6–3.0;
  pair plateau edges 2.2/3.4. Methods weighed (size, interpolation error, flow,
  Fourier, Kalman, Savitzky–Golay, Hampel, deletion, outermost): flow detail.

### The eased retime — a part that rushes on its way

Tail short of cycle rushes at wrap on its way; flow passes it or leaves rush over two
steps. `repair.surges` reads speed after flow groups.

- **Rush:** flow path/windows, loop as ghost+flow left it: 1–2 steps (`SURGE_SPAN`),
  mean ≥**3.0** usual (`SURGE_LIMIT`) and ≥**3.0×** mean of 3 either side
  (`SURGE_RATIO/AROUND`), no `turn<0`. Worst ratio first, no shared step. Synthetic
  2026-10-17: ordinary step 2.1–2.4 no rush; tail 5/8/10% short rushes; quarter short
  rushes after flow.
- **Stretch:** 3–4 drawings/side (`EASE_WIDTHS`), kept ends, 6 frames one-step rush,
  9 two-step. From filmed frames; flow-made inside remade (`supersedes`), never
  source/end; no given-way/refused/turning-back. Four only >2% better (`EASE_SLACK`);
  one/loop; ≤half loop made incl. ghost/flow (`MADE_SHARE`).
- **Times:** progress=coverage-centre px in rush windows (blurred distance saturates).
  1/20 grid (`EASE_GRID`), forward; body measures (foot centre, torso x, lowest solid
  row y; `repair.drift_points`) within largest played step and ½px
  (`DRIFT_PIXEL−EASE_MARGIN`), rest windows within own largest on filmed-state line.
  `repair.ease_times` minimises largest part-step change (`accel`); within 2%, nearest
  own times.
- **Torso:** swaying part pulling mass is purpose, not drift. Head/torso anchor regions
  (`repair.Torso`, `auto_motion.discover`), masked NCC within 14×28px
  (`SEARCH_RADIUS`) of first frame, weights .7/.3, sub-pixel x. None/edge → body mass
  (`loop.body_centre`). Recorded regions or stand_in+why; `drift.body_mass` always.
  Overlap uses same.
- **Re-read made:** off-time drawings RIFE between filmed either side, shown all their
  frames; ≤9 calls outside flow 3. Taken only: no `fault`; body ≤1px past largest
  played (`drift`); part step falls (`no gain`); none further off flow ≥limit; no new
  rush; rest ≤ own largest (`the rest faster`); rest each step as played ±¼ usual
  (`EASE_BEAT`, `the body off its beat`). Refused: flow result, length/outside intact.
- **Outcome:** made frame is whole picture — part time stops then hurries legs, so every
  synthetic stand-in stretch refused (beat 1.35–2.42; 36-frame `rest faster` 1.5–19%);
  loop keeps flow, `surge_after` names rush, calls spent. (≤2.45.0 first five taken,
  legs stopped.) Part-apart making not done. Cost ~1s/call Mac GPU; Modal CPU
  12–30s/280×520 frame → rushing loop +2–4½min, else nothing.
- **Report:** `surge`, `surge_after|null`, `ease_skipped` (no interpolator / >half made
  / frames given-refused-flung / no timing in bound); `why:ease` round fields in detail.
  Taken joins `replaced`, rendered-cell seam, summary `eased`. No RIFE: filmed+warning
  "RIFE not installed — the rush cut as filmed"; `on` refuses.

### The overlapped wrap — a part on its own beat that no cut of two steps closes

Two-step cut closes legs, not own-beat part (tail 41 vs walk 26): gate refuses all,
recut/ease (turn-back) cannot help. Clip frame a cycle on: same legs, part carried on.
`--anchor motion-auto` remakes wrap frames between cycle-apart and own
(`repair.overlap_wrap`), before jump repair.

- **When:** `--repair auto|on`, `--overlap-wrap on` default, `cycle.steps.by:crossings`,
  wrap >`--seam-max` corrected (`loop.wrap_on_cells`); uncounted keeps gate; not twos/
  threes.
- **Frames/runs:** cycle after early (`after`) or before late (`before`), one past
  widest, lead-in limit; translation+correction as cut frame (`loop.cycle_apart`).
  Widths 4/6/8/10/12 (`OVERLAP_WIDTHS`), ≤half (`MADE_SHARE`), least-differing side.
  Each RIFE late↔early at searched early-weight + 16-pass torn read; weight 0/1 whole,
  no call; made once/weight. Weights 0→1 monotonic 1/20 grid, rest/body bounds on
  state line, nearest ease x²(3−2x), x=p/(width+1).
- **Body:** stretch before-run→after-run, wrap inside, ease bound/same torso as played,
  never cycle-apart frames. Mass pull reported not held; slid torso held to cut's own,
  limiting closure.
- **Taken only:** no fault incl `torn` (nearest-half first, first fault ends, `unmade`);
  `seam` passes; 3 turns still two steps (`loop.ring_steps`); `drift` ≤1px past
  largest; part windows (`OVERLAP_APART` ≥1 usual apart) no further (`no gain`); no
  `a new rush`; rest ≤ largest (`the rest faster`); none further off flow ≥limit.
  First taken ends; none→filmed, gate refuses. Jump repair nothing from/beside/over
  (`jump_repair.overlapped`); ghost beside → other filmed side.
- **Torn:** whole-move bridge drags smaller crossed part (tail/hand); no-line art
  otherwise blind. 16 passes disagree → refuse; every run crossing → gate-refused, no
  torn hand delivered. Walker 480×640 tail 48°→−8°: v4.6 .44/.26 >0.21, no-hand ≤.04,
  v4.25 1.0/.12 (2026-11-01).
- **Evidence:** 26/41 walker filmed seam 6.23 jolt .71; jump alone 3.17/.44; overlap 6
  (4 `a new rush`) 1.04/.30 two steps. Tuft walker taken 4 calls 3.41→1.53; torso slid
  3px → all held .85, `seam` refused, 15 calls.
- **Report/cost:** `wrap_overlap` seam/seam_max/widths/calls/tries/taken seam_after/
  interpolator binary_calls/skipped (twos/short/no frames/no RIFE/off); warning per
  fault run. No RIFE filmed+warning, `on` refuses. 34 binary calls/made frame; fault
  ends run; whole-refused ≤40 frames.
- **Off:** CPU minutes/frame (960², 2 cores, TTA off 160–174s) risks deadline masking
  seam failure. `--overlap-wrap off`: only stage off, skipped "turned off
  (--overlap-wrap off)", no tries, calls 0, warning, gate refuses; rest unchanged;
  `--repair off` also off.

### The part pop: a hand or a foot that jumps at the wrap

Half-body windows/3% blur miss hand jump at wrap (usual step from tail/legs, `off` half
change, blur saturates); hand windows false-positive ordinary. Side walker fist slip
2.5/3.5/5%: flow ≤1.46, no rush, part reading names it.

- **Read:** `part_pop.read` every walk/run, filmed cut after anchor/blend, before repair
  any `--repair`, on drawings. Squares 8% body (`PART_PATCH`) seeded 8% first drawing,
  coverage ≥.15, luma sd ≥.02, at 400px (`PART_READ`), NCC within 8% (`PART_SEARCH`),
  sub-pixel.
- **Followed:** every step reads back ≤1.5px@400 (`PART_FOLLOW`), no edge; else dropped.
  Fur/change/>search (run legs) unfollowed; blink may follow, bounds leave it. Usual=
  median floored median-of-medians, .5px (`PART_NOISE`).
- **Jerk/bounds:** 1–2-step run vs quadratic through 3 step vectors either side; jerk=
  mean |actual−predicted|. Wrap-touching runs; <8 drawings skipped; no independent
  lead run→no pop. Kind `flung` if ≥half taken back (`PART_FLUNG` .5) else `stays`.
  Pop iff all: step ≥2% body (`PART_POP_FLOOR`); jerk/usual ≥3.0; jerk ≥5×
  (`PART_POP_CURVE`) max(predicted, fit RMS, .5px); jerk ≥2× (`PART_POP_LEAD`) largest
  other equal run fitted without it. 2026-10-26, 50 ordinary/24 broken paths: 5× least
  naming no ease; fast-ease jumps missed (20px in 8px ease ≈2.2×). Gaps: unfollowed,
  <8% detail, <8 drawings, fast-motion jump.
- **Cut/retake:** bytes identical pop or not, any cut; made wrap frames don't mend clip
  jump; no other cut (hand alone not whole-body; waits whole-body gate). Re-read:
  outcome none/closed/named, `left`. Pop playing → `retake{reason:"part-pop",reasons,
  part_pop:{pops,cut,searched},limits,remedy}` else null; remedy `retake` searched cut,
  `recut-or-retake` given. `--unfixed refuse` refuses any `--repair`; warn+warning
  exact in detail.
- **Start-stop:** stands + verdict ≠two → retake `start-stop`; both → one retake,
  reasons both, numbers own keys. Cut kept; `--unfixed refuse` does not refuse it.
  Every walk/run `part_pop`+`retake`; ~1s/loop CPU.
- **Evidence:** fist still none; drift .18px/f → 4.7px/3% jump margin1.39 retake; drift
  f12–24 search cuts past, none; fixed slip3.5% five pop worst jerk3.43%/10.2/14.6×/
  lead7.4 stays; tail/foot16px/eye and run none. Attacks unread (strike would pop);
  declared-strike/repeated-lead options unbuilt. Surge mean baseline unchanged, curve
  there unmeasured.

### The seam bridge: a loop that is not a walk, whose wrap jumps

Non-gait not flow-read (blink/mouth would be remade away); wrap only.
`repair.seam_bridge` (`loop.run_loop`), `--repair auto|on`, looping cut; once/
once-return/lifetime keep `"not a gait state (...)"`; gate-refused pin skipped. After
anchor/blend, before outputs.

- **Read/skip:** played frames, union box, gate thumbnail (`loop.cell_features`); wrap
  vs mean 3 steps either side. No jump ratio ≤`--seam-max`2.0 or step ≤.005
  (`PIN_NOISE_MAX`): skipped "the wrap reads as a step of the loop", no RIFE, off bytes.
  Same twos/threes (hold>1) and <12 frames (`BRIDGE_MIN_FRAMES`).
- **Runs:** 1/2/4 (`BRIDGE_WIDTHS`) ceil before/floor after wrap (48f: 47; 47,0;
  46,47,0,1). Anchor straight line >bound → `line`, none made. Else RIFE anchors own
  times; smear/outline/ghost(stretch±3)/empty → `fault`, crossfade kept+named. First
  fault-free within bound taken, else `seam`; none→filmed for gate. ≤7 calls. No RIFE:
  auto filmed+install warning, on fails; sought only to make.
- **Cases/cost:** J2.6 1f gate1.55; J5 4f 1.84; J12 lines jump none, refused10.22;
  closed/whole-pixel/near-still unbridged; twos refused3.00; real v4.6 closes J2.6.
  960² Modal cpu2 v4.6 4.3–6.2s/f no aug, 44–60.5 `-x -z`; v4.25 default none, CPU v4.6
  `SPRITE_GEN_RIFE_TTA=` empty.
- **Limits:** ≤5-apart anchors can tear crossed small part, unread (torn 34 calls/f;
  stop 4); mouth-only reads step; blink/mouth in made frames lost ≤4f; >4 needed
  gate-refused/regenerate.
- **Report:** `jump_repair reading:seam`, limit/floor/around3/widths/facing/replaced/
  calls/applied, seam/wrap/hold or skipped, tries, taken width/seam_after,
  interpolator; summary + `video-set` seam; warnings made/none-taken/no-RIFE/crossfade.

## Detail Files

- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-jump-core-detail.md` — ghost/report/unfixed/seam/no-RIFE full rules, exact strings, old size reading. Open with `muse.read` implementing/debugging core.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-jump-flow-detail.md` — path/drawings/target choice/record, limit data, methods weighed. Open with `muse.read` tuning flow.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-jump-ease-detail.md` — rush/stretch/times/torso/refusals, beat/rest readings, tables, report. Open with `muse.read` changing retime.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-jump-overlap-detail.md` — weights/refusals/torn, walker tables, report/cost/CPU. Open with `muse.read` changing overlap.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-jump-part-pop-detail.md` — seeding/following/jerk/bounds, curve data, retake records, outcomes, exact warnings. Open with `muse.read` tuning/parsing pop.
- `~/workspace/custom-skills/sprite-gen/docs/loop-repair-jump-seam-bridge-detail.md` — rules/cases/cost/limits/report/warnings. Open with `muse.read` changing bridge.
