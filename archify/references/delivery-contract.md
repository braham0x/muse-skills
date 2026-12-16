# Delivery contract

Run `finalize` on a complete first candidate and after every repair; its embedded validation checks before delivery. Standalone commands remain authoritative for diagnosis/recovery/single gates; a finalize failure relaxes no gate. A passing finalizer receipt suffices for all four gates — replay one only if separate executions are explicitly required or diagnosis needs it.

```bash
node bin/archify.mjs finalize <type> <candidate.json> <output.html> --quality showcase --json
```

`finalize` invokes verified `deliver` once, reuses its embedded showcase validation, then runs strict `check --require-provenance` and `browser-check --require-provenance`, stopping at the first failed/skipped stage, preserving its full receipt; Chrome starts only after delivery and strict checking pass. Compact stdout is also written atomically to `<output-stem>.finalize-summary.json` — use it for normal repair; full receipts/timings are in `<output-stem>.finalize.json` (`--out-dir` relocates both, HTML stays put; `--receipt <path.json>` overrides the full path, deriving `<path>-summary.json`). Read the full receipt only when the summary cannot identify a coherent repair or audit was requested. It reports `visualReview: "not-requested"`; no images or perceptual reviewer are required.

`visualReviewRecommendation` (crossings/detours) and `layoutReviewRecommendation` (unused leading area) are advisory strict-check clues, changing no gate/exit and claiming no review: tangled routes → [Architecture layout repair](architecture-layout-repair.md); unintentional leading space → reposition preserving meaning/fixed geometry, finalize again. Full contract: [Browser and capture evidence detail](delivery-browser-and-capture-evidence.md).

## Failed finalize and candidate repair

`finalize` stops at the first non-passing gate; use compact stdout/`evidence.summaryReceipt`, full sidecar only if the summary lacks repair evidence. Four artifact checks are basic validation, not showcase acceptance: require all nine checks, zero composition errors, zero warnings. Fix `meta.quality_profile`/schema before geometry. A dense full-schema ERD may keep `standard` for its first complete-field pass with zero structural/edge-through-node failures, complete fields, readable grouped grid, recording composition warnings.

One automatic repair exists: when every first-validation diagnostic is `repository-evidence/line-out-of-range`, `finalize` may narrow a citation's `end_line` to its pinned file's last line and retry the complete gates once. It only bounds the range, never establishes the fact; exact conditions/restore rules: [Citation auto-repair detail](delivery-citation-auto-repair.md). Only a completed passing command is a handoff.

Edit the existing JSON in the diagnostics' connected neighborhood, preserving semantics, labels, evidence, and fixed/agreed topology. Several routes sharing nodes = one placement repair ([Architecture layout repair](architecture-layout-repair.md)); reflow a blocked main path rather than nudging labels, keep clear unrelated geometry, `--layout-json` only when compact evidence lacks measurements. Workflow v2 evidence is its stable compiler receipt, not solver internals. Keep the best route-clearing candidate before a viewport repair; restore it if that repair adds collisions.

Rerun complete `finalize --quality showcase` (plus `--repo-root` when repository-backed), fresh `--out-dir <output-stem>.review-<revision>` if the output already has another candidate's browser evidence, omitting any earlier `--candidate-sha256` (it binds the previous candidate). Compare diagnostics by code/subject/stage/evidence, never error count; repair limit per persistent issue, new issues start their own sequence. Surviving two focused repairs → inspect geometry/contract, one evidence-based retry, then report the gap.

Standalone `validate` is focused diagnosis only (`--repo-root` when repository-backed). Passing marks `candidateFrozen: true`: run `nextAction.arguments` replacing only `<output.html>`, no editing/revalidating/rereading; retry environmental/evidence failures on frozen bytes. A measured edit reason makes a new candidate and a complete `finalize` without the old hash.

## Validate and deliver

Use verified delivery only after the candidate is frozen:

```bash
node bin/archify.mjs deliver <type> <candidate.json> <output.html> --quality showcase --json
```

`deliver` reads the specification once, renders a private same-directory snapshot of those exact bytes, runs the complete artifact checker, and replaces the target only after all checks pass; the receipt carries specification/artifact SHA-256 and byte counts. It first adds the required [update notice](update-awareness.md), hash-bound as `updateNotice` (offline, zero network).

Each output has `<output-stem>.delivery.json` (latest attempt) and `<output-stem>.delivery-pending.json` (journal). One directory-wide `.archify-delivery-lock.json` serializes same-directory deliveries — run serially. The journal (created after ownership, before rendering, kept through the pair commit) may survive failure/interruption; all checkers fail closed on any journal/lock entry. Strict `check` follows a zero-exit `deliver`, browser/visual checks a zero-exit strict check; past a failed marker/journal/lock, complete a successful recovery delivery before new browser evidence. Only pair commit + journal finalization + lock release together allow exit zero/success/`--open`; an unremovable lock exits 1 `delivery/lock-release`, preserved.

