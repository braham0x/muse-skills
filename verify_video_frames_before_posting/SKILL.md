# Verify Visual Content From Its Own Evidence

## Inventory every part of the source before you generate

- List every file the user supplied for the generation before you read any of them.

- Open each supplied file in full instead of reading only its visible text or its first pages.

- Extract the embedded parts of a document, a spreadsheet, a deck, or an archive, and list what each part holds.

- Treat a file as unread until you have listed its embedded images, its hidden slides, its hidden sheets, its comments, and its attachments.

- Tell the user in plain text which parts you could not open and why, and do not generate from a file with unopened parts until the user decides how to proceed.

- Read every embedded and hidden image yourself with `muse.read` before you use it as a reference.

- Describe what each image shows, including the face, the hair, the clothing, the pose, and the expression of any character in it.

- Record which image belongs to which scene, line, or step, so a later check can repeat the same mapping.

- Treat an overlay graphic as a separate item with its own place, and record the scene where it belongs.

- Do not use a placeholder face or a generic character when a reference image exists in the source.

- Ask the user for the missing reference or for a readable copy when the missing part decides the result.

- Do not claim a source was fully read when any embedded or hidden part stayed unopened.

## Reproduce the reference template before you produce

- Treat an example, a template, a storyboard, or an earlier finished piece the user points to as the specification when they ask for something similar, and open that actual artifact again instead of working from a summary of it.

- Write down what stays the same and what changes before you produce anything, using the split the user gives when they give one, such as the same format and process with a different character or design, and change only the elements the user named as different.

- Extract the structure at the template granularity, including units per script or scene, pacing per unit, recurring title cards, overlays, callouts, and text placement.

- Generate the intermediate artifact in the same format for each new input before final production when the template has one, such as a storyboard with one row per short line, and build the final piece from that artifact.

- Compare the unit count of the new breakdown against the template before you generate scenes, and redo the breakdown when it collapses the template granularity, such as one scene per paragraph where the template breaks the material into many short rows.

- Answer a memory check about the steps, the process, or the reference being copied by naming the template artifact and its format elements, and reopen the reference before you start when you cannot name them.

## Sample frames across the whole clip

- Treat a transcript, a caption, a title, or an audio score as evidence about sound and words only.

- Never use audio evidence to claim what a video shows, what game is on screen, who is in frame, or where a scene takes place.

- Treat a ranking, a score, or a moment picked from audio as unranked for visual content until frames confirm it.

- Extract stills from the start, the middle, and the end of each cut clip, plus at least one still from each distinct segment inside the clip.

- Sample the source region the same way before you cut, because one checked minute does not prove the hours around it.

- Read every sampled still yourself with `muse.read` and describe only what you can see in the stills.

- Sample more stills when the first set mixes scenes, when the picture is dark or static, or when the audio suggests a change the stills do not show.

## Judge only what the visual evidence shows

- Identify the main character or narrator from the reference images before you generate the first scene.

- Check the face, the hair, the eyes, and the smile against the reference, and use that face in every scene where the character appears.

- Test the first few scenes and show the user the result before you generate a large batch.

- Stop and correct the reference when a test or the user shows the face is wrong, and do not keep generating with the wrong face.

- Apply a user rule about variety or expression to every later scene, and record that rule with the reference.

- Call a clip gameplay only when the sampled frames show the game itself across the clip, not a menu, a loading screen, a reaction face, or a room.

- Reject a clip when the frames show a different activity from the claimed content, even when the audio matches the claim.

- Mark a clip as inconclusive when the frames are unclear, when a scene changes between samples, or when a still cannot be read, and do not upgrade an inconclusive clip on audio alone.

- Record the verdict, the sampled times, and what each still showed, so a later check can repeat the same frames.

## Gate generation, queueing, and posting on the verdict

- Queue, schedule, describe, or post a clip as specific visual content only after its frames pass the check in this skill.

- Keep a rejected clip out of the queue and out of every posting run, and keep an inconclusive clip out until new frames resolve it.

- Check the final exported file, not only the source, because a cut can shift the picture after the source check.

- Tell the user in plain text when a clip was rejected or marked inconclusive, with the times and the frames that decided it.

- Correct a published description as soon as a frame check or the user shows the claim was wrong, and say what the frames actually show.

- Do not defend the first claim with the transcript or the audio score that produced it.

- Remove or replace the wrong clip only on the user decision for that clip, and report the removal or replacement after it happens.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the source files the user supplied.

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading a document in place when the file lives in Google Docs.

- [Social Publishing](/opt/muse/skills/social-publishing/SKILL.md) for the approval and posting gate a verified clip still has to pass.

- [Transcribe Recordings](/opt/muse/skills/transcribe-recordings/SKILL.md) for the audio side of a clip, which never proves what the frames show.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to point to the reference image directly when a source file holds many images and the main reference is unclear.

- Pair this skill with [Transcribe Recordings](/opt/muse/skills/transcribe-recordings/SKILL.md) when you need both the words and the picture, and let each side prove only its own part.

- Check the source region first when a long recording mixes activities, so you cut from a region the frames already prove.

- Ask the user to confirm a borderline clip before you queue it, instead of posting a clip the frames leave in doubt.
