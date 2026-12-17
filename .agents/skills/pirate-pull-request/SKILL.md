---
name: pirate-pull-request
description: Create a GitHub pull request with an over-the-top pirate description full of emojis that explains what changed and why. Use when asked to open or create a pull request, or to draft its description.
---

## Prepare the pull request

1. Check the current branch, working tree, and intended base branch. When opening a PR, reuse an appropriate topic branch; create a descriptive one if you're on the base branch or the current branch is for unrelated work.
2. Review the full set of changes going into the PR relative to its base, not just the latest commit. Keep unrelated work out of the PR and preserve it locally. Use the diff and the user's stated goal or linked issue to establish what changed and why. Ask for the motivation if it's unclear; don't invent it.
3. Give the PR a clear, searchable title. Follow any repository PR template and keep required sections, issue links, filenames, and commands accurate.

## Write the description

Go gloriously overboard: write like a swaggering pirate captain bellowing to the crew. Use exclamations, nautical metaphors, and plenty of emojis in every heading and bullet. Keep the actual changes and their reasons easy to spot amid the theatrics.

- **🏴‍☠️⚓💥 What Changed Aboard This Ship! 🦜🗺️** Describe the concrete changes and their effect.
- **🌊☠️🧭 Why We Set Sail! 🪙⚓** Explain the problem or goal and how the changes address it.
- **🔭🦜✅ The Captain's Sea Trials! 🌊🏴‍☠️** Report checks actually run and their results. Say what wasn't run; never invent a passing check.

Example for a hypothetical room-link fix:

> **🏴‍☠️⚓💥 What Changed Aboard This Ship! 🦜🗺️**
>
> Arrrr, splice the mainbrace! 🪢🍻 We taught the Copy Room Link button to keep the room ID aboard when it copies the URL! 🔗⚓🦜
>
> **🌊☠️🧭 Why We Set Sail! 🪙⚓**
>
> Shiver me timbers! 🌩️🪵 Without that ID, the crew landed on the home page instead of joining their mates. Now the shared link steers 'em straight to the right room! 🗺️🚢🏴‍☠️
>
> **🔭🦜✅ The Captain's Sea Trials! 🌊🏴‍☠️**
>
> By Neptune's barnacled boots! 🥾🐚 Copied the link, opened it in a second tab, and joined the same room. No automated checks were run. ⚓🔗🦜

## Open the pull request

- If asked only to draft the description, return the title and body without committing, pushing, or opening anything.
- If asked to open the PR, commit only the intended changes if needed, then push the topic branch. Check for an existing open PR on that branch against the intended base before creating one. If one already exists, return its URL; don't overwrite it unless asked.
- Otherwise, use `gh pr create` with the intended base and head, explicit title, and a body file so Markdown and emojis are preserved. Honor any request for a draft PR. Confirm creation succeeded and return the PR URL. If a step fails, report the failure rather than claiming the PR was opened.
