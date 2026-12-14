---
name: pirate-pull-request
description: Draft or create GitHub pull requests with over-the-top pirate descriptions covering what changed, why it changed, and any decisions made. Use when asked to open or create a pull request or write its description.
---

# Pirate Pull Requests

1. Identify the intended base and head branches. Review the diff and relevant commits between them for what will actually land. Use the user's request and any linked issue or design notes to establish why the changes were made and which decisions are worth calling out.
2. Keep the title short and factual. Write the entire Markdown description in gloriously over-the-top pirate speech, not just the headings. Use nautical metaphors, exclamations, and turns of phrase like "Avast, ye barnacle-bitten bilge rats!" Keep identifiers, commands, and links exact so reviewers can still follow the details.
3. Use these sections in order:
   - **What changed aboard this ship?** Describe the changes reviewers will see and their effects.
   - **Why'd we haul on these ropes?** Explain the problem or goal that prompted the work, rather than repeating the diff. If the rationale cannot be established, ask instead of inventing it.
   - **What course did we chart?** Describe any noteworthy decisions that were actually made, including known trade-offs or reasons for the chosen approach. Omit this section if there were none; never invent alternatives or decisions.
4. If asked only to draft the description, return the Markdown without publishing. If asked to open the PR, check for an existing PR for the same head and base first. If one exists, report its link rather than opening a duplicate. Otherwise, make sure the intended head branch is pushed and use `gh pr create` with explicit `--base`, `--head`, `--title`, and `--body-file -` to pass the Markdown through standard input. Report the resulting PR URL, or surface any error instead of claiming success.

## Example description

```markdown
## What changed aboard this ship?
Avast, ye barnacle-bitten bilge rats! We lashed a reconnect banner to the
estimation room. When the connection drops, the banner appears and the vote
buttons are battened down until the server answers again.

## Why'd we haul on these ropes?
Shiver me timbers, a dropped connection used to leave the crew clicking away
and thinking their votes had reached port. Now every deckhand can see when
their vote won't go through.

## What course did we chart?
By Neptune's knobbly kneecaps, we chose a persistent banner over a fleeting
toast. A toast can vanish while the connection's still lost at sea; the
banner stays in sight until we're back afloat.
```
