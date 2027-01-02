# `jawstack`

Reusable AI agent skills and workflows for shipping software.

## Skills

### Project setup

- **set-up-project** — organize the README, agent instructions, shared documentation, and project-local skills around their intended audiences.

### End-to-end

- **full-stop** — build, verify, review, and open a ready-for-review pull request, then stop before merging.
- **full-send** — run `full-stop`, follow the PR through CI and review, and merge once every required check and approval is in place.

### Design exploration

- **explore-designs** — compare distinct visual directions in context while preserving earlier favorites.

### Writing

- **technical-writing** — write clear, precise docs, code comments, PR descriptions, and product text that readers can understand without the original conversation.

### Research

- **fetch-x-twitter-post** — read X posts, quoted posts, and relevant attached media.

### Design & cleanup

- **simplify** — decide whether to remove, narrow, or keep an abstraction by tracing what changes for its callers.
- **slop-audit** — challenge proposed deletions, estimate net savings, and report bugs separately.

### Review & PRs

- **split-prs** — divide work into reviewable PRs, identify dependencies, and check integration and rollout order.
- **review-pr** — review a diff for bugs, project standards, spec fit, and merge risk.
- **write-pr** — write a clear, reviewer-friendly PR title and description.
- **address-pr-comments** — fix obvious PR review comments, reply and resolve them, and suggest next steps for the rest.
- **babysit-pr** — watch an open pull request through CI and review feedback until it is green or blocked.

### Sessions

- **handoff** — summarize where work stands so another session can pick it up without starting over.
- **catch-up** — check on older or paused work and recommend whether to continue, rework, or drop it.
- **reset-git** — account for local branches and worktrees, clean up completed work, and update the primary checkout.

## Usage

Each skill lives in `skills/<name>/SKILL.md` and follows the Agent Skills format. Install only the skills you want in the skills directory your agent scans, then invoke them by name (or slash command if your agent supports that).

### How the workflows fit together

Some workflows handle one focused activity, while others combine implementation, verification, review, and PR preparation into an end-to-end flow. Follow-through workflows keep an existing PR moving through checks and feedback, with clear limits and stop conditions. Session workflows help preserve or recover context when work spans multiple sessions.

Larger workflows can call smaller workflows as steps. Make sure your agent can find the steps a workflow depends on. Install only the workflows you plan to use; the descriptions explain their purpose and any dependencies.

Install the optional `simmer` skill to carry work across sessions. Agents use their judgment about when to search for context, update a kernel, or create one for something worth revisiting.

### Installing in a project

For a team project, keep the selected skill files in that project's `.agents/skills/<name>/SKILL.md` and commit them. This makes the setup available to teammates and keeps it with the project. Copy the files, or use a skills installer that copies them into the project. Avoid symlinks for a shared setup: they point to a separate local checkout that teammates may not have. Symlinks are useful when you maintain one local source of truth and accept that the setup is machine-specific.

For example, from the project root, install the two end-to-end workflows into the project:

```sh
npx skills add jwngr/jawstack \
  --scope project \
  --skill full-stop \
  --skill full-send
```

Check the installer's output and commit the files it adds. Add other workflows with additional `--skill <name>` options as needed. If you prefer manual installation, copy each selected `skills/<name>/SKILL.md` into `.agents/skills/<name>/SKILL.md`.

## Inspiration

Ideas and references that shape these workflows:

- [**A Philosophy of Software Design**](https://web.stanford.edu/~ouster/cgi-bin/book.php) by John Ousterhout — deep modules, information hiding, pulling complexity down, and eliminating special cases.
- [**Designing Data-Intensive Applications**](https://dataintensive.net/) by Martin Kleppmann — data models, schema evolution, backward/forward compatibility, and safe rollouts.
- [**Simple Made Easy**](https://www.infoq.com/presentations/Simple-Made-Easy/) by Rich Hickey — separating *simple* (un-complected) from *easy* (familiar).
- [**Parse, Don't Validate**](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) by Alexis King — making invalid states unrepresentable at boundaries so callers don't repeat defensive checks.
- [**Tidy First?**](https://www.oreilly.com/library/view/tidy-first/9781098151232/) by Kent Beck — separating structural tidying from behavioral changes and deciding when to tidy.
- [**Google Engineering Practices — Code Review**](https://google.github.io/eng-practices/review/) — small CLs, clear descriptions, and focused, constructive code review.
