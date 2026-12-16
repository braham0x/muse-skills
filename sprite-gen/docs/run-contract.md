# Run Contract — pipeline stages · run-dir folder tree · curation-view display (SSoT)

> Owns: The atlas pipeline's normative contract: stages, a flag against the file that holds the same key (every verb), the run-dir folder tree, curation-view display, atomic extract, concurrency scope · Index: [docs/README.md](README.md)

Precedence: [`user-workflow.md`](user-workflow.md) owns the conversation,
[`atlas-workflow.md`](atlas-workflow.md) row execution, **this doc** stages, folder
tree, display payload and import source rule (what scripts enforce).
[`architecture.md`](architecture.md) is description, never contract. Disagreement:
behavior → workflows win; structure/display → this doc; architecture is the bug.

## 1. Pipeline stages

One image-gen call **per state row** is the only AI step; later stages are deterministic, one job per script, canonical files only.

| Stage | Script | Input → Output |
|---|---|---|
| Prepare | `prepare_sprite_run.py` | base + flags/JSON → `sprite-request.json`, guides, prompts, empty `raw/`+`frames/` |
| Generate | `sprite-gen gen` | prompt + refs → verified `raw/<state>.png` + audit |
| Extract | `extract_sprite_row_frames.py` | `raw/<state>.png` → frames (+ `.plain` twin), manifest; failure: nothing in `frames/` (§6) |
| Curate (opt) | `sprite-gen curation` + `curation.py` | `frames/` → `curation.json` |
| Compose | `compose_sprite_atlas.py` | `frames/` + `curation.json` → atlas, `manifest.json`, reports |
| Engine export (opt) | `sprite-gen export-aseprite` | manifest + atlas → `exports/aseprite.json` (Flame: per-state) |
| Recolor (opt) | `sprite-gen recolor` / `recolor-palette` | base sheet + spec → `variants/<name>.png` (+ manifest), report |
| QA | `preview_animation.py` | `frames/` → `qa/<state>-contact.png`, `qa/<state>.gif` |
| Inspect | `inspect_sprite_run.py` | request, `raw/` or `frames/` → inspect report |
| Score | `score_sprite_run.py` | inspect report → score report, hints |
| Correction loop | `run_correction_loop.py` | run dir + optional provider → `correction-loop.report.json`, attempts |
| GIF export | `compose_sprite_gif.py` | selected frames → GIF in `exports/` |
| Selected cycle | `compose_selected_cycle.py` | `curation.json`/`--frames` → cycle manifest + QA |
| Inverse / import | `unpack_atlas_run.py` | finished atlas **or** `--pngs-dir` → curator-ready run dir (§4) |
| Export stills | `export_curated_pngs.py` | curated frames → `curated/` PNGs |
| Chroma guard | `scripts/dev/check_visible_magenta.py` | screenshot → leakage warning |

**Flag vs file, same key** (`prepare --request`/`--request-json`, `pixel-draw
--spec`): flag wins, one stderr line names every overlapping flag
(`[prepare] --style, --cell-size given both as a flag and in --request-json: the flag wins`);
never silent, same for every verb (`gen.base.flags_over_spec`). `prepare` flags
replace cell measures however spelled (`size`/`width`/`cell_width`; `--safe-margin`
both margins).

Modules: `gen`=`generate_sprite_image.py`, `curation`=`serve_curation.py`,
`export-aseprite`=`sprite_gen/compose/export_aseprite.py` (Flame
`exports/aseprite/<state>.json`), `recolor`=`sprite_gen/effects/recolor.py` (base
default atlas; report is substituted/unused/passthrough SSoT), GIF also
`gif_utils.py`. Happy path: `prepare -> gen -> extract -> compose`, delivery, optional
curation (requested/saved defaults; edits recompose).
Internals: [`architecture.md`](architecture.md) §2, §6.

## 2. Run-dir folder contract

**One worker owns one character folder.** Canonical tree — point here, don't restate.

