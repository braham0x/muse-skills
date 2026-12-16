# Run Contract Detail — Taxonomy, Takes, Frame Cache, Twins

> Detail for [`run-contract.md`](run-contract.md) §2. Open when implementing taxonomy paths, takes, frame-cache healing, or the plain/orig twins. The canonical tree and headline rules are in the main contract.

## Taxonomy and takes

```text
# ── 파일 택소노미 (layout: taxonomy/v1 — 신규 런 기본, maintainer 확정 2026-07-14) ──
  # 방향 계약(directions) 런은 위 두 경로가 방향/자세 폴더로 나뉜다. 상태 ID 는 그대로
  # <direction>_<pose>, 파일 경로만 분리. 리졸버 SSoT = sprite_gen/spec/layout.py.
  # 이미 추출된 프레임을 읽는 소비자는 frames-manifest 의 row.files 경로를 따른다
  # (row_frame_rel) — 패턴 조립 금지. layout 필드 없는 legacy 런은 flat 유지.
  # 프로젝트별 정비 방식이 지침으로 오면 지침이 우선한다.
  raw/<direction>/<pose>.png                 # 택소노미: 생성 스트립
  raw/<direction>/<pose>.takes/<label>.png   # 테이크: 같은 상태의 추가 후보/보강 스트립 (아래 참조)
  frames/<direction>/<pose>/frame-N.png      # 택소노미: 추출 프레임 (+ .plain / orig/)
  references/layout-guides/<direction>/<pose>.png
  prompts/<direction>/<pose>.txt
  # ── 테이크 (takes 1급 계약, 2026-07-15) ── request `states.<s>.takes: [{label, frames}]`
  # 가 선언하면 추출이 primary 스트립 뒤에 각 테이크 스트립을 이어붙여 한 행의 프레임
  # 풀을 만든다 (스트립별로 따로 스냅 — 프레임 자체 검출 격자 1순위, 스트립 합의는
  # 검출 실패 프레임 fallback 전용. 행 정합·팔레트·배치는 함께).
  # manifest row 에 labels("blink#0"…)/takes(start·frames·raw)가 남고, 소비자가 행
  # 크기를 request 에서 셀 때는 layout.state_frame_total(primary+takes 합)을 쓴다.
  # 어느 스트립 하나라도 실패하면 행 전체가 이전 세대로 남는다 (부분 풀 게시 금지).
```

## Derived frame cache

`frames/` is a derived cache of (raw + request + engine) (maintainer, 2026-07-14):
the per-row `engine_revision` (engine source hash) stamp is the cache key. Consumers
(the curation view's `/api/run`·`/api/progress`, `compose_atlas`, `/download/*`) call
`extract.heal_run` on entry to re-derive stale rows from `raw/` — the view has no
"re-extract" concept. A row with no raw is preserved with a `kept_stale` observation
note. The manifest's `extract_args` reproduces the re-derivation flags.

## Plain and orig twins

- **`frames/<state>/frame-N.plain.png`** (pixel-unfake runs only) is the *cell-sized*
  pre-fit twin that `compose` bakes when the sidecar turns pixel-unfake off for that
  state (`states.<state>.pixel_unfake:false`, or the run-wide `pixel_unfake:false`
  default — resolver: `curation.frame_variant(curation, state)`) — the
  atlas slot is cell-sized, so this twin must be too. **`frames/<state>/orig/frame-N.png`**
  is the *hi-res* (S×cell) pre-fit twin the view displays when the user turns
  pixel-unfake off, so "off = original" is crisp instead of an upscaled cell blur.
  S is **per-row native**: the ceil of the largest component-crop / final-content-bbox
  ratio across the row's frames (bounded by `2048 // cell`), so the twin resample is a
  mild upscale — never a downscale (and, like the other places that scaled with LANCZOS, through `resize_cell`:
  coverage and colour scaled apart, no rim or key tint added at the edge). The old fixed ×4 cap squeezed high-pitch raws
  (synthetic_fixture_b down rows, ~14px pitch) ~3.5× and the "original" view stopped being the
  original (maintainer, 2026-07-23). The
  view prefers `orig/`, falling back to `.plain.png` when no hi-res twin exists. Both
  twins are fitted into the pixel-unfake frame's content bbox (same footprint), so the
  toggle compares pixel treatment at identical size and a plain bake keeps the same
  character size as pixel rows.
  Sidecar-baking semantics are owned by [`pixel-unfake.md`](pixel-unfake.md); the
  display contract for the toggle is §3.
