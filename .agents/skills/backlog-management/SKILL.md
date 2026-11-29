---
name: backlog-management
description: 'Create an epic, slice it into tickets and optionally push them to GitHub issues. Use when the user wants to write an epic, break work into tickets or stories, plan a backlog, turn a meeting transcript into tickets, or push local tickets under docs/tickets/ to GitHub.'
argument-hint: 'Short idea for the epic, a meeting transcript file, or a docs/tickets/<epic-slug> folder to push'
---

# Backlog Management

Turn an idea into a refined epic plus INVEST tickets, stored as Markdown under `docs/tickets/<epic-slug>/`, then offer to push them to GitHub issues. Write only under `docs/tickets/`; this skill plans work and leaves code untouched.

If the user points at an existing `docs/tickets/<epic-slug>/` folder and asks to push, run Step 0, then jump to Step 5.

## Interview style

Sessions are **compact**: one epic with its tickets in about 30 minutes. A session always produces exactly one epic; any other theme that surfaces is listed under *Next epics* in `notes.md` for a later session. Every interview in this skill works the same way:

- **Draft first.** Start each step by drafting everything you can infer from the idea, any transcript, the codebase and docs. Ask only about what the draft cannot settle.
- **Question budget**: Step 1 at most 5 questions, Step 3 at most 3, Step 4 at most 2 per ticket. Ask the highest-impact gaps first. When the budget is spent, list what is still unknown as open questions in `notes.md`.
- One question per message. Offer options A / B / C and mark the recommended one in **bold** with a one-line reason. "ok" accepts the recommendation; "decide the rest" accepts every remaining recommendation in the step.
- Facts are your job: look them up in the codebase and docs. Decisions are the user's. Personas, thresholds, third-party choices, deadlines and named teams come from the user or a transcript; an unknown persona is always the first question.
- An interview is done when the draft has no gaps left or the budget is spent.

## Meeting transcripts

The user may supply one or more transcripts (a file path or pasted text) at any point. Read each in full, then before the next interview:

1. Extract, per focus area of Steps 1, 3 and 4: decisions, personas, scope and out of scope, dependencies, acceptance criteria, risks, and questions left open in the meeting.
2. Present the extraction as one table: focus area, what the transcript says, short supporting quote or timestamp. Mark contradictions and anything said tentatively ("maybe", "we could") as **unconfirmed**.
3. The user confirms or corrects the table in one reply. Confirmed rows count as answered; the interview then covers only uncovered focus areas and unconfirmed rows.
4. If the transcript covers several independent themes, propose one epic per theme; the user picks one for this session and the rest go under *Next epics*.

**Mid-flow.** When a transcript arrives after files are written, pause the current step and add a column to the table: what the files already say. Mark each row **new**, **matches** or **conflicts**. For every conflict, the user decides which version wins. Then:

- Apply approved changes to the files they touch (`epic.md`, earlier tickets) and re-run the validation checklist on each.
- If the changes alter the slicing (a slice added, removed or merged), go back to Step 3 for the affected slices only.
- Otherwise resume the paused step. The confirmed rows now pre-fill the remaining tickets' drafts.

Files that already have an `issue` number are updated on GitHub at the next push.

Ticket content restates decisions in the writing rules' voice: no verbatim quotes and no attendee names. In `notes.md`, list each transcript used and which decisions came from it.

## Step 0 — Project name

Find the project name used in every introduction (`*As the* <project name> <persona>`):

1. The `project` field of any existing `docs/tickets/*/epic.md`.
2. Otherwise, propose the name from the README's first heading (or the repository name) and confirm it with the user once.

Done when: the project name is known.

## Step 1 — Epic interview

Focus areas:

- Personas and their goal and outcome
- Background and motivation
- Scope: what is in, what is explicitly out
- Dependencies on other teams or systems
- Materials and reference links
- INVEST minus Small (see [breakdown-patterns.md](breakdown-patterns.md)). The usual failure is **Valuable**: a task dressed as an epic. Surface it.
- Size: if the epic spans independent themes, propose separate epics with a one-line rationale; the user decides.

