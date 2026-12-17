# Planning Poker: Agent Guide

## Required: keep this guide current

**Update `AGENTS.md` in the same change whenever you make an important change to the project.** This includes changes to architecture, entry points, project layout, backlog or development workflow, API integration, testing, or deployment. Replace stale guidance, update the relevant source documentation, and keep this guide focused on durable facts future agents need.

## Project and sources of truth

- Planning Poker is an agile estimation app: teammates join a shared room, vote privately, reveal their votes together, and agree on an estimate.
- This repository owns the frontend only. See the [README](README.md) for workshop setup and deployment and the [API contract](docs/api-contract.md) for the separately maintained backend.
- Use the project backlog's epics, stories, and acceptance criteria for feature scope, UI, and behavior. [.backlog/config.json](.backlog/config.json) identifies the project and organization. The template's project number is a placeholder; if you need the backlog and can't identify it, ask rather than guessing requirements. Keep local backlog files out of Git.

## Architecture and verification

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Do not use frameworks (such as React), build systems, bundlers, or preprocessors. Use plain HTML, CSS, and vanilla JavaScript only.
- Target GitHub Pages as a static site. Don't assume a backend or server-side routing is available on the Pages host.
- The template does not yet include an app entry point, package manifest, automated test suite, or deployment workflow. Once the app exists, use a modern browser to verify changes against the relevant acceptance criteria. For room behavior, use multiple tabs to check joining, vote privacy before reveal, host-only reveal/reset, and host transfer on disconnect as applicable.

## WebSocket integration

- The [API contract](docs/api-contract.md) defines the endpoint, query validation, message shapes, and error handling. The frontend generates the room ID and chooses how to share it in a URL. The first connection creates the room and becomes host.
- Use `welcome.userId` to identify the local participant. Each `state` is a full snapshot: replace the previous snapshot and derive host status from the current `hostId`. Display names are not unique.
- Send vote values as strings. Before reveal, `votes` is `null`; use `hasVoted` for progress, not vote values. The room creator can provide a deck identifier; if omitted, the server does not choose a default.
- Expose reveal/reset controls only to the current host and handle errors returned by the server. To leave, close the socket; there is no `leave` message.
- Rooms are in memory. If the host leaves, the oldest remaining participant takes over. A reconnect is a fresh join, not a way to restore identity, a vote, or host privileges; empty rooms are discarded.

## Workshop workflows

- Use the [grilling skill](.agents/skills/grilling/SKILL.md) when asked to stress-test a plan or decision.
- Use the [pirate pull request skill](.agents/skills/pirate-pull-request/SKILL.md) when asked to open a PR or draft its description.
- Use the [process-transcripts skill](.agents/skills/process-transcripts/SKILL.md) for transcript work. Put originals in `transcripts/in/`, write summaries to `transcripts/out/`, and move originals to `transcripts/archive/` only after successful summarization. These folders are local-only; only their `.gitkeep` files are tracked.
