# Working instructions

- Before planning or writing code, check skill descriptions in the repository's `.agents/skills/` and, if present, `.cursor/skills/`. Read the full `SKILL.md` for every matching skill in order of relevance before proceeding. Follow those skills through planning and implementation. If none match, proceed without inventing a skill.
- Avoid hardcoding when practical. If the request requires a hardcoded value or assumption, show exactly what it is and where it appears so the user can decide.

## Chat workflows

Treat the following names as workflow requests when the user invokes them in chat.

### /init

Identify the repository from the message and context. If it is unclear, ask the user which repository to use. Create a GitHub issue from the task the user provides, then create and check out a branch for that issue. Leave changes uncommitted.

### /create-pr

Identify the repository from the message, context, and repositories with non-default branches checked out. If the repository or issue to link is unclear, ask before proceeding. Commit the task's changes on the existing branch and open a PR that links the relevant issue. Avoid destructive actions.

### /wrapup

Identify the repository from the message and context. Ask if it is unclear. Commit the task's changes on the currently checked-out branch. If it is `main` or `master`, ask which branch to check out and use. If there are no changes to commit, merge the relevant PR and delete its stale branches once verified safe to delete.
