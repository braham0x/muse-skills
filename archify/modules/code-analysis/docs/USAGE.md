# Code Analysis Quick Start

Code Analysis examines one language adapter's captured source at a time and reports
static structure: cycles, coupling, complexity, configured boundaries and related
signals. A finding is static evidence, not a proven defect or runtime behaviour.
Verify current source before editing, and treat a zero as scoped to the checks that
ran — a rule that did not run is labelled unchecked. Detail that is not needed on
every run lives in the files under [Detail Files](#detail-files).

## Start the workbench

From the `archify/` package directory inside the Archify repository:

```sh
npm start -- "/path/to/project" --locale zh-CN
# equivalent: node bin/archify.mjs start "/path/to/project" [--ir architecture.json] [--locale zh-CN]
```

Open the printed URL and keep the terminal running; double-clicking a static HTML
file cannot start local code analysis. The legacy `code-analysis serve` command
remains supported. Output defaults to a system temporary directory; add
`--out out/my-project` for a persistent output directory.

Without `--ir`, analysis starts on page load: the left workbench presents priorities
and task-copy controls alongside the interactive whole-repository Atlas. Select a
finding to highlight its Atlas evidence; **Open source evidence** returns from Atlas
to the left reader. Narrow screens stack the workbench above Atlas.

To align an existing authored architecture diagram, add `--ir architecture.json`.
That mode delivers the original diagram first and analyzes only after
**Code Analysis** is clicked. Use **Atlas** / **Classic view** to switch views;
source mapping and IR validation are preserved. `--map overlay-map.json` gives an
explicit mapping between diagram components and code modules and requires `--ir`.

In either mode choose a priority or browse all findings, copy an AI task, and inspect
captured source excerpts. **Show full file** expands a snippet. The task labels its
evidence status. `--locale en|zh-CN` overrides the diagram locale; without an
override the IR locale is used, then English. Unrecognized IR locales fall back to
English.

After changing source code or the `--config` file, click **Re-analyze**: the
repository and config are read again without restarting, the page reloads, and the
overview shows what changed since the previous analysis (new, no longer detected,
and findings whose code changed). A finding no longer detected is not necessarily
fixed; if the config, rules that ran, or files that parsed changed, the comparison
is marked not directly comparable and says why (see [Comparing runs](#comparing-runs)).
A failed re-analysis keeps the last good result and shows the reason next to the
button. Only a changed architecture JSON needs a restart (see
[workbench details](USAGE-FIRST-LOOK-AND-ATLAS.md#workbench-details)).

Analysis reads the working tree, including uncommitted and untracked source files,
and is labelled **Working tree**; any base commit is context only and working-tree
results provide no commit-based source links. Source panels use text captured during
extraction; the raw facts retain that text and a snapshot digest so findings, graphs
and panels refer to the same extraction. Non-Git directories are supported. The
source panel marks captured changes against the base commit; markers stay tied
to the captured source, so re-analyze to see later edits.

## Languages and prerequisites

Select one adapter with `--language ts|py|java|go|rust|c|cpp`; `ts` covers both
JavaScript and TypeScript. Each run uses one adapter; the
[language reference](LANGUAGE-REFERENCE.md) has example commands and limits. A JS/TS
or Python tree that also holds `.java` files keeps its language unless its root has
a Maven/Gradle build file (see the [upgrade note](JAVA.md)). Choose explicitly for a
mixed-language root.

| Adapter | Required tools and source scope |
| --- | --- |
| `ts` | Node.js; the module's bundled TypeScript parser. |
| `py` | Node only; transplanted Pyright parser, Python 3.14 syntax by default. Set `python.targetVersion` to 3.8–3.14. |
| `java` | Node.js; the module's bundled `java-parser` dependency; no JDK or project build. |
| `go` | Go 1.18+ and a root `go.mod`; see [Go scope and tooling](GO.md). |
| `rust` | Cargo/rustc 1.71+, a root `Cargo.toml` and the locked helper dependencies; see [Rust scope and tooling](RUST.md). |
| `c`, `cpp` | An existing `compile_commands.json`, Python clang bindings and libclang; see [C/C++ scope and tooling](C_CPP.md). |

The Go and Rust adapters compile Archify's source helper, not the target project.
Rust's first use may fetch the helper's locked dependencies; cached dependencies are
required for `rust.offline`. These tools remain necessary when optional duplicate
detection is enabled.

For Java without a diagram:
`node bin/archify.mjs code-analysis check /path/to/java-repo --language java --out out/java`.
No JDK or project build is required; see
[Java support and limitations](JAVA.md) for conservative dependency resolution,
complexity measurements and syntax coverage.

## Agent entry and investigation

Code Analysis is independent of native diagrams, explainers and stories. Ordinary
diagram requests use `finalize` and deliver the diagram alone. For architecture
health, coupling, cycles, configured layers, large files, complexity or refactoring
orientation, prepare the standalone investigation directly:

```sh
node bin/archify.mjs code-analysis prepare /path/to/repo --out out/project-analysis --language ts --locale zh-CN
```

Use `--ir architecture.json` only for an existing relevant diagram or an explicit
request to align authored architecture boundaries. Do not author JSON merely to
unlock analysis. Each run handles one adapter and discloses other languages; select
the adapter from source counts. Tool prerequisites and first-run installs affect
preparation time, so report measured latency rather than a fixed speed promise.

`prepare` shares extraction, rules, tasks and atomic output rotation with `serve`,
then exits. The JSON receipt gives scoped counts, coverage, priority leads and `html`
(`out/project-analysis/analysis/repo.analysis.html`); `diagram` is null without IR,
otherwise it names the untouched delivered diagram. Open the HTML directly: the
workbench and Atlas are ready offline, with captured tasks, source excerpts, an
architecture brief and manual-copy fallbacks.

Under **Recheck after edits**, copy the saved start command and run it on the
generating machine. It preserves language, locale, config, baseline and optional
IR/map. Without IR, opening the printed URL starts analysis and compares with the
captured result; with IR, click Code Analysis. Later edits use **Re-analyze**. The
report never runs a command automatically. Tasks remain captured snapshots until
current source is verified.

Deliver the analysis HTML with one or two scoped conclusions; tasks may be given to
a coding AI or investigated in the current conversation. Users need not learn
command flags or supply a maintenance objective. Preserve a separately delivered
diagram if analysis fails, and disclose the coverage/tool gap.

The reader follows explicit `--locale`, then `meta.locale` (`zh-CN` Chinese, else
English); source text, symbols, rule IDs and task evidence keep their original
language. First-screen and priority-card behaviour is in
[USAGE-FIRST-LOOK-AND-ATLAS.md](USAGE-FIRST-LOOK-AND-ATLAS.md#reader-and-first-screen).

After edits, the comparison reports **no longer detected**, **new** and changed
evidence. Missing findings do not prove fixes. Configuration, grouping, model or
coverage changes make results non-comparable and show the reason. Verify source
changes and project tests before claiming an improvement.

## GitHub PR and offline commit review

An explicitly requested GitHub PR uses the same workbench:

```sh
node bin/archify.mjs code-analysis prepare /path/to/repo --pr https://github.com/OWNER/REPO/pull/42 --out out/pr-42 --locale zh-CN
node bin/archify.mjs start /path/to/repo --pr 42 --repository OWNER/REPO --out out/pr-42
```

`--scope` selects a repository-relative directory (default: the supplied local
subdirectory). PR mode captures the merge-base and head as immutable Git blobs and
runs the analyzer on both with one captured configuration and language adapter,
without changing the local checkout or index or executing repository code, hooks or
package scripts. Comparison stays against the merge-base; refreshing recaptures the
PR; failed runs preserve the last successful result.

Two local commits can be reviewed offline with exact IDs and no GitHub contact:

```sh
node bin/archify.mjs code-analysis prepare /path/to/repo \
  --base <40-character-base> --head <40-character-head> --language ts \
  --out out/pinned-review
```

Open `out/pinned-review/analysis/repo.analysis.html` directly. The base is compared
directly with head, so pass the merge-base yourself to match a GitHub PR comparison.
Changed-file lists, source panes, PR priorities and their bounds, rename and preview
limits, and the `.md` exports are in
[USAGE-PR-REVIEW.md](USAGE-PR-REVIEW.md).

## Review architecture drift between two commits

Use `drift` when a code change may invalidate an existing Architecture diagram. It
compares observed directed component pairs under the same authored IR and component
mapping, and says which relationship was already observed and which is newly
observed in the selected head:

```sh
node bin/archify.mjs code-analysis drift /path/to/local/repo \
  --base BASE_FULL_SHA --head HEAD_FULL_SHA --ir architecture.json \
  --map overlay-map.json --out /path/to/new-review-directory --json
```

Use two full local Git commit SHAs and a fresh output directory outside the source
repository. Output files, exit codes, verification of an undeclared relationship,
and the first version's JS/TS-only static scope are in
[USAGE-DRIFT.md](USAGE-DRIFT.md).

## First look at an unfamiliar repository

Run `check` without a diagram — or with `--ir architecture.json [--map overlay-map.json]`
to verify diagram-to-code component mapping and undeclared component-level imports:

```sh
node bin/archify.mjs code-analysis check /path/to/repo --language ts --out out/first-look --json
```

Archify auto-selects an adapter only when it is the sole eligible choice or leads
with at least 90% of eligible-matched files (Go/Rust also need their root manifest;
a C/C++ lead still needs a choice). When a choice is needed,
`extract/adapter-ambiguous` reports counts and flags; explicit `--language` wins.
Details in [USAGE-FIRST-LOOK-AND-ATLAS.md](USAGE-FIRST-LOOK-AND-ATLAS.md).

Start from the JSON receipt, not the full finding list: `investigation.leads` (the
three ranked priorities, each with a runnable `task` command),
`investigation.architecture` (module-graph orientation and structural signals),
`ruleCounts`, and `coverage` (parse failures and languages left out; coverage does
not change the finding gate). Field-by-field receipt semantics, hotspot ranking,
shell quoting, and the `diagram` mapping counts are in
[USAGE-FIRST-LOOK-AND-ATLAS.md](USAGE-FIRST-LOOK-AND-ATLAS.md).

For each lead you keep, run its `task` command to get source excerpts, facts,
suggestions, acceptance and evidence digests, then read the cited source before
changing code. A complexity warning says a function is harder to read and test, not
that it must be split, and a coupling signal may be an intentional design. If the
branching or dependency is inherent, record that and leave the code as it is.

## Rules at a glance

Full semantics and config examples are in [USAGE-RULES.md](USAGE-RULES.md).

- **Architecture boundaries** come only from `--config` `boundaries` (layers of
  globs, rules with `from` plus `disallow` or `allow`); the diagram is not a rule.
  Without `boundaries` the overview lists boundaries as not checked. An invalid block
  stops analysis with `config/boundaries-invalid`.
- **Entry points**: `coupling/internal-leak` reports other modules importing a
  module's internal files instead of its entry point — warning when entry files are
  declared in config, otherwise info. Java is not checked.
- **Function complexity**: cyclomatic complexity is 1 plus one per decision point.
  Info from complexity 15 or nesting 5, warning from complexity 25 or nesting 6;
  function length is context, never reported alone. Thresholds are configurable.
- **Concentration**: `coupling/concentration` reports reach (default share 0.5),
  size (0.4) or a file reaching 1500 lines. High reach alone in a module with no
  dependencies of its own is info — a shared kernel.

## Severity levels

Red `error` is a structural problem (a circular dependency) to fix; yellow
`warning` runs but is hard to maintain — review it, fix it, or accept it with a
reason; blue `info` is a signal to read and affects neither verdict nor CI. Red
means "structure that should be fixed", not "proven to fail at runtime". Cycle
grading by kind (module-scope, deferred/conditional, Java package/class, Rust) and
the colour table are in [USAGE-RULES.md](USAGE-RULES.md#severity-levels).

`check` fails on warnings by default; when it fails without `--baseline`, its
receipt includes the exact command to record today's findings. The rule-version
upgrading history is in the same file.

## Duplicate code (C6, optional)

All six source languages can use **jscpd 5.4.3** for `redundancy/duplicate-block`
warnings. Install the native executable separately, then enable it in the analysis
config (`"duplicates": { "enabled": true, ... }`). Nothing is downloaded or
installed by an analysis run, and when the block is absent, disabled, or the rule
is ignored, the executable is not probed or run. Settings, coverage recording,
finding identity and page presentation are in
[USAGE-DUPLICATES.md](USAGE-DUPLICATES.md).

## Accepting known findings (baseline)

```sh
node bin/archify.mjs code-analysis check "/path/to/project" --baseline analysis-baseline.json --update-baseline --reason "existing debt when analysis was adopted"
```

This writes every current finding to `analysis-baseline.json` with that reason.
Edit the reasons per entry and commit the file. Pass it with `--baseline` to the page
or to `check`.

Accepted findings stay listed with their reason but leave the verdict, priorities,
diagram colours and CI — except an accepted **error**, whose component stays red
(**accepted · still to fix**): the baseline records a decision to wait, not a
repair. If fingerprinted code changes, the finding returns as
**accepted · evidence changed**. Stale entries are listed as no longer found;
`--update-baseline` keeps reasons, adds new findings, drops stale entries.

## Terminal and CI: `code-analysis check`

`check` runs the same analysis without a diagram and exits with a pipeline status:

```sh
node bin/archify.mjs code-analysis check "/path/to/project" --baseline analysis-baseline.json --fail-on warning --out .analysis
```

Options: `--fail-on error|warning|info|never` (default `warning`), `--baseline`,
`--out`, `--compare`, `--new-only`, `--update-baseline [--reason]`, `--json` —
meanings in [USAGE-FIRST-LOOK-AND-ATLAS.md](USAGE-FIRST-LOOK-AND-ATLAS.md#terminal-and-ci-code-analysis-check).

Exit codes: `0` passed, `1` the gate failed, `2` the analysis could not run (the
diagnostic says why). A failing run without `--baseline` offers the command that
records today's findings in `analysis-baseline.json`, for a first run or after a
rule became stricter. If the baseline or drill-down
command contains control characters, the summary points to the exact command in the
`--json` receipt under `gate.adopt` or `investigation.drillDown`. The printed
summary lists failing findings as `path:line` with their ids, the comparison counts,
and stale baseline entries.

## Config files

`--config file.json` merges into `config/defaults.json`: objects merge at every
depth; arrays replace the default list whole (`include`, `exclude`, `ignore`, role
globs — copy the default `exclude` and append to add one); other values replace.
`"ignore": ["rule/code"]` suppresses rules. Absent input/config leaves rules such
as boundaries unchecked; a non-object config stops with `cli/config-invalid`.

## Atlas view

The Atlas draws the analyzed tree itself — module arcs, file ticks, dependency
curves, function complexity spikes — with **Map**/**Files** tabs; click a module or
finding to focus it. It adds no analysis and needs the run's raw facts. Navigation,
sector zoom and motion are in
[USAGE-FIRST-LOOK-AND-ATLAS.md](USAGE-FIRST-LOOK-AND-ATLAS.md#atlas-view).

## Comparing runs

A comparison lists new, **no longer detected**, and evidence-changed findings, with
`comparable` true, false with `reasons`, or null when context is missing. Only a
comparable run plus passing project checks supports saying a problem was fixed.
Recorded run context and `likelyCause` values are in
[USAGE-FIRST-LOOK-AND-ATLAS.md](USAGE-FIRST-LOOK-AND-ATLAS.md#comparing-runs).

## AI optimization tasks: `code-analysis task`

A task is a brief for a coding agent, built from one finding (or a few related ones):
facts, cited locations with captured excerpts, possible impact, suggested directions
kept apart from the facts, files to change and to read, what must stay unchanged,
when it is done, how to verify, and what is still to confirm. Business constraints
and test commands are never guessed; unless passed, they are listed as to confirm.

```sh
node bin/archify.mjs code-analysis task .analysis --finding COMP-bcd966585099 --root "/path/to/project" > task.md
node bin/archify.mjs code-analysis task --verify task.json --root "/path/to/project" --require-valid
```

With `--root`, evidence is marked **valid**, **changed**, **missing** or
**unverifiable**; without it the task is **captured** and unchecked. **Copy task
for AI** on the page prepares and copies the brief in one click. A task never
connects to an AI recipient, applies a patch, or runs project checks.

## Verify a previous task after edits

Download the task JSON before editing, make the change, run project checks
separately, then **Re-analyze** or `prepare` again with the same output directory.
Under **Verify a previous task**, select the JSON, optionally load a checks template
(`passed`/`failed`/`skipped`/`not-run`), and download the verification JSON; it
separates observed changes from reported checks and does not prove a fix. Headless
`verify-change` and source-question modes are in [USAGE-TASKS.md](USAGE-TASKS.md).

## Detail Files

All under `~/workspace/custom-skills/archify/modules/code-analysis/docs/`; open with
`muse.read` when the topic comes up.

- `USAGE-PR-REVIEW.md` — PR and offline two-commit review in full: captured blobs,
  change markers, changed-file browsing, bounded PR priorities, exports. Open for
  any PR or pinned base/head review.
- `USAGE-DRIFT.md` — drift in full: inputs, outputs, exit codes, verifying an
  undeclared relationship, scope and inconclusive cases. Open for `drift`/`verify-drift`.
- `USAGE-RULES.md` — boundaries, entry points, complexity measurement, severity
  tables and upgrading history, concentration. Open when configuring those rules.
- `USAGE-DUPLICATES.md` — C6/jscpd in full: enablement, defaults, scan scope,
  coverage, finding identity, presentation. Open for duplicate detection.
- `USAGE-TASKS.md` — task verification and AI tasks in full: evidence statuses,
  source/changed-file questions, page export, per-language limits. Open when
  exporting, verifying or investigating from a task.
- `USAGE-FIRST-LOOK-AND-ATLAS.md` — `check` receipt field by field, Atlas
  navigation/view, comparing runs, workbench and CI option details. Open when
  reading a receipt or judging whether a finding was fixed.
- `LANGUAGE-REFERENCE.md` — per-language commands and limits; `JAVA.md`, `GO.md`,
  `RUST.md`, `C_CPP.md` hold language-specific scope and tooling.
