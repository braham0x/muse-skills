# Code Analysis technical guide: what is behind the code

Pipeline order: runtime, contracts, extract → graphs → evaluate → overlay,
the `serve` click, tests, cross-platform. Detail: [Detail Files](#detail-files).

Archify's integrated code analysis, imported from Bauify (the `bauify-*`
overlay ids remain). Language contracts: [Java](JAVA.md) (Node parsing, each
file's CST reduced immediately), [Python](PYTHON.md), [Go](GO.md),
[Rust](RUST.md), [C/C++](C_CPP.md). This guide covers the shared pipeline plus
TS/Python/Java specifics not in those files.

## 1. Runtime: Node.js and ES modules

Node.js (≥18), `.mjs` ES modules (`import`/`export`, not CommonJS);
`"type": "module"` makes the package ESM — matching Archify, and a static
`import` is the analysable dependency this module relies on in other code.

Where it bites:

- Relative imports **must include the extension**: `'./files.mjs'`, not
  `'./files'`. Node built-ins take the `node:` prefix (`node:path`).
- No `__dirname`; use `fileURLToPath(import.meta.url)`
  (`scripts/build-python.mjs` does, for the build entrypoint).
- `import()` is a dynamic import: it returns a Promise and its argument can be
  any expression. That is the "opaque" case in §5.

## 2. Contracts: JSON Schema and ajv

Each JSON stage has a schema in `schemas/` (`raw-facts`, `module-graph`,
`findings`, `baseline`, `ai-task`), compiled in `schemas/validate.mjs` with
ajv draft 2020-12: `new Ajv2020({ allErrors: true, strict: true, strictRequired: false })`.

Contract before code: extract output validated **before writing**, graphs
input **on read**; non-conforming JSON fails as `extract/schema-invalid`, not
a downstream crash. `if`/`then`/`else` enforces invariants (`resolved: true`
requires `to`, false forbids it — once only a comment);
`"additionalProperties": false` stops adapters smuggling private fields.

Where it bites: draft 2020-12 must be imported from `ajv/dist/2020.js` (the
default export knows only draft-07 and reports "no schema with key or ref");
`strictRequired` is off because ajv strict mode rejects a `then` that
`required`s a property defined one level up. Every other strict check stays.

## 3. extract/ts: the TypeScript Compiler API

The `typescript` package parses source to an AST and does type analysis,
plain JavaScript included (`allowJs: true`): one adapter for JS and TS.
Traversal is a depth-first walk with `ts.isXxx(node)` guards and
`ts.forEachChild`.

It builds a Program — `ts.createProgram(files, { noResolve: true, noLib: true })`
plus `program.getTypeChecker()` — not one `ts.createSourceFile` per file,
because syntax alone cannot tell a local `require` from the CommonJS loader:

```js
function local() { require('./dep'); var require = (s) => s; }
```

The checker's `getSymbolAtLocation(identifier)` says which declaration an
identifier binds to: none means the global `require`, a declaration means a
local. `noResolve`/`noLib` keep this to lexical binding, without module or
standard-library resolution. The adapter reuses this Program and traversal for
import edges, function measurements and conservative lexical call facts; it
adds no second parser or resolver (no dependency-cruiser, no Babel). Complete
symbol and call graphs remain unimplemented.

### Project SDK and configuration

Default `typescript.sdk: "bundled"` (TypeScript 5.9.3) follows project
configs/references and executes no checkout code; pinned-tree analysis (drift,
pull requests) always uses it with captured inputs. Trusted-project opt-ins —
`"auto"` (discover installed packages in the source's or ancestors'
`node_modules`, even above a narrower root) or an explicit package path —
execute that package's code in-process, without downloading an SDK or running
project scripts. Auto falls back to bundled (declared-but-missing is recorded
in `languageScope.limitations`); `typescript.requireProjectSdk: true` rejects
bundled/fallback live. Validated range 5.6–6.0; invalid SDKs fail.

Every Archify-selected source is analyzed: one outside configured Programs
enters an inferred project (VS Code-style defaults), and one capture can use
different SDKs for different subprojects (`repository.adapter` becomes
`typescript@multi`). Ownership, Program membership (`projects[].files` vs
`projects[].members`), config discovery against the frozen inventory, snapshot
hosting and comparability digests are in
[TECH-GUIDE-TS.md](TECH-GUIDE-TS.md).

### Module resolution

`program.getModeForUsageLocation` fixes each literal import's resolution mode
(syntax, file/package format, compiler options, type-only `resolution-mode`
attributes); `ts.resolveModuleName` then runs against the captured snapshot
host, so package `imports`/`exports` maps pick the right `import`/`require`
condition. A result becomes a resolved edge only inside the analyzed root and
the selected file set. The bounded selector for conditional-null/empty exact
JS package routes, declaration-to-implementation lookup for runtime JS, and
the unsupported forms that stay `unknown` are in
[TECH-GUIDE-TS.md](TECH-GUIDE-TS.md). This is not a Node loader: a resolved
edge does not prove Node will load that file.

### Bounded ESM and CommonJS call targets

#### Explicit ESM call forwarding

`js-ts-lexical-v5` follows captured, module-acyclic explicit value
import/export paths to a unique measured body, retaining forwarding in
`calls[].via`; overloads are not targets, binding writes/direct eval block
attribution. `v6` also follows top-level `const { name } = require('./file')`
to a unique function exported via static `module.exports.name` /
`exports.name` / `module.exports = { name }`, under strict guards (loader
alias, dynamic require, cache access or escape anywhere in the caller Program
blocks CommonJS attribution). Star/type-only exports, CJS reexports/dynamic
forwarding, aliases, factory results, cyclic routes: unsupported. Bounded
evidence only — no proof of initialization, identity, execution or impact;
historical captures keep their coverage. [Detail](TECH-GUIDE-TS.md).

`node.getStart(source)` needs the sourceFile or positions are wrong in
Program mode; never `localeCompare` (§11).

## 4. extract/py: a transplanted Pyright parser in Node

Entirely in Node: `extract/py/upstream` is the MIT tokenizer/parser/
positions/diagnostics slice of Pyright 1.1.414 (provenance in `UPSTREAM.json`);
`syntax.ts` selects Python 3.8–3.14 (default 3.14) host-independently.
`npm run build:python` esbuild-bundles it into checked-in `analyze.mjs`;
`check:python` verifies bundle + types and runs with the tests. Production
needs no Python, esbuild or full Pyright.

Import semantics are the hard part — packages vs PEP 420 namespace packages,
relative-import levels, submodule-vs-attribute, root-then-`src/` search,
parent-package confinement, literal vs opaque `import_module`, and partial
initialisation (`sys.modules` holds the half-built module; only a
`from a import X` before `X` is bound fails). They, the binding/declaration
model, Python call capture and the Java qualifier evidence are in
[TECH-GUIDE-LANGUAGES.md](TECH-GUIDE-LANGUAGES.md) and [PYTHON.md](PYTHON.md).

## 5. The four kinds of "unresolved": why they are counted separately

`raw-facts.json` has four required counters under `unresolved`:

| category | meaning | expectation |
|---|---|---|
| `external` | bare module name or `node:` prefix: third-party or standard library | mostly normal |
| `outside` | resolved, but outside the analyzed root | usually a test referencing a script one level up |
| `unknown` | looks like a path but no file is there | **should be 0**; non-zero means a resolution gap or a broken reference |
| `opaque` | `import()` / `require()` / `import_module()` argument is not a string literal | the blind spot of static analysis; it must stay visible |

Java: undeclared package (JDK/third party) is `external`; unresolvable
analyzed-package import or matching type reference is `unknown`; reflective
loading is not modeled, so `opaque` 0 does not mean none exists
([JAVA.md](JAVA.md#dependencies)).

`opaque` matters most: `bin/archify.mjs` spawns renderers and
`import(pathToFileURL(...))`s the delta module, so no `bin`→renderers edge
exists. A missing edge alone would read as "no dependency"; the count makes
the omission visible.

## 6. Small utilities: glob matching, file roles, Git

`**/test/**`, `**/*.{js,mjs}` in `config/defaults.json` are globs. Node 18 has
no stable built-in glob, so `core/glob.mjs` translates glob to regex by hand
(`**` any depth, `*` within one segment, `{a,b}` either); an unclosed `{`
reports `cli/config-invalid` instead of looping.

Every file is tagged `source` / `test` / `generated`, precedence
**test > generated > source** (`test/generated-artifact-xml.test.mjs` is a
test).

`extract/shared/git.mjs` runs three read-only `spawnSync('git', [...])`
commands: `rev-parse --show-toplevel`, `rev-parse HEAD` (`baseRevision`),
`remote get-url origin`. Extraction reads the working tree (`sourceKind:
working-tree`, `revision` null even when clean; no Git → nulls, analysis
proceeds). Parsed text is retained per file and hashed into `snapshotId`
(propagated to graphs/findings); panels show captured text, never a re-read,
and working-tree results get no commit-based source links.

## 7. graphs/module: graph basics and metrics

`graphs/module.mjs` maps files to modules (configured groups, package
boundary, or directory depth; root files are their own) and merges file edges:
`weight` counts, `kinds` splits static/dynamic, `evidence` keeps ≤5 file:line
entries. Markers (`package.json`, `pyproject.toml`, `__init__.py`; Java
`pom.xml`/`build.gradle(.kts)`) go in `packageMarkers`, never `files`. Java
groups by build module or package unless `modules.depth` /
`modules.packageBoundaries: false`; JS/TS also splits at the innermost nested
`src` ([detail](TECH-GUIDE-EVALUATE.md)).

- **fan-in**: modules that depend on me. High = widely used, change with care.
- **fan-out**: modules I depend on. High = fragile.
- **instability** I = fanOut / (fanIn + fanOut), Robert C. Martin's metric:
  0 a pure sink, 1 a pure source; healthy is "unstable depends on stable".
  With no edges I is `null`, not 0 — no data is not pretended into a number.

Test/generated files are excluded from the graph but counted
(`excluded.files`): they would inflate fan-in / reflect no design.

## 8. evaluate: rules, Tarjan, and import-cycle tiers

`evaluate/index.mjs` runs each rule with graph, raw facts and config.
Finding ids (`COUP-3f9a2c1b07de`) hash rule code + subject (sorted file paths
or module grouping paths, not generated ids), independent of output order;
changing grouping changes module ids. With raw facts each finding carries
`evidenceDigest` (SHA-256 of subject source): unrelated edits leave it
unchanged (unlike `snapshotId`); changed digest, same id = same problem,
evidence to re-check. Rules never read each other's output; suppressed rules
are counted in `summary.suppressed`.

Cycles are SCCs via **Tarjan** (one DFS pass); a singleton counts only with a
self-edge. `coupling/import-cycle` includes file self-imports, `coupling/cycle`
only multi-module SCCs; BFS picks the shortest cycle to quote. Tiers grade
import-time risk, never proof: mixed = info (`not-proven`), module-scope =
warning (`potential-at-import`), binding-order hypothesis may add
`partialInitCandidate`, never error. Confidence 0.7 is an ordinal heuristic.
`coupling/hub`: fan-in and fan-out both ≥ thresholds, echoed in the finding.

Tier construction, complexity measurement (info from complexity 15 or nesting
5, warning from 25 or 6), `coupling/internal-leak` entry points and
`architecture/boundary` layer rules are in
[TECH-GUIDE-EVALUATE.md](TECH-GUIDE-EVALUATE.md). Two boundary facts belong
here: the rule is opt-in (unconfigured means "not checked", never "clean"),
and the architecture diagram is never a constraint source — a missing diagram
connection does not forbid a dependency.

## 9. overlay/inject: layering onto Archify's HTML

`buildOverlay` inserts three blocks before `</body>` in the delivered HTML
string: JSON data (one record per component), a `<style>`, the page-logic
`<script>`. Original markup untouched, new file out, all embedded — works from
`file://`. A component's `sources` are claimed by the deepest containing
module (descendants follow parent unless claimed elsewhere); `--map` overrides
explicitly; unclaimed modules are listed, not dropped.

The Atlas view, overview ranking/coverage, indicators and halo, diagrams and
source excerpts are in
[TECH-GUIDE-OVERLAY-SERVE.md](TECH-GUIDE-OVERLAY-SERVE.md). Where it bites:

- Browser scripts/styles are ordinary files in `overlay/client/`, inlined by
  `overlay/client-assets.mjs`. Each script is a classic IIFE: no
  `import`/`export`, and never the text `</script`.
- Panels use Archify viewer's CSS variables (`--panel`, `--bg`, `--text`, …).
  A variable that does not exist silently falls back to nothing and makes text
  invisible in one theme.

## 10. bin/serve: deliver first, analyze on click

`serve` is the diagram entry point (also `check`, `prepare`, `drift`,
`task`). It runs `archify deliver architecture` via Archify's CLI child
process (same checks/receipt a person gets), appends a **Code Analysis**
button script, serves on loopback, and analyzes nothing until the click.
`POST /analyze` must carry the page's `Origin` and a per-process token, so
another tab cannot start analysis or pick paths. Analysis runs in
`bin/analyze-run.mjs` (JSON options on stdin, one JSON line back) so a large
repository does not block the server.

Click, re-analysis, atomic output swap, baseline/comparison review, the
`check` gate and page handover are in
[TECH-GUIDE-OVERLAY-SERVE.md](TECH-GUIDE-OVERLAY-SERVE.md). Where it bites:
the injected client is `client.toString()`, so it must be plain,
self-contained, ES5-ish JavaScript (no imports, no module-scope references, no
nested backticks); appending a `<script>` with `textContent` runs it, which is
how the layer comes alive without a reload; on Windows use `process.execPath`
plus the script path, never `archify` on `PATH`.

### Extractor revisions

Raw facts record `repository.adapter` (parser/runtime, e.g.
`typescript@<version>`, `python@<version>`, `java-parser@<version>`) and
`adapterRevision`, the adapter logic revision, exported as `REVISION` from
each `extract/<lang>/index.mjs`. A change to either is reported as
`adapter-changed` in comparisons, so an edge appearing because extraction
changed is not read as a code change; a run with no recorded revision compares
as changed against one that has it, once, after upgrading.

Bump `REVISION` when the same sources can produce different raw facts: files,
roles, parse errors, imports and resolution, unresolved counts, symbols,
function measurements. A shared-code change that alters an adapter's output
bumps that adapter; refactors, messages and performance changes with identical
output do not. Revisions are per language. `test/extractor-revisions.test.mjs`
enforces the decision: it extracts fixed fixtures (`ts-basic`, `py-basic`,
`java-basic`) and checks an output digest plus `REVISION` against
`test/fixtures/extractor-revisions.json` (digest excludes `repository` and
captured source text). Logic changed → bump; only the fixture changed → keep;
either way record the new digest and revision.

## 11. Determinism: why "byte-identical" matters so much

Same input, byte-identical output: `diff` of analyses = `diff` of structure.
Sort every array by a stable key; no timestamps/absolute paths
(`repository.root` is Git-relative); **no `localeCompare`** (OS-locale order,
`ä` vs `z`) — byte-order comparison only; fixed object field order for
`JSON.stringify(..., 2)`. A test runs the pipeline twice and compares bytes.

## 12. Failure is a structured diagnostic

Never a stack trace: `fail(code, message, details)` throws a
`DiagnosticError` in Archify's fixed shape (`code`/`severity`/`message`/
`subject`/`evidence`/`supportedFixes`, `core/diagnostics.mjs`). `serve` returns
`{ error, diagnostics }` (500) with retry; unexpected errors become
`internal/unclassified`, never an invented fix.

## 13. Tests: node:test, fixtures, self-analysis

Node 18's runner, no jest: `node --test test/*.test.mjs`,
`node:assert/strict`, `{ skip: 'reason' }` when no Archify checkout is present.
Fixtures (`ts-basic`, `py-basic`, `java-basic`) are miniature repositories, one
case per few-line file; `expected.json` was derived by hand, then confirmed by
running, asserted with `deepEqual` — one changed edge names file and line.
`extract-regressions.test.mjs` pins review-caught bugs (locale sorting,
`..generated/`, glob loop, local `require`); `evaluate.test.mjs` checks
`import-cycle` tiers field by field, including a layout that really raises
`ImportError`. Self-analysis asserts `bin → renderers/* → renderers/shared`,
`shared` fan-out 0, no static bin→renderers edge but `opaque ≥ 1`. Most tests
call the library (`extractFacts`, `buildGraph`, `evaluateGraph`,
`analyzeRepository`); a few spawn `test/run-extract.mjs` (locale, clean env,
failure shape); the click flow runs `serve` in-process under `fetch`.

## 14. Cross-platform: what you meet on Windows

- Paths written to JSON go through `toPosix()` (`/`), or the same repository
  yields different artifacts per machine.
- Windows Git `autocrlf` converts LF to CRLF; `* text=auto eol=lf` in
  `.gitattributes` keeps LF, and `lineCount` accepts `/\r\n|\n|\r/`.
- Ordinary Windows users cannot create symlinks without Developer Mode; some
  Archify tests fail there for that reason alone.
- Never hard-code `/tmp`; use `os.tmpdir()`. Python analysis needs no Python
  interpreter (§4).
- `import('C:\\...')` throws `ERR_UNSUPPORTED_ESM_URL_SCHEME`; wrap absolute
  paths with `pathToFileURL()` first.

## 15. Glossary

| term | one line |
|---|---|
| findings | evaluate's output: typed diagnostics with evidence and fixes |
| lazy import | inside a function body; runs when called, not at load time |
| partially initialised module | in `sys.modules` but not finished executing; source of circular-import errors |
| PEP 420 | a directory without `__init__.py` is still a Python package |

## 16. Further reading

- TS Compiler API wiki, "Using the Compiler API" (print a small
  `ts.createSourceFile` tree first); tested boundaries:
  [TS-UPSTREAM-LEDGER.md](TS-UPSTREAM-LEDGER.md).
- Python import-system reference (`sys.modules`, partial initialisation).
- "Understanding JSON Schema": `if/then/else`, `additionalProperties`.
- Tarjan/SCC in any algorithms text; Martin, *Agile Software Development*
  ch. 20, for fan-in/out.
- Archify `references/authoring-contract.md`, `delivery-contract.md`.

## Detail Files

Open with `muse.read`; all under `~/workspace/custom-skills/archify/modules/code-analysis/docs/`.

- `TECH-GUIDE-TS.md` — SDK selection/ownership/membership, module
  resolution, bounded call targets. Open when changing any of those.
- `TECH-GUIDE-EVALUATE.md` — grouping, cycle tiers, complexity,
  internal-leak, boundaries. Open when changing grouping or rules.
- `TECH-GUIDE-OVERLAY-SERVE.md` — Atlas, overview, indicators,
  click/re-analysis, baseline/comparison, `check`, AI tasks/evidence. Open
  when changing page payload, serve flow or review.
- `TECH-GUIDE-LANGUAGES.md` — Python import/call semantics, Java
  static-import and qualifier evidence. Open when changing those adapters.
