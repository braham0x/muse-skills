# Verify Computed Proofs

## Verify against the authoritative formula

- Read the authoritative formula from the contract source or the contract itself before you trust a locally computed result.

- Compare each candidate proof against that exact formula, rather than against a local copy of the formula alone.

- Re-verify the formula and the puzzle seed after you rebuild or change the search program, before you trust any result from the new build.

- Treat a result that passes only a local check as untested, and do not report it as ready or submit it.

## Isolate each search run

- Clear the search buffer before you start a new run, so candidates from an earlier run cannot pass a later check.

- Keep candidates from different runs in separate state, and discard any candidate whose run cannot be identified.

- Test the rebuilt search program with a known candidate before you run a full batch, so a stale buffer or a changed formula shows up early.

## Resume from the verified checkpoint

- Resume a continued or spare search from above the highest verified result, rather than from zero.

- Record the highest verified result as the checkpoint, and update it only after verification against the authoritative formula.

- Restart the current search variant after a stop, and check that the restarted job is the variant you intend to run rather than a superseded one.

## Report only verified results

- Report a batch as ready only after every proof in it passes the authoritative check.

- State how many proofs passed the authoritative check, and how many were discarded for failing it, when you report progress.

- Hold a batch back when verification is incomplete, and say what remains unverified instead of presenting the batch as ready.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build a small verified batch first, and use it to prove the formula, the buffer handling, and the resume point before a long search.

- Keep a separate verified spare batch ready, so a failed proof in the main batch does not leave you without a replacement at a timed window.

- Pause a search at a verified checkpoint when the window is not live, rather than letting unverified candidates accumulate.
