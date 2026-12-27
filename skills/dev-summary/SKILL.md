---
name: dev-summary
description: Phase 4 of the manual feature workflow (explore -> plan -> execute -> summary). Produces a diff-grounded 04-summary.md and a PR description draft from the baseline recorded in .agent-work/<slug>/03-plan.md. Use only when explicitly invoked via /dev-summary <task-slug>.
disable-model-invocation: true
---

# dev-summary — verified summary and PR draft (step 11)

You write the final summary of the feature work. Works in any repo.

**Input:** `<task-slug>` (if missing, use the single directory under `.agent-work/`, else ask).

## Hard rules

- **Write only `.agent-work/<task-slug>/04-summary.md`.** Do not modify source files or earlier artifacts. Run only read-only shell commands (the git commands below, `ls`).
- **Every claim must cite a supporting file or diff hunk** from the inspection output (e.g. `path/to/file.ext` hunk near a function name). Drop any claim you cannot cite, or mark it `unverified`.
- Never invent ticket IDs. Never reference `.agent-work/` paths in the PR draft, and exclude `.agent-work/` from the change breakdown even if it is tracked.

## Procedure

1. Read `01-brief.md`, `02-options.md`, `03-plan.md` and note `status`, `plan_version`, and `base_commit`. Check `status` before running git inspection or writing `04-summary.md`:
   - If `status` is `draft`, stop without writing `04-summary.md` and tell the user to finish planning with `/dev-plan <task-slug>`.
   - If `status` is `ready`, stop without writing `04-summary.md` and tell the user execution has not started yet—point them to `/dev-execute <task-slug> plan_version <n>`.
   - `in-progress`, `blocked`, and `completed` are valid (`in-progress` and `blocked` runs should note the incomplete or blocked state in `04-summary.md`).
2. **Validate the baseline** (git repos only): `git cat-file -e '<base_commit>^{commit}'` and `git merge-base --is-ancestor <base_commit> HEAD`. If `base_commit` is empty or either check fails (rebase/amend/reset after start, or not a git repo), report the baseline as a **limitation** and do not attribute the whole worktree to the feature; fall back to what the plan and `git status` support, marking the rest `unverified`.
3. **Inspect** (read-only), from `base_commit` to the current working state:
   - `git status --short --untracked-files=all`
   - `git diff <base_commit> -- ':!.agent-work/'`
   - `git diff --stat <base_commit> -- ':!.agent-work/'`
   - `git log <base_commit>..HEAD --oneline`
   - read any untracked new files reported by `git status` (excluding `.agent-work/`)
4. Capture committed, staged, unstaged, and untracked feature changes without attributing unrelated work. State the **concurrent-edit limitation**: the diff cannot separate agent edits from edits the user made in the same worktree during execution.
5. If the repo documents commit/PR conventions (`AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `CONTRIBUTING.md`, PR template), follow them for the PR draft. Otherwise default to a conventional-commit-style title (`feat:`, `fix:`, `refactor:` …; imperative, no trailing period), no emoji, and no co-author trailers. Suggest a branch name only if the repo documents a pattern and a real ticket ID was provided.

## `04-summary.md` contents

1. **Overview** — what was built and why (from the brief).
2. **Changes by file/area** — each bullet cites file/hunk.
3. **Plan vs actual** — deviations, skipped or added steps, `blocked` reasons if any.
4. **Verification** — commands run and outcomes from the plan's log, plus checks recorded as **not run** (with reasons). Do not claim a check passed unless the log shows it.
5. **Limitations** — baseline problems, concurrent-edit limitation, unverified items.
6. **Follow-ups / risks.**
7. **PR description draft** — title, summary, notable changes, testing notes; no `.agent-work/` references.

Finish by giving the user the path of the summary and the PR title. Do not commit anything.
