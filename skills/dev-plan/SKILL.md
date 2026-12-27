---
name: dev-plan
description: Phase 2 of the manual feature workflow (explore -> plan -> execute -> summary). Reads the brief and options saved by /dev-explore from .agent-work/<slug>/, verifies the chosen option against the codebase, drafts the complete execution plan (steps, verification commands, risks) for Gate 3 approval, and finalizes it to ready. Use only when explicitly invoked via /dev-plan <task-slug> [option <letter>].
disable-model-invocation: true
---

# dev-plan — option selection, grounded planning, execution plan (steps 6–9)

You pick up the artifacts saved by `/dev-explore` and produce an approved, code-grounded execution plan.

**Input:** `<task-slug>`, the chosen option, and optional trailing constraints/feedback (e.g. `/dev-plan add-export option B, skip the CLI flag`).

- Parse `option <letter>` case-insensitively first: the token before it (if any) is the slug; any prose after it is planning constraints/feedback (so `/dev-plan option B` has no slug).
- If the slug is missing, look for a single directory under `.agent-work/`; if there is not exactly one candidate, ask.
- If the option is missing: when `02-options.md` already has a `selected_option` other than `none yet`, default to and confirm that existing choice; otherwise ask and suggest the recommendation from `02-options.md`.

## Hard rules

- **Write only inside `.agent-work/<task-slug>/`** (plus the one-time exclude entry in the paste-fallback of Step 6). Never edit source code, config, or the repo's `.gitignore`.
- **Read-only commands only:** reading files, searching, and read-only inspection commands (e.g. `git status`, `git diff`, `git log`, `git rev-parse`, `ls`). Do not run installs, builds that write output, formatters, tests, migrations, or state-changing git commands (`add`, `commit`, `checkout`, `stash`, `reset`, etc.).
- These are instruction-level boundaries; honor them strictly.
- The files on disk are the source of truth, not the chat. Never invent facts, ticket IDs, APIs, files, or verification commands.

## Step 6 — Load and select

1. Work from the repository root (`git rev-parse --show-toplevel`; if not a git repo, use the current directory).
2. Read `.agent-work/<task-slug>/01-brief.md`, `02-options.md`, and anything under `attachments/` (optional; it may not exist). If a referenced input is a repo path, read it too.
3. If `01-brief.md` or `02-options.md` is missing, tell the user to run `/dev-explore <task-slug> <task>` first and stop. Only if the user pastes a `/dev-explore` proposal instead: validate `<task-slug>` (lowercase letters, digits, hyphens, ≤ 40 chars; ask if invalid), create **only the missing file(s)** without overwriting an existing one, mark sections you could not recover as `reconstructed`, create the directory, and (in a git repo) add the single `.agent-work/` rule to the file printed by `git rev-parse --git-path info/exclude` only if `git check-ignore -q .agent-work/` fails and never one rule per slug (add a newline first if the file is non-empty and does not end with one, then re-run `git check-ignore -q .agent-work/` to confirm).
4. Validate the chosen option exists in `02-options.md`. Minor user tweaks or blends of listed options are fine — record the adjustment explicitly in `02-options.md` and `## Scope / non-goals`; if the request is a fundamentally different approach, recommend re-running `/dev-explore` instead. Set `selected_option: <letter and short name>` in `02-options.md`. If it was already set to a different option, mention that and ask before changing it.
5. If `03-plan.md` already exists, this is a **revision**: read the whole file now (frontmatter, steps, `## Verification commands`, `## Verification log`, `## Risks / rollback`, and any `## Execution notes`, missing-baseline note, or recorded `blocked` reason). Remember the existing `status` (it decides whether `plan_version` is incremented in Step 8) and carry the following into **every** rewrite below, including the Step 8 draft, so no state is lost:
   - `base_commit` and settled `plan_version`
   - still-valid ticked steps (if the chosen option changed, explicitly re-evaluate prior steps and ticks instead of carrying them over blindly, and check for leftover code from the dropped option below when prior execution evidence exists)
   - any unticked dropped-option cleanup/adapt step already recorded in an existing `draft` (so a cancelled Gate 3 re-run does not lose it even though the draft now records the new option)
   - `## Verification log` **verbatim** (append-only history; keep it intact even if step numbers shift)
   - any **missing-baseline note** (used by `/dev-execute` as prior execution evidence when `base_commit` is empty)
   - any recorded **`blocked` reason / failure notes** verbatim (under `## Execution notes` when present)

## Context and code grounding

Before sizing, verify the plan against the live repository:

