# Cut witness detail — cut_word record and held lines

> Detail for [loop-repair-step-count-detail.md](loop-repair-step-count-detail.md). Open for the exact
> local_cycle.cut_word return shape, the mark, the report/summary cycle.cut_witness records,
> or the held-on-one-step warning. When it runs and what stands or is held is in the main detail.

## What cut_word returns

`local_cycle.cut_word` returns `{says, by, lines, on, why, mark}`: `by`, `["screen", "feet"]` where the body said the
word and `["order"]` where the order did, never one place, only where it says one; `lines`, each place's
record, `{screen: {...}, feet: {...}}`, each `{says, bob, on, why}` (`says` in both places the body's word,
the same in both, the cut's word where the body said it, the body's reading as it stood where the order did,
`bob` that place's reading on the cut, `on` its reading at L/2 or 2L that said four steps or one step, with
its `interval`, only for four steps or one step, `why` only where `says` is null; the record over the feet's
`bob` and `on` record `over`, the row it was read over, `reach` or `sole`); `on`, for four steps or one step,
the screen's reading that said it, with its `line` (`"screen"`), `interval` and `top_line`; `why`, only
where nothing says a word: each place's why, repeated ones once, joined by "; "; `mark`, only where marked.
Where the cut stands (two steps or four steps) and its lowest row (the one the line over the feet is read
over: `sole` where the record over the feet was read over `sole`, else the lowest solid row) rises and falls
twice the cut more than the line that stood (`top_line`) does on the screen (`local_cycle.own_beat`'s `sole`
or `lowest` greater than its `beat`, both rounded to two places), the record carries `mark: {over, feet,
beat}` (`local_cycle._feet_mark`), in rows up and down to two places. The line over the feet is then the
feet's as much as the body's: a foot hidden behind the other shakes it so once a cycle, and a cut of two
cycles could be stood on it as one. A mark holds nothing: the cut stands as its word says, and nothing is
warned or left out for it.

## Held on one step — the warning

The warning of a cut held on one step names the line that rose and fell once ("its top line" or "its first
solid row"), "on the screen and over its feet"; the word being one line in both places, there is no other
line to say nothing of. `local_cycle.held_verdict` refuses by name, with a
`ValueError`, a cut held on one step whose record names no line it was read on (no `by` or `lines`), and
`step_verdict` with it; no engine path hands it one, its one caller saying the record the same run has just
written.

## Records

The loop report's `cycle.cut_witness` records `{cut, says, by, lines, on, why, held, mark, order}` (`order`, the foot-order record, where the order was read on the cut) (`by`
only where it says a word, `on` only for four steps or one step, `why` only where `says` is null, `held`
only where held, `mark` only where marked); the printed summary's `cycle.cut_witness` records
`{cut, says, by, held, mark}` (each where present). `by` is `["screen", "feet"]` or `["order"]`, never one
place; `lines.screen.says` and `lines.feet.says` are the body's word, the same in both, the cut's word where
`by` is `["screen", "feet"]`, the body's reading as it stood where it is `["order"]`; `lines.*.bob`,
`lines.*.on` and `on` carry `top_line`, the line that stood. The record over the feet's `bob` and `on`
record `over`, the row it was read over (`reach` or `sole`). No key in the record tells a right hold from a
false one.
