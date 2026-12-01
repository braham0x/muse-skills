# Readable Action Delivery

## Confirm how the user can receive it

- Ask which device the user is reading on and which device will act on the item before you send a code, a link, an image, or a file the user must use.

- Ask whether images, cards, attachments, and formatted links display on that reading device when the item matters and the answer is not already known.

- Treat a short lived code as unusable until you know a delivery route the user can actually open on the reading device and act on from the acting device.

- Do not generate a code that expires in minutes until the delivery route is confirmed, because expiry turns a delivery problem into a second failure.

## Deliver files in a format and place the user can open

- Put files the user must open in Google Drive, and send the Drive copy instead of a sandbox folder link as the only route.

- Send images as PNG or JPEG, never as webp, unless the user asks for another format.

- Convert generated images to PNG or JPEG before you upload them, and treat the converted set as the delivered set.

- Confirm the user can open the Drive copy before you call the delivery done, and do not start another batch in the old format until that check passes.

## Deliver it as plain text

- Put the item itself in plain copyable text in the chat message, with no image, card, attachment, or formatted link as the only copy.

- Put each address, code, and value on its own line so the user can copy it exactly without extra formatting.

- State the expiry, the device that must act, and the one next action in plain text in the same message.

- Keep the plain text copy even when you also offer another format, so the message still works if the other format fails to display.

## Scope a live finding to the moment you checked it

- State what a live check showed at the time you checked it, and name the time of the check in plain text.

- Name the condition that would change the advice, such as a service returning to full operation or a login expiring, instead of treating the current state as permanent.

- Do not close a pending user action on a current state check alone when the action still matters if that condition changes, and say what would reopen it.

- Correct a closed action in plain text as soon as a later check shows the first advice was too broad, and say what changed and what the user must still do.

- Keep the correction in its own short message when it changes what the user must do, instead of burying it inside a long report.

## Ask a decision question on its own

- Send a yes-or-no question the user must answer in its own short message when the answer decides whether work is set up.

- Keep that message to the question, the one next action, and the deadline, and do not bury it inside a long report or a list of other results.

- Do not repeat the same question inside a long update after the user has missed it once, and send it again on its own instead.

- Confirm the answer was received in plain text before you claim the work is set up, and say what is set up and when it runs.

## Recover after a failed format

- Stop sending the reported format as soon as the user says an image, card, link, or message did not display, and do not send a larger or rehosted version of the same format as the next attempt.

- Ask one short question that changes the route, such as which device the user is reading on, whether another device or app can display the item, or whether plain text alone will work.

- Switch to the route the user confirms, and confirm in plain text that the new message contains no item in the failed format.

- Check that the user can see the new plain text item before you generate another short lived code, and start a fresh code only after that check passes.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with Custom Connectors and MCPs, or build a custom connector.

## Alternatives for better results

- Offer a second screen route when the acting device must scan something the reading device cannot show, such as opening a plain text address on a computer and scanning from a phone.

- Offer a direct tap or open route when the user is already on the acting device and cannot scan their own screen.

- Offer to wait for a display the user trusts, such as another app or device, instead of burning a short lived code on an unconfirmed route.
