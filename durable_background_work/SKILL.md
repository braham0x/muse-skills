# Durable Background Work

## Set up a resumable job

- Write progress to a file before you start a long search or computation, so a restart can pick up where the last run stopped.

- Record the start point and the last completed checkpoint in that file, and update the checkpoint as work advances.

- Keep the work itself in a file that survives a restart, and keep the running process separate from the saved state.

- Split a long job into checkpoints that are small enough to resume without redoing hours of work.

- Resume a continued job from the last checkpoint, and check that the restarted job is the variant you intend to run rather than a superseded one.

## Reconcile an interrupted server attempt before you retry

- Treat a lost or timed out reply as unknown instead of failed, because the server may have accepted the answer before the reply was lost.

- Ask the server for the current attempt and stage before you retry a submit or create a new attempt, and continue from the stage the server reports.

- Create a new attempt only when the server says no attempt exists, because a second create can collide with the attempt that is already running.

- Fetch the next puzzle or next step from the server state you just read, and do not replay a submit the server already accepted.

- Stop and report the attempt as stranded when the server gives no puzzle and no next stage, instead of looping on the same submit.

- Read the actual response fields the server sends before you write code that depends on a field, and test the check against a real live response.

- Poll the live window or status field the server actually returns, and treat a missing field as a broken check instead of a closed window.

- Log the raw response for the first live window you watch, and compare the fields you read against the fields the server sent.

- Retry a short or cut off fetch with more tries and a longer wait before you declare the attempt lost, because a busy server can drop a connection at the start of a window.

- Wait after a window opens before you start the first attempt, so your request does not land in the first rush, and lengthen that wait when the server keeps dropping connections.

- Lengthen timeouts and add retries in small steps after each live failure, and record which change fixed which failure so the next failure does not undo it.

## Keep scheduled jobs durable and checked

- Create a scheduled check with `cron.add` that runs often enough to catch a stop before the user has to ask about it.

- Make the check read the checkpoint file and look for a live process, and restart the job from the last checkpoint when the process is missing.

- List the scheduled check with `cron.list` after you create it, and confirm it is still listed after any machine change.

- Do not rely on a single background process as the only way a long job stays alive, because that process does not survive a machine restart.

- Store every script and helper a scheduled job needs under a durable workspace path, and never under /tmp alone.

- Keep the approved script in that durable path after the user approves it, so a machine reboot does not force a fresh download.

- Add a startup check that restores the durable script after a reboot and reports whether the restore worked.

- Keep the approval gate for a freshly downloaded script, and treat a durable approved copy as already approved for its next run.

- Tell the user in plain text when a scheduled job was lost to a reboot, when it was restored, and which run was missed.

## Keep tests off production and report a gap

- Point every test run at a separate test record, and never let a test write to the file that tracks which real attempts were already tried.

- Restore the production record after a test that touched it, and check the restored record before the next live window opens.

- Run a mock of the resume path first, and label the path as mock tested until a live attempt completes through it.

- Say plainly when a machine outage hid a window, because no check inside the machine can run while the machine is down.

- Report what was missed, what was kept, and what resumes on return, instead of claiming the watcher ran through the outage.

- Tell the user in plain text when a job stopped, when it restarted, and what checkpoint it resumed from.

- Say what progress was kept and what work was lost, instead of reporting the job as if it had run without a break.

- Check the job again after a restart before you claim it is running, and say what that check showed.

- Stop restarting a job that keeps failing at the same checkpoint, and bring that failure to the user with the checkpoint where it stops.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer a shorter first run that proves the checkpoint and the restart work before you commit to a job that runs for days.

- Offer a scheduled check at a shorter interval when a stop would waste a lot of work, and a longer interval when progress is cheap to redo.

- Offer a shorter first live window that proves the resume path before you rely on it for a window that cannot be repeated.

- Offer to pause the job and save its checkpoint when the user needs the machine for other work, instead of letting it compete for resources.
