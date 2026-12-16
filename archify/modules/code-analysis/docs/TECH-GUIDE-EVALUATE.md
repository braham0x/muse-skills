# Technical guide detail: module grouping and evaluate rules

Detail for [TECH-GUIDE.md](TECH-GUIDE.md) §§7–8. Open when changing module grouping, import-cycle tiers, complexity measurement, entry-point or boundary rules.

## Nested source-root grouping

For JS/TS, the default also recognizes nested source roots: `web/src/pages/x.ts`
belongs to `web/src/pages`, while a file directly in `web/src` stays in that root.
This uses the innermost `src` at any package nesting depth, with or without a
package marker, including `src/apps/web/src`. A single root-level `src/*` keeps
the established depth-two policy. Explicit `modules.groups` wins; an explicit
`modules.depth` or `modules.packageBoundaries: false` restores the original
directory policy. Unchanged grouping paths retain their module/finding anchors. Newly split paths
get their own anchors; `grouping.typescript: nested-source-roots-v2` enters the
analysis configuration digest so history comparison reports regrouping as
non-comparable rather than calling disappeared findings fixed. Historical v1
graphs used the first `src`; they remain readable and compare as a grouping
change against the innermost-root v2 strategy. Historical graph
and finding documents remain accepted. Default roles mark Vitest, Jest,
Playwright and Cypress configuration, Vitest workspace and Karma configuration
as `test`; configured role arrays replace these defaults.



## Evaluate rules

### The rule engine

`evaluate/index.mjs` loads each rule module, runs it with the module graph, the raw facts, and the configuration, and gives every finding a stable id such as `COUP-3f9a2c1b07de`: the dimension prefix plus a hash of the rule code and the finding's subject (sorted file paths, or module grouping paths rather than generated module ids). The id does not depend on output order, so adding or fixing one finding leaves the other ids unchanged and findings can be matched across runs. Changing the module grouping configuration changes module-level ids, because it changes what the module is. When raw facts are available, each finding also carries `evidenceDigest`: the files it is about (the subject's files, or every file of the subject's modules) and a SHA-256 over their source text. Editing an unrelated file leaves the digest unchanged, unlike `repository.snapshotId`, which changes on any edit; a changed digest with an unchanged id means the same problem whose evidence needs re-checking. Rules do not read each other's output. A suppressed rule is counted in `summary.suppressed` rather than silently skipped.

### Strongly connected components

A cycle in a directed graph is a set of nodes that can all reach each other. **Tarjan's algorithm** finds every such set (a strongly connected component, SCC) in one depth-first pass, keeping a stack and, for each node, the lowest index reachable from it. A singleton SCC is a cycle only when its node has a self-edge. Both rules use the same implementation, but `coupling/import-cycle` includes singleton file self-imports while `coupling/cycle` reports only multi-module SCCs. A second BFS then picks the **shortest** cycle inside the SCC so the message can quote one concrete loop rather than the whole component.

### Why the tiers

`import-cycle` excludes type-only imports from runtime analysis, then runs
Tarjan over all runtime edges and over the module-scope, unconditional subset.
Mixed components are informational with `loading: not-proven`: a deferred
function can still run during module initialization. Module-scope components
warn with `potential-at-import`. `findPartialInitCandidate` may attach a
binding-order hypothesis under `partialInitCandidate`, setting
`potential-partial-init`; this is not an execution proof and never raises the
severity to error. Tests compare small authored fixtures with real Python/JS
loading, including counterexamples to the former safety and failure claims.
Runtime-risk confidence 0.7 is an ordinal heuristic, not a measured probability.

Python uses an AST visitor to distinguish function bodies from enclosing
default/decorator expressions, mark TYPE_CHECKING-only and conditional edges,
and include the package initializers a submodule import loads. A `match` subject
inherits its enclosing context; case guards and bodies are conditional.
TypeScript marks explicit type-only edges, deferred import()/require() calls
and guarded CommonJS loads. For example, `if (require("./a")) require("./b")`
evaluates the first load before deciding whether to run the second.
Optional-chain arguments and computed keys also guard CommonJS loads:
`sink?.use(require("./b"))` and `sink?.[require("./b")]` are conditional.
The base in `require("./b")?.use` stays eager, as does the argument in
`(sink?.use)(require("./b"))`, where grouping breaks the chain. These syntax
flags do not prove whether a load runs or whether initialization is safe.
The adapter uses tsconfig options when resolving aliases and inline type specifiers.
If TypeScript resolves a relative CommonJS require to a declaration, the adapter
checks the captured inventory for the requested file, including Node's implicit
`.js` extension. For a directory it checks an explicit JavaScript main or the
default `index.js`. A confirmed runtime file takes precedence for the require,
while a type-only import keeps its declaration target.
Source text, in-root JSON configuration/package metadata, and the resolution file
inventory are captured before compiler setup. Configuration parsing and module
resolution use that inventory, including negative lookups, rather than rereading
the working tree. Installed configuration packages and unusual configuration
extensions are memoized on first use and checked again before returning; a
change rejects extraction with `extract/source-changed`. This consistency check
does not claim an OS-atomic filesystem snapshot.
The graph keeps structural dependencies, assigns collision-safe module IDs,
and stores exact file ownership for the overlay. After schema shape checks,
semantic validation verifies uniqueness and cross-record references.

