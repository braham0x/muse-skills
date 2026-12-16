# Code Analysis: architecture drift between two commits

Detail for [USAGE.md](USAGE.md). Open when a code change may invalidate an existing Architecture diagram.

`drift` compares observed directed component pairs under the **same** authored IR
and component mapping. Unlike `check --ir`, it says which relationship was
already observed and which is newly observed in the selected head.

```sh
node bin/archify.mjs code-analysis drift /path/to/local/repo \
  --base BASE_FULL_SHA --head HEAD_FULL_SHA --ir architecture.json \
  --map overlay-map.json --out /path/to/new-review-directory --json
```

Use two full local Git commit SHAs and a fresh output directory outside the
source repository (with an existing parent). `--map` is optional and uses the
same component-to-module mapping as `check --ir`. `--config` supplies one
Code Analysis configuration for both pins. Use `--locale en` or
`--locale zh-CN` to choose the review language. An authored IR with repository
evidence must pin either compared commit and pass the ordinary Architecture
delivery checks.

Open `architecture-drift.html` offline and choose **Architecture drift**.
Select a relationship to see its direction on the diagram and its evidence in
the side panel. Source buttons open the captured import line and identify the
exact commit; the panel never reads the current working tree. **Download .md**
saves the selected relationship, both pins, source paths and line numbers, and
coverage limits, without copying the source text. `architecture-drift.json`
contains the same comparison used by the page. `--json` also prints it to
stdout. Exit 0 means the comparison was produced, even when it reports an
undeclared relationship or inconclusive evidence. Errors exit 2 with
structured diagnostics. Existing `check` gates and ordinary render output
are unchanged.

For a newly observed undeclared relationship, download its Markdown and
**Download verification task .json**. Keep the original report JSON alongside
the task. After the prospective change is committed, run `drift` again using
the first report's head as the new base and the same IR, mapping and config.
Pass `--from-report original/architecture-drift.json` to check the starting
commit, IR, mapping and configuration against that report. This also lets
you reuse an IR that pins the original base revision.

```sh
node bin/archify.mjs code-analysis verify-drift original/architecture-drift.json \
  --task DRIFT-<id>.json --after follow-up/architecture-drift.json
```

The verification receipt reports `not-observed-at-head`, `still-observed`, or
`inconclusive` for that pair. If the starting observation cannot be reproduced
or the relevant source does not parse, the outcome is inconclusive. The task
is tied to the original report bytes. Save those bytes without reformatting.
The verifier accepts saved drift reports up to 32 MiB each.
Add `--checks-template` to generate a template, and then pass the completed
template with `--checks <checks.json>` to record project checks. The command
records these results as reported, without running or verifying the checks.

The first version covers resolved module-scope static JS/TS imports, exports
and requires, excluding type-only, conditional and deferred references. It
uses committed files only. It does not check out refs, run project scripts,
load local dependency configuration outside the capture, or fetch missing
objects. Symlinks and submodules are omitted and disclosed. A link change,
conflicting ownership, missing component coverage, affected parse errors, or a
change in resolution inputs can make a relationship inconclusive. A new
import site on an existing pair is still an existing relationship. Unmapped
and unresolved source is outside the report; even a report with no added
relationship does not establish full-coverage alignment or runtime behavior.
