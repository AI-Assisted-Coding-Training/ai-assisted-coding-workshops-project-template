# Ticket Template

```md
---
type: ticket
title: <title>
blocked-by: []
issue:
url:
---
*As the* <project name> <persona>
*I want* <goal>
*So that* <outcome>

## Acceptance Criteria
- AC01: ...

## Out of Scope
...

## Technical Notes
...

## Testing Notes
...
```

`blocked-by` lists ticket numbers in the same folder, e.g. `[01, 03]`. `issue` and `url` stay empty until [push.md](push.md) fills them.

## Title

Starts with an action verb ("Add", "Create", "Update", "Fix", "Implement", "Investigate") and says specifically what will be done.

## Sections

### Introduction — required

- **Persona**: who interacts with the system; **Goal**: what the ticket gives them; **Outcome**: why it matters
- No technical detail

### Acceptance Criteria — required

- Each item: `- AC01: <criterion>`, numbered `01`, `02`, … with no gaps; 15 at most
- Specific, measurable and observable by a user
- Past tense, as a completed outcome ("Export completed for…")
- No full stop at the end
- Business language: no file names, paths, field names, environment variables, library calls or schema concepts

| Instead of                                            | Write                                                           |
| ----------------------------------------------------- | --------------------------------------------------------------- |
| `Order saved to the orders table with status=PENDING` | `Order recorded as awaiting payment`                            |
| `If API_TOKEN is not set, a clear error is shown`     | `User informed with a message when the access token is missing` |

### Out of Scope — optional

Related items explicitly excluded from this ticket.

### Technical Notes — required

Actionable items in the imperative: components or services involved, architecture decisions, constraints, prerequisites, technologies or patterns to use. Name modules or workflows, not classes or functions, which go stale quickly.

### Testing Notes — required

Actionable items in the imperative: test types (unit, integration, end-to-end), edge cases, manual steps where needed.

## Example

```md
*As the* Acme Portal customer
*I want* to download my invoices as a single PDF
*So that* I can file them with my accountant in one step

## Acceptance Criteria
- AC01: Download option offered on the invoices page when at least one invoice exists
- AC02: Downloaded file contained every invoice in the selected date range
- AC03: User informed with a message when the selected range has no invoices

## Out of Scope
- Emailing the PDF directly to a third party

## Technical Notes
- Reuse the existing document rendering service to build the combined PDF
- Stream the file to the browser instead of storing it

## Testing Notes
- Add integration tests for single, multiple and empty date ranges
- Verify the PDF opens in the default viewers on Windows and macOS
```
