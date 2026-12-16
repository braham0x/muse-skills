# Code Analysis: first look, Atlas, comparing runs and workbench detail

Detail for [USAGE.md](USAGE.md). Open for the full `check` receipt, reader and Atlas
behaviour, run-comparison semantics, workbench restart/source-panel rules, or the
`check` option table.

## First look at an unfamiliar repository

Run `check` without a diagram (or pass `--ir architecture.json [--map overlay-map.json]` to verify diagram-to-code component mapping and undeclared component-level imports alongside the headless check) and write the artifacts to a directory:

```sh
node bin/archify.mjs code-analysis check /path/to/repo --language ts --out out/first-look --json
```

Archify selects an adapter automatically when it is the only eligible choice. In a mixed tree, the leading adapter must account for at least 90% of files matched by eligible adapters. Go or Rust also needs a regular `go.mod` or `Cargo.toml`, respectively, at the analysis root. A C or C++ lead still requires a choice because source counts cannot tell which files have unique compilation commands. The [Java detection rules](JAVA.md) still apply, and the C++ adapter also covers C when both match.

When Archify needs a choice, `extract/adapter-ambiguous` reports the source counts and corresponding `--language` flags. An explicit `--language` takes precedence. Each run reports the other languages and their file counts in `coverage.otherLanguages`.

Start from the JSON receipt, not the full finding list:

- `investigation.leads` repeats the three ranked `priorities` with `message`, `where` (`path:line`), `symbol`, `impact`, and a runnable `task` command. The text output prints the same list under **Start here**.
- `investigation.architecture` provides deterministic module-graph orientation (`modules`, `edges`, `hotspots`, `strongestEdges`) plus up to five open `structuralSignals` (`coupling/*` and `architecture/*`) that sit outside `leads`, each with its own runnable `task` command so function-complexity warnings never hide architectural signals. Connected hotspots sort by `loc * (1 + log2(1 + fanIn))`, then fan-in, fan-out and ID. Each includes `readingWeight`, and `hotspotRanking` states the rule. This balances size with incoming dependencies; it is a reading order, not inferred business importance or a reason to refactor.
- `investigation.shell` identifies the command syntax: `cmd.exe` on Windows and `POSIX sh` elsewhere. Copy the command into that shell. Spaces and apostrophes are preserved; Windows paths with `%` or `!` use a Node argv launcher to avoid environment-variable expansion. The `drillDown` template quotes `<id>`; replace it with a finding ID.
- `diagram` (when `--ir` is supplied) reports `mappedComponents`, `emptyComponents`, `unmappedModules`, `ambiguousModules`, `offDiagramFindings`, and `undeclaredEdges` (uniquely attributed cross-component code imports absent from `ir.connections`). Directory `sources` use captured file ownership, including Go package paths, Rust crates and configured groups; `.` selects the analyzed root. More specific directories take precedence for their files. A file anchor or explicit `--map` associates the whole folded module with a component. If several components claim the same module, their import attribution remains unresolved and `ambiguousModules` names them. Those imports retain their module-level evidence and are omitted from `undeclaredEdges`. Inspect both unmapped and ambiguous modules before judging alignment. Without `--ir`, `counts.offDiagram` is `null`.

- `components[].sources` is an array of one to three objects, such as
  `[{"path":"src/cli"}]`; a string array is a schema error with a repair diagnostic.
  `check --ir` validates this shared shape while accepting an otherwise partial
  architecture IR. Full `start`/`deliver` additionally require a renderable IR and,
  when sources are present, pinned `meta.repository` and its matching Git checkout.
  A directory reference verifies that tree at the pinned revision and links to the
  directory; it has no `line`/`end_line` and does not prove its descendants were
  inspected. A leading `./` and one trailing `/` are normalized; `.` denotes the
  repository root for pinned evidence. Mapping uses paths relative to the analysis
  root (or repository-relative paths with that root prefix); a pinned source always
  names a path relative to the Git top level. Use a concrete file with line numbers
  when the claim needs source-level evidence.
- `ruleCounts` shows how findings divide by rule, so a dominant rule is visible before reading every finding.
- `coverage` lists parse failures and languages left out. When there are parse failures or role exclusions, `analyzedFiles` counts successfully parsed files in the graph and rule scope. The top-level `files` count can include failed files retained by an extractor for source navigation or partial facts. Role exclusions also report `excludedByRole` and `excludedRoleCounts`. Coverage does not change the finding gate.

For each lead you keep, run its `task` command (or `archify code-analysis task out/first-look --finding <id> --root /path/to/repo --format json`) to get source excerpts, facts, suggestions, acceptance and evidence digests. Then read the cited source before changing code. A finding is static evidence, not a proven defect: a complexity warning says the function is harder to read and test, not that it must be split, and a coupling signal may be an intentional design. If the branching or dependency is inherent, record that and leave the code as it is.

## Reader and first screen

The reader follows explicit `--locale`, then `meta.locale`: `zh-CN` uses Chinese,
`en` and unrecognized locales use English. Source text, symbol names, rule
identifiers, imported diagnostics and exported task evidence retain their original
language. The first screen summarizes error-level diagnostics, file cycles, module
dependency loops and configured layer rules. Information-level signals remain
available through finding filters. Select a priority card title to see its
measurements and source location in the finding. The copy icon copies the AI task
without opening the finding; a check mark confirms success briefly without adding a
status message. **Copy architecture brief** shares the bounded hotspot and structural
orientation with the headless receipt; its order is not inferred business importance.

## Atlas reader navigation

