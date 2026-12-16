# Code Analysis: rules in detail

Detail for [USAGE.md](USAGE.md). Open for boundary, entry-point, complexity, concentration and severity semantics,
including the severity upgrading history.

## Architecture boundaries

To check that layers only depend on what they should, pass a config file with `--config analysis.config.json`:

```json
{
  "boundaries": {
    "layers": {
      "domain": ["src/domain/**"],
      "ui": ["src/ui/**", "src/components/**"],
      "shared": ["src/shared/**"]
    },
    "rules": [
      { "from": "domain", "disallow": ["ui"], "reason": "domain logic stays UI-free" },
      { "from": "shared", "allow": [] }
    ]
  }
}
```

Each rule names a `from` layer and either `disallow` (layers it must not import) or `allow` (the only other layers it may import; `[]` means none). A file matching several layers belongs to the first one listed. Imports involving files outside every layer, and test or generated files, are not checked. Every import that breaks a rule is listed as evidence, grouped into one finding per layer pair.

Boundaries come only from this config. The architecture diagram is not used as a rule: a missing arrow on the diagram does not forbid a dependency. Without `boundaries`, the overview lists architecture boundaries as not checked. Coverage shows how many files each layer matched; a layer matching no files usually means a mistyped glob. An invalid `boundaries` block stops analysis with `config/boundaries-invalid`.

## Entry points

`coupling/internal-leak` reports when other modules import a module's internal files instead of going through one entry point. Each such module is one finding listing every import that reaches inside it, the files reached, and the modules that import them.

A module's entry files are, in order:

1. files matching `rules.coupling.internalLeak.entries` in the config, when you declare your convention;
2. otherwise an `index.*` (JS/TS) or `__init__.py` (Python) directly in the module's folder.

```json
{ "rules": { "coupling": { "internalLeak": { "entries": ["src/*/index.ts", "src/*/api.ts"], "minFiles": 3 } } } }
```

Severity follows what is known about your convention:

- **warning**: you declared entry files and imports bypass them;
- **info**: an `index.*` or `__init__.py` exists and imports bypass it, or the module has no entry file and other modules reach `minFiles` (default 3) or more of its files. Deep imports are a common, deliberate style in ES modules and Python packages, so without a declared convention this is a signal, not a defect.

Imports within one module, test and generated files, and modules under a `vendor/` or `third_party/` folder are not checked. Java is not checked: a package's public classes are its interface. If deep imports are your convention, add `"coupling/internal-leak"` to `ignore`. An invalid option stops analysis with `config/internal-leak-invalid`.

