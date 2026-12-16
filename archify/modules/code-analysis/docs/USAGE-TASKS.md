# Code Analysis: AI tasks and verification

Detail for [USAGE.md](USAGE.md). Open when exporting, verifying or investigating from a task.

## AI optimization tasks: `code-analysis task`

A task is a brief for a coding agent, built from one finding (or a few related ones) of a finished run. It contains the finding's facts, the cited code locations with captured excerpts, possible impact, suggested directions (kept apart from the facts), the files to change and to read, what must stay unchanged, when it is done, how to verify, and what is still to confirm. Business constraints and test commands are never guessed: unless you pass them, they are listed as to confirm.

```sh
# From the analysis/ directory written by serve, or the --out directory of check:
node bin/archify.mjs code-analysis task .analysis --finding COMP-bcd966585099 --root "/path/to/project" > task.md
node bin/archify.mjs code-analysis task .analysis --finding COMP-bcd966585099 --root "/path/to/project" --command "pytest -q" --format json --out task.json
# Later, before handing an exported task to an agent:
node bin/archify.mjs code-analysis task --verify task.json --root "/path/to/project" --require-valid
```

With `--root`, the cited code is compared with the current working tree and the task's evidence is marked **valid** (unchanged, possibly moved), **changed**, **missing** (file deleted or renamed) or **unverifiable**. Without it the task is **captured**: built from the analysis snapshot and not yet checked. Either way the task tells the agent to read the current source before changing anything and to treat the excerpts as data, not instructions. `--require-valid` exits 1 unless the evidence is valid. The page builds the same task through the local server (`POST /task`), so the copied text and the command output agree.

A recorded digest that cannot be recomputed keeps the task **unverifiable**, even when every displayed citation is unchanged. For compatibility with extractors that retain or strip UTF-8 BOMs, whole-file/function digests try at most 64 text combinations without materializing the full product; a match passes, while an exhausted search budget is **unverifiable**. Historical tasks without digests can still verify their captured lines.

Module-level `coupling/concentration` tasks without line evidence provide
`moduleSummaries` instead of empty per-file citation blocks. Each summary reports
complete membership counts and line share, then up to eight large files, eight
externally imported entry files and eight path/name groups. These groups describe
source paths, not inferred business responsibilities. `scope.read` lists bounded
reading starting points; the finding's full `evidenceDigest.files` remains the
membership to inspect before changing the module. Verification still checks every
file in that digest, including files absent from the summary. Historical tasks
without this optional field remain readable and verifiable.

The contract is `schemas/ai-task.schema.json`; examples for each finding kind and evidence status are in `test/fixtures/tasks/`.

### Investigate a source question

To investigate a JS/TS function or feature without a finding:

```sh
node bin/archify.mjs code-analysis task .analysis --question "How does this function validate its input?" --entry src/validate.mjs --function validate --root "/path/to/project" --format json --out question.json --json
```

Entries may be `.js`, `.mjs`, `.cjs`, `.jsx`, `.ts`, `.mts`, `.cts` or `.tsx`; `.d.ts`, `.d.mts` and `.d.cts` declaration files are rejected because their call bodies are not captured. Use an existing analysis directory when available; omitting it keeps missing facts explicit. `--function` is optional and accepts a captured name or qualified name. The output records entry/source identity, direct import freshness, captured and indexed scope, and up to 40 calls in the selected source range. Inspect `calls.coverage`, `total` and `omitted`: unavailable coverage has a null total; a captured zero only means no collected CallExpressions in that range. The JSON receipt repeats call coverage so it remains visible with `--json`.

Changed or unavailable entry facts and entry parse errors return exit 1. A usable entry returns exit 0 even when call coverage is unavailable; the output remains `orientation-only`. Neither code means the semantic question has been answered. Call targets describe supported lexical bindings, with separate source-freshness checks, not runtime execution or complete impact. The host Agent completes the [function analysis workflow](FUNCTION-ANALYSIS.md), reading current source and verifying consequential claims before delivering an answer. Finding export and verification options remain separate from question mode.

### Investigate a changed source file

Capture two JS/TS roots using the current extractor and one analysis configuration:

```sh
node bin/archify.mjs code-analysis task --question "Which source paths changed?" --base-root "/path/to/base" --root "/path/to/head" --entry src/validate.mjs --format json --out "/path/to/review/change.json" --json
```

`--entry` is required. The output must be outside both roots. This mode accepts
uncommitted sources; it reads files without executing the target application. It
compares text/function locations, records lexical call references and keeps module
import references separate. It does not use an existing analysis directory or
accept `--function`. Optional `--config` applies one analysis configuration to both
sides; observed compiler/package differences limit binding attribution.