Atlas shows the relationship map and the four labelled repository totals in the right sidebar. **Map** and **Files** are short tabs. Map stays selected by default. Files replaces the map with a searchable captured-file list; it does not add a third column or a lower scrolling region. Hover a tab for its explanation, or use Left/Right and Home/End while a tab is focused. Choosing a file replaces the current finding and highlights its owner module when you return to Map; choosing a module/finding or clearing the selection replaces the file. The right panel previews and downloads its path, module and captured function names/lines as Markdown. This is navigation context from the saved analysis, without source content or complete diagnostic/task evidence; use a finding's source evidence and task actions for those. No fresh source or external-tool verification is implied. The complexity distribution, the scrollable module list, the dependency records and the legend are visible without expanding anything. Selecting a module smoothly expands its outer arc and dims unrelated modules; inspecting a function retains the selected module. When you leave a finding in the standalone report, Atlas restores the previous selection, zoom, tab and search. Use **Hide analysis** to free space for the star map and the left-edge grip to bring the reader back.

## Atlas view

The Classic view reads the result against your architecture diagram and opens source evidence. The Atlas draws the analyzed tree itself, so the shape of the problems is visible at once:

- each **module** is an arc around the circle; a thicker arc is a reported hub;
- each **file** is a tick inside its module's arc;
- each **dependency** between two analyzed files is a curve, coloured by the importing module and bundled through both modules, so heavy coupling shows as a thick strand;
- each measured **function** is a spike outside its file, longer for higher cyclomatic complexity; a reported function carries a dot in its severity colour.

Hover for names and numbers. Click a module arc (or a module in the side panel) to focus it: its own dependencies stay coloured, other modules' dependencies on it are drawn in a neutral colour, and the rest fades. A mark inside the rim shows each of its files that other modules import (longer for more importing modules), and the side panel says how many of its files are imported from outside and by how many modules: the module's public surface as the code actually uses it. Click a dotted spike or a finding in the side panel to draw that finding over everything else: a cycle's path, a module cycle's modules, a boundary's crossing imports, the imports reaching inside a module (its arc thickens and its entry files, if any, are ringed), or a function and its file's dependencies. **Open evidence in Classic view** shows the same finding with its source excerpt and AI task.

Motion is used only to show change: the picture grows out from the centre when the Atlas opens, a new focus or finding cross-fades in, and a light travels around a selected import cycle in the direction of its imports. With your system's reduced-motion setting on, everything is drawn at once and stays still.

The Atlas adds no analysis: it draws the raw facts, module graph and findings of the same run. Dependency records that could not be resolved draw no curve; the side panel states how many there are, so a missing curve is not proof that there is no dependency. Test and generated files are left out, as in the module graph. The Atlas needs the raw facts of the run and is not offered without them.

Selecting a module redistributes angular space within the circle: the selected
sector expands while surrounding sectors shrink and move around it. The radius
stays fixed, and sectors remain separate. The wheel adjusts this distribution.
Click the selected arc again, click blank space, use **Clear selection**,
or press **Esc** to return to the overview. **Disable sector zoom** retains the
current selection and dependency highlighting. Function tips and bodies use the
same transformed positions for clicking, and findings reuse the existing source
selection and Classic evidence view. Cross-module findings return to the overview.

## Comparing runs

Every `findings.json` records what the result depends on besides the code: the analyzer version, the extractor (its parser or runtime version and the revision of its own logic), a digest of the effective config, the rules that ran, the excluded file roles and the files that failed to parse. Go runs also record `analysis.goBuildScope`: effective GOOS/GOARCH, explicit/release/tool tags, tests and cgo selection, including environment and host defaults. A comparison (Re-analyze, or `check --compare`/`--out`) lists findings that are new, **no longer detected**, and whose evidence changed, and adds:

- `comparable`: `true` when both runs measured the same way, `false` with `reasons` (config, rules, analyzer version, extractor, Go build scope, scope or parse errors changed), `null` when required context is missing, including historical Go results without build scope, unless another known difference establishes non-comparability;
- per finding no longer detected, a `likelyCause` when one is visible: `rule-not-run`, `files-missing` (deleted, renamed or excluded), `parse-error`, or `possibly-renamed` with the new finding ids that cover the same files.

Only a comparable run in which the finding is no longer detected, together with passing project checks, supports saying a problem was fixed. `review.json` keeps `fixed` as an alias of `notDetected` for existing readers.

## Workbench details

Only a changed architecture JSON needs a restart: if it changes or becomes
unavailable after startup, the request is rejected and the page asks you to
regenerate the diagram. Restart with the updated JSON and open the new URL. The
server never rewrites your input JSON or combines a new architecture with the
previous diagram.

The source panel marks captured changes against the base commit — green gutters for
added lines, amber for modified lines, red deletion markers between lines, staged
and unstaged included, files absent from the base labelled **New file**. Markers
stay tied to the captured source, so re-analyze to see later edits. Without a
readable Git base the panel reports markers unavailable rather than treating every
line as new.

## Terminal and CI: `code-analysis check`

| Option | Meaning |
| --- | --- |
| `--fail-on error\|warning\|info\|never` | Fail when an open finding reaches this level (default `warning`). |
| `--baseline file` | Accepted findings do not fail the run unless their code changed. |
| `--out dir` | Write `raw-facts`, `module-graph`, `findings`, `review` and `overview` JSON. The previous `findings.json` in that directory is compared with automatically. |
| `--compare findings.json` | Compare with a specific earlier run instead. |
| `--new-only` | Fail only on findings new since the comparison, for gating pull requests. Without a previous run, every open finding counts as new, so a missing comparison artifact cannot pass the gate. |
| `--update-baseline [--reason text]` | Write the baseline instead of checking. |
| `--json` | Print a machine-readable receipt instead of the summary. |