An existing lock is never auto-recovered; shared paths are always preserved: PID running/death unprovable → `delivery/concurrent-attempt`; PID exited → `delivery/lock-stale`; unreadable/malformed/symlink/dangling/directory/non-regular → `delivery/lock-invalid`; capability mismatch → `delivery/ownership-lost`, stopping all mutation (all exit 1). Stale recovery: stop all attempts, confirm no owner/entry unreplaced, remove only that lock, rerun `deliver` — never artifact/provenance/journal.

Checkers strictly validate the sidecar, reject its symlinks, and bind/re-verify provenance against the bytes checked. No sidecar/journal/lock is still supported (backward compatibility, `render`) with `provenance: "unknown"`; `--require-provenance` on `check`/`browser-check` makes that fail non-zero.

Publication is no-clobber/recoverable, not crash-atomic: interruption can leave the public path absent, previous bytes in an adjacent `.archify-remove-*/` backup. Stop concurrent writers and restore the exact reported directory with `node bin/recover-output.mjs /absolute/path/to/.archify-remove-<id> --json`. Full lock/fence/ownership/hard-link/pair-commit/failed-provenance/error/protected-input/receipt contract: [Delivery locking and publication detail](delivery-locking-and-publication.md); static SVG path diagnostics: [Browser and capture evidence detail](delivery-browser-and-capture-evidence.md) — passing them establishes neither browser nor perceptual acceptance.

Four claims, none implying another: `deliver` deterministic/byte identity; `browser-check` automated browser evidence; `visual-check` optional captures; perceptual review human/image judgment. Never claim the deterministic receipt includes browser/perceptual evidence.

## Output path contracts

Authored and CLI paths are not interchangeable. Required `meta.output` is a portable POSIX-relative `.html` path such as `reports/diagram.html`, remaining physically inside the working directory after symlinks. CLI outputs use native syntax, may be absolute/outside the working directory, and must end in `.html` after symlink resolution; compare receipts must end in `.json`. Mismatch fails pre-write (`output/cli-extension`/`output/cli-resolved-extension`), preventing file-type overwrites, not sandboxing directories. A CLI output never hides an invalid/missing `meta.output`; `validate` checks the authored output even when not publishing there. Repair by adding a portable POSIX-relative `.html` path, no schema change otherwise required. Full rules: [Output path contracts — full detail](delivery-output-paths.md).

## Architecture Diagnosis offer

After a passing `finalize architecture --repo-root`, receipts include `codeAnalysisOffer` if a bounded scan finds eligible sources (effective `quality`, passed in `start.argv`; `dependencies`: `installed`|`missing`; nothing is started or installed). End the delivery summary with the section below in the user's language, once per repository per task (part of the summary, not a question; skip if already asked/declined; keep bullets, adapt wording only). If `dependencies` is `missing` (incomplete Skill copy), replace the closing line with the reinstall line. If `linkedDiagrams: true`, add that sibling-diagram links work from the original diagram, not the Diagnosis server. Mention the diagram button only when `codeAnalysisOffer.diagramButton` is `true`. Start only after the user agrees.

**中文**

**还可以：架构诊断**（Archify 自带，在本机运行）
- **环形星图**：几千个文件、几万个函数之间的依赖一眼看全
- **可旋转的 3D 模型**：换个角度看模块怎么连在一起
- **组件问题数**：直接标在这张架构图上，哪里最拥挤、哪里有循环依赖、哪些依赖图里没画
- 每条发现都能点开看源码，也能一键交给 AI 修

回复「好」我就启动。图右上角的「架构诊断」按钮也随时能看到这个功能。
（依赖缺失时，最后一句改为：分析组件缺失，需要先重新安装 Archify 才能使用。）

**English**

**Also available: Architecture Diagnosis** (built into Archify, runs locally)
- **Radial star map**: dependencies across thousands of files and functions at a glance
- **Rotatable 3D model**: see how modules connect from any angle
- **Issue counts per component**, right on this diagram: where things are most crowded, where dependencies cycle, and which dependencies the diagram doesn't show
- Every finding opens its source and can be handed to an AI as a fix task

Reply "yes" and I'll start it. The **Code Analysis** button at the top right of the diagram shows this anytime.
(If dependencies are missing, the closing line becomes: The analysis components are missing; reinstall Archify to use it.)

