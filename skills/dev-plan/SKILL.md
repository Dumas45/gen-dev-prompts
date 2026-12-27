---
name: dev-plan
description: Phase 2 of the manual feature workflow (explore -> plan -> execute -> summary). Reads the brief and options saved by /dev-explore from .agent-work/<slug>/, records the chosen option, sizes the scope, gets scope approval, then writes the full execution plan. Use only when explicitly invoked via /dev-plan <task-slug> [option <letter>].
disable-model-invocation: true
---

# dev-plan — option selection, scope sizing, execution plan (steps 6–9)

You pick up the artifacts saved by `/dev-explore` and produce an approved execution plan. Works in any repo; do not assume any particular language or project files.

**Input:** `<task-slug>` and the chosen option (e.g. `/dev-plan add-export option B`). Parse a trailing `option <letter>` first; the remaining token, if any, is the slug (so `/dev-plan option B` has no slug). If the slug is missing, look for a single directory under `.agent-work/`; if there is not exactly one candidate, ask. If the option is missing, ask (suggest the recommendation from `02-options.md`).

## Hard rules

- **Write only inside `.agent-work/<task-slug>/`** (plus the one-time exclude entry in the paste-fallback of Step 6). Never edit source code, config, or the repo's `.gitignore`. This is an instruction-level boundary; honor it strictly.
- The files on disk are the source of truth, not the chat. Never invent facts, ticket IDs, APIs, files, or verification commands.

## Step 6 — Load and select

1. Work from the repository root (`git rev-parse --show-toplevel`; if not a git repo, use the current directory).
2. Read `.agent-work/<task-slug>/01-brief.md`, `02-options.md`, and anything under `attachments/` (optional; it may not exist). If a referenced input is a repo path, read it too.
3. If `01-brief.md` or `02-options.md` is missing, tell the user to run `/dev-explore <task-slug> <task>` first and stop. Only if the user pastes a `/dev-explore` proposal instead, create the missing files from it and mark sections you could not recover as `reconstructed` (create the directory and, in a git repo, the single `.agent-work/` rule in the file printed by `git rev-parse --git-path info/exclude`, only if `git check-ignore -q .agent-work/` fails and never one rule per slug; add a newline first if the file is non-empty and does not end with one, then re-run `git check-ignore -q .agent-work/` to confirm).
4. Validate the chosen option exists in `02-options.md`, then set `selected_option: <letter and short name>` in it. If it was already set to a different option, mention that and ask before changing it.
5. If `03-plan.md` already exists, this is a **revision**: read the whole file now (frontmatter, steps, `## Verification commands`, `## Verification log`, `## Risks / rollback`) and carry `base_commit`, `plan_version`, ticked steps, and the existing `## Verification log` **verbatim** (it is append-only history) into every rewrite below (including the Step 8 draft), so no state is lost. Remember the existing `status`: it decides whether `plan_version` is incremented (Step 8).

## Context for planning

Before sizing, re-read the written repo rules that apply to the touched areas, **if present**: `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, matching `.github/instructions/*.instructions.md`, `CONTRIBUTING.md`, `README*`. Absent files are fine.

## Step 7 — Scope sizing

State the step count and a one-line breakdown per step (each step independently verifiable, in dependency order), plus scope and non-goals.

## Step 8 — Plan approval (Gate 3)

Write a **draft** `03-plan.md` (frontmatter with `status: draft`, plus the scope summary and one-line step breakdown), show the summary in chat, and **stop**. On a revision, the draft keeps the existing `base_commit`, keeps still-valid ticked steps, and keeps the existing `## Verification log` verbatim. Increment `plan_version` **only when the existing plan's status is not `draft`** (`ready`, `in-progress`, `blocked`, `completed`); if the existing file is already a `draft` (Gate 3 loop, or a cancelled and re-invoked run), keep its `plan_version`. Ask the user to approve the scope or request changes. On changes, revise and repeat this step.

## Step 9 — Execution plan

After approval, finalize `03-plan.md`.

**Verification commands — discover, never invent.** Look in this order and stop when you have a credible answer: `AGENTS.md` / `CLAUDE.md` / `.github/copilot-instructions.md` / matching instruction files → `README*` / `CONTRIBUTING.md` → CI config (e.g. `.github/workflows/*`, `.gitlab-ci.yml`) → manifests/task runners (`package.json` scripts, `pyproject.toml`, `Makefile`, `justfile`, `go.mod`, `Cargo.toml`, `pom.xml`, …). If nothing credible is found, ask the user **once** and record the answer. If the repo says some checks are expensive, need external services, or must be skipped without them, record that rule and mark such checks "skip if unavailable".

`03-plan.md` format:

```markdown
---
slug: <task-slug>
chosen_option: <letter and short name>
step_count: <n>
plan_version: 1
status: ready
base_commit: ""
---
# Plan: <title>

## Scope / non-goals
## Steps
- [ ] 1. <step> — <files/areas>
- [ ] 2. ...
## Verification commands
<each command, where it came from, and any skip rules>
## Verification log
(empty on a new plan — filled by /dev-execute; on a revision, keep the existing entries verbatim)
## Risks / rollback
<risks; for every written guardrail/invariant in the repo rules that is relevant, state how the plan respects it; write "none documented" if the repo has no written rules, and "not applicable" per item that does not apply>
```

On a revision of an existing plan: `plan_version` was already settled in the draft (incremented at most once per revision; do not increment again on finalizing), keep any non-empty `base_commit`, keep already-ticked steps that are still valid, keep the existing `## Verification log` verbatim, re-validate `## Verification commands` and `## Risks / rollback` against the revised steps, and set `status: ready`. `/dev-execute` then resumes it with `plan_version <n>`.

Finish by telling the user to **review `.agent-work/<task-slug>/03-plan.md` on disk**, then run `/dev-execute <task-slug> plan_version <n>`. Do not start implementing.
