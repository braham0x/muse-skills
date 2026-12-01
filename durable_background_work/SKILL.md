# Durable Background Work

## Set up a resumable job

- Write progress to a file before you start a long search or computation, so a restart can pick up where the last run stopped.

- Record the start point and the last completed checkpoint in that file, and update the checkpoint as work advances.

- Keep the work itself in a file that survives a restart, and keep the running process separate from the saved state.

- Split a long job into checkpoints that are small enough to resume without redoing hours of work.

## Add a scheduled liveness check

- Create a scheduled check with `cron.add` that runs often enough to catch a stop before the user has to ask about it.

- Make the check read the checkpoint file and look for a live process, and restart the job from the last checkpoint when the process is missing.

- List the scheduled check with `cron.list` after you create it, and confirm it is still listed after any machine change.

- Do not rely on a single background process as the only way a long job stays alive, because that process does not survive a machine restart.

## Keep scheduled job scripts durable

- Store every script and helper a scheduled job needs under a durable workspace path, and never under /tmp alone.

- Keep the approved script in that durable path after the user approves it, so a machine reboot does not force a fresh download.

- Add a startup check that restores the durable script after a reboot and reports whether the restore worked.

- Keep the approval gate for a freshly downloaded script, and treat a durable approved copy as already approved for its next run.

- Tell the user in plain text when a scheduled job was lost to a reboot, when it was restored, and which run was missed.

## Report a stop and a restart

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

- Offer to pause the job and save its checkpoint when the user needs the machine for other work, instead of letting it compete for resources.