Then present a summary (persona, goal, outcome, scope, out of scope, dependencies) and wait for approval.

## Step 2 — Write the epic

Read [epic.md](epic.md). Derive `<epic-slug>` from the title (kebab-case) and write `docs/tickets/<epic-slug>/epic.md` in one go from that template. Run the validation checklist below and fix every failure.

Done when: `epic.md` passes validation.

## Step 3 — Break the epic into tickets

Read [breakdown-patterns.md](breakdown-patterns.md). Focus areas:

- Dominant splitting pattern, proposed with a one-line rationale
- Unknowns the pattern surfaces (middle workflow steps, the operations behind "manage", non-functional thresholds, third-party choices)
- Whether a `[Spike]` slice must come first

Present the proposal as a numbered list: title, introduction, blocked by. Aim for 3–6 slices; if the epic needs more, propose splitting the epic instead. Ask whether the granularity and dependencies are right; at most two revision rounds, then the user approves.

Then read [ticket.md](ticket.md) and write one file per slice, `docs/tickets/<epic-slug>/NN-<ticket-slug>.md` (`01`, `02`, … in creation order: most independent and highest-value first, every slice after the slices it is blocked by). Each file holds only frontmatter and the introduction at this point.

Write `docs/tickets/<epic-slug>/notes.md`: the pattern chosen and why, alternatives rejected, slices merged or split, open questions.

Done when: every approved slice has a file and `notes.md` exists.

## Step 4 — Refine all tickets in one pass

1. Draft every ticket in full from [ticket.md](ticket.md), using the epic, the breakdown answers and any transcript. Focus areas: acceptance criteria completeness and testability; out of scope; dependencies; technical approach at module or workflow level; testing approach.
2. Ask the questions that block a required section, within the budget of 2 per ticket, prefixing each with the ticket ("Ticket 2: …").
3. Present one review: per ticket, the title, acceptance criteria and a one-line technical approach, with assumptions in *italics*. The user corrects any ticket in one reply. If a ticket turns out to hold independent deliverables, propose a split; on approval add the new file and renumber the files after it, updating `blocked-by`.
4. Write every ticket file and run the validation checklist on each, fixing every failure.

Done when: every ticket file in the folder passes validation.

## Step 5 — Offer the push

Show a table of the folder: file, type, title, existing issue number (if any). Ask:

- **A) Push everything to GitHub issues**
- B) Keep it local for now

On A, read [push.md](push.md) and follow it. On B, tell the user the files are in `docs/tickets/<epic-slug>/` and that invoking this skill with that folder pushes them later.

Finish with a summary: files written, issues created or updated, open questions from `notes.md`.

## Writing rules

- **Title**: clear and professional, 8 words maximum (flag a longer one and ask the user to shorten it), first character uppercase, at least two words. Spike tickets start with `[Spike] ` (capital `S`, one space).
- **Audience**: every section except *Technical Notes* and *Testing Notes* is written for non-technical readers (product managers, business analysts, stakeholders): business names for concepts, with no code formatting, identifiers, field names or class names.
- **Layout**: the introduction has no heading. Every other section is a `## <Heading>` line with content starting on the very next line, and one blank line between sections. Use only the sections the template defines; leave out an empty optional section.

## Validation checklist

Run every check on the file and report each failure before fixing it.

1. **Frontmatter**: `type` and `title` set. In `epic.md`, `project` set. In tickets, every `blocked-by` number names an existing file in the folder with a lower number.
2. **Title** follows the title rule above.
3. **Introduction**: exactly three non-empty lines, `*As the* <project name> <persona>` (persona non-empty; `*As a*` fails), `*I want* <goal>`, `*So that* <outcome>`.
4. **Sections**: every section the template marks *required* is present and non-empty; no section outside the template.
5. **Acceptance criteria** (tickets): every line matches `- ACNN: <text>`, with `NN` two digits starting at `01`, sequential with no gaps; 1–15 items.
