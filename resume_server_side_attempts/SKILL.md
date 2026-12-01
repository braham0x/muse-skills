# Resume Server-Side Attempts

## Treat a lost reply as unknown

- Treat a lost or timed out reply as unknown instead of failed, because the server may have accepted the answer before the reply was lost.

- Ask the server for the current attempt and stage before you retry a submit or create a new attempt, and continue from the stage the server reports.

- Create a new attempt only when the server says no attempt exists, because a second create can collide with the attempt that is already running.

- Fetch the next puzzle or next step from the server state you just read, and do not replay a submit the server already accepted.

- Stop and report the attempt as stranded when the server gives no puzzle and no next stage, instead of looping on the same submit.

## Check the live fields before you act

- Read the actual response fields the server sends before you write code that depends on a field, and test the check against a real live response.

- Poll the live window or status field the server actually returns, and treat a missing field as a broken check instead of a closed window.

- Log the raw response for the first live window you watch, and compare the fields you read against the fields the server sent.

## Retry a partial fetch and stagger under load

- Retry a short or cut off fetch with more tries and a longer wait before you declare the attempt lost, because a busy server can drop a connection at the start of a window.

- Wait after a window opens before you start the first attempt, so your request does not land in the first rush, and lengthen that wait when the server keeps dropping connections.

- Lengthen timeouts and add retries in small steps after each live failure, and record which change fixed which failure so the next failure does not undo it.

## Keep test runs off production state

- Point every test run at a separate test record, and never let a test write to the file that tracks which real attempts were already tried.

- Restore the production record after a test that touched it, and check the restored record before the next live window opens.

- Run a mock of the resume path first, and label the path as mock tested until a live attempt completes through it.

## Report a gap you cannot close

- Say plainly when a machine outage hid a window, because no check inside the machine can run while the machine is down.

- Report what was missed, what was kept, and what resumes on return, instead of claiming the watcher ran through the outage.

- Bring a repeated failure at the same stage to the user with the stage where it stops, and stop restarting the same failing step.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pair this skill with [Durable Background Work](~/workspace/custom-skills/durable_background_work/SKILL.md) for checkpointing and a scheduled liveness check, and use this skill for the attempt itself.

- Offer a shorter first live window that proves the resume path before you rely on it for a window that cannot be repeated.
