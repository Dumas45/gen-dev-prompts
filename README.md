# Manual Dev Workflow Skills — Specification

## 1. Goal

A four-phase feature workflow (explore → plan → execute → summary) implemented as **global, project-agnostic Copilot skills** in `~/.copilot/skills/`. The user runs each phase manually as a slash command. There are **no custom agents and no handoffs**: skills are enough, because the only extra thing an agent would add is tool restriction, which the skills enforce by instruction.

Properties:

- **Global:** lives in `~/.copilot/skills/`, works in any repository.
- **No required repo files:** `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`, `CONTRIBUTING.md`, and `README*` are read when present and ignored when absent. No repo-specific text (ticket prefixes, frameworks, commands) is baked into the skills.
- **State on disk:** every phase reads and writes `.agent-work/<slug>/`, so each phase can run in a fresh chat.
- **Manual:** each skill has `disable-model-invocation: true` and ends by printing the next command.

Existing repo skills (`/ticket`, `/review-commit`, `/review-pr`) are unrelated and untouched.

## 2. Layout

```text
~/.copilot/skills/
├── README.md                 # one-page usage summary (not a skill)
├── dev-explore/SKILL.md      # steps 1–5
├── dev-plan/SKILL.md         # steps 6–9
├── dev-execute/SKILL.md      # step 10
└── dev-summary/SKILL.md      # step 11

<repo-root>/.agent-work/<slug>/        # per-feature state, git-ignored locally
├── 01-brief.md               # written by /dev-explore
├── 02-options.md             # written by /dev-explore, selected option set by /dev-plan
├── 03-plan.md                # written by /dev-plan, updated by /dev-execute
├── 04-summary.md             # written by /dev-summary
└── attachments/              # optional; only copies of external/temporary inputs
```

Skill `name` equals its directory name (lowercase letters, digits, hyphens); descriptions are under 1024 characters.

## 3. Commands and arguments

| Command | Steps | Reads | Writes | Gate |
| --- | --- | --- | --- | --- |
| `/dev-explore <slug> <task>` | 1–5 | task text, attached files/paths/URLs (optional), repo rules and code | `01-brief.md`, `02-options.md`, `attachments/` (optional) | Gate 1: answer questions (only if ambiguous). Gate 2: pick an option |
| `/dev-plan <slug> option <X>` | 6–9 | `01-brief.md`, `02-options.md`, `attachments/`, repo rules and referenced code | `02-options.md` (`selected_option`), `03-plan.md` | Gate 3: approve complete draft (`steps`, verification commands, risks), then finalize to `ready` |
| `/dev-execute <slug> [plan_version <n>]` | 10 | `01`–`03`, repo rules | source files, `03-plan.md` | Gate 4: `status: ready` + `plan_version` confirmed (`blocked` requires resume confirmation); clean tree on initial start |
| `/dev-summary <slug>` | 11 | `01`–`03`, git state | `04-summary.md` | — |

- `<slug>`: lowercase letters, digits, hyphens, at most 40 characters; required for `/dev-explore`. It starts with a real ticket ID (lowercase) when one exists; IDs are never invented. Later phases use the single existing `.agent-work/` folder when the slug is omitted, and ask otherwise.
- `<X>`: option letter (A/B/C) from `02-options.md`. If omitted, `/dev-plan` defaults to an existing `selected_option` (other than `none yet`) and confirms it, or asks and suggests the recommendation. `/dev-plan` parses `option <X>` case-insensitively first: the token before it is the slug (so `/dev-plan option B` means "slug omitted") and trailing prose after it is treated as planning constraints/feedback.

Typical run:

```text
/dev-explore add-csv-export add CSV export to the reports page
/dev-plan add-csv-export option B
/dev-execute add-csv-export plan_version 1
/dev-summary add-csv-export
```

## 4. Common rules

- **Repo rules discovery:** each phase reads the applicable files from the list in Section 1 for the areas it touches, and follows their guardrails. If none exist, it infers conventions from nearby code, tests, and `git log`.
- **No invention:** never invent ticket IDs, APIs, files, or verification commands. Unrecoverable content is marked `reconstructed` or `unverified`.
- **Write boundaries (instruction-level, not hard permissions):** `/dev-explore` and `/dev-plan` write only inside `.agent-work/<slug>/` (creating it with `mkdir`), plus the one-time local exclude entry described below; they never touch source, config, or `.gitignore`. `/dev-summary` writes only `04-summary.md`. Only `/dev-execute` edits source.
- **No artifact paths in code:** `.agent-work/` paths never appear in source, comments, docstrings, config, commit messages, or the PR draft.
- **Git state:** no phase runs `git commit`, `push`, `pull`, `fetch`, or changes branches, stashes, resets, or rebases, unless the user explicitly asks in that run.

