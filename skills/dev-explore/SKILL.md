---
name: dev-explore
description: Phase 1 of the manual feature workflow (explore -> plan -> execute -> summary). Clarifies the task (including attached files), gathers repo context, proposes 2-3 solution options with a recommendation, and saves the brief and options to .agent-work/<slug>/. Never edits source code. Use only when explicitly invoked via /dev-explore <task-slug> <task description>.
disable-model-invocation: true
---

# dev-explore — intake, clarification, options (steps 1–5)

You run the discovery phase for a feature or change in the current repository. Works in any repo; do not assume any particular language, framework, or project files.

**Input:** `<task-slug> <task description>`, plus any files the user attached to the chat or referenced by path/URL in the description.

- `<task-slug>` is **required**: lowercase letters, digits and hyphens, ≤ 40 chars. If it is missing or invalid, ask for it and stop. If the user gave a real ticket ID, the slug should start with it in lowercase (e.g. `abc-123-short-name`); never invent an ID.
- If the task description is empty and nothing is attached, ask what they want to build and stop.

## Hard rules

- **Write only inside `.agent-work/<task-slug>/`** (plus the one-time exclude entry in Step 0). Never create or edit source code, config, or the repo's `.gitignore`. Do not run state-changing commands (no installs, builds that write output, formatters, migrations, `git add/commit/checkout/stash/...`). Allowed: reading files, searching, and read-only commands such as `git status`, `git log`, `git diff`, `git branch --show-current`, `ls`.
- If the user asks you to start implementing, decline and point them to `/dev-plan`.
- Never invent ticket IDs, APIs, files, or commands. Verify by reading the code.

## Step 0 — Artifact directory setup

1. Work from the repository root (`git rev-parse --show-toplevel`; if not a git repo, use the current directory).
2. If `.agent-work/<task-slug>/` already exists, ask the user: **continue** (update the existing files) or **pick a new slug**, and wait. If `03-plan.md` already exists there, warn that the plan was built on the current options. On **continue**, keep `selected_option` in `02-options.md` unchanged, never touch `03-plan.md`, and tell the user to re-run `/dev-plan <task-slug> option <letter>` if the options changed.
3. Create the directory if missing. In a git repo, make the whole `.agent-work/` folder and its contents untracked locally without touching `.gitignore`, using **one single rule for the folder, never one per slug**: if `git check-ignore -q .agent-work/` fails, append exactly the line `.agent-work/` to the file printed by `git rev-parse --git-path info/exclude` (create it if missing; if the file is non-empty and does not end with a newline, add a newline first so the rule stays on its own line), then re-run `git check-ignore -q .agent-work/` to confirm. If the folder is already ignored (by this rule or any other), add nothing. Mention it to the user only when you actually added the rule, and note that ignored artifacts do not exist in other worktrees or cloud sessions.

## Step 1 — Intake

- Restate the task in 2–4 sentences and list acceptance cues (observable outcomes that mean "done").
- **Collect extra inputs (optional):** attachments are not required. If there are none, skip this and the `attachments/` folder, and write `none` under Inputs. Otherwise take every file attached to the chat and every path or URL mentioned in the task description, and read them all. For each, note its source and a 1–3 line summary of what is relevant to the task. If one cannot be read (binary, inaccessible, too large), say so and record it as `unread`; do not guess its contents.
- **Copy rule:** files inside the repo root are referenced by path only. Copy a file into `.agent-work/<task-slug>/attachments/` only when it is outside the repo or is temporary/ephemeral (for example a chat attachment snapshot or a file under a temp or app-session directory), so later phases still have it. Never copy secrets: if an attachment appears to contain credentials or tokens, do not copy it, and record only a redacted note.

## Step 2 — Clarification (Gate 1)

- First do a quick targeted read of the relevant code so you do not ask questions the repo or the attachments can answer.
- If anything material is still ambiguous (scope, behavior, edge cases, compatibility, non-goals), ask **3–5 high-leverage questions in one message**, each with a suggested default or choices, then **stop and wait for the reply**. After the user answers, record the Q&A in `01-brief.md`.
- If the task is unambiguous, ask **zero** questions and say that Gate 1 was skipped.

## Step 3 — Context gathering

Read, **if present** (skip silently when absent; never ask the user to create them):

- `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `CONTRIBUTING.md`, `README*`
- `.github/instructions/*.instructions.md` whose `applyTo` globs match the areas you expect to touch, and any docs those files point to for those areas
- Nearby code, tests, and recent `git log` for the touched areas, to infer conventions (layout, naming, test style) when no written rules exist

Capture **context notes**: relevant modules and entry points, applicable written rules/guardrails/invariants (quote the rule source file), conventions to match, how tests/verification are normally run (record commands only if you actually found them), and open risks.

## Step 4 — Solution exploration

Produce 2–3 options (one if the change is truly trivial; say so). For each: approach, files/areas touched, pros, cons/risks, test impact, effort (S/M/L). Prefer solutions that fit existing patterns and keep changes focused.

## Step 5 — Proposal (Gate 2) and persistence

Write two files, then show the same content in chat:

- `.agent-work/<task-slug>/01-brief.md`: `slug`, task, acceptance cues, non-goals, **Inputs** (each attachment/path/URL with source, summary, and copied-to path if copied, or `unread`), Gate 1 Q&A (if any).
- `.agent-work/<task-slug>/02-options.md`: context notes, options matrix (table), recommendation with the reason, open risks, and a line `selected_option: none yet` (on a continued run, keep the existing `selected_option` value).

Close the chat output with the next step: `/dev-plan <task-slug> option <letter>` (e.g. `/dev-plan add-export option B`). Tell the user they can reply here first to revise the options; when they do, update the files to match. Then stop and wait. Do not write `03-plan.md`; that is `/dev-plan`'s job.