### Hub

`coupling/hub` is arithmetic on the module graph: fan-in and fan-out both at or above the configured thresholds. The thresholds are echoed in the finding so the reader can see what was compared.

### Function complexity

The Python extractor records one entry per function in `facts.functions`: `file`, `name`, `qualname` (`Class.method`, `outer.<locals>.inner`), `line`, `endLine`, `complexity`, `nesting`, and `deepestLine`. Complexity follows the McCabe/radon reading: 1 for the function, plus 1 for each `if`/`elif`, `for`/`while`, `except` handler, conditional expression, `match` case other than an irrefutable `case _`, each comprehension `for` and its `if`s, and each extra operand of an `and`/`or`. Nesting counts stacked `if`/loop/`with`/`try`/`match` blocks; an `elif` is an `If` alone in its parent's `orelse` and keeps the parent's depth. Nested functions and classes are measured separately and are not added to their parent; a lambda is part of the enclosing function.

The JS/TS extractor records the same fields from the TypeScript syntax tree (`extract/ts/functions.mjs`).
- **Complexity:** each `if` (including `else if`), conditional expression, `for`/`for…in`/`for…of`/`while`/`do`, `catch`, non-default `case`, and each `&&`, `||`, `??` and their assignment forms adds 1. Optional chaining is not counted.
- **Nesting:** counts `if`/loop/`switch`/`try`/`with` blocks. An `else if` keeps its `if`'s depth and a `catch` stays at its `try`'s depth, so the same logic gets the same numbers in both languages; a parity test checks this.
- **Records:** declarations, methods, constructors, accessors, and function or arrow expressions bound to a name (variable, object property, class field, assignment target, `export default`) get their own record. Names are qualified as `Class.method`, `object.method`, or `outer.<locals>.inner`.
- **Callbacks:** an anonymous callback is folded into the function that contains it. At module scope it has none, so it is recorded as `<callback of callee>` (for example `<callback of runCheck(…).then>`), with the call's first literal argument when there is one (`<callback of server.on("request")>`), so registering or removing another handler does not rename it. Only callbacks with the same call and literal in one file get `#2`, `#3` in source order.
- **Skipped:** functions without a body (overload signatures, abstract methods) and declaration files.

`complexity/function` runs only when `facts.functions` is present (its `enabled(config, facts)` checks the facts); a run whose adapter emits no function facts reports complexity as not checked rather than clean. The JS/TS and Python extractors both emit them. It reports info from complexity 15 or nesting 5 and a warning from 25 or 6, configurable per level under `rules.complexity.function`. The subject is `{ file, function, line, endLine }`; the id hashes only file and qualified name, so edits above a function keep its id, and `evidenceDigest` hashes only the function's own lines (`evidenceDigest.lines`), so edits elsewhere in the file keep the evidence current.

### Entry points

`coupling/internal-leak` (version 1) walks `facts.imports` like the boundary rule, but groups by the imported module: every resolved import whose two ends lie in different modules of the module graph either lands on one of the target module's entry files (counted as `viaEntry`) or is cited as reaching inside. Entry files come from `rules.coupling.internalLeak.entries` globs when set (`entrySource: "config"`), else from an `index.*` or `__init__.py` directly in the module's folder (`"detected"`), else there are none (`"none"`). A module with cited imports gives one finding with `subject: { module }`, so its id is stable while imports come and go, and `evidenceDigest` is computed over both ends of every cited import. Severity is per finding: warning only for a configured convention; info for a detected entry, or for no entry once at least `minFiles` internal files are reached. Modules under `vendor/` or `third_party/` are skipped, and the rule is not enabled for Java or without raw facts, so it is listed as not run there.

The Atlas maps the finding to `kind: "edges"` with `module` and `entries` (file indices), and separately computes each module's surface (files imported from other modules, with their importing modules) in the browser from the dependency list, so a focused module shows it without any rule.

### Architecture boundaries

`architecture/boundary` checks layer rules the reader declares under `boundaries` in the `--config` file: `layers` maps names to path globs, and each rule names a `from` layer with either `disallow` (forbidden layers) or `allow` (the only other layers permitted). It is opt-in: a rule may export `enabled(config)`, and the engine skips a rule that is not enabled and leaves it out of `findings.rules`, so the overview says boundaries were not checked instead of reporting them clean.

The rule walks `facts.imports`, not module edges, because module edges keep at most five evidence imports. Each resolved import is assigned the first layer whose globs match each end; imports with an end in no layer, within one layer, or touching an excluded role (test, generated) are not checked. Type-only imports count and are marked. All crossing imports for one `from → to` pair form one finding (`subject: { boundary: { from, to } }`, severity warning, confidence 1), so its id stays the same as crossing imports are added or removed while `evidenceDigest`, computed over both ends of every cited import, changes. An invalid `boundaries` block stops analysis with `config/boundaries-invalid` rather than checking less than was declared. The architecture diagram is never used as a constraint source: a missing connection on the diagram does not forbid a dependency.

The overview's coverage lists each declared layer with the number of analyzed files it matched; a layer matching nothing usually means a mistyped glob. On the page a component gets an "Architecture boundary" indicator only when a configured boundary is crossed by one of its files; there is no green boundary claim when nothing was configured.

---
