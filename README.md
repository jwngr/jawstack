# Jawstack

A personal collection of reusable AI agent skills and workflows for carrying software work from idea to a reviewable pull request.

## Skills

- **full-stop** — take an authorized change through implementation, verification, review, and a ready pull request; stop before merge.
- **full-send** — run the full-stop workflow and merge once the agreed gates pass.
- **babysit-pr** — follow an open pull request through CI and review feedback, addressing valid findings and checking again.
- **review** — inspect a change for correctness, project standards, spec fit, and merge risk.
- **write-pr** — write a concise, reviewer-focused title and description.
- **handoff** — leave a compact state summary so another session can continue.
- **catch-up** — reassess older work and recommend whether to continue, revise, or drop it.

These skills are starting points. Project instructions define local commands, conventions, and authorization boundaries.

## Use

Each skill lives in `skills/<name>/SKILL.md` and follows the Agent Skills format. Copy or install the skills you want into an agent's skill directory, then invoke them by name. `full-stop` and `full-send` compose the other pull request skills.