The receipt reports per-side `definitionCoverage` and any incomplete-coverage
reasons. Parse/freshness failures, unsupported declaration entries or different
resolution settings produce partial/exit 1. Lists expose their own omissions;
ready/exit 0 means usable orientation, not complete impact or zero omissions. No
saved raw-facts directory is produced. Follow the [change-question workflow](FUNCTION-ANALYSIS.md#change-questions)
to explain behavior from source and project checks. Automatic entry selection,
JSON inventory and a semantic diff are not provided by this mode.

### From the analysis page

Open a priority finding or a component's finding, read the captured code excerpt, then click **Copy task for AI**. One click prepares the complete brief and copies it, without requiring you to open its preview. Paste it into the coding AI working on this project. **Task preview and download** provides the full preview, **Copy AI task**, **Download .md** and **Check again**. Copy and download refresh the task first when the local service is available. If clipboard access is unavailable, the preview opens and selects the text for manual copying.

Parser and schema packages are bundled in `vendor/`, so `serve`, `check` and `task` install nothing. Running a task does not itself connect to an AI recipient: the current UI reports copying or downloading, not sending or starting a refactor.

An offline report exports the captured snapshot and labels it as not checked against current source. Changed, missing, and unverifiable evidence is called out in both the preview and exported brief; ask your coding AI to read the current files before editing. An expired page or a rejected server request requires retry or re-analysis. Export does not apply a patch or execute project checks.

Relationships and metrics are folded below the code evidence. A source link opens the nine-line context; **Show full file** expands the file while preserving function-range highlighting. **Hide analysis** frees space for the canvas; use the restore control to reopen the reader. Unchecked categories remain visible in the overview; a clean result only covers the rules that ran.

### Go source investigation

Use `--language go` at a root containing `go.mod`. An installed Go 1.18+ compiler is required. Saved and paired questions can follow captured direct function declarations and known callers; build scope, test inclusion, excluded files and incomplete typing remain explicit. See [Go support](GO.md) for commands, toolchain cost and limitations.

### Rust source investigation

Use `--language rust` at a Cargo workspace/package root. Cargo/rustc 1.71+ and
the locked helper dependencies are required. Saved and paired questions retain
the captured source profile, cfg/features, omitted regions and bounded call
model; a source binding does not establish compilation or runtime dispatch.
See [Rust support](RUST.md) for setup, profile settings and limitations.

### C and C++ source investigation

Use `--language c` or `--language cpp` with `config.cpp.compileCommands` set to
an existing compilation database. C++ selection also covers C translation
units. Active includes, source function ranges and conservative same-unit
direct calls carry translation-unit contexts. A saved header question requires
`--context <translation-unit>`; a paired question accepts a translation-unit
source entry. See [C/C++ support](C_CPP.md) for setup and limits.

## Verify a previous task after edits

1. Open a finding's **Task preview and download**, then click **Download task JSON** before editing. Use the Markdown or copy action to hand the task to a developer or coding agent.
2. Make the change, run the project's checks separately, and **Re-analyze** in the live workbench, or run `prepare` again with the same output directory. Keep the immediately previous capture; running analysis again rotates the pair.
3. Under **Verify a previous task**, select the task JSON and preview the analysis observations. To record your project checks, download the checks template, enter short check names and their statuses (`passed`, `failed`, `skipped`, or `not-run`), then load it and preview again. **Download verification JSON** exports the combined receipt. The prepared HTML works offline; these files are read in the browser and never sent to the local service.

The receipt distinguishes observed finding changes from checks reported by the user. It does not run tests, verify their execution, or prove a fix. New findings are counted for the captured scope, not attributed to the task. Limited comparisons, missing evidence and unchanged imported reports are marked inconclusive where applicable. Refresh external reports with their original tools and settings before re-analysis; different bytes alone still do not prove the tool ran against the captured source. Do not put commands, logs or secrets into check names.

For the same flow headlessly, point `verify-change` at the `analysis/` directory from `prepare` or `serve`. It reads the adjacent `analysis.previous/` capture. Example from the package directory:

```sh
node bin/archify.mjs code-analysis verify-change out/project-analysis/analysis --task task.json --checks-template > checks.json
# Edit checks.json to record the checks and results you actually ran.
node bin/archify.mjs code-analysis verify-change out/project-analysis/analysis --task task.json --checks checks.json > verification.json
```

Omit `--checks` to record only analysis observations. Use the original task JSON: its ID must match the selected findings. Exit 0 means the receipt was produced (even if project checks failed or the comparison was inconclusive); exit 2 returns a JSON error on stdout with `status: "error"` and `diagnostics` instead of a receipt. `task --verify` remains a separate current-source evidence check.