After consent, run `start.argv` (`--locale zh-CN`/`en` if needed; `--language` for multi-language repositories, see [Code Analysis guide](../modules/code-analysis/docs/USAGE.md#agent-entry-and-investigation)), share the printed local URL, and click **Code Analysis** (**架构诊断**) for findings, radial star map, and Atlas 3D.

## Comparison presentation changes

Adding/removing/editing authored `meta.translations` changes `summary.presentationChanged`; reordering keys does not; an empty object equals an omitted catalog for classification (canonical digest still records the authored form). Other classifications stay independent.

## Recovering a failed comparison

`compare` commits HTML+JSON as a pair, restoring previous files on failure (complete rollback removes the temp directory). Unrestorable file → non-zero `delta/commit-rollback-failed`, recovery directory at `diagnostics[].evidence.recoveryDirectory` with `recoveryFiles` `{ backup, target }`. Resolve the error, inspect targets, restore each backup before retrying, keep the directory until both are verified — it may contain rejected candidates, not backups.

## Automated browser evidence

`finalize` and both browser commands inspect the exact trusted HTML without rerendering/modifying it. Focused: `node bin/archify.mjs browser-check <output.html> --json --require-provenance`. Light containment at 1440×900, 1600×1000, 1920×1080, 2048×1320; requested light at all four, dark at both endpoints, READ/Still; a differently-resolving theme fails with measured evidence. One `<output-stem>.browser-check.json` (`--out-dir` relocates), no screenshots, artifact SHA/bytes bound, `evidenceKind: "automated-browser"`, `visualReview: "not-requested"`. Discovery (`ARCHIFY_CHROME` authoritative, Edge fallbacks), Windows startup, full overflow contract: [Browser and capture evidence detail](delivery-browser-and-capture-evidence.md).

Horizontal overflow always fails; vertical scrolling only under a renderer-declared contract with readable text (`data-reader-fit` `intrinsic-height`/`width-first`, or `authored-height` for Architecture with explicit `meta.viewBox`, full SVG in-panel, no internal scrolling/clipping), recorded as `verticalScrollAccepted: true`, `overflowDisposition: "readable-vertical-scroll"`. Missing/unknown declarations, other-mode viewBoxes, unreadable text, clipping, Viewer chrome collisions fail; never add an internal scroller or hide overflow.

`browser_evidence`: `passed` = exit 0/`status: "pass"`/all measurements passed; `failed` = exit 1/`"fail"` (defect, command failure, runtime-incomplete); `skipped` only = exit 2/`"skipped"`, no browser, no inspection. Runtime failures are never `skipped` nor invalidate deterministic delivery; retry environmental failures browser-capably when practical.

## Sequence width review

`layoutReviewRecommendation.action: "inspect-sequence-width"` measures fixed columns' unused right-hand space after labels/notes/segment titles — no warning, failure, screenshot, or automatic change, and no perceptual claim. Passing receipts may also carry `severity: "warning"` `i18n/*` locale-fallback diagnostics failing no gate; repair listed keys from `evidence` and rerun `finalize` for full localization. Omitted `meta.column_fit` means `spread`; explicit `"fixed"` preserves historical columns. If a fixed-column suggestion remains and geometry change is authorized, save the candidate, set only `meta.column_fit: "spread"`, rerun complete `finalize` once with `--out-dir <folder>/width-review` (keeping order/messages/y/labels/notes/sources/canvas); on failure restore and finalize with `--out-dir <folder>/width-restore`, reporting the suggestion rather than iterating. Preserve/disclose intentional fixed geometry otherwise. Full procedure: [Browser and capture evidence detail](delivery-browser-and-capture-evidence.md).

## Optional capture evidence

Requested/escalated review: `node bin/archify.mjs visual-check <output.html> --summary --require-provenance` (`--summary` compact JSON with diagnostics and absolute receipt/contact-sheet/screenshot paths; `--json` full receipt; same checks/exit; cleanup failure after publication leaves final diagnostics/`publication` recovery in the summary, earlier committed evidence in the linked receipt). Same browser measurements, light/dark captures at 1440×900 and 2048×1320, four PNGs, one relative-path contact sheet, one JSON receipt (`--out-dir` moves all; `visualReview: "pending"` — capture is not approval). The set is owned/identity-bound/no-clobber: unknown/unowned evidence is never deleted to pass, and Chrome/provenance failures neither invalidate delivery nor decide perceptual review. `browser-check` follows the same rules separately. Full transaction: [Browser and capture evidence detail](delivery-browser-and-capture-evidence.md).

## A new candidate at an existing output path

Evidence belongs to exact bytes. After editing a candidate whose HTML already has browser evidence, use a fresh evidence directory for the next `finalize`, preserving old receipts/captures; `--out-dir` relocates browser-check and default finalize receipts/summary, explicit `--receipt` overrides the finalize path (summary follows), delivery still rewrites HTML plus sibling `*.delivery.json`, and earlier evidence never transfers to changed HTML (e.g. `--out-dir diagram.review-2` for both `finalize` and `visual-check`). The evidence directory is not an HTML archive — copying HTML there rebinds nothing; preserve candidate/artifact separately for a snapshot. Stable HTML path, new revision directory per changed candidate, same for unchanged retries, omit `--repo-root` without repository evidence, let commands create it; no-HTML/evidence validation failures need none. Never remove unknown evidence to pass.

## Optional opening

`--open` only for a user-wanted immediate preview, after pair commit/journal removal/lock release (5s macOS/Linux, 15s Windows opener bound; receipt `open.status`/`open.failure`). Off for CI/unattended use; failure does not invalidate delivery.

## Last-Good Live Preview

Active desktop loop only — never by default, not CI/unattended/remote/mobile: `node bin/archify.mjs preview <type> <input>.json <output>.html --quality showcase`. Watches one input on loopback, advances only after verified delivery passes; bad/deleted/superseded input leaves the last verified revision on screen/disk, identical bytes do not rebuild, and it works without `node_modules`. `--no-open` only for opening the printed URL manually or loop testing. Ctrl-C before handoff: first drains the active delivery unpublished, second forces shutdown. Full rules: [Opening, preview, and perceptual review detail](delivery-review-and-preview.md).

## Perceptual review

The automated path ends at the browser gate, `visual_review: not_requested`; ordinary generation needs no screenshots, including new/repositioned Architecture. For README/project documents, open at reading size and follow the reader's question: README default static SVG unless link/interactive HTML is asked, other documents SVG when static is requested, via `node <skill-dir>/bin/export-svg.mjs <diagram.html> <image.svg> [auto|light|dark]` (refuses existing output). Inspect at natural size, max-width 100%; where small labels/cards matter, paste-ready Markdown image + caption + names/outcomes/conditions in ordinary text.

Capture when `visualReviewRecommendation` flags crossings/detours, the user asks for visual review, a template/renderer/Viewer change needs regression evidence, confidence is low, or sampled audit/dogfood. Measure the four desktop viewports (`scrollWidth <= innerWidth` always; vertical only via the Reader exception), check the largest for an empty lower band, fix overflow by removing redundancy/compacting spacing before shrinking — never hide/clip/internal-scroll/reduce typography. Escalate with `visual-check`, inspecting the contact sheet (themes, READ, crossings, label masks, fit, focus/search/passport, export); it never changes `browser_evidence`. Report `visual_review: not_requested|passed|skipped (image reader unavailable)|failed` truthfully (`passed` only after inspecting, `failed` with the defect), `correction_rounds: 0|1|2` (max two; `0` if not requested). Candidate changes rerun `finalize`. Full contract: [Opening, preview, and perceptual review detail](delivery-review-and-preview.md).

## Handoff receipt

Only for a requested diagnostic/structured handoff, from existing receipts; ordinary replies follow [Output](../SKILL.md#output).

```text
diagram_type: <actual diagram type>
output: /absolute/path/to/file.html
specification_sha256: <receipt value>
artifact_sha256: <receipt value>
validation: <quality profile, check counts, errors, warnings>
browser_evidence: passed|failed|skipped
visual_review: not_requested|passed|skipped (image reader unavailable)|failed
correction_rounds: 0|1|2
```

`browser_evidence` comes only from the latest artifact-bound `browser-check` receipt, normally finalize's stage; capture/manual work is recorded separately with binding/scope/observations. Opening, preview, Share Cards, exports are not validation claims. Only a completed passing command is a successful handoff.

## Detail Files

- `delivery-locking-and-publication.md` — full lock/journal/provenance/publication/recovery contract. Open with `muse.read` on any such failure.
- `delivery-output-paths.md` — full `meta.output`/CLI path rules, Windows forms, 8.3, migration exception. Open with `muse.read` when a path is rejected.
- `delivery-browser-and-capture-evidence.md` — finalize recommendations, browser discovery/startup, overflow, capture ownership, SVG paths, sequence procedure. Open with `muse.read` on startup/evidence/SVG failures.
- `delivery-citation-auto-repair.md` — citation auto-repair conditions/restore rules. Open with `muse.read` when `autoRepair` appears.
- `delivery-review-and-preview.md` — opening, Last-Good Live Preview, perceptual review. Open with `muse.read` when previewing, exporting SVG, or escalating review.

