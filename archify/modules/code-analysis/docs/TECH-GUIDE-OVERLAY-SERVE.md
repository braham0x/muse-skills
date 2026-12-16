# Technical guide detail: overlay, Atlas, serve, review and AI tasks

Detail for [TECH-GUIDE.md](TECH-GUIDE.md) §§9–10 and AI tasks. Open when changing the Atlas/overview payload or page, the click/re-analysis flow, baseline/comparison, `bin/check.mjs`, or task/evidence verification.

## The Atlas view

`overlay/atlas.mjs` builds a second payload from the same run, `buildAtlas({ graph, facts, findings, review })`, embedded as `#bauify-atlas-data` before the Classic script (which offers the **Atlas** button only when it exists) with its own style and script after it. It is a projection, not an analysis: files owned by the module graph, grouped by module in path order; one entry per resolved file-to-file dependency between them; every measured function as `[file, name, line, complexity, nesting, length, finding]`; and each finding with the indices it selects (`function`, `cycle` path and files, `modules`, `module` for a hub, `edges` for boundary imports, and `edges` plus `module` and `entries` for imports reaching inside a module). Module labels are the shortest path tails that stay unique. Without raw facts there is no Atlas.

The page draws it on a `<canvas>`: files on a circle with a gap between modules, dependencies as cubic curves whose control points sit at the two modules' mid-angles near the centre (intra-module curves stay near the rim), functions as radial spikes scaled to complexity, capped at 26. Hit testing is polar: radius picks the ring (arc, spike, tick), angle picks the module, file or function. Colours come from the page's theme variables and are redrawn when `data-theme` changes. The picture is painted into an off-screen frame; the visible canvas composites it with time-based motion (a circular reveal on opening, a cross-fade from the previous frame on selection, a light moving along the selected import cycle's curves) and the hover mark, so hovering never repaints the whole graph. Frames come from `requestAnimationFrame`, backed by a timer where frames are throttled; `prefers-reduced-motion: reduce` turns all three off. `data-bauify-atlas-animating` and `data-bauify-atlas-flow` on `<html>` expose the motion state. Selecting a finding sets `data-bauify-atlas-finding` on `<html>` and a focused module sets `data-bauify-atlas-focus`, which the browser tests read; `window.__archifyShowFinding(id)` (from the Classic script) opens a finding there with its evidence.

## Mapping components to modules

A component's `sources` in the IR name files; the deepest module whose path contains that file claims the component, and descendants follow their parent unless another component claims them. `--map` replaces this with an explicit `{ componentId: [moduleId] }` table. A module no component claims is listed, not dropped.

Per-component `findings` repeat a finding on every component it touches, and a finding whose modules no component claims appears on none of them. The payload therefore also carries a top-level `findings` list: each finding exactly once, with `moduleIds` (named in its subject, or owning one of its files) and `componentIds` (the components that show it, possibly empty). A project-level view counts and ranks from this list rather than from the components.

## The overview

`overlay/overview.mjs` turns that list into the payload's `overview`, also written to `overview.json`. It produces no wording and no quality score: `verdict` is `attention` (a warning or error fired), `signals-only` (only info) or `none-found` (nothing fired within the checks that ran). `groups` counts findings per rule. Findings that are the same structure at another level are related: a file cycle nested in a wider file cycle, or a file cycle spanning two or more modules that all lie inside a module-level cycle. `priorities` takes at most three findings by severity, then by reach (modules, summed fan-in, files), then id, and skips any finding related to one already picked. `coverage` states the language and adapter, analyzed and role-excluded file counts, the configured exclude patterns (excluded paths are never enumerated, so they are named rather than counted), parse failures, sources of another language left out when `--language` was given, unresolved imports, the rules that ran and the ones suppressed, the modules no component claims, and, when duplicate detection ran, how many of its selected files it analyzed and whether that coverage is complete.

The overview ranks a complexity finding by its size within the same severity and reach, and picks the best finding of each rule at the top severity before filling the remaining priorities, so one rule with many instances does not take all three slots.


On the page the overview is the left column's default: turning the layer on shows it (it replaces the former hint, and the colour key moves into it). Each priority and each finding under "All findings" opens in the detail panel with its diagram, evidence and related findings; the components it involves stay lit and the rest are dimmed (`data-bauify-focus`). A finding on no component opens the same way, using a stand-in component built from its modules. Clicking a component replaces the overview with that component's panel, whose "← Overview" link and close button return to it. The overview collapses to its verdict line. Below 1180 px the detail panel covers the left column, and below 860 px the source panel covers both, instead of overlapping them. The wording is template text in English, like the rest of the overlay.

## Indicators and the halo

For each component the indicators are computed on the Node side from the findings that touch it: the cycle indicator looks at `import-cycle` findings on its files and `cycle` findings on its modules and takes the worst tier; the hub indicator looks for `hub` findings on its modules; instability is fan-out over fan-in plus fan-out summed over its modules. The component's colour is the worst indicator. On the page, `drawLayer` draws one rounded `rect` per component in an SVG group appended to Archify's SVG, sized from `getBBox()` of the component's `g[data-node-id]`, pushed 10 px outside the box and blurred with a CSS filter so it reads as a halo rather than a second border; red animates.

## Diagrams and source excerpts

The second panel's diagrams are plain SVG strings built in the page: the cycle ring places the files of the shortest cycle on an ellipse and draws clipped arrows between them (dashed when the closing import is lazy); the hub star puts dependents on the left and dependencies on the right; instability is two bars and a marker on a 0–1 scale. `collectSnippets` embeds the full text of every file a finding cites, taken from the extraction snapshot (`facts.files[].sourceText`) rather than re-read from the working tree, so the third panel shows the cited line inside exactly the bytes that were analyzed.

## Overlay pitfalls

- The browser scripts and styles are ordinary files in `overlay/client/` (`overlay.js`, `overlay.css`, `atlas.js`, `atlas.css`), inlined into the page by `overlay/client-assets.mjs`. Write them as normal code. Each script is a classic IIFE: no `import`/`export`, and never the text `</script`.
- Archify's viewer defines the CSS variables the panels use (`--panel`, `--bg`, `--text`, …). A variable that does not exist (`--panel-bg` was one such guess) silently falls back to nothing and makes text invisible in one theme.

## The click

The button POSTs to `/analyze`. The request must come from the served page (the `Origin` header) and carry a token minted for this process; anything else is refused, so a page in another tab cannot start an analysis or pick paths. On the first accepted request the server starts `bin/analyze-run.mjs` as a child process. It passes the `analyzeRepository` options as JSON on stdin and reads back one JSON line: the receipt, or the structured diagnostics. Extract → graphs → evaluate → overlay run there, so a large repository does not block the server's event loop.

Each run writes to `<out>/analysis.next-<random>`. Only on success is it swapped in: the current `<out>/analysis` moves to `<out>/analysis.previous`, and the new directory becomes `<out>/analysis`. A failed run's directory is removed. The current `findings.json` is passed as `previous`, so every run carries a comparison with the one before. The response is the analysis page. Concurrent clicks share the one run; later clicks get the latest result back without running again.

## Re-analysis

A request with `X-Analysis-Refresh: 1` discards the cached result (unless a run is already in progress, which it joins) and starts a new run. The client exposes `window.__archifyReanalyze`; when it exists, the overview shows **Re-analyze**. On success the page reloads with `?analysis=open`, and the client clicks its start button, which fetches the new cached result. This re-mounts the layer from scratch instead of patching a running one; the query string is then removed. On failure the button re-enables and the error is shown under it, while the last good result stays on screen and on disk. A changed architecture IR is still refused with 409, as on the first click.

## Review: baseline and comparison

`lib/review.mjs` compares this run's findings with two things, both keyed by the stable finding id:

- **Baseline** (`--baseline`, `schemas/baseline.schema.json`, ids unique). Each finding is `open`, `accepted`, or `accepted-changed`. An entry that recorded a `sha256` whose value no longer matches the finding's `evidenceDigest` is `accepted-changed`. Entries whose finding is gone are `stale`.
- **Previous run** (`previous`). Findings are `new`, `evidence-changed`, or `unchanged`; previous findings that are gone are `notDetected` (`fixed` is kept as a deprecated alias with the same entries). `comparability(previous.analysis, current.analysis)` sets `comparable` (`true`, `false`, or `null` when a side has no `analysis` block) and `reasons[]` with codes `language-changed`, `analyzer-changed`, `adapter-changed`, `config-changed`, `rules-removed`, `rules-added`, `rules-changed`, `scope-changed`, `parse-errors`, `context-missing`. Each `notDetected` entry may carry `likelyCause`: `rule-not-run`, `parse-error`, `files-missing` (needs the current file list), or `possibly-renamed` with `candidates` (new findings of the same rule over the same files).

`findings.json` carries that `analysis` block (`evaluate/index.mjs`, `analysisContext`): analyzer name and version from `package.json`, `adapter` and `adapterRevision` (see [Extractor revisions](TECH-GUIDE.md#extractor-revisions)), `configDigest` (sha256 of the canonicalized merged config without `schema_version`), `ruleVersions` (rules that ran, suppressed ones left out; a rule exports `version` when its logic changes, default 1), and `coverage` (analyzed file count, excluded roles, files with parse errors). The block is optional in the schema so older findings stay valid.

`review.json` holds both. The overlay copies each finding's status onto the top-level findings list. The overview keeps accepted findings in its lists and counts them as `counts.accepted`, but excludes them from the severity counts, the verdict, and the priorities. Component indicators and diagram rings are computed from open findings only. An unreadable previous `findings.json` means no comparison, not a failure; an invalid baseline stops the run with `baseline/invalid`.

## Extractor revisions

See [TECH-GUIDE.md](TECH-GUIDE.md#extractor-revisions) — kept there because code comments point to it.

## The check gate

`bin/check.mjs` runs the same review without a diagram. The gate counts open findings at or above `--fail-on`; `accepted-changed` counts as open. With `--new-only`, only findings new since the comparison count; with no comparison available, every open finding counts as new. Exit codes are 0 (passed), 1 (gate failed), and 2 (diagnostic). `--update-baseline` writes `baselineFrom(findings)`: existing reasons are kept, new findings get `--reason`, and gone entries are dropped.

## Handing over to the layer

The page does not navigate to the analysis page. It parses the response, copies the three overlay blocks (`bauify-analysis`, `bauify-style`, `bauify-script`) into itself, removes its own start button — the overlay adds a **Code Analysis** toggle of its own to the toolbar — and clicks that toggle once. So the reader sees the same page, now with the layer on; the toggle then shows or hides it. A failure comes back as structured diagnostics ([TECH-GUIDE.md](TECH-GUIDE.md) §12) and is shown next to the button with the option to retry.

## Serve pitfalls

- The client script is injected as `client.toString()`, so it must be plain, self-contained, ES5-ish JavaScript: no imports, no references to module scope, no template literals with nested backticks.
- Appending a `<script>` element with `textContent` runs it; appending the overlay's script this way is what makes the layer come alive without a reload.
- `execFile` on Windows needs `process.execPath` plus the script path, never `archify` on `PATH`.


## AI tasks and evidence checks

`lib/task.mjs` builds a task (`schemas/ai-task.schema.json`) from `findings.json` and `raw-facts.json` of one run; mixing runs is refused (`task/snapshot-mismatch`). `locationsOf` turns each finding into line ranges: a complexity finding into the function's lines (with `focusLine` at the deepest block), an import cycle into the imports along its path, a boundary or module cycle into its evidence imports (one location per line, all targets listed), a hub into its files without lines. Each range gets `sha256` over its exact lines joined with `\n`; the excerpt is bounded (`EXCERPT`: full functions up to 60 lines, otherwise head, ±10 lines around the focus, and the last lines, with `omitted` ranges and `complete: false`). `scope.modify` is the files with cited lines, `scope.read` the rest of the files the finding was computed from. Facts are the finding messages, suggestions are the rule's `supportedFixes`, and preserve/acceptance come from per-rule templates; verification commands appear only when supplied. `taskId` hashes the sorted finding ids with their evidence digests. `renderTaskMarkdown` renders the same object; source sits in a fence longer than any backtick run it contains. `buildTaskPayloads` returns `{ [findingId]: { task, markdown } }` for a page without a server.

`lib/evidence.mjs` `verifyTask(task, root)` reads cited files only inside `root` (no absolute paths, `..`, or symlink escapes). A location is `valid` when its hash matches at the same lines or at another position in the file (`currentStartLine`), `changed` otherwise, `missing` when the file is gone, `unverifiable` without a captured hash. Per finding, the evidence digest is recomputed as `evaluate` computes it (function spans at their current position); a valid location with a changed digest makes the finding `changed`. The task roll-up is the worst of `missing > changed > unverifiable > valid`. A UTF-8 BOM is accepted with or without, since Python's decoder drops it.
