# Audit Execution Readiness Before Reporting

## Trace the path to the first real action

- List every step between the current state and the first real action the user authorized, such as a live trade, a posted item, a sent order, or a completed claim.

- Check each input the system reads and confirm it is present and non empty, including watchlists, allowlists, account lists, and config values.

- Check each gate the system applies and confirm it can pass with the current inputs, including any quorum or count threshold measured against the size of the tracked set.

- Check the execution state itself, including funding, enabled and dry run flags, credentials, and the destination account or channel.

- Treat an empty input or an unreachable gate as a defect in the setup, not as a normal quiet result.

## Fix what is yours to fix

- Fix every blocker that sits inside the authorization the user already gave, without asking the user to supply what you can research, load, or verify yourself.

- Verify loaded inputs against a live source before you rely on them, and record when they were checked so stale inputs get refreshed.

- Keep safety rules exactly as the user set them while you fix readiness blockers.

- Bring the user a single standalone decision when a blocker needs a rule change, funding, or an approval only the user can give, and state the exact change and what it does not change.

- Re run the readiness trace after each fix, because fixing one blocker often exposes the next one behind it.

## Report the real state, not a substitute

- Report progress against the real action the user asked for, and name the remaining blocker and its owner in plain text.

- Present paper, shadow, or simulated tracking as progress only when the user asked for that mode, and label it as simulation when you do.

- Say plainly when a system cannot act yet and why, instead of reporting quiet runs or clean skips as if the system were working.

- Give the one next step that unblocks the real action, and separate what you will do from what only the user can do.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Run one harmless end to end pass in dry run mode to prove every gate can pass before the system goes live.

- Keep a short readiness checklist beside the system config and update it whenever an input, gate, or credential changes.
