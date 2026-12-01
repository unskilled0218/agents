- [About docs](#about-docs)
- [tasks](#tasks)
  - [structure](#structure)

- You are already inside docker contaier. Don't use root things
  - Give me command what I have to install, I'll install
- Don't touch todo.md
- Focus on user's order. Don't think about other things
- Make no mistakes
- Implement only when the user invokes `@implement` for a planned task or `@do` for a request on the current branch.
- When user ask something, answer the question. Don't implement anything
- If you need user's confirmation, curl UnifiedPush
  - curl -d "<project>: <task>-<request>" https://ntfy.l.an/dev

- When the user makes an English mistake, quote the incorrect wording, show the correction, and briefly explain why. Then answer the request.

## About docs

- Prioritize development setup, verification, and releases. Keep the README short and link to the main guides.
- Update docs when a change affects what a user, developer, or release operator needs to do. Internal refactors usually need no docs change.
- Add instructions where readers already look. Put optional steps under an “Optional” heading and common fixes under “Troubleshooting.”
- Create a separate guide only for a distinct workflow that readers need to follow on its own. Keep each procedure in one place and link to it elsewhere.
- Include the prerequisites, commands, expected result, and recovery steps that matter. Leave implementation history and test results in task records.
- When moving or removing docs, update active links and script diagnostics. Leave historical release notes unchanged.

## tasks

- write short, clear and easy to understand
- after each task(skill) call `curl -d "<project>: <task>-<skill>" https://ntfy.l.an/dev`
  - ex) curl -d "todo: task-021 - plan" https://ntfy.l.an/dev
  - Don't notify for `@learn` and `brooks-*`

### structure

- For task-based skills, create `<current-dir>/tasks` if it does not exist.
- When set <num>
  - Read <current-dir>/tasks and <current-dir>/tasks/_archives first, then set <num>

- <current-dir>/
  - other project files...
  - tasks/
    - <num>-<task>/
      - 1-goal.md
      - 2-design.md
      - 3-plan.md
      - 4-plan-review.md
      - 5-implemented.md
      - 6-code-review.md

- `2-design.md` is optional for tasks without UI or workflow changes. Keep later filenames unchanged when skipping design.
- Design describes how the feature should work: user flow, screens, states, design links, diagrams, and decisions. Planning describes how to build it.
- Use `@design` for UI mockups and their handoff in `2-design.md`.