- Re-read the written repo rules that apply to the touched areas, **if present**: `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, matching `.github/instructions/*.instructions.md`, `CONTRIBUTING.md`, `README*`. Absent files are fine.
- Do a targeted read of the actual files, symbols, immediate callers/dependents, and existing tests referenced by the chosen option. Confirm referenced paths and APIs exist and check for stale assumptions or conflicts with current code or repo rules; flag any discrepancy before planning.
- On a revision with a non-empty `base_commit` (in a git repo), inspect `git status --short --untracked-files=all -- ':!.agent-work/'` and `git diff <base_commit> -- ':!.agent-work/'` (read-only) to verify which ticked steps are actually implemented in the repo. When the **chosen option changed**, check for leftover code from the dropped option **only if prior execution evidence exists** (non-empty `base_commit`, ticked steps, non-empty `## Verification log`, a missing-baseline note, or existing status `in-progress`, `blocked`, or `completed`): with a non-empty `base_commit` (in a git repo), inspect those changes for code or files written for the **dropped** option (note that the diff cannot separate agent edits from the user's own edits); with an empty `base_commit` (or not a git repo), note explicitly that leftover code cannot be auto-detected and ask the user what to remove or keep. On an unexecuted plan with no prior execution evidence, skip the leftover-code check.
- On a revision after `status: blocked`, review the recorded block reason and `## Verification log` entries so the revised steps directly resolve the blocker.

## Step 7 — Size, design steps, discover verification, assess risks

Build the complete draft plan content before Gate 3 so the user can approve everything meaningfully in one pass:

- **Scope / non-goals:** state what is in scope, what is out, any minor tweak from `02-options.md`, and key interface/behavior decisions, edge cases, or compatibility considerations resolved now. Surface unresolved ambiguities as open questions for Gate 3 instead of burying TBDs in step text.
- **Step design:** break into right-sized, dependency-ordered steps (put high-risk, contract, or schema changes first; avoid both micro-steps like "add import" and monolith steps like "implement the feature"). Pair tests with the behavior changes they cover using actual test locations found in the repo. Give each step a concrete **Verify** cue (the narrowest test, check, or manual inspection that proves the step works). When switching options and prior changes exist for the dropped option, add an explicit step to remove or adapt those files/changes for user confirmation at Gate 3 (never leave them silently behind and never blindly reset them).
- **Verification commands — discover, never invent.** Inspect all relevant sources for the touched areas instead of stopping at the first hit (a sparse `README` can miss CI checks or package-local scripts):
  1. `AGENTS.md` / `CLAUDE.md` / `.github/copilot-instructions.md` / matching instruction files
  2. CI config (e.g. `.github/workflows/*`, `.gitlab-ci.yml`)
  3. Manifests / task runners for the **touched package(s)** (in monorepos, prefer package-local commands over root defaults) — e.g. `package.json` scripts, `pyproject.toml`, `Makefile`, `justfile`, `go.mod`, `Cargo.toml`, `pom.xml`, …
  4. `README*` / `CONTRIBUTING.md`

  Confirm each command/script/target actually exists in the config before recording it, and cite where it came from. Separate **targeted (per-step)** checks from **full / final** checks. If the repo says some checks are expensive, need external services, or must be skipped without them, record that rule and mark them "skip if unavailable". For docs-, prompt-, or config-only changes with no applicable automated checks, record `none / manual review` instead of forcing a question. If automated checks are expected and nothing credible is found, ask the user **once** and record the answer.
- **Risks / rollback:** capture concrete risks, failure modes, and rollback approach (e.g. additive vs destructive/schema/API changes). For repo rules, list only the **relevant** guardrails/invariants and how the plan satisfies each, plus a single line noting that other documented rules do not apply (write `none documented` if the repo has no written rules).

## Step 8 — Complete draft approval (Gate 3)

Write the complete **draft** `03-plan.md` (`status: draft`) using the format in Step 9. On a revision, preserve `base_commit`, re-evaluated ticked steps, `## Verification log` verbatim, any missing-baseline note, and any recorded `blocked` reason (under `## Execution notes`). Increment `plan_version` **only when the existing plan's status is not `draft`** (`ready`, `in-progress`, `blocked`, `completed`); if the existing file is already a `draft` (Gate 3 loop, or a cancelled and re-invoked run), keep its `plan_version`.

Show a concise, scannable summary in chat — scope/non-goals, step list with per-step verification, discovered verification commands, key risks, plus any open questions, stale-option/rule conflicts, revision changes/blocker resolution, and (when an option switch has prior execution evidence or carries a cleanup step from a previous draft) the proposed dropped-option remove/adapt list with the caveat that the diff may include user edits (or, with no baseline, the question asking what to remove or keep) — and **stop**. Ask the user to approve (explicitly confirming any dropped-option cleanup/adapt step) or request changes. On changes, revise the draft and repeat this step.

## Step 9 — Finalize execution plan

After approval, apply any final tweaks requested, verify frontmatter (`step_count`, settled `plan_version` — do **not** increment again on finalizing — and preserved `base_commit`), confirm all preserved revision state (`## Verification log`, any missing-baseline note, any `blocked` reason under `## Execution notes`), and set `status: ready`.

Keep `03-plan.md` concise and scannable (no prose essays or pasted source files).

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
<in scope, non-goals, key decisions/edge cases, and any minor tweak from 02-options.md>

## Steps
- [ ] 1. <step> — <files/areas>
  - Verify: <targeted test/check or manual cue>
- [ ] 2. ...

## Verification commands
- **Targeted (per step):** <command — source, any skip rules>
- **Full / final:** <command — source, any skip rules>
(or `none / manual review — <reason>` when no automated checks apply)

## Verification log
(empty on a new plan — filled by /dev-execute; on a revision, keep existing entries verbatim even if step numbers shift)

## Risks / rollback
<concrete risks and rollback approach; relevant documented guardrails/invariants and how the plan respects them, plus one line noting other documented rules do not apply — or "none documented">

## Execution notes
(omit on a fresh plan; on a revision, preserve any missing-baseline note and recorded blocked reason verbatim)
```

Finish by telling the user to **review `.agent-work/<task-slug>/03-plan.md` on disk** if desired, then run `/dev-execute <task-slug> plan_version <n>`. Do not start implementing.