```text
<target>/assets/generated/sprites/<character-id>/
  sprite-request.json          # numeric SSoT (cell, chroma, states, fit) — every stage reads this
  base-source.<ext>            # identity truth; base reference row (§3)
  references/layout-guides/<state>.png    # layout guide (motion only)
  references/anchors/<dir>-anchor-x8.png  # DERIVED CACHE ×8 NEAREST; `sprite-gen anchor` rewrites
                                          #   it — never hand-edit or treat as truth
  references/imported/<group>/ # imported-run generation material → chips (§4)
  prompts/<state>.txt          # row prompt (frame count, safe margin, anchor lock)
  raw/<state>.png              # one image-gen strip per state (the only AI output)
  frames/<state>/frame-N.png   # extracted cells — PRE-CURATION, not the deliverable (§2-c)
  frames/<state>/frame-N.plain.png  # pixel-unfake only: cell-sized twin, compose bake (§3)
  frames/<state>/orig/frame-N.png   # pixel-unfake only: hi-res twin, pp-off display (§3)
  frames/frames-manifest.json  # per-row extract report — only a COMPLETE ok generation (§6)
  extract-failure.json         # unresolved per-state failures, OUTSIDE frames/ (§6)
  curation.json                # optional sidecar (selected/order/transforms/pixel_unfake)
  unpack-source.json           # import only: atlas/pngs source, base_source, imported_refs
  sprite-sheet-alpha.png (+ .report.json)  # composed atlas + compose report
  manifest.json                # runtime SSoT: frame_layout absolute rects
  variants/                    # recolor only; pick in curation.json.recolor.picked (recolor.md)
  sprite-inspect.report.json / sprite-score.report.json
  correction-loop/             # attempt-N/ + candidate-N/
  qa/<state>-contact.png, qa/<state>.gif   # QA contact sheet + GIF
  qa/<name>.{gif,-contact.png,.json}  # selected cycle + manifest
  qa-notes.md                  # per-state motion verdict + reference-plan notes
  curated/                     # export_curated_pngs.py only — CURATION APPLIED (§2-c)
  exports/                     # compose_sprite_gif.py --run-dir only (GIF + gif-manifest.json)
  .sprite-gen.lock             # single-writer lock (runio.py) (§7)
  .frames.sg-staging/          # transient extract staging, swapped in under publish_guard
```

**Taxonomy** (`layout: taxonomy/v1`, default for new runs, 2026-07-14): direction
runs split paths by direction/pose (`raw/<direction>/<pose>.png`,
`raw/<direction>/<pose>.takes/<label>.png`, `frames/<direction>/<pose>/frame-N.png`,
guides and prompts likewise); state ID stays `<direction>_<pose>`. Resolver:
`sprite_gen/spec/layout.py`. Consumers follow manifest `row.files` (`row_frame_rel`),
never pattern-assemble; no `layout` = legacy flat; project 정비 instruction overrides. **Takes** (2026-07-15): `states.<s>.takes: [{label, frames}]` appends take
strips after the primary into one frame pool (per-strip snap, frame grid first, strip
consensus fallback only; alignment/palette/placement together; manifest `labels`/
`takes`; count with `layout.state_frame_total`; any strip failing keeps the prior
row). **`frames/` is a derived cache** of raw+request+engine: per-row
`engine_revision` is the key, consumers heal stale rows via `extract.heal_run` on
entry (no view "re-extract"), raw-less rows are kept with `kept_stale`, manifest
`extract_args` reproduces flags. Detail:
[`run-contract-folder-detail.md`](run-contract-folder-detail.md).

Transient publish sidecars, only during a commit: `.frames.sg-backup`,
`.extract-failure.sg-backup`, import `.<name>.<pid>-<random>.sg-staging` (beside the
run dir) and `.sg-backup.<pid>-<random>` (in it), `.<name>.sg-rwlock` (parent). §7.

**`base-source.*` is identity truth**, top reference row whether attached or not
(Prepare; imports from `pngs/_base/`). **`raw/<direction>_idle.png` /
`raw/down_<state>.png`** resolve into real runs' chips
([`directional-anchor-workflow.md`](directional-anchor-workflow.md) naming);
`references/imported/<group>/` is the imported equivalent. **Twins**: `.plain.png`
cell-sized, compose-baked when pixel-unfake is off (resolver
`curation.frame_variant`); `orig/` hi-res S×cell shown when off (S per-row native,
ceil of largest component-crop/content-bbox ratio, ≤ `2048 // cell`, mild upscale
never downscale via `resize_cell`; view prefers `orig/`; both share the content
bbox). Bake: [`pixel-unfake.md`](pixel-unfake.md); display §3. Runtime
`manifest.json.frame_layout` is owned by [`../SKILL.md`](../SKILL.md), out of scope.