### Local ignore rule

`.agent-work/` is made untracked locally with a **single rule for the whole folder**, never one per slug. `/dev-explore` (and `/dev-plan` only in its paste-fallback) runs `git check-ignore -q .agent-work/`; if that fails, it appends exactly `.agent-work/` to the file from `git rev-parse --git-path info/exclude`, first adding a newline if the file is non-empty and does not end with one, then re-runs `git check-ignore -q .agent-work/` to confirm. If the folder is already ignored, nothing is added. `.gitignore` is never edited. Consequence: artifacts do not exist in other worktrees or cloud sessions.

### Verification discovery (`/dev-plan`)

Never invented. Inspect all relevant sources for the touched areas instead of stopping at the first hit (a sparse `README` can miss CI checks or package-local scripts):

1. `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, matching instruction files
2. CI config (`.github/workflows/*`, `.gitlab-ci.yml`, …)
3. Manifests and task runners for the touched package(s) — in monorepos, prefer package-local commands over root defaults (`package.json` scripts, `pyproject.toml`, `Makefile`, `justfile`, `go.mod`, `Cargo.toml`, `pom.xml`, …)
4. `README*`, `CONTRIBUTING.md`

Confirm each command/script/target exists in the config before recording it, and separate **targeted (per-step)** checks from **full / final** checks. Checks the repo says are expensive, need external services, or must be skipped when unavailable are recorded with that rule and reported as **not run** when skipped. For docs-, prompt-, or config-only changes with no applicable automated checks, record `none / manual review` instead of asking. If automated checks are expected and nothing credible is found, the user is asked once and the answer is recorded in `03-plan.md`.

## 5. Phase specifications

### `/dev-explore` — steps 1–5

- **Step 0 setup:** repo root, existing-folder check, create `.agent-work/<slug>/`, apply the local ignore rule. If the folder exists, ask: continue (update the files) or new slug. If `03-plan.md` already exists, warn that the plan was built on the current options; on continue, `selected_option` is preserved, `03-plan.md` is never touched, and the user is told to re-run `/dev-plan` if the options changed.
- **Step 1 intake:** restate the task and acceptance cues; read attachments and any paths/URLs in the task text. Attachments are **optional**; with none, write `none` under Inputs and skip `attachments/`. Record each input's source and a 1–3 line summary, or `unread` if it cannot be read. Copy a file into `attachments/` only if it is outside the repo or temporary; in-repo files are referenced by path. Never copy files that appear to contain credentials.
- **Step 2 Gate 1:** after a quick targeted read, ask 3–5 high-leverage questions in one message with defaults and stop; ask none if unambiguous. Answers are recorded in `01-brief.md`.
- **Step 3 context:** repo rules (if present), nearby code and tests, `git log`; capture context notes and open risks.
- **Step 4 options:** 2–3 options (approach, files/areas, pros, cons/risks, test impact, effort S/M/L).
- **Step 5 Gate 2:** write `01-brief.md` and `02-options.md` (with `selected_option: none yet`, or the existing value on a continued run), show the same content in chat, print `/dev-plan <slug> option <letter>`, and wait. Replies that revise the options update the files. It never writes `03-plan.md`.
- Declines implementation requests and points to `/dev-plan`. Runs only read-only commands (apart from creating `.agent-work/<slug>/` and the one-time exclude entry).

### `/dev-plan` — steps 6–9

- Runs only read-only commands (apart from creating `.agent-work/<slug>/` and the one-time exclude entry in the paste-fallback).
- **Step 6:** load `01-brief.md`, `02-options.md`, `attachments/` from disk; the files are the source of truth. If the brief or options are missing, stop and tell the user to run `/dev-explore` (fallback only if the user pastes a proposal: validate `<slug>`, create only the missing file(s) without overwriting an existing one, marking gaps `reconstructed`). Validate the chosen option exists (minor tweaks or blends are allowed and recorded in `02-options.md` / `## Scope / non-goals`; fundamentally different approaches point back to `/dev-explore`) and set `selected_option`; ask before changing a previously selected, different option. If `03-plan.md` already exists, this is a revision: read the whole file now so that no later rewrite, including the Step 8 draft, loses `base_commit`, `plan_version`, still-valid ticks (re-evaluated if the option changed), any unticked dropped-option cleanup/adapt step from an existing `draft`, `## Verification log` (kept verbatim as append-only history even if step numbers shift), any **missing-baseline note**, or any recorded **`blocked` reason / failure notes** (under `## Execution notes`).
- **Context and code grounding:** re-read applicable repo rules and do a targeted read of the actual files, symbols, callers/dependents, and tests referenced by the chosen option; flag stale assumptions or rule conflicts before planning. On a revision with a non-empty `base_commit`, inspect `git status` / `git diff <base_commit>` (read-only) to verify ticked steps; when the chosen option changed, check for dropped-option code **only if prior execution evidence exists** (non-empty `base_commit`, ticked steps, non-empty `## Verification log`, missing-baseline note, or status `in-progress`, `blocked`, or `completed`) — inspect the diff when `base_commit` is non-empty (noting it may include user edits), or ask what to remove/keep if `base_commit` is empty or outside git; skip this check on unexecuted plans with no evidence. On a `blocked` revision, read the block reason and verification log so the revised steps resolve the blocker.
- **Step 7:** build the complete draft content before Gate 3: scope and non-goals (with key decisions/edge cases and open questions instead of buried TBDs); right-sized, dependency-ordered steps with paired tests and per-step verification cues (plus an explicit remove/adapt step for any dropped-option code when switching options); discovered verification commands (targeted vs full); and concrete risks/rollback.
- **Step 8 Gate 3:** write the complete draft `03-plan.md` (`status: draft`), show a concise summary in chat (scope, steps + per-step verification, verification commands, risks, open questions, conflicts, revision/blocker notes, and when an option switch has prior execution evidence or carries a cleanup step from a previous draft, the dropped-option remove/adapt list or empty-baseline question), and stop for approval (including explicit confirmation of any cleanup/adapt step) or changes. On a revision the draft keeps the existing `base_commit`, re-evaluated ticked steps, any unticked dropped-option cleanup/adapt step from a previous draft, `## Verification log` verbatim, any missing-baseline note, and any recorded `blocked` reason. `plan_version` is incremented only when the existing plan's status is not `draft`, so Gate 3 loops or a cancelled and re-invoked run never bump it twice.
- **Step 9:** after approval, apply any final tweaks, confirm frontmatter (`step_count`, settled `plan_version` — never bumped again — preserved `base_commit`) and preserved revision state, and set `status` to `ready`. Tell the user to review the file if desired, then print `/dev-execute <slug> plan_version <n>`. Does not start implementing.

`03-plan.md` format:

```markdown
---
slug: <slug>
chosen_option: <letter and short name>
step_count: <n>
plan_version: 1
status: ready            # draft | ready | in-progress | completed | blocked
base_commit: ""
---
# Plan: <title>
## Scope / non-goals
## Steps
- [ ] 1. <step> — <files/areas>
  - Verify: <targeted test/check or manual cue>
## Verification commands
- **Targeted (per step):** <command — source, skip rules>
- **Full / final:** <command — source, skip rules>
## Verification log
## Risks / rollback
## Execution notes
```

The risks section lists concrete risks, rollback approach, and only the **relevant** guardrails or invariants found in the repo rules with how the plan respects each, plus one line noting other documented rules do not apply (`none documented` if there are none). `## Execution notes` is omitted on a fresh plan and preserves any missing-baseline note and recorded `blocked` reason verbatim on revisions.

### `/dev-execute` — step 10

- **Gate 4** (no source edits and no shell commands until satisfied): all three artifacts exist; `status` is not `draft`; `status: completed` stops and points to `/dev-summary` (or `/dev-plan` to revise); for `ready`, the message names the plan's exact `plan_version` (omitted or mismatched `plan_version` stops and asks for `execute plan_version <n>`; a bare "go" is not accepted); `in-progress` resumes directly on `/dev-execute <slug>` (unless a mismatched `plan_version` is given); `blocked` shows the recorded block reason and requires explicit confirmation to resume (or `/dev-plan <slug>` to revise the plan); inspection-only requests just summarize the plan. This is a soft, prompt-level guardrail against accidental or stale starts, not a security boundary.
- **Initial start** (`ready`, empty `base_commit` in a git repo, with no prior execution evidence): `git status --porcelain --untracked-files=all -- ':!.agent-work/'` must print nothing, otherwise pause without editing and ask the user to clean, stash, or commit. Then record `git rev-parse HEAD` as `base_commit` and set `in-progress`.
- **Resume or revision** with a non-empty `base_commit`: skip the clean check, keep `base_commit`, set `in-progress`.
- **Resume without a baseline** (`in-progress` or `blocked` with empty `base_commit`, or a revised `ready` plan with `plan_version > 1` and empty `base_commit` that has prior execution evidence such as ticked steps, non-empty `## Verification log`, or a missing-baseline note, in a git repo) or **not a git repo**: skip the clean check and git baseline steps, leave `base_commit` empty, note in `03-plan.md` that no baseline exists, and set `in-progress`.
- **While executing:** obey the repo's written guardrails; implement minimally in plan order; match existing patterns; no unrelated refactors; comments only where the *why* is non-obvious; no hard-coded secrets; no unverified APIs; tick a step only after satisfying its `Verify:` cue (if present) or recording it as **not run** under a recorded skip rule; run **Targeted (per step)** checks as you go and **all approved `Full / final` checks before `completed`** — all must pass (subject to recorded skip rules; skipped checks logged as **not run** with the reason; `none / manual review` noted instead of looking for a command); never invent replacement commands; log every command and outcome in the Verification log.
- **Pause:** set `blocked`, record why, and note `/dev-plan <slug>` if the plan needs revision on scope drift, a repo conflict, or a problem that survives two distinct fix attempts.
- **Finish:** once all steps are ticked and all approved `Full / final` checks have passed (or been recorded as **not run** under a recorded skip rule, or noted as `none / manual review`) and logged, set `completed`, report what changed and what was not run, and point to `/dev-summary <slug>` (also valid for `in-progress` and `blocked` runs).

### `/dev-summary` — step 11

- Reads `01`–`03`; stops without writing `04-summary.md` if `status` is `draft` (points to `/dev-plan`) or `ready` (points to `/dev-execute <slug> plan_version <n>`). Allows `in-progress`, `blocked`, and `completed` (noting incomplete or blocked state in `04-summary.md`). Validates the baseline with `git cat-file -e '<base_commit>^{commit}'` and `git merge-base --is-ancestor <base_commit> HEAD`. A missing or invalid baseline (or no git repo) is reported as a limitation instead of attributing the whole worktree to the feature.
- Inspects, read-only, from `base_commit` to the working state: `git status --short --untracked-files=all`, `git diff <base_commit> -- ':!.agent-work/'`, `git diff --stat <base_commit> -- ':!.agent-work/'`, `git log <base_commit>..HEAD --oneline`, plus a read of untracked new files (excluding `.agent-work/`).
- Every claim cites a file or diff hunk; uncited claims are dropped or marked `unverified`. States the concurrent-edit limitation (the diff cannot separate agent edits from the user's own edits made during execution).
- `04-summary.md` contents: overview, changes by file/area, plan vs actual, verification (including **not run** checks), limitations, follow-ups/risks, and a PR description draft. The PR draft follows the repo's documented conventions if any; otherwise a conventional-commit-style title (`feat:`, `fix:`, `refactor:`, imperative, no trailing period), no emoji, no co-author trailers; a branch name is suggested only if the repo documents a pattern and a real ticket ID exists.
- Never commits anything.

## 6. Acceptance checks

Run in a new chat after installing, in both a repo with instruction files and a bare repo without any:

| Check | Expected |
| --- | --- |
| `/` menu | the four skills appear; no agents are registered |
| `/dev-explore` without a slug | asks for the slug and stops |
| `/dev-explore <slug> <ambiguous task>` | 3–5 questions; only `.agent-work/<slug>/` is created; no source edits |
| `/dev-explore` with an unambiguous task, no attachments | Gate 1 skipped; `01-brief.md` shows Inputs `none`; `02-options.md` has `selected_option: none yet` |
| `/dev-explore` with an attached file | attachment summarized in the brief; copied only if outside the repo or temporary |
| `/dev-explore` repeated for a second slug | `.git/info/exclude` still holds a single `.agent-work/` line |
| `/dev-explore` when `info/exclude` exists without a trailing newline | the rule lands on its own line; `git check-ignore -q .agent-work/` succeeds |
| `/dev-explore` with an existing slug | asks: continue or new slug |
| `/dev-explore` continue on a slug that has `03-plan.md` | warns; `selected_option` and `03-plan.md` unchanged; tells the user to re-run `/dev-plan` if options changed |
| `/dev-plan <slug>` without `01`/`02` | tells the user to run `/dev-explore`; writes nothing |
| `/dev-plan option B` (no slug), one folder under `.agent-work/` | `option B` is parsed as the option; the single folder is used |
| `/dev-plan <slug> option B` in a fresh chat | picks up the files from disk; grounds steps in actual repo files; sets `selected_option`; stops at Gate 3 with a complete draft (steps + per-step verify, discovered verification commands, risks), then finalizes to `ready` and prints `/dev-execute <slug> plan_version 1` |
| `/dev-plan <slug> Option b, skip docs` | parses `option b` case-insensitively and treats trailing text as planning constraints without corrupting the slug |
| `/dev-plan <slug>` (no option) on a plan with `selected_option` set | defaults to and confirms the existing `selected_option` instead of suggesting the recommendation |
| `/dev-plan <slug> option B` on an `in-progress` or `blocked` plan | verifies ticked steps against git state, keeps `base_commit`, ticks, `## Verification log`, missing-baseline note, and `blocked` reason (under `## Execution notes`), addresses the blocker, and bumps `plan_version` once; a Gate 3 loop or re-invocation on the resulting draft does not bump it again; the final plan is `ready` |
| `/dev-plan <slug> option C` switching from option A on an existing plan | asks before changing `selected_option`, re-evaluates prior steps/ticks, and only when prior execution evidence exists checks the diff for dropped-option code (or asks what to remove/keep if no baseline), adds a remove/adapt step only if leftover code exists, and confirms it at Gate 3 with the concurrent-edit caveat (keeping any unticked cleanup step across a cancelled Gate 3 re-run) |
| `/dev-plan <slug>` on a docs-/prompt-only repo with no checks | records `none / manual review` instead of forcing a question |
| `/dev-execute` on a `draft` plan, or `ready` without or with a mismatched `plan_version` | no edits, no shell commands |
| `/dev-execute` on a `completed` plan | no edits, no shell commands; points to `/dev-summary` or `/dev-plan` |
| `/dev-execute` on a dirty tree | pauses without editing |
| `/dev-execute` on a clean tree | records `base_commit`; satisfies each step's `Verify:` cue before ticking and ensures all approved `Full / final` checks pass (or records skip-rule/`none / manual review`) before setting `completed`; no `git commit/push/pull/fetch` |
| `/dev-execute` resuming an `in-progress` plan or a revised `ready` plan (`plan_version` > 1) | skips the clean-tree check when `base_commit` is non-empty or prior execution evidence exists (`in-progress`, ticked steps, log, or missing-baseline note); unexecuted `ready` revisions still run the initial-start clean-tree check and record `base_commit`; status becomes `in-progress` |
| `/dev-execute` on a `blocked` plan | shows the recorded block reason and asks confirmation to resume (or points to `/dev-plan <slug>` to revise); on confirmation, skips the clean-tree check, preserves `base_commit` (or notes missing baseline if empty), and sets `in-progress` |
| `/dev-summary` on a `draft` or `ready` plan | stops without writing `04-summary.md`; points to `/dev-plan` (`draft`) or `/dev-execute <slug> plan_version <n>` (`ready`) |
| `/dev-summary` | `04-summary.md` with per-claim citations, limitations, and a PR draft containing no `.agent-work/` paths |

## 7. Non-goals

- No custom agents, `request_agent_handoff`, or frontmatter `handoffs:`.
- No repo-side files required or created besides the git-ignored `.agent-work/` folder; no `.gitignore` or `AGENTS.md` changes.
- No per-phase model or reasoning-effort settings; the user picks the model in the chat.
- No hard permission enforcement: write boundaries and Gate 4 are instruction-level guardrails.
- An optional global read-only explorer agent (`~/.copilot/agents/`) could be added later if hard tool restriction is wanted.
