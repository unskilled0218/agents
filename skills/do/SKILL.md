---
name: do
description: Use when the user invokes @do to implement a request on the current branch without creating a task or branch.
metadata:
  opencode/slash: "true"
---

# Do

- [Do](#do)

1. Run `@learn`. Use the user's request as the scope; no task plan is required.
2. Work in the current checkout. Do not create a task directory, task files, worktree, or branch. Do not switch branches.
3. Implement the request, preserve unrelated changes, and run relevant checks.
4. Report the changes and verification results. Commit only if requested.
5. Send the usual completion notification using a short request summary instead of a task number.
6. Don't commit
