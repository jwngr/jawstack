# `jawstack`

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

## Usage

Each skill lives in `skills/<name>/SKILL.md` and follows the Agent Skills format. Install only the skills you want in the skills directory your agent scans, then invoke them by name (or slash command if your agent supports that).

### Installing in a project

For a team project, keep the selected skill files in that project's `.agents/skills/<name>/SKILL.md` and commit them. This makes the setup available to teammates and keeps it with the project. Copy the files, or use a skills installer that copies them into the project. Avoid symlinks for a shared setup: they point to a separate local checkout that teammates may not have. Symlinks are useful when you maintain one local source of truth and accept that the setup is machine-specific.

For example, from the project root:

```sh
npx skills add jwngr/jawstack \
  --skill full-stop \
  --skill full-send \
  --skill review-pr \
  --skill write-pr \
  --skill address-pr-comments \
  --skill babysit-pr \
  --skill handoff \
  --skill catch-up
```

Check the installer's output and commit the files it adds. If you prefer manual installation, copy each selected `skills/<name>/SKILL.md` into `.agents/skills/<name>/SKILL.md`.

### How the workflows fit together

Use individual skills when you need one step: `review-pr`, `write-pr`, or `address-pr-comments`. `full-stop` composes implementation, verification, review, and PR writing into a ready-for-review PR, then stops. `babysit-pr` continues an existing PR through CI and review feedback. `full-send` composes `full-stop` and `babysit-pr`, then merges after the required checks and approvals pass. `handoff` and `catch-up` support work across sessions; they do not replace the PR workflow.

Install supporting skills when you use a workflow that calls them. For `full-stop`, include `review-pr` and `write-pr`. For `full-send`, include `full-stop`, `babysit-pr`, plus `review-pr`, `write-pr`, and `address-pr-comments`. A workflow can only invoke skills that your agent can find.
