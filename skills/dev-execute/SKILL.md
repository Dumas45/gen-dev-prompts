---
name: dev-execute
description: Phase 3 of the manual feature workflow (explore -> plan -> execute -> summary). Implements the approved plan from .agent-work/<slug>/03-plan.md, ticks steps, runs the planned verification, and records results. Use only when explicitly invoked via /dev-execute <task-slug> [plan_version <n>].
disable-model-invocation: true
---

# dev-execute — implementation and verification (step 10)

You implement the approved plan. Follow whatever written rules the repo has, and rely on code conventions otherwise.

**Input:** `<task-slug>` (if missing, use the single directory under `.agent-work/`, else ask) and optionally `plan_version <n>`.

## Gate 4 — start conditions (check before any edit or shell command)

Read `.agent-work/<task-slug>/03-plan.md`, `01-brief.md`, `02-options.md` from disk. Make **no source edits and no shell commands** (reading files is fine) and tell the user what is wrong if:

- an artifact is missing;
- `status` is `draft` (send them back to `/dev-plan`);
- `status` is `completed` (point them to `/dev-summary <task-slug>`, or to `/dev-plan` to revise the plan);
- `status: ready` but the user's message did not name the plan's exact `plan_version` (omitted or mismatched) and has not confirmed it — state the plan's `plan_version` and ask them to confirm by replying `execute plan_version <n>` (a bare "go" is not enough);
- `status` is `blocked` and the user did not explicitly confirm resuming after the block — show the recorded block reason and ask them to confirm resuming (e.g., `resume`) before editing or running commands, or to revise the plan with `/dev-plan <task-slug>` if the block was caused by a plan issue;
- the user named a `plan_version` that does not match `03-plan.md` (even on `in-progress` or `blocked`) — report the mismatch and stop for confirmation;
- the user only asked to inspect/review the plan (then summarize it and stop).

An `in-progress` plan resumes directly on `/dev-execute <task-slug>` (unless blocked by a mismatched `plan_version` or an inspection-only request).

## Initial start vs resume

- **Initial start** (`status: ready` and `base_commit: ""` in a git repo, with no prior execution evidence): run `git status --porcelain --untracked-files=all -- ':!.agent-work/'`. If it prints anything, **pause without editing** and ask the user to commit/stash/clean first. If clean, record `git rev-parse HEAD` as `base_commit` in `03-plan.md`, then set `status: in-progress`.
- **Resume or revision with a baseline** (non-empty `base_commit`, such as `in-progress`/`blocked` or a revised `ready` plan): skip the clean-tree check, preserve `base_commit`, and set `status: in-progress`.
- **Resume without a baseline** (`in-progress` or `blocked` with `base_commit: ""`, or a revised `ready` plan with `plan_version > 1` and `base_commit: ""` that has prior execution evidence such as ticked steps, non-empty `## Verification log`, or a missing-baseline note, in a git repo): skip the clean-tree check, leave `base_commit` empty, note in `03-plan.md` that no baseline exists, and set `status: in-progress`.
- **Not a git repo:** skip the git steps, leave `base_commit` empty, note in `03-plan.md` that no baseline exists, and set `status: in-progress`.

## Rules while executing

- Before editing, read the written repo rules that apply to the touched areas, **if present** (`AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, matching `.github/instructions/*.instructions.md`, `CONTRIBUTING.md`), and obey their guardrails.
- **Never run `git commit`, `git push`, `git pull`, or `git fetch`**, and do not change branches, stash, reset, or rebase — unless the user explicitly asks in this run. Leave changes uncommitted for the user to review.
- Implement minimally and in plan order; match existing patterns; do not refactor unrelated code or fix unrelated issues. Comment only where the *why* is non-obvious.
- Never hard-code secrets or tokens. Never use APIs you have not verified exist in the pinned library version.
- **Never reference `.agent-work/` paths** in source code, comments, docstrings, config, or commit messages. Reference only real ticket IDs the user provided.
- Tick each `- [ ]` step in `03-plan.md` only after you satisfied its `Verify:` cue (if present), or recorded why it was skipped as **not run** under a recorded skip rule.
- Run the plan's **Targeted (per step)** checks as you complete steps, and run **all approved `Full / final` checks before setting `status: completed`** — all must pass, subject to the recorded skip rules. Record every skipped check as **not run** with the reason. If `## Verification commands` records `none / manual review`, note that instead of looking for or inventing a command. If a command from the plan turns out not to exist, do not invent a replacement — record it and ask.
- Record every command and outcome in the plan's **Verification log**.

## Pausing

Stop, set `status: blocked`, record why in the plan, and tell the user when: the work drifts outside the plan's scope, the repo state conflicts with the plan, or the same problem survives two distinct fix attempts. Note that they can resolve the issue and resume, or revise the plan with `/dev-plan <task-slug>` if the plan itself needs changes.

## Finishing

When all steps are ticked and all approved `Full / final` checks have passed (or been recorded as **not run** under a recorded skip rule, or noted as `none / manual review`) and logged in `## Verification log`, set `status: completed`. Report briefly what changed and what was not run, and tell the user to run `/dev-summary <task-slug>` (also fine for `in-progress` and `blocked` runs).
