# Verify On The Target Side Before Declaring Done

## Check the destination constraints first

- Name the destination where the user will open, upload, install, or use the result before you package or build it.

- Read the destination limits for that use, such as one item per upload, a character limit on a description, a file size limit, or a required format.

- Package the result to fit those limits on the first delivery instead of packaging a tidy bundle and fixing it after the user reports a failure.

- Test one packaged item against the real destination rule when a rule is unclear, and record the rule you found for the next delivery.

## Prove it on the target side

- Treat a builder side check as proof of your side only, never as proof the user side works.

- Run the check the user will run, on the account, chat, device, or upload flow the user will use.

- For a bot, confirm the exact user chat is allowed to use it and ask the user to send the first message, then confirm the reply arrived before you call the bot live.

- For a file the user must open or upload, confirm the user can open or upload the delivered copy before you call the delivery done.

- For a live account or signup, use the live signup result instead of a handle or availability check.

## Check what already exists before you assume it is missing

- Search the workspace, the config paths, and the conversation for a key, a file, a login, or a credential the user already gave you before you say it is missing.

- Ask the user only after that search finds nothing, and name the places you searched.

- Wire the existing item in and test it with a harmless read before you build a mock or a replacement around its absence.

- Record which model, version, or endpoint actually works when the first one you tried is dead, and use the working one for the next run.

## Correct a false done claim at once

- Tell the user in plain text as soon as a target side check or the user shows a done claim was wrong, and say what actually happened.

- Fix the delivery, the allowlist, or the wiring on the same day when the fix is known, and do not defend the first claim with the builder side check that produced it.

- Re-run the target side check after the fix and report what that check showed before you call the work done again.

## Available connectors

- [Telegram](~/workspace/custom-connectors/custom.telegram/CONNECTOR.md) for proving a bot answers the exact user chat through the Bot API.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a small test delivery first when the destination rule is unknown, so one failed upload teaches the rule before a large batch is packaged.

- Offer to watch the user run the first target side check with you, so a failure is seen at once instead of reported later.
