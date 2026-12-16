# Code Analysis: PR and offline commit review

Detail for [USAGE.md](USAGE.md). Open when reviewing a GitHub PR or two pinned local commits.

## GitHub PR review

An explicitly requested GitHub PR uses the same workbench:

```sh
node bin/archify.mjs code-analysis prepare /path/to/repo --pr https://github.com/OWNER/REPO/pull/42 --out out/pr-42 --locale zh-CN
node bin/archify.mjs start /path/to/repo --pr 42 --repository OWNER/REPO --out out/pr-42
```

`--scope` selects a repository-relative directory (default: the supplied local subdirectory). PR mode captures the merge-base and head as immutable Git blobs and runs the existing analyzer on both with one captured configuration and language adapter. `--language` and `--locale` retain their normal meanings. The local checkout and index are not changed; repository code, hooks and package scripts are not executed.

The native workbench shows head findings, source evidence, review decisions and AI tasks. Its comparison stays against the PR merge-base; refreshing recaptures the requested PR. Failed runs preserve the last successful result. Atlas keeps before/after counts and the complexity distribution visible. Green `+` and amber `◇` mark added and changed captured objects; red dashed curves mark removed dependencies whose endpoints remain in head. Removed objects stay in the change list and open base source through the shared source pane. Source-side buttons switch between captured base and head text. Ambiguous function names are not paired. Source changes do not establish changed runtime behavior or a confirmed defect; an existing head finding is not automatically introduced by the PR. External reports retain the original binding, coverage and comparison limits; this workflow does not run an AI reviewer.

Capture snapshots remain under the chosen output directory so live tasks and review decisions can verify the pinned head even if the local checkout changes. Review acceptance uses the configured baseline and existing service authorization. Offline tasks stay labeled as captured evidence; verify the intended checkout and source revision before editing.

In a PR report, Atlas **Files** opens the captured changed-file list. Select
**All captured files** to browse the repository listing. Search matches both
paths of a rename. Select a changed file to open its merge-base or PR-head
source at the exact saved commit. A source control is disabled when its side
was absent or its contents were outside capture. **Download .md** records the
repository, both commits and the selected file's repository-relative paths
and availability, without source text.

PR priorities use a bounded impact layer over the saved facts and graph, not the whole head's existing hotspots. It compares changed dependency edges and module fan-in/out, reads exact definition fingerprints only in changed source files, and reuses the existing incoming-reference reader to locate direct callers/importers, including unchanged source files. A same-metric body change remains a reading signal; position-only movement does not become an impact. Existing constraints appear only as context attached to a changed dependency or coupling witness. Rule-report evidence updates alone are not promoted to increased risk.

This layer performs no new extraction or repository traversal. Reading is bounded to 32 changed files, 4 MiB of paired source, 80 changed definitions and 160 result records; each reference preview is bounded. Unsupported models, parse errors, excluded roles and exhausted budgets remain explicit unknowns. This is direct static orientation, not runtime tracing, behavior equivalence or complete transitive impact. Full head findings remain separately available as background. The PR brief copies change evidence and its coverage rather than unrelated whole-head recommendations.

In PR mode, short file/function addition and removal counts follow the original module labels, with detailed counts available on hover. Change badges (+/−/◇) open the captured source; grey dashed spikes show merge-base complexity alongside the current spikes. Removed functions can be marked against a surviving file; deleted files/modules remain in the change list. These annotations do not appear in ordinary repository analysis. A same-metric source edit can have a change badge without implying increased complexity or changed behavior.

## Offline review of two local commits

Use exact Git commit IDs to generate a self-contained review without contacting GitHub:

```sh
node bin/archify.mjs code-analysis prepare /path/to/repo \
  --base <40-character-base> --head <40-character-head> --language ts \
  --out out/pinned-review
```

Provision the Code Analysis dependencies and language tools beforehand. Git objects
needed by the selected scope must be available locally. Missing commit or tree
objects produce a diagnostic, and a failed run keeps the last good report.
The reader compares the selected base directly with head. To match GitHub's PR
comparison, resolve and pass its merge-base yourself. A dirty checkout, Git
branch moves and untracked files do not change the selected commits or evidence.
For a large repository, use `--scope <repo-directory>` to select a subtree.
Git uses 50% similarity to detect renames; moves across the scope boundary
appear as additions or removals, and Git may skip expensive similarity searches
when more than 1000 unmatched paths remain.

Open `out/pinned-review/analysis/repo.analysis.html` directly in a browser.
**Review commits** shows the full Git identities. **Files** in Atlas lists
changed files, and a rename links both saved paths. Source buttons are available
for captured text. Changed files outside the analysis selection may still have
a preview if they are regular UTF-8 files (up to 128 KiB per file and 4 MiB
per side for supplemental previews). These previews do not expand analysis coverage. **Architecture assessment**
links observed dependency changes to source. For JS/TS, add an existing
`--ir architecture.json` and optional `--map overlay-map.json` to compare
authored component relations using the same static analysis as `drift`.
Select a relation to highlight its components or open its import evidence.
Uncertain ownership, resolution and parsing remain visible in the relation.

**Download review .md** exports both commits, changed paths, recorded
dependency changes, source coordinates and coverage. The export omits source
text. The HTML includes captured source excerpts and tasks. Share it with
people who may read that source. You can also use the same pinned options with
`archify start` or `code-analysis serve`.
