# Push to GitHub Issues

On GitHub an epic is an issue labelled `epic`; each ticket is an issue labelled `ticket`, linked to the epic as a sub-issue. Pushing is idempotent: files that already have an `issue` number are updated, not duplicated.

## 1. Preconditions

- `gh auth status` succeeds. If not, ask the user to run `gh auth login` themselves and stop.
- Target repository: propose the output of `gh repo view --json nameWithOwner --jq .nameWithOwner` and confirm it with the user in one question. Pass `-R "$REPO"` to every `gh issue` / `gh label` command.
- Every file in the folder passes the validation checklist in [SKILL.md](SKILL.md).

## 2. Labels

List existing labels with `gh label list -R "$REPO" --limit 500 --json name --jq '.[].name'` and create only the missing ones:

```sh
gh label create epic   -R "$REPO" --color 5319E7 --description "Epic: a group of related tickets"
gh label create ticket -R "$REPO" --color 0E8A16 --description "Ticket: a deliverable slice of an epic"
```

## 3. Issue body

The body is everything after the closing frontmatter `---`:

```sh
BODY=$(mktemp)
awk 'f>=2{print} /^---$/{f++}' "$FILE" > "$BODY"
```

For a ticket with a non-empty `blocked-by`, append a blank line and `Blocked by #<n>, #<m>` using the `issue` numbers of those ticket files.

## 4. Create or update

Push `epic.md` first, then tickets in file-number order, so every `blocked-by` target already has an issue number. For each file:

- `issue` empty: `gh issue create -R "$REPO" --title "$TITLE" --body-file "$BODY" --label <epic|ticket>`. The command prints the issue URL, and the number is its last path segment. Write `issue` and `url` into the file's frontmatter immediately, before moving on.
- `issue` set: `gh issue edit "$ISSUE" -R "$REPO" --title "$TITLE" --body-file "$BODY"`.

For every ticket, make sure it is a sub-issue of the epic:

```sh
gh api "repos/$REPO/issues/$EPIC/sub_issues" --paginate --jq '.[].number'   # already linked?
ID=$(gh api "repos/$REPO/issues/$ISSUE" --jq .id)                            # REST id, not the number
gh api -X POST "repos/$REPO/issues/$EPIC/sub_issues" -F sub_issue_id="$ID"
```

## 5. Failure and report

Stop at the first failing command and show its output. Files pushed before it keep their `issue` numbers, so pushing again resumes where it stopped.

On success, show a table: file, issue number, URL.