## 2-b-2. Reading a run never writes to it

One read gate (`runio.load_request`), one schema writer (`runio.migrate_request_file`,
`sprite-gen migrate-request <run-dir> --apply`) — separate on purpose.

- **Reads are byte-stable** (`state_revision`, `run_revision`, `load_curation`, view
  snapshots). Retired keys normalize **in memory only**: `fit.pixel_perfect` →
  `fit.pixel_unfake`; `rig`/`layers`/`states.<state>.track` (unread since 3.0.0) left
  out; first read names them once on stderr; renamed + current both present = hard
  fail. Mismatched `curation.json` salvages row by row in memory, file untouched, no
  backup written.
- **Migration is explicit** (dry run without `--apply`): `publish_guard`, re-read
  after acquiring, atomic replace. Deliberately not `.sprite-gen.lock` — that guards
  stage outputs; the real competitors (reroll, interpolate, fps edit) would walk past
  it. One resource, one isolation domain.
- **Every request read-modify-write** (migration, `reroll.record_take`,
  `interpolate.write_take`, fps POST) is acquire → fresh re-read → atomic replace in
  `publish_guard` (`tests/test_request_write_isolation.py`).
- **`curation.stale-<hash>.json`** only from `curation.write_curation_atomic` when an
  overwrite would lose rows — never from a read.
- **Unrelated edits preserve on-disk key form** (`runio.write_request`), so an fps
  edit never migrates the schema.

A query must not change what it reports on. Migration moves `run_revision`; the
sidecar survives by per-row `revision` salvage, unstamped rows drop, and
`migrate-request` prints them before writing.

## 2-b-3. A run never writes over, moves or deletes its inputs

Every verb writing beside what it reads checks first — before anything is made, with
or without `--force` — via `runio.refuse_overlap` (§4 details `unpack-atlas`).

- **Input**: paths given to read, plus files/folders found in a given folder and
  read, followed as the system opens them (`runio.follow_path` — every link/folder
  lookup counts).
- **Output**: files written, folders replaced/emptied, the report. A folder only
  added to is not an output (hence `video-loop`/`video-stop` `--out-dir` is not
  compared). Outputs compare at the write path as opened: a link there is its target,
  and a link at a written file leading to an input is refused even if replaced.
- Same as / inside / path-through-inside an output → refused, naming both; compared
  by real path + identity (`same_folder`/`inside_folder`), so links and
  case-insensitive spellings match. Link loop refused by name; through-and-out via
  `..` is allowed.

Exceptions: `logo` may retake its own `mood.png`/`lettering.png`; `correction-loop`'s
in-run `--out-dir` (default) is only added to, excluded from the best-candidate copy,
and reusable by a second loop. Write-then-delete folders are new `runio.new_stage`
folders; old fixed names (`.gait-fallback-frames`, `.webp-frames`, `.keyed.work`,
`.logo-work`) are never written/removed. Single-output verbs (`background-tile`,
`inspect-motion`, `scene-inspect`, `scene-render`, `video-sway-inspect`) share the
same comparisons. Table: [`run-contract-input-overlap-detail.md`](run-contract-input-overlap-detail.md).

## 2-c. External consumers install from `curated/`, never from `frames/`

`frames/` is extractor output; picks, **pixel edits**, transforms, deletions, clones
live in `curation.json`, applied downstream — copying `frames/` silently ships the
un-edited image. Outside: stills → `export_curated_pngs.py` → `curated/`; animation →
atlas + `manifest.json`; never `frames/` unless re-deriving the cache; a tool
accepting both prefers `curated/` and says which it read. Inside, reading `frames/`
with `curation.json` is correct.

## 3. Curation-view display contract

`GET /api/run` returns the snapshot the webview (`sprite_gen/serve/curator/*`)
renders. **Omitting an element it has data for is a broken view.** Elements derive
from run-dir files; a missing source means the element is absent. Full rules/payload:
[`run-contract-display-detail.md`](run-contract-display-detail.md).

