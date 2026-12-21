# Jawstack

Reusable AI agent skills and workflows for shipping software.

## Skills

### End-to-end

- **full-stop** — build, verify, review, and open a ready-for-review pull request, then stop before merging.
- **full-send** — run `full-stop`, follow the PR through CI and review, and merge once every required check and approval is in place.

### Review & PRs

- **review-pr** — review a diff for bugs, project standards, spec fit, and merge risk.
- **write-pr** — write a clear, reviewer-friendly PR title and description.
- **address-pr-comments** — fix obvious PR review comments, reply and resolve them, and suggest next steps for the rest.
- **babysit-pr** — watch an open pull request through CI and review feedback until it is green or blocked.

### Sessions

- **handoff** — summarize where work stands so another session can pick it up without starting over.
- **catch-up** — check on older or paused work and recommend whether to continue, rework, or drop it.

These skills are defaults, not overrides. Always follow the project's own instructions for local commands, conventions, and what requires approval.

## Usage

Each skill lives in `skills/<name>/SKILL.md` and follows the Agent Skills format. Copy or install the skills you want into your agent's skills directory, then invoke them by name. `full-stop` composes `review-pr` and `write-pr`, `babysit-pr` composes `address-pr-comments`, and `full-send` composes `full-stop` and `babysit-pr`.
