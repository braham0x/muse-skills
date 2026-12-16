# Clarify Which Product Before Acting

## Name the candidates before you act

- Stop before you act, schedule, fund, or set up anything when a go-ahead, a funding question, or a build order could fit two or more live products.

- List each candidate product in plain text with what the request would mean for that product and what funding or action it needs.

- Name the product you think the user means only as a guess, and say what would confirm it.

- Wait for the user to pick one product before you run a command, create a job, spend money, or move funds.

- Treat "lets do it", "how do i fund", "go ahead", and "do it" as ambiguous when more than one product is live, and never answer them from the most recent product alone.

## Clarify the role before you act

- Stop before you propose using, buying from, or boosting through a third party product when the user is building, selling, or supplying that same kind of product.

- Name the role you think the user is playing, builder, supplier, or customer, and say what would confirm it.

- Treat the user as the builder when they have said they are building their own version, and trace a third party product read only to learn the supplier or method behind it, never as a place for the user to shop.

- Wait for the user to confirm the role before you ask which third party site to use, propose a purchase through it, or run a boost through it.

- Say plainly when an earlier proposal treated the user as a customer of a product they are building, what it proposed, and what you changed.

## Ask one short question

- Ask a single question that names the products and asks the user to pick one.

- Keep the question short enough to answer with one product name.

- Do not bury the question inside a long report or a list of other questions.

- Repeat the pick back in plain text once the user chooses, and act only on that product.

- Use a new detail from the user to narrow the list, and ask again when it still leaves two or more products.

## Record the pick and act only on it

- Record the chosen product and the confirmed role, the funding amount or action, and the destination before you act.

- Act only on the chosen product, and do not start work on the other candidates in the same turn.

- Stop the first action when the user switches products, and confirm the switch before you start the second one.

- Say plainly when an earlier action was for the wrong product, what it did, and what you changed.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Act directly when only one product is live, and say which product you acted on.

- Act directly on the builder role when the user has already said they are building their own version, and say that you are acting as their builder, not as a customer.

- Confirm the product and the amount back in one line when the user names both in the same message, and then act.

- Pair this skill with [Verify On Target Before Declaring Done](/home/hatch/workspace/custom-skills/verify_on_target_before_declaring_done/SKILL.md) when a funding step has a live target to check, and confirm the action landed on the chosen product before you report it done.