- **Base reference row** — when `base-source.*` exists (`baseUrl`, else null): top
  row, pure image, no preview/select UI. Identity truth, always visible.
- **Generation-material chips** — when resolvable (`states[].refs[]` `{role,name,url}`,
  role `anchor`/`basis`/`guide`, labels `방향 앵커`/`basis row`/`레이아웃 가이드`,
  i18n `ref_<role>`): header shows what generated the row. Only existing files —
  except the anchor chip (`anchorFrame: true`), a live bake
  (`/api/anchor?direction=<dir>`, named `<state>#<index>`), because the on-disk anchor
  cache goes stale on edit.
- **Anchor frame** — with a `directions` block (`directionGroups[].anchorFrame`
  `{state,index,source}`, `anchorError`/`anchorErrorCode`/`anchorPending`/`anchorUrl`,
  `curation.anchors`): the direction's identity instance. `picked` = human pin
  (`curation.anchors.<dir>`, `앵커` badge tinted), `default` = anchor row's sequence
  head. Unresolvable pin → `anchorError`, never silent revert (`pick-missing`,
  `pick-stale-generation` — pin carries `state_revision`). `anchorPending` is not an
  error. SSoT `sprite_gen/curate/anchor.py`.
- **Pixel grid** — always (`states[].pixelScale` ≥1, never null;
  `pixelUnfake{label,scale}`; `contentBox`): per-state checkbox on the refs strip,
  top toggle-all (indeterminate when mixed), display only, never persisted.
  `pixelScale` is exact (largest k of uniform k×k blocks; k=1 identity) — no
  "unknown grid". Pixel view: output raster (request scale or measured `auto`);
  original view: green correspondence grid (1 cell = 1 result pixel);
  `input_grids` diagnostic only.
- **Direction groups** — with `directions` (`directionGroups[]`, mirrors
  `{direction,mirrorOf}`): grouped per direction, anchor first (badge `방향 앵커`);
  mirrors are an informational strip (`<src> 런타임 미러 — 생성 없음`), never missing
  rows. No block → flat request order.
- **Original-quality toggle** — always, every row (`plainUrl`, `fitPixelUnfake`):
  per-state checkbox on refs strip + zoom modal, top-right toggle-all (indeterminate
  when mixed). Twin rows: on = `frame-N.png`, off = `plainUrl` (`orig/` else
  `.plain.png`), a source switch persisted per state. Twin-less rows: on =
  re-quantize by measured `pixelScale` (k=1 identity), a display lens, never
  persisted.

`runRevision` fingerprints the generation (`POST /api/curation` echoes it, stale ⇒
409); `contentSize` exposes size-parity drift; `contract.sourceless=true` warns at
startup. Interaction model: [`curation.md`](curation.md).

## 4. Import-run source rule (`--pngs-dir`)

An imported run (separate PNGs) reaches the same display contract; source material is first-class.

```text
pngs/
  _base/<any>.png       # optional identity image
  <group>/              # one subfolder = one row (state); numeric prefix = play order
    1-name.png  2-name.png
    _refs/              # optional generation material: anchor-*.png, basis-*.png, guide-*.png
  meta.json             # optional labels + iso tile/anchor (§3 overlay)
```

Mapping: `_base/<img>` → `base-source.png`; `<group>/*.png` →
`frames/<group>/frame-N.png`; `_refs/<role>-<name>.png` →
`references/imported/<group>/` (chips). Role must be `anchor`/`basis`/`guide`
(`curation.IMPORTED_REF_ROLES`); other prefixes fail loud, never relabelled.
`_state_refs`: one vocabulary, `raw/` or imported source, identical rendering. No
`_base`/`_refs` works, honestly showing "no source material".

