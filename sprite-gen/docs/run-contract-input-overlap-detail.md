# Run Contract Detail — Input/Output Overlap by Verb

> Detail for [`run-contract.md`](run-contract.md) §2-b-3. Open when implementing or debugging a verb's overlap check, its exception, or a write-then-delete staging folder. The rule itself is in the main contract; this file holds the per-verb table and staging names.

## Per-verb inputs and replaced outputs

| Verb | Inputs | What the run replaces or deletes |
| --- | --- | --- |
| `unpack-atlas` | see [`run-contract-import-detail.md`](run-contract-import-detail.md) | the run dir, whose prior content `--force` replaces; an `--out-dir` inside an input is refused as well |
| `video-loop` | `--frames-dir` and every PNG found in it | `cycle/`, `cycle.source/`, `cycle.refused/`, `follow.source.png`, `<name>.strip.png`, `<name>.strip.json`, `<name>.gif`, `<name>.webp`, the report |
| `video-stop` | `--frames-dir` and every PNG found in it; `--loop` and the strip PNG beside it | `<name>.strip.png`, `<name>.strip.json`, `<name>.gif`, `<name>.webp`, the report |
| `video-chain` | Each `--piece`'s folder; `--places`; `--holds` | `keyed/`, `keyed.refused/`, the report |
| `video-frames` | `--clip`, `--reference` | `raw/` (its frames are replaced), `keyed/`, `keyed.refused/`, the report, `--source-manifest` |
| `correction-loop` | `--run-dir`, and every file, folder and link the best candidate's copy reads in it | `--out-dir` and everything the loop writes in it: each attempt's folder and the files in it, each candidate a provider makes, `best-candidate/`, the report |
| `logo` | `--mood`, `--lettering` | `lettering.png`, `logo.png`, `logo.rejected.png`, `logo.preview.png`, `mood.png` (when the run writes one), the report |
| `video-extend`, `video-edit` | `--video` | `--out`, the download staged beside it (`<out>.part`), the report |
| `video-loop-compare` | every artifact given (`--baseline-*`, `--candidate-*`, `--origin-*`), the source inputs (`--source-*`) and every PNG in `--source-frames-dir`, `--repair-evidence` | the report |
| `video-loop-repair` | `--baseline-*`, `--origin-*`, the source inputs (`--source-*`) and every PNG in `--source-frames-dir` | the report (the candidate's `--out-dir` must not exist yet) |
| `video-source-manifest` | `--clip`, `--canvas`, `--frames-report`, `--frames-dir` and every PNG in it | `--out` |
| `shadow` | `--source` and every file the asset loader reads for it | the frame PNGs, `shadow.png`, `shadow.asset.json` |

Two verbs have an exception. In `logo`, `--mood` may be the folder's own `mood.png` and
`--lettering` may be the folder's own `lettering.png`. That is a picture an earlier run made,
given back to start again from it; the run reads it and writes its own pixels back. Any other
output file given as `--mood` or `--lettering` is refused. In `correction-loop`, an `--out-dir`
inside the run dir (the default, `<run-dir>/correction-loop`, is) is only added to, and the best
candidate's copy of the run dir leaves it out. Before this change the copy copied itself into
itself until the path was too long. An out dir that already holds an earlier loop's attempts,
best candidate and report is the loop's own, and a second loop into it is not refused.

A folder a run writes into and then deletes is a new one of its own, made with `runio.new_stage`
(named `.<name>.<pid>-<random><suffix>`). These are: the frames `video-loop` scales back for a
size hold or the gait fallback (`.gait-fallback-frames.<pid>-<random>`, removed however the run
ends); the PNG frames every animated WebP is built from (`.<name>.webp.<pid>-<random>.frames`
beside the WebP, for `video-loop`, `video-stop`, `video-cycle-align`, `video-sway` and
`video-loop-repair`); the working folder `video-frames` keys into
(`.keyed.<pid>-<random>.work`); and the working folder of `logo` (`.logo-work.<pid>-<random>`).
A folder at one of the old fixed names (`.gait-fallback-frames`, `.webp-frames`, `.keyed.work`,
`.logo-work`), whether it holds an input or belongs to anyone else, is never written into or
removed.

The verbs that check a single output against their inputs call the same two functions,
`runio.same_folder` and `runio.inside_folder`, and have no comparison of their own:
`background-tile`, `inspect-motion`, `scene-inspect`, `scene-render` and `video-sway-inspect`. Case-insensitive spellings
count as the same entry throughout: `video-sway-inspect` refuses an `--out-dir` that
is the loop directory spelt in capitals, and `video-loop-compare`,
`video-loop-repair`, `video-source-manifest` and `shadow` refuse a report or output
spelt in capitals of an input, via `runio.refuse_overlap`.
