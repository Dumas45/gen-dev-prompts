# Manual dev workflow skills (global, project-agnostic)

Run in order, each as a slash command in the Copilot chat. No agents or handoffs; you move between phases yourself. State lives on disk in `.agent-work/<slug>/`, so each phase can run in a fresh chat.

| Command | Steps | Writes | Gate |
|---|---|---|---|
| `/dev-explore <slug> <task>` (attach files or give paths/URLs for extra info) | 1–5 intake, clarify, context, options | `.agent-work/<slug>/01-brief.md`, `02-options.md`, `attachments/` (only for files outside the repo or temporary) | answer questions; pick an option |
| `/dev-plan <slug> option <X>` | 6–9 select, ground, plan | `02-options.md` (selected option), `03-plan.md` | approve complete draft (steps, verification, risks), then finalize to `ready` |
| `/dev-execute <slug> [plan_version <n>]` | 10 implement + verify | source, `03-plan.md` | `ready` needs `plan_version` confirmation + clean tree on initial start; `blocked` needs resume confirmation |
| `/dev-summary <slug>` | 11 summary + PR draft | `04-summary.md` | — |

- `<slug>`: lowercase-hyphenated feature name you choose (≤ 40 chars; prefix a real ticket ID if you have one).
- `AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md`, `.github/instructions/*`, `CONTRIBUTING.md` are used when present, never required.
- Verification commands are discovered across instruction files, CI config, touched-package manifests, and README/CONTRIBUTING (split targeted vs full; never invented; `none / manual review` for docs/prompt-only changes; asked once if expected but unknown).
- Attachments are optional.
- The whole `.agent-work/` folder is excluded locally by one rule in `.git/info/exclude` (added once, only if not already ignored); `.gitignore` is never edited.
- `/dev-explore` and `/dev-plan` run read-only commands and write only inside `.agent-work/<slug>/`; only `/dev-execute` edits source. It never runs `git commit/push/pull/fetch`.
