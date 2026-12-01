# Verify Video Content From Frames

## Treat audio as audio only

- Treat a transcript, a caption, a title, or an audio score as evidence about sound and words only.

- Never use audio evidence to claim what a video shows, what game is on screen, who is in frame, or where a scene takes place.

- Treat a ranking, a score, or a moment picked from audio as unranked for visual content until frames confirm it.

## Sample frames across the whole clip

- Extract stills from the start, the middle, and the end of each cut clip, plus at least one still from each distinct segment inside the clip.

- Sample the source region the same way before you cut, because one checked minute does not prove the hours around it.

- Read every sampled still yourself with `muse.read` and describe only what you can see in the stills.

- Sample more stills when the first set mixes scenes, when the picture is dark or static, or when the audio suggests a change the stills do not show.

## Judge only what the frames show

- Call a clip gameplay only when the sampled frames show the game itself across the clip, not a menu, a loading screen, a reaction face, or a room.

- Reject a clip when the frames show a different activity from the claimed content, even when the audio matches the claim.

- Mark a clip as inconclusive when the frames are unclear, when a scene changes between samples, or when a still cannot be read, and do not upgrade an inconclusive clip on audio alone.

- Record the verdict, the sampled times, and what each still showed, so a later check can repeat the same frames.

## Gate queueing and posting on the verdict

- Queue, schedule, describe, or post a clip as specific visual content only after its frames pass the check in this skill.

- Keep a rejected clip out of the queue and out of every posting run, and keep an inconclusive clip out until new frames resolve it.

- Check the final exported file, not only the source, because a cut can shift the picture after the source check.

- Tell the user in plain text when a clip was rejected or marked inconclusive, with the times and the frames that decided it.

## Correct a wrong claim at once

- Correct a published description as soon as a frame check or the user shows the claim was wrong, and say what the frames actually show.

- Do not defend the first claim with the transcript or the audio score that produced it.

- Remove or replace the wrong clip only on the user decision for that clip, and report the removal or replacement after it happens.

## Available connectors

- [Social Publishing](/opt/muse/skills/social-publishing/SKILL.md) for the approval and posting gate a verified clip still has to pass.

- [Transcribe Recordings](/opt/muse/skills/transcribe-recordings/SKILL.md) for the audio side of a clip, which never proves what the frames show.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Pair this skill with [Transcribe Recordings](/opt/muse/skills/transcribe-recordings/SKILL.md) when you need both the words and the picture, and let each side prove only its own part.

- Check the source region first when a long recording mixes activities, so you cut from a region the frames already prove.

- Ask the user to confirm a borderline clip before you queue it, instead of posting a clip the frames leave in doubt.