**`--force` re-import is writer-isolated, rollback-safe, reader-atomic**: validate,
stage, publish. Success reflects only current input (no stale base/refs); failure
leaves the prior run byte-intact; single-writer lock held throughout; inputs untouched
(§2-b-3). **Reader isolation**: republishing frames holds exclusive
`runio.publish_guard` (sidecar `.<name>.sg-rwlock`) around the swap; `serve_curation`
reads under shared `runio.read_guard` — complete old-or-new, never mixed/`HTTP 500`.
No `fcntl`/sidecar → fail loud (`RWLockUnavailable`), never no-op.
`POST /api/curation` takes the exclusive lock and must echo `runRevision` (else
`HTTP 409`). Curation load is row-wise (surviving `revision` prefix keeps picks
through a heal; drops report via `curationDropped`; load writes nothing). Detail:
[`run-contract-import-detail.md`](run-contract-import-detail.md).

## 5. Conformance status

Enforced: stages, tree, base/chips/grid, original-quality toggle (canonical
bytes deterministic), `_base`/`_refs` embedding, startup self-report.

## 6. Failed extract is atomic — no partial generation in `frames/`

`frames/` holds only a **complete** generation: a failed extract publishes nothing
there, the prior generation stays byte-intact, publish is reader-atomic (§4). Failure
goes **outside** `frames/`: `extract-failure.json` (union of unresolved per-state
`ok:false`/`errors`/`warnings`, CLI exits `1`) feeds
`inspect._manifest_state_notes` → correction loop. Per state: subset success removes,
failure (re)records, untouched keep theirs; deleted only when none remain. The
`frames/` swap + failure update is one transaction under one `publish_guard`, rolled
back together in-process (kill: §7). Consumers verify manifest ↔ tree ↔ request; a
corrupt canonical record fails loud everywhere (absence returns empty).
`compose_atlas` refuses missing/non-`ok` manifests. No generation serves the scaffold;
frames without a manifest are an orphan and fail loud. Gates:
[`run-contract-atomicity-detail.md`](run-contract-atomicity-detail.md).

## 7. Guarantee boundary — atomicity & concurrency (honest scope)

In force: **in-process rollback** (§6 commit, §4 re-import; `atomic_write_text`/
`os.replace` torn-free, `atomic_write_set` stages a set before renaming any in);
**reader isolation** (exclusive `publish_guard`, complete old-or-new, unavailable
locks fail loud; each consumer uses shared `read_guard` over the whole read —
`serve_curation`, `inspect`, `preview`, run-dir `compose_gif`, `compose_cycle` — or
writer exclusion — `compose_atlas`, `export_pngs`; gating once then reading unguarded
is a TOCTOU window); **cross-process single-writer** (`.sprite-gen.lock`; link/folder
there refused; same-process re-entry allowed). Lock reclaim/pid/fork rules and their
three boundaries: [`run-contract-atomicity-detail.md`](run-contract-atomicity-detail.md).

Out of scope by decision (maintainer, 2026-07-12), not deferral: **process-kill
durability** (`SIGKILL` mid-rename can mix generations + orphan `.sg-backup`; the §6
gate fails loud, a re-run fixes it — no journal) and **thread-level isolation** (lock
is per process; one-worker-owns-one-folder makes it a non-scenario). §4/§6 atomicity
is scoped to in-process cases; revisit if sprite-gen becomes multi-user/server.

## Detail Files

Open with `muse.read` when implementing or debugging that part:
[`run-contract-folder-detail.md`](run-contract-folder-detail.md) (§2 taxonomy/takes/cache/twins) ·
[`run-contract-input-overlap-detail.md`](run-contract-input-overlap-detail.md) (§2-b-3 per-verb table, staging names) ·
[`run-contract-display-detail.md`](run-contract-display-detail.md) (§3 payload, scale arithmetic) ·
[`run-contract-import-detail.md`](run-contract-import-detail.md) (§4 refusal, staging/lock, load salvage) ·
[`run-contract-atomicity-detail.md`](run-contract-atomicity-detail.md) (§6 gates; §7 isolation, lock/fork rules).

## Related

- [`../SKILL.md`](../SKILL.md) — behavior + Runtime Contract
- [`architecture.md`](architecture.md) — realization
- [`curation.md`](curation.md) — interaction, `curation.json` schema, standalone candidates
- [`recolor.md`](recolor.md) — palette-swap bake (`variants/`)
- [`pixel-unfake.md`](pixel-unfake.md) — `fit`/`pixel_unfake` + plain-twin bake
- [`directional-anchor-workflow.md`](directional-anchor-workflow.md) — anchor naming for §3 chips