In the Atlas, focusing any module marks the files other modules import, whether or not the rule fired; see [Atlas view](USAGE-FIRST-LOOK-AND-ATLAS.md#atlas-view).

## Function complexity

Every Python and JS/TS function is measured the same way. **Cyclomatic complexity** is 1 plus one for each decision point:

Java methods and constructors use the same thresholds, with the Java-specific decision points and naming described in [Java complexity](JAVA.md#complexity).

| | Python | JS/TS |
| --- | --- | --- |
| Conditions | `if`/`elif` | `if`/`else if` |
| Loops | `for`/`while` | `for`/`for…in`/`for…of`/`while`/`do` |
| Error handling | `except` | `catch` |
| Conditional expressions | `x if c else y` | `c ? x : y` |
| Cases | non-default `case` | non-default `case` |
| Boolean operators | each extra `and`/`or` operand | each `&&`, `||`, `??` (and `&&=`, `||=`, `??=`) |
| Comprehensions | each `for`/`if` clause | — |

Optional chaining (`?.`) is not counted. **Nesting depth** is the deepest stack of blocks; `elif`/`else if` stays at its `if`'s depth.

Nested named functions are measured on their own:
- in Python: methods and nested `def`s;
- in JS/TS: methods, constructors, accessors, and arrow or function expressions assigned to a name.

Lambdas and anonymous callbacks count toward the function that contains them. A callback at module level has no such function, so it is measured on its own, named after the call it is passed to, and its first literal argument, such as `<callback of server.on("request")>`. Test, generated and vendored files are skipped: `roles.generated` includes `vendor/`, `vendored/`, `third_party/` and `third-party/` by default, because bundles there are not first-party source. Override `roles.generated` in a config to measure those folders and keep them in the module graph.

A function is reported as info from complexity 15 or nesting 5, and as a warning from complexity 25 or nesting 6. Function length is shown as context but never reported on its own. A high count is a maintenance signal, not a defect. The problem page links to the function's first line and its deepest nested block.

To change the thresholds, set any of them in the `--config` file; unset values keep their defaults:

```json
{ "rules": { "complexity": { "function": { "info": { "complexity": 12 }, "warning": { "complexity": 30, "nesting": 7 } } } } }
```

## Concentration

`coupling/concentration` reports where too much of the project sits in, or depends on, one place. It reports numbers, not a verdict that something must be split.

| Reason | Reported when | Default |
| --- | --- | --- |
| reach | a share of the other modules depend on a module, directly or through other modules | `reachShare: 0.5` |
| size | a module holds a share of the analyzed source lines | `sizeShare: 0.4` |
| file | a source file reaches a number of lines | `fileLines: 1500` |

Reach and size compare one module with the rest, so they are only checked when the project has at least `minModules` modules (default 6). Reach counts static dependencies of every kind, including deferred and type-only imports; it is not runtime impact. Test and generated files are not measured.

Findings are warnings, with one exception: high reach alone in a module that depends on no other module is info. That is a shared kernel, which is what the cycle rules recommend moving shared code into. A high-reach module with dependencies of its own passes their changes on to most of the project, so it stays a warning.

```json
{ "rules": { "coupling": { "concentration": { "reachShare": 0.6, "fileLines": 2000 } } } }
```

If the concentration is intended, accept the finding with that reason. An accepted finding is shown again when the module's or file's source changes.

## Severity levels

The colour says what kind of problem a finding is, not which rule reported it.

| Colour | Level | Meaning | What to do |
| --- | --- | --- | --- |
| Red | `error` | A structural problem: a circular dependency. The parts involved cannot be understood, tested or changed on their own, and cycles tend to grow. | Fix it. It can be accepted in the baseline so CI is not blocked, but it stays red on the page. |
| Yellow | `warning` | The code runs, but people will find it hard to maintain: duplicated code (when C6 is enabled), a hub or concentrated module, a very large file, a very complex function, a crossed boundary. | Review it. Fix it, or accept it with a reason. |
| Blue | `info` | A signal to read. | Nothing is required; it does not affect the verdict or CI. |

Red means "structure that should be fixed", not "proven to fail at runtime". An
import cycle shows static structure and a possible load-order risk; the messages
keep that wording.

| Finding | Level |
| --- | --- |
| `coupling/import-cycle`: files that import each other at module scope | error |
| `coupling/import-cycle`: a cycle that only closes through deferred or conditional imports | warning |
| `coupling/cycle` in Java: packages that depend on each other | error |
| `coupling/import-cycle` in Java: classes that refer to each other | warning: classes load on demand, so there is no load-order risk, and mutual references between classes are common |
| `coupling/cycle`: modules that depend on each other through module-scope imports | error |
| `coupling/cycle`: a component that only closes through deferred, conditional or type-only edges | warning |
| Rust file and module cycles | info: files of one crate compile together, and mutual `use` is ordinary there |

## Severity upgrading history

**Upgrading.** Before rule version 2, file cycles were warnings and module and Java cycles were info. `check` fails on warnings by default, so a project whose only cycles were module-level or Java cycles passed and will now fail. When `check` fails without `--baseline`, its receipt includes the exact command for this project (language and config included). To adopt the new levels without blocking CI on existing cycles, record them once and commit the file:

```sh
node bin/archify.mjs code-analysis check "/path/to/project" --baseline analysis-baseline.json --update-baseline --reason "existing cycle, tracked in <issue>"
```

A comparison with a run made before the change is marked not comparable (the rule versions differ), so a changed level is not misread as a new or fixed problem.

In rule version 3 of `coupling/import-cycle`, Java class cycles went from error back to warning. They still fail `check` at the default `--fail-on warning`, but they no longer stay red once accepted, and Java package cycles (`coupling/cycle`) remain errors.
