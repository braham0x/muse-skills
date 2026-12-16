# Vet Third-Party Skills Before Installing

## List what will be installed

- List every skill folder name and its source before you install anything from a third party collection.

- Count the folders in the list and compare that count with the folders you actually install, so a skipped or extra folder is visible at once.

- Read the description of each listed skill and group the list by what each skill does, so the user can see the set at a glance.

- Keep the list in plain text in the message to the user, and do not install from a zip or folder you have not listed.

## Flag code that can run or connect

- Open each skill folder and check whether it contains a script, a helper, an MCP server config, or a tool that runs code on the machine.

- Flag every skill that can run code, call an external service, or connect through MCP in the list, and name what it can run or reach.

- Treat a skill with no readable instructions or with instructions you cannot verify as unvetted, and keep it out of the install set.

- Do not claim a set is verified when you have only counted its folders, and say which checks you ran and which you did not run.

## Get explicit approval before installing

- Send the grouped list with the flagged skills marked, and ask the user to approve that exact set before you install any of it.

- Wait for the user to say yes to that set in their own words, and do not treat a yes to a different set as approval for this one.

- Install only the approved set, and bring any skill added after approval back to the user as a new approval request.

- Record the approved set and the date of approval in plain text, so a later install can be checked against it.

## Install in a small vetted batch and verify

- Install the approved skills in a small batch first when the set is large, and check that each installed skill loads before you install the next batch.

- Read back the installed folder names after the install and compare them with the approved list, and remove any folder that was not approved.

- Tell the user in plain text how many skills were installed, which flagged skills were included, and which skills were left out.

- Correct a wrong install claim at once when a later check shows a skill was not installed, was installed unapproved, or does not work as described.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Offer to install only the skills for the task at hand first, and add the rest later after they prove useful.

- Offer a plain text summary of the flagged skills with their risks, so the user can approve the safe set and hold the risky set for later.
