# Agent guide: Planning Poker

## Keep this guide current

**Update `AGENTS.md` in the same change whenever you make an important change to this project.** This includes changes to architecture, scope or sources of truth, backend integration, repository layout, deployment, or development and verification workflows. Before finishing, check whether any guidance here is now missing or stale. Record durable decisions and remove obsolete guidance; keep feature details in the backlog and protocol details in the API contract.

## Scope and sources of truth

- Planning Poker lets teams join a shared room, vote privately, then reveal estimates together. This repository owns the frontend only; the backend is maintained separately.
- Use the project backlog's epics, stories, and acceptance criteria as the source of truth for features, UI, and behavior. [`.backlog/config.json`](.backlog/config.json) points to the GitHub project; this template ships with a placeholder project number. Confirm the intended project if it has not been configured instead of guessing requirements.
- Use the [API contract](docs/api-contract.md) as the source of truth for the WebSocket protocol. See the [README](README.md) for onboarding and deployment context.

## Architecture

- Build the entire application as a single HTML file containing all HTML, CSS, and JavaScript.
- Use plain HTML, CSS, and vanilla JavaScript only. Do not introduce frameworks, build systems, bundlers, or preprocessors.
- The deployment target is GitHub Pages. Keep the frontend static and the backend separate. This template does not yet ship an application entry point, test suite, or deployment workflow; do not assume there is a build step.

## WebSocket invariants

- The frontend generates a valid room ID. The first connection creates the room and becomes host; later connections using that room ID join it.
- `welcome` supplies the current connection's user ID. Replace local room state with each full `state` snapshot and derive host controls by comparing that user ID with the latest `hostId`. The server enforces host-only actions and can promote another host when the current one leaves.
- Votes are strings. Before reveal, room snapshots expose only `hasVoted` and send `votes: null`. Do not expose other participants' vote values before reveal.
- Leaving means closing the socket. Reconnecting is a fresh join with a new identity, not a resumed session; do not assume the prior vote or host role survives. Empty rooms are discarded.

## Working in this repository

- Reusable agent skills live in [`.agents/skills/`](.agents/skills/). Local backlog files (except the tracked config) and files under `transcripts/in/`, `transcripts/out/`, and `transcripts/archive/` are ignored. Do not force-add them.
- Use the [create-pull-request skill](.agents/skills/create-pull-request/SKILL.md) whenever the user asks to create a PR or pull request. Create a feature branch when working from the base or default branch, and commit local changes only when the user explicitly asks to include them.
- For frontend changes, verify the relevant acceptance criteria in a modern browser. For multiplayer behavior, use separate clients in the same room and exercise the affected paths, such as vote privacy, reveal/reset, host handoff, or reconnecting as a new user.
