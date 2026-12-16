# Code Analysis: duplicate code (C6, optional)

Detail for [USAGE.md](USAGE.md). Open when enabling or interpreting jscpd duplicate detection.

All six source languages can use **jscpd 5.4.3** to report token duplicates as
`redundancy/duplicate-block` warnings. Install the native executable separately
using [jscpd's distribution instructions](https://github.com/kucherenko/jscpd/blob/b82d84186389590fed0813d005391f3b8147dcfa/README.md#quick-start),
then enable it in the existing analysis config:

```json
{
  "duplicates": {
    "enabled": true,
    "executable": "/absolute/path/to/jscpd",
    "minTokens": 50,
    "minLines": 5,
    "identifiers": "exact",
    "timeoutMs": 30000,
    "maxFileBytes": 1000000
  }
}
```

Run from the `archify/` package directory:

```sh
node bin/archify.mjs code-analysis check /path/to/project --language ts --config analysis.config.json --out out/analysis --json
```

Use the same `duplicates` configuration with `--language py`, `java`, `go` or
`rust`. Each invocation checks the selected adapter's captured source scope;
it does not combine all languages in a mixed repository or expand Go/Rust
build/profile coverage.

C6 compares the raw text of those selected files. In Rust, text inside an
inactive `cfg` region or an opaque macro can still match. Duplicate coverage
describes scanned files; it does not establish runtime reachability or coverage
of every build profile.

These are the defaults when `enabled` is true. `executable` defaults to `jscpd`
on PATH; a relative path containing a directory separator is resolved from the
caller's working directory. On Windows select the native `.exe`, not an npm
`.cmd` launcher. No detector is downloaded or installed by an analysis run.
When the block is absent, `enabled` is false, or `ignore` includes
`redundancy/duplicate-block`, the optional executable is not probed or run.
The selected language's extraction prerequisites (see [USAGE.md](USAGE.md#languages-and-prerequisites)) still apply. C6 adds
the jscpd executable to that setup; it does not replace the language adapter.

The mode is `weak`: whitespace and comments are ignored, while identifiers and
literals remain significant. Set `identifiers` to `consistent` to also consider
consistent renaming; this is a different matching policy, not a more accurate
default. Python docstrings and TypeScript declarations can still be repeated
tokens. Review their purpose before deciding to change code. These thresholds
have been sampled on real source but are not a universal maintenance threshold.

The detector scans a temporary UTF-8 copy of the already captured source,
following the selected language and module file roles. Test/generated roles
follow `modules.excludeRoles`; conventional `vendor`, `vendored`, `third_party`
and `third-party` directories are omitted. Parse failures, unsupported formats
and files above `maxFileBytes` are also recorded as omissions. The temporary
tree is removed after the invocation; the target project's code is not executed.

`findings.json` records engine/version, effective settings and selected/analyzed/
omitted paths under `analysis.duplicates`; `check --json` includes the same data
under `duplicates`. Native reports also omit files below their token/line limits;
when the report does not state an individual reason, it stays
`not-reported-by-engine`. An incomplete or empty scan is visible even with zero
findings: the CLI summary warns, `overview.json` records `coverage.duplicates`
(analyzed/selected/omitted counts and `complete`), and the page marks Coverage as
incomplete with `Duplicate code: x/y files analyzed · incomplete`. Comparisons involving incomplete coverage, a changed scan scope,
settings or engine are marked not directly comparable. Missing tools, wrong
versions, timeouts and invalid reports fail the analysis with exit 2; they do not
become clean results, even with `--fail-on never`.

Each finding retains one **native pair** and both locations, including duplicates
within one file. It does not infer every pair in a larger group. Coordinates are
converted from jscpd's UTF-8 byte offsets to UTF-16 source offsets and one-based
columns. IDs distinguish content, file, enclosing symbol and repeated occurrence;
leading lines and unrelated findings do not change them, but changing clone
content or the number of identical occurrences can produce new IDs.

The existing `task` command exports both sides and their allowed files. Evidence
hashes cover the complete cited lines, including context beside a partial-line
match. Both sides are checked independently; unique unchanged ranges can move,
while ambiguous moves or a changed number of identical copies invalidate the
old evidence. The original line-level evidence formats remain supported.
In the page, **Duplicate code** shows both file paths and complete short matched
ranges. Theme-coloured highlighting and an underline follow the recorded columns; text
beside a partial-line match stays unmarked. The mark denotes the detector's token
range, whose whitespace or comments may differ under `weak` mode. Long ranges
show bounded beginning/end excerpts with an explicit omission count. Open either
file to inspect its complete source; the exact marks survive full-file expansion
and returning to the finding. Older results without columns show a notice and
leave the source unmarked. The two locations are stacked in the existing reader.
