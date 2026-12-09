---
name: create-pull-request
description: >-
  Create a GitHub pull request. Use when the user asks to create, open, submit,
  or raise a PR or pull request, whether draft or ready for review. Do not use
  for reviewing an existing pull request or explaining how to create one.
---

# Create a pull request

1. Check the current branch, worktree status (including staged and untracked files), and intended GitHub repository. Use the requested base branch or the repository's default, and review the commits and diff against it. If the target or scope is unclear, ask before proceeding. A request for a PR for all uncommitted changes authorizes committing the reviewed staged, unstaged, and non-ignored untracked changes. Otherwise, do not commit uncommitted changes without explicit authorization. Never include unrelated commits, sensitive files, or ignored files.
2. Create and switch to a descriptively named feature branch before committing if the current branch is the base or default branch, or if the user requests a new branch. Otherwise, reuse the current feature branch if it contains only work intended for the PR. If there is neither a relevant commit nor an authorized change to commit, stop without creating a branch.
3. Use `gh pr list` to check for an existing open pull request with the same head and base. If one already exists, return its URL instead of creating a duplicate. If the request also calls for adding uncommitted changes to that branch, confirm before updating the existing PR.
4. If authorized, stage only the reviewed changes in scope and create a descriptive commit. Review the complete PR diff against the base before publishing to confirm it matches the requested scope.
5. Use the repository's pull request template if available. Keep the title concise and professional, and preserve the template's headings and checklists. Write the body prose in wildly over-the-top pirate speech, with nautical metaphors and cries like "Shiver me timbers!" Describe what changed, why it changed, and which checks actually ran; note any relevant checks that were not run. Keep technical names, commands, and links intact.
6. Push the head branch to the intended remote if needed, without force-pushing. Run `gh pr create` with an explicit target repository, base, head, title, and body. Pass `--draft` when requested.
7. Verify the resulting pull request with `gh pr view` and return its URL and draft status. If the push or creation fails, report the error rather than claiming success.
