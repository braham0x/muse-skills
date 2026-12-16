# Technical guide detail: Python and Java semantics

Detail for [TECH-GUIDE.md](TECH-GUIDE.md) §§4–5. Open when changing Python import resolution/call capture or Java unresolved/qualifier evidence. The feature contracts are [PYTHON.md](PYTHON.md) and [JAVA.md](JAVA.md).

## Python syntax, binding and source declarations

`bindings.ts` collects lexical binding events before lookup. `collect.ts` and
`facts.ts` retain import timing/type-only guards, module symbols, function ranges,
call inventory, McCabe complexity and nesting. `source.ts` follows bounded
receiver/signature types to captured declarations, with explicit unknowns for
unsupported or ambiguous forms. The existing captured-tree package/namespace
import resolver remains in `index.mjs`.

Build/bundle commands are in [TECH-GUIDE.md](TECH-GUIDE.md) §4; [PYTHON.md](PYTHON.md) holds the feature contract, reference comparison and update procedure.

## Python import semantics (the part newcomers find hardest)

- **Package**: a directory with `__init__.py`. Within one search directory, Python prefers `pkg/__init__.py` to a sibling `pkg.py`. The adapter follows this order among captured sources.
- **Relative import**: the dots in `from .a import x` mean "relative to the package this file is in". `level=1` is the same directory, `level=2` the parent. Leaving the analyzed root is recorded as `outside`.
- **`from pkg import name`** has two readings: `name` is `pkg/name.py` (a submodule) or a variable defined in `pkg/__init__.py` (an attribute). The code tries the submodule first and falls back to the attribute, pointing at `__init__.py`.
- **PEP 420 namespace packages**: since Python 3.3 a directory **without** `__init__.py` can be a package. It has no file of its own, so only `from ns import submodule` yields an edge; `from ns import attribute` is `unknown`.
- **Search path for absolute imports**: real Python searches `sys.path`; the analyzer cannot know the user's runtime, so it follows the common convention: the repository root first, then `src/`.
- **Parent packages**: each dotted component is resolved before its children. A captured module such as `pkg.py` blocks `pkg.child`; a regular package confines child lookup to that package. Namespace portions across the two absolute search roots combine only when no regular package or module takes precedence. Directories are derived from captured `.py` paths, so excluded files and empty directories do not become extra resolution inputs. Relative imports also search the inferred namespace portions in root/src order when the caller belongs to that package. Regular packages remain confined to their own directory. An analyzed root that is itself a package, or a source directory outside the inferred package, keeps lexical relative lookup because its external import context is unknown. Import hooks, arbitrary runtime search paths and changes to `__path__` are not modeled.
- **Dynamic imports**: `importlib.import_module("a.b")` resolves when the argument is a literal; a variable is recorded as `opaque`.
- **Partial initialisation**: when A imports B and B imports A, Python does not fail by itself. The module being loaded is already in `sys.modules`, so the second `import a` simply returns the half-built module. It only fails when B does `from a import X` and A has not yet executed the line that binds `X`. This distinction is what the `import-cycle` rule's tiers are built on ([TECH-GUIDE-EVALUATE.md](TECH-GUIDE-EVALUATE.md)).

## Python call capture

Python adapter revision 13 emits the Node-only `python-source-v3` declaration
model. See [Python support](PYTHON.md). Historical revision 7 adds `python-lexical-v1`, source-contained Call records
and optional exact `functions[].sourceRange` proof. UTF-8 byte offsets from the
AST are converted to UTF-16 columns against decoded source. Ranges exclude
preceding decorators; their hashes retain actual interior line endings. Old
captures without the model remain unavailable rather than known-zero. See
[the architecture contract](../ARCHITECTURE.md#python-call-facts) for binding
limits and freshness; the fresh paired change workflow remains JS/TS only.

## Java static imports and type lookup

A single Java static import of a field or method does not hide an unrelated type with the same name. Type lookup proceeds past that import only when its owner is uniquely analyzed, declares the static member, and has a complete known member-type scope with no matching declared or inherited type. Genuine member-type imports and uncertain owners or supertype chains retain the conservative guard; this does not add classpath or general hierarchy resolution.

## Java captured superclass qualifier evidence

Java call model v4 admits explicit class-qualified static source candidates from callers extending closed captured chains of ordinary top-level classes. It reuses the type/member inheritance graph and collects inherited instance and static field names in the same traversal. Incomplete, external, cyclic or ambiguous ancestry cannot prove value absence; the type-only JDK allowlist does not supply a field inventory. Member-type shadowing keeps the existing type namespace guard. Bare inherited calls, interface/virtual dispatch, inherited target owners and argument applicability remain unproved.

Each new inherited-context target records qualifierAncestry source points. Saved-question navigation requires these files to remain fresh; changing a parent can change the qualifier binding even when caller/target text is unchanged. Historical Java v1–v3 captures remain readable with their original scope, without rebinding under v4.

New inherited-context candidates and ancestor evidence also stay within one captured Maven/Gradle marker root. A sibling module can contain a compatibility class with the same FQCN as an external dependency; without classpath evidence it must not become the target. Cross-root inherited-context calls report java-inherited-build-scope, including legitimate known calls that remain misses. This does not implement Maven/Gradle dependency resolution or change the older non-inherited source-global contract.
