# Inspect Embedded Source Content

## Inventory every part of the source file

- List every file the user supplied for the generation before you read any of them.

- Open each supplied file in full instead of reading only its visible text or its first pages.

- Extract the embedded parts of a document, a spreadsheet, a deck, or an archive, and list what each part holds.

- Treat a file as unread until you have listed its embedded images, its hidden slides, its hidden sheets, its comments, and its attachments.

- Say which parts you could not open, and do not generate from a file with unopened parts until the user decides how to proceed.

## Read every embedded and hidden image

- Read every embedded and hidden image yourself with `muse.read` before you use it as a reference.

- Describe what each image shows, including the face, the hair, the clothing, the pose, and the expression of any character in it.

- Record which image belongs to which scene, line, or step, so a later check can repeat the same mapping.

- Treat an overlay graphic as a separate item with its own place, and record the scene where it belongs.

- Do not use a placeholder face or a generic character when a reference image exists in the source.

## Verify the main character and references before generating

- Identify the main character or narrator from the reference images before you generate the first scene.

- Check the face, the hair, the eyes, and the smile against the reference, and use that face in every scene where the character appears.

- Test the first few scenes and show the user the result before you generate a large batch.

- Stop and correct the reference when a test or the user shows the face is wrong, and do not keep generating with the wrong face.

- Apply a user rule about variety or expression to every later scene, and record that rule with the reference.

## Report what you could not open

- Tell the user in plain text when a part of the source could not be opened, and name the part and the reason.

- Ask the user for the missing reference or for a readable copy when the missing part decides the result.

- Do not claim a source was fully read when any embedded or hidden part stayed unopened.

## Available connectors

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the source files the user supplied.

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading a document in place when the file lives in Google Docs.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user to point to the reference image directly when a source file holds many images and the main reference is unclear.

- Generate a small test batch first when a large batch would be costly to remake after a wrong reference.

- Pair this skill with [Verify Video Content From Frames](~/workspace/custom-skills/verify_video_frames_before_posting/SKILL.md) when the output is a video, and let each skill check its own side of the work.
