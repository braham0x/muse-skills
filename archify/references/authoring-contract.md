# Authoring contract

Read only after Native diagram authoring calls for more detail; schemas and examples remain authoritative. Detail lives under [Detail Files](#detail-files); this contract keeps the every-draft rules.

## Composition repair

When correcting an authored overview's abstraction, map every affected role, relationship direction, protocol, boundary, condition, and source reference to its surviving node or relationship before regrouping. A startup citation does not prove a message protocol. Preserve each claim's inspected evidence. Keep user-supplied or agreed topology fixed; fewer routes alone do not justify merging. A boundary around one node requires an explicit isolation fact and must not merely repeat its label.

## Label repair

Relationship labels are semantic data; deleting one is not a spacing repair. When a label collides, move the label, adjust the route or spacing, then shorten the wording while preserving meaning. Omit wording only when both endpoints fully imply it and it conveys no protocol, action, direction, synchronous or asynchronous behavior, or cross-boundary mechanism; if a relationship starts unlabeled for that reason, explain why the wording is redundant — that is a semantic authoring choice, not a spacing repair.

Spacing means clear gap rather than center distance — a 200px center distance between 165px-wide nodes leaves only 35px of clear gap — and measured mask width takes precedence:

```text
clear gap > label mask width + 8px breathing room
label mask width ≈ 6.5px × ASCII units + 13px
CJK characters count as two units
```

The first-draft gap and node-width budgets are in [Layout and routing](authoring-defaults.md#layout-and-routing). For a disproportionate sublabel, keep its exact role or protocol concise and place the supplementary fact in a note or card, preserving every required responsibility, protocol, and boundary fact.

## Schema lookup

Read both the mode schema and `schemas/common.schema.json`. The mode schemas use `$ref`, so the common file is where shared enums live.

- `componentType`: `frontend`, `backend`, `database`, `cloud`, `security`, `messagebus`, `external`
- Entity-relationship documents use `entities` and `relationships`; `key` accepts `pk`, `fk`, or `uk`, and `fromCardinality`/`toCardinality` accept `one` or `many`.
- `variant`: `default`, `emphasis`, `security`, `dashed`
- Relationship IDs use the shared identifier pattern and must be unique in their collection.

Do not invent fields. Before writing any new field, enum, or constrained text, read its schema definition, including common `$ref` targets. In particular, check boundary kinds, repository identity, and source-reference shapes. An example demonstrates structure; it does not enumerate every valid value. Author fresh IDs, wording, facts, and layout.

## Workflow layout contracts

Use schema v2 for new workflows and keep schema v1 when an existing source must retain fixed geometry. In both versions, `col` stays in `0..5` and semantic edge labels are never deleted as a spacing repair. Do not change only `schema_version` when absolute coordinates exist: follow the canonical [migration and layout-receipt contract](../renderers/workflow/README.md#migration-and-layout-receipt). The complete normative invariants live in the workflow renderer's [layout contracts](../renderers/workflow/README.md#layout-contracts). For sequential stages stacked in one container, use one v2 lane and group, omit `meta.viewBox`, and center nodes around the lane content with symmetric `yOffset` values such as `-90 / 0 / 90`. Keep semantic edge labels and act on compiler diagnostics.

## Legend contract

Omit `meta.legend` for the truthful default: `auto` lists only semantic kinds present in typed IR. Use `mode: "all"` for a renderer reference or `mode: "hidden"` to remove the full legend. A label override changes reader wording only; never infer a kind from prose or use the legend to compensate for missing nodes, states, messages, or flows. Entries, visibility, measured label wrapping, and viewBox capacity are in [Authoring language and legend detail](authoring-language-legend.md#legend-contract).

## Language consistency

Choose one primary authored language: an explicit user choice wins, otherwise the language of the request, or the conversation's dominant language when the request itself is language-neutral. Separately choose the Viewer locale and always write the matching `meta.locale` as a well-formed language tag (`"en"`, `"zh-CN"`, `"es"`, or any other tag). The renderer consumes the authored locale without inferring language from diagram strings; documents that omit it remain valid and default to English. `meta.locale` controls only renderer-owned surfaces and never translates authored content, so apply the primary language separately to titles, subtitles, node and relationship copy, boundaries, lanes, groups, legend label overrides, and cards.

Bundled Viewer catalogs are enrolled in `locales/manifest.json`: currently `en`, `zh-CN`, `zh-TW`, `es`, `ko`, `ar`, and `ru`; for these, `meta.locale` alone selects the full catalog. Tags match case-insensitively (`zh-cn` selects `zh-CN`), but region and script variants are distinct: `zh-Hant`, `es-MX`, or `ko-KR` select no bundled catalog. For a language without one, supply `meta.translations`; if you cannot, keep authored strings in the requested language, omit `meta.locale`, and tell the user fixed Viewer UI and `<html lang>` remain English and the artifact is not fully localized. Never silently substitute `zh-CN` for another language or Chinese locale, and do not machine-translate `meta.translations` values without disclosing that they are unreviewed. Keep exact product names, code identifiers, commands, protocols, API paths, and environment names intact, with surrounding explanatory prose in the selected language. Bilingual choice, translation resolution, and `i18n/*` diagnostics are in [Authoring language and legend detail](authoring-language-legend.md#language-consistency).

## Visual preset default

Omit `meta.visual_preset` by default. The renderer then opens the diagram in `classic` for both light and dark color modes. Color mode and visual preset are independent viewer state: switching Light / Dark must preserve the current preset. Author `signal-flow`, `blueprint`, or `editorial` only when the user explicitly requests that visual style.

## Engineering profile default

Omit `meta.engineering_profile` for an ordinary system architecture. Region, cluster, and security boundary wording do not by themselves enable an engineering profile. Enable `deployment-ownership` only when the user explicitly asks for a production deployment topology, ownership handoff, or fail-closed deployment review and the source facts are known. Once enabled, do not remove the engineering profile merely to pass validation; repair the authored facts or report the diagnostics truthfully.

## Title hierarchy

One concise title; the diagram explains. Omit `meta.subtitle` by default and never restate title, nodes, edges, or cards in it. One short supporting line only on explicit request; omitted/blank must leave no empty visual row.

## Executable geometry rules

Generate one responsive artifact for laptops and external displays, preserving the authored SVG/viewBox, proportions, semantic geometry, and normal document flow. Use meaningful content rows and the Reader-declared readable page-scroll behavior when the complete diagram needs more height; viewport fitting does not authorize alternate topology or smaller typography.

- A side is a direction contract. The first and final route segment must be perpendicular and outward/inward in the named direction.
- Container borders are intentional pass-through geometry, but a long edge running along a structural border is not.
- An edge crossing an unrelated opaque node is always a hard failure, independent of quality profile.

Port spread, straight routes, showcase rhythm/compactness/corridor limits, explicit `via` alignment with its worked example, bounded label placement, and `--layout-json` repair evidence are in [Authoring geometry detail](authoring-geometry.md).

### Repair order

1. Fix missing/invalid `meta.quality_profile` and schema errors.
2. Fix node overlap or out-of-range placement.
3. Fix edge-through-node and endpoint-direction errors.
4. Fix crossings, ambiguous corridors, border runs, excessive detours, and route rhythm.
5. Fix label-to-node, label-to-label, then label-to-route clearance.
6. Fix labels that leave the canvas: move the label with `labelAt`/`labelDx`/`labelDy`/`labelSegment`, or widen `meta.viewBox`. Suggested `labelDx`/`labelDy` values replace the authored field; they are not added to it.

After every edit, rerun the complete `finalize` as the delivery contract requires; use `validate` only for focused diagnosis between finalize runs. Consume `diagnostics[]` by stable `code`, exact `subject`, measured `evidence`, and `supportedFixes`. If the diagnostic gives `labelAt`, use that point instead of estimating another offset.

## Mode placement

### Architecture

Choose overview or mechanism detail using [Composition and meaning](authoring-defaults.md#composition-and-meaning). Use one obvious primary reading path, which may step across meaningful rows when the requested topology needs room. Keep the overview readable at its chosen abstraction; expand implementation details when they answer the reader's question. Group only real ownership, trust, process, or deployment boundaries. Boundaries do not replace relationships.

For a fresh Architecture, set `"layout": {"mode": "auto"}` at the top level, supply the real components and directed connections, and omit `meta.viewBox`; the renderer positions components without a `pos` and measures cards with no `size` from their text ([example](authoring-modes.md#architecture-auto-layout)).

Keep a supplied absolute location in the component's `pos`. Explicit sizes, connection sides, waypoints and label positions continue to constrain the drawing. Use `mode: "grid"` for row/column assignments. A document that omits the layout mode keeps its existing coordinate contract. Inspect resolved component boxes and connection paths with `validate architecture <source.json> --layout-json` when a branch is hard to follow.

Keep external actors outside the system boundary when that is factually true. A boundary is drawn as the padded box around all of its members, so place them as one compact axis-aligned cluster (no empty bay that lets a non-member sit inside the padded frame) and keep every non-member outside that box; `layout/boundary-encloses-non-member` reports a component the box swallows in showcase quality. Standard retains its existing acceptance behavior.

### Workflow

Lanes express responsibility or phase. Columns `0..5` express logical progression. Start new workflows on `readable-v2`; retain `fixed-v1` only for legacy geometry compatibility. In readable-v2, nodes may share a `(lane, col)` when distinct `yOffset` values leave room for their full rectangles, labels and connecting routes. Keep the happy path monotonic, preserve semantic edge labels, and route retries and exception returns outside the main lane corridor.

#### Workflow viewport repair

For `viewer/viewport-overflow` with `workflowLanes`, inspect the tallest rendered frames and their node span before changing the source, then follow [Workflow viewport repair](authoring-modes.md#workflow-viewport-repair): match frames to lanes with `validate workflow <source.json> --layout-json`, redistribute across columns and lanes only where ownership and explicit geometry permit, and re-check in the browser — a static pass alone does not settle viewport fit.

### Sequence

Participants are ordered by conversation role. Messages own their vertical order. Use return/async/security variants for meaning, not decoration; sequence does not use Automatic Port Spread. A segment's `from`/`to` edges must stay at least 4px off every message arrow (`message.y`): an edge along an arrow leaves the reader unable to tell which phase the message belongs to, and showcase quality reports `sequence/segment-message-border-run`. Standard retains its existing acceptance behavior.

First-draft shape: every message needs an `id`, `from`, `to`, `label`, and integer `y` at least 160. `from` and `to` must be different participants — self-messages are unsupported (`sequence/self-message-unsupported`). Optional phase bands are `segments[]` with only `from`, `to`, and `label` (no segment `id`). Inventing `pos`/`size` on participants fails schema validation — order alone places them. Omit `meta.viewBox`: automatic height fits timeline + legend (minimum 327px readable band, not a fixed 760px floor) and 2–3 participant spreads pack below the 920px default when labels fit (4+ stay at 920px; long labels widen).

### Dataflow

Stages express transformation or custody. Rows separate parallel streams. Give every flow a concise data-contract or movement label; choose its visual convention using the required [Dataflow authoring defaults](authoring-defaults.md#presentation-and-modes).

First-draft shape: declare `stages[]` (each a `{label}`), then place every node with integer `stage` and `row` — not `pos`/`size`. Flows are `flows[]` with required `from`, `to`, and non-empty `label`. Canvas fitting, showcase conditions, and quality-profile precedence are in [Dataflow canvas](authoring-modes.md#dataflow-canvas).

### ERD

A table catalogue as well as a relationship map: include every physical column in `attributes` with its source SQL type (Chinese comment as `SQL_TYPE｜中文备注`; no comment property), shown at the `read` level — cards explain constraints or domain rules but never replace the field list. More than 8 tables or 50 fields is dense: start `meta.quality_profile: "standard"`. Domain rectangles/bands, key roles, cardinality, and marker capacity are in [ERD detail](authoring-modes.md#erd).

### Tree

One root, every other node exactly one `parent`; links mean containment only, not calls, data movement, or cross-branch dependencies. Missing parent, wrong root count, cycles, and duplicate ids are refused. `layout.direction: "down"` (default) for a shallow breakdown, `"right"` for a deep or leaf-heavy tree. Decision tree only when each outcome has one parent and conditions fit child labels; otherwise Workflow. Full rules in [Tree detail](authoring-modes.md#tree).

### Class

Types on the `row`/`col` grid (not `pos`/`size`), supertypes above subtypes; fields in `attributes[]`, operations in `methods[]` with `parameters` as one string such as `"msg: Message"`, enum members as attributes with only `name`, relationships with `id`, `from`, `to`, and `kind`. Kinds, member growth, and relationship notation are in [Class detail](authoring-modes.md#class-placement).

### Timeline

Every event needs an ISO 8601 `at` with an explicit `Z` or `±HH:MM` offset and visible text in `title` (not `label`); `meta.evidence` is `observed` only for recorded events, otherwise `illustrative` — never mark invented times observed or fill gaps. Lanes, `kind` values, stacking, and axis breaks are in [Timeline detail](authoring-modes.md#timeline).

### Waterfall

Each span has `id`, `name`, `start`, and `end` or `duration` in `meta.unit` (`us`, `ms`, `s`; default `ms`); bar geometry comes only from those numbers. `meta.evidence` is `measured` only for recorded timing, otherwise `illustrative`. A span with no recorded end is `status: "incomplete"`. Refusals, percentages, and critical-path rules are in [Waterfall detail](authoring-modes.md#waterfall).

### Lifecycle

Schema v3 is the only lifecycle contract. `mainPath` lists the happy path from the initial state; every consecutive pair needs a transition. The renderer owns all geometry, and there are no lanes, columns, sizes, or routing controls; exit sharing, composite frames, and layout retries are in [Lifecycle geometry and exit sharing](authoring-modes.md#lifecycle-geometry-and-exit-sharing).

Keep the main path to the phases a reader follows, at most about six states, and keep transition labels short. A recoverable failure needs a real transition back to an active state; a card saying “retry” is not topology.

Pick each state's `type` by what the reader should notice (color and corner sigil follow it): `waiting` (person/time/input), `decision` (review/branch), `success`/`failure`, `neutral` (parked/neither), `external` (outside party holds it), `active` otherwise. From Mermaid `stateDiagram`: `[*] -->` names the first `mainPath` state, `--> [*]` is an outcome (drawn final with no other outgoing), `<<choice>>` becomes `decision`; flatten composite `state X { ... }` into inner states repeating its exit from each with one label (consecutive sharing phases frame automatically); concurrent regions (`--`) need one lifecycle per region.

## Repository evidence

Inspect entrypoints, runtime boundaries, storage, transports, and deployment configuration before authoring; record only verified evidence, never infer causality from proximity or naming. Declare `meta.repository.url` and one full 40-character `revision`; attach `sources` (repository-relative `path`, optional `line`/`end_line`/`label`) to the mode's node collection. Verification reads blobs at that pinned commit, locally, in every link mode. `--repo-root`, source collections, provider/`link_mode`, and identity matching: [repository-evidence detail](authoring-repository-evidence.md).

## Hand-placed fallback

Only when no renderer can run: start from `assets/template.html`, keep semantic CSS classes and the inline SVG/accessibility structure, run the delivery visual checklist, and never add inline literal colors that break dark/light parity.

## Node icons

For domain-specific diagrams, set an optional `icon` on architecture components, workflow/dataflow nodes, sequence participants, or lifecycle states. Choose `calendar`, `clock`, `person`, `briefcase`, `flag`, or `moon` for everyday concepts; the complete catalog (including existing technical and lifecycle symbols) is `common.schema.json#/$defs/nodeIcon`. Use `icon: "none"` to hide the corner symbol. Omitting `icon` keeps the type-based default; lifecycle `start`, `active`, and `neutral` states default to no symbol. These inline SVG symbols are renderer-owned and export with the diagram; URLs and raw SVG are not accepted.

Icon changes only the corner symbol; type still determines color/grouping, brand marks stay independent. For a holiday workflow, pair `type: "backend", icon: "calendar"` with `meta.legend.entries.backend.label: "假期"`, and use `icon: "briefcase"` plus an appropriate legend label for make-up work. Keep the node label meaningful: icons are decorative and are hidden from assistive technology.

Complete example: [holiday planning](../examples/holiday-planning.workflow.json).

## Detail Files

- `~/workspace/custom-skills/archify/references/authoring-geometry.md` — port spread, straight/`via` routes, showcase limits, label placement, `--layout-json` evidence. Open with `muse.read` when a diagnostic names a route, port, label, boundary, or canvas problem.
- `~/workspace/custom-skills/archify/references/authoring-modes.md` — architecture auto layout, workflow viewport, dataflow canvas, ERD, tree/class/timeline/waterfall, lifecycle geometry. Open with `muse.read` for the mode in hand when its summary above is not enough.
- `~/workspace/custom-skills/archify/references/authoring-language-legend.md` — legend entries/visibility/capacity, `meta.locale`/`meta.translations`, `i18n/*` diagnostics. Open with `muse.read` for non-English/bilingual work or a legend override.
- `~/workspace/custom-skills/archify/references/authoring-repository-evidence.md` — `--repo-root`, per-mode `sources`, provider/`link_mode`, identity matching. Open with `muse.read` when grounding a diagram in a real repository.
