# Authoring mode detail

Mode-specific placement and notation behind the [Authoring contract](authoring-contract.md#mode-placement). Open the section for the mode in hand when its summary in the contract is not enough: architecture auto layout, workflow viewport overflow, dataflow canvas sizing, a dense ERD, tree/class/timeline/waterfall placement, or lifecycle exit sharing.

## Architecture auto layout

Top-level fields placing the two endpoints of a relationship:

```json
{
  "layout": {"mode": "auto"},
  "components": [
    {"id": "client", "type": "frontend", "label": "Client"},
    {"id": "api", "type": "backend", "label": "API"}
  ],
  "connections": [{"from": "client", "to": "api", "label": "HTTP"}]
}
```

## Workflow viewport repair

When `viewer/viewport-overflow` includes `workflowLanes`, inspect the tallest rendered frames and their node span before changing the source. Measurements are CSS pixels; space above/below nodes includes lane titles and routing, so it is not a removable-space budget. Frame IDs identify rendered lane indices.

Run `validate workflow <source.json> --layout-json` and match those frames to source lanes and nodes. Check whether many steps share the last logical column and use large `yOffset` values. Readable-v2 reserves symmetric space around offsets. With a same-column vertical stack, an implicit canvas and no absolute route or label pins, it measures each lane independently. Other cases retain shared-height geometry for compatibility; see the canonical [lane measurement contract](../renderers/workflow/README.md#readable-v2).

Where the source's ownership and explicit geometry permit, redistribute steps across logical columns and meaningful lanes, keeping the main path monotonic. Preserve every required node, relationship, label and semantic check. If ownership or absolute pins prevent reflow, report that constraint instead of merging lanes or moving pins automatically. Validate the changed JSON, deliver a fresh HTML, then rerun browser checks and inspect the first screen; a static pass alone does not settle viewport fit. These are repair directions, not guaranteed coordinates.

## Dataflow canvas

Omit `meta.viewBox` to fit canvas width to all stages and nodes in either quality profile, including explicit node widths. Width uses content + 24px right padding with a 480px minimum (five default stages still need ~1068); left-edge overflow still needs a node repair. An authored viewBox stays fixed. Showcase node growth, readable typography, content height, port bridges and bounded label placement apply only when the canvas and all node widths are omitted. `--quality` overrides `meta.quality_profile`; without it, the renderer uses `ARCHIFY_QUALITY_PROFILE` when set, otherwise the JSON profile.

## ERD

Before placing boxes, classify tables into functional domains using verified table names, comments, module paths, and foreign-key meaning. Put the domain name in `tag` and give each domain one solid rectangle of grid cells: a single row, a single column, or a filled rectangular block — not an L or a diagonal — with every cell of the rectangle holding one of its tables. All tables with the same tag stay together; do not interleave unrelated tables between members. A domain that fills one such rectangle is drawn as a labelled band behind its tables, so the grouping is visible without reading every box; a tag whose tables do not fill one rectangle earns no band, and because the band is the only place a domain name is drawn the renderer reports `erd/domain-not-drawn` rather than publishing a diagram that cannot name the domain. Absolute coordinates have no grid cells at all, so a tagged table always needs `row`/`col`. Order parent/core tables toward the shared boundary and place their direct children beside or beneath them. Columns read left to right and rows read top to bottom, so a relationship between neighbouring columns is one straight corridor. Never place an unrelated entity between two aligned anchors; the router can detour around it, but the clear corridor is shorter and reads better. A junction table has two parents: put it in a cell beside or between both, not beneath one of them with tables stacked between it and the other, and keep every table that shares its domain tag in one solid rectangle of cells. A relationship must connect two different entities; a self-reference such as manager_id stays as a foreign-key column (and optionally a card), not an `employees`→`employees` edge. Use `row`/`col` for this normal grouped layout, and only use explicit `pos`/`via` after a diagnostic identifies a concrete geometry problem.

State every key role a column carries in `key`, and the real references in `references`. A column is often more than one at once — a junction table's `tenant_id` is both part of the primary key and a foreign key to `tenant.id` — so `key` takes a role or a list (`["pk", "fk"]`), and dropping a role claims less than the schema does. A many-to-many pair is a real fact about the model, so state it and identify the join table when one exists. A relationship has two ends and each one declares its own maximum, so a `many`-to-`one` foreign key needs both `fromCardinality` and `toCardinality`; `fromOptional`/`toOptional` only lowers that same end's minimum from one to zero (an optional `one` end reads zero-or-one, an optional `many` end reads zero-or-many), and `identifying: false` draws the non-identifying dashed line and owns that dash — the schema rejects a `variant` that would draw the relationship solid beside it. The foot opens toward the entity it describes, so the drawn glyph states the end's maximum, not a direction of travel.

A table side only has room for so many ends: the ports spread at most `(side extent - 32) / (ends - 1)` apart, and a cardinality glyph is 14 units tall. More relationship ends than that room allows is `layout/marker-capacity`, which names the table, the side, and the ways out — add fields so the side is taller, spread the relationships, or reduce the fan-in. Never fix it by hiding the cardinality.

Give the domains a column each when the model has to read completely inside a laptop viewport. The Reader scales a wide canvas up to the reader width and narrows a tall one until the whole page fits, so the same eleven tables cost text size when they are stacked as four horizontal domains instead of four vertical ones. Leave a whole tile of the grid free where a long relationship has to cross a domain: a run that crosses an occupied cell forces a jog, and a jog below the interior floor is a `composition/short-interior-segment` failure.

An automatic canvas is sized so the default legend is always in the generated content, and a canvas the author fixes with `meta.viewBox` reports its legend capacity instead of dropping the key; see [`../renderers/erd/README.md`](../renderers/erd/README.md) for the band, port, and reader contract.

## Tree

A tree answers "how is this decomposed?": one root, and every other node names exactly one `parent`. Links mean containment only; do not use a tree for calls, data movement, or cross-branch dependencies. Nothing is inferred: a missing parent (`tree/missing-parent`), zero or several roots (`tree/root-count`), a parent cycle (`tree/cycle`, which also covers every node stranded beneath it), and duplicate ids are refused. Children read in declaration order.

Use `layout.direction: "down"` (default) for a shallow breakdown and `"right"` for a deep or leaf-heavy tree such as a repository layout. A rightward tree whose automatic canvas is taller than it is wide starts near the root and scrolls vertically in the reader. Labels wrap between words. `collapsed: true` makes a branch start collapsed in the Viewer. Every export contains the complete tree. For a real codebase, ground each node in the observed path and attach `sources`.

When a user asks for a decision tree, use Tree if each outcome has exactly one parent and the conditions fit in the child labels. Use Workflow for labeled transitions, joins, or loops. See [`../renderers/tree/README.md`](../renderers/tree/README.md).

## Class placement

A class diagram explains the contracts inside one module: which types exist, which members matter to the explanation, and how the types relate. Choose the members the question needs; a type may show none. Each type states its `kind` (`class`, `abstract`, `interface`, `enum`, `record`); every kind except `class` draws its UML keyword, so an interface never reads as an empty class. For a real codebase, ground every type, member, and relationship in repository evidence and attach `sources`.

Place types on the `row`/`col` grid with supertypes above their subtypes. Two or more automatic generalizations into one supertype draw as one hierarchy bus with a single triangle. Members never truncate: a type grows to its widest member up to `layout.typeMaxW` and longer members wrap at parameter boundaries. See [`../renderers/class/README.md`](../renderers/class/README.md).

First-draft shape: types use `row`/`col` (not `pos`/`size`), fields go in `attributes[]`, operations in `methods[]` with `parameters` as one string such as `"msg: Message"` (not an array of objects). Enum members are attributes with only `name`. Relationships need an `id`, `from`, `to`, and `kind`.

### Relationship notation

Every relationship reads `from` -> `to` and its `kind` owns the notation: `dependency` (`from` uses `to`, dashed open arrow), `association` (`from` holds a `to`, solid open arrow), `inheritance` (`from` extends `to`, solid hollow triangle), `realization` (`from` implements interface `to`, dashed hollow triangle), `composition` and `aggregation` (`from` is the whole, filled or hollow diamond at `from`). Realization must target an interface from a non-interface; inheritance must not cross the interface boundary; an inheritance cycle is rejected.

## Timeline

A timeline answers "when did what happen, and how far apart?". Every event needs an ISO 8601 `at` with an explicit `Z` or `±HH:MM` offset; a timestamp without one is rejected rather than guessed. `meta.timezone` (IANA, default `UTC`) is the display clock for ticks and labels, and the axis caption states it. `meta.evidence` is required: `observed` for recorded events (logs, git history, pager records) and `illustrative` for explanatory input. Never mark invented or approximate times as observed, and never fill gaps with events the input does not contain.

Use `lanes` for sources or categories (release, monitoring, response); every event then names one. Each event's visible text is `title` (not `label`). `kind` (`default`, `change`, `alert`, `action`, `recovery`) only colours the card; inventing values such as `milestone` fails schema validation. Events are drawn in time order whatever the authored order; simultaneous and close events stack. By default a quiet period longer than 8× the median gap and 10% of the span is drawn as a fixed-width break labelled with the omitted duration; `layout.breaks: "none"` keeps one proportional axis. See [`../renderers/timeline/README.md`](../renderers/timeline/README.md).

## Waterfall

A waterfall answers "where did the time go?" for one request, job, or agent run. Each span has `id`, `name`, `start`, and `end` or `duration` in `meta.unit` (`us`, `ms`, `s`; default `ms`), plus optional `parent`, `status`, `service`, and `detail`. Bar position and length come only from these numbers. `meta.evidence` is required: `measured` only for recorded timing (trace export, logs, profiler, timed run); otherwise `illustrative`. Never infer a duration from code structure, and never present estimated numbers as measured.

A span with no recorded end must be `status: "incomplete"`; it is drawn as an open lower bound to the last recorded instant. Contradictory end/duration, an end before the start, a missing parent, or a parent cycle is refused. Percentages are always "of the wall-clock total"; parent and child durations are inclusive and never summed. Do not mark a critical path or waiting time unless the input states the dependency. See [`../renderers/waterfall/README.md`](../renderers/waterfall/README.md).

## Lifecycle geometry and exit sharing

Schema v3 is the only lifecycle contract. `mainPath` lists the happy path from the initial state; every consecutive pair needs a transition. The renderer owns all geometry: the main path is one row, transitions back to an earlier phase (or skipping ahead) become arcs above it, and every other state sits below the state it branches from, one row deeper per step away from the main path. Equivalent exits share one arrow only when their labels, notes and variants match and exactly one group from at least two main-path phases qualifies for that target. Consecutive phases receive a composite frame; non-consecutive phases share a bus. Other exits stay separate, including distinct notes on their original transitions. Do not remove or copy notes to force sharing. There are no lanes, columns, sizes, or routing controls. Layout retries retain the transition text's minimum gap and stop widening the main-path row when its minimum width would exceed the original text readability budget; the final width and label-clearance checks still apply.
