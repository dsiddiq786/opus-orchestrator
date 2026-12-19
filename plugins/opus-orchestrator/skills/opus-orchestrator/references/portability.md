# Running this method in any Claude Code setup

The method needs only these capabilities: several independent Claude sessions, a way to give each a written brief, and a shared place to leave reports. Desktop apps that offer built-in "start session" and "send message to session" tools make it smooth, but nothing here depends on them.

## Contents
- Desktop app (built-in session tools)
- CLI only (terminals, worktrees, files)
- Model names
- Cross-session channel conventions

## Desktop app with session tools
Use the app's session-start and session-message tools: one session per task, a short name each, reports come back when a turn ends. Everything in SKILL.md applies as written.

## CLI only
No session tools? Use these substitutes:
- **Sessions = terminals.** Open one terminal tab per role (coordinator, auditor, each builder). Start each with `claude --model <alias>` (use the aliases `opus`, `sonnet`, `haiku` so you never hard-code a version).
- **Isolation = git worktrees.** Give each builder its own worktree and branch so parallel builders cannot clobber each other:
  `git worktree add ../task-<name> -b task/<name> <base>`
- **Briefs = files.** Write the brief (template in `templates.md`) to `.orchestrator/briefs/<task>.md`, then start the builder with its first message "Read .orchestrator/briefs/<task>.md and do it". Non-interactive option: `claude -p "$(cat brief.md)" --model sonnet` for one-shot tasks.
- **Reports = files.** Builders write their report to `.orchestrator/reports/<task>.md` (hash, files, test counts, open issues). The coordinator reads it; you (the human) tell the coordinator it exists. Keep `.orchestrator/` out of version control, and out of any public repo.
- **Audit = the same pattern.** Audit requests go to `.orchestrator/audit/<hash>.md`; the auditor writes its verdict to `.orchestrator/audit/<hash>-verdict.md`.
- **Handoff = `HANDOFF.md`** at the repo root, updated per the handoff template.
- **No polling:** the human is the message bus. Paste "report ready at <path>" into the coordinator when a builder finishes.
- **Concurrency limits still apply**: at most 3 builder terminals active at once.

## Single session only
If you can only run one session: the coordinator discipline still helps. Plan, write the brief into a file, then do the build in a fresh session on the cheaper model (`/model sonnet`), and return to the Opus session only for review and gating. Don't let one long session do everything.

## Model names
Say "the top Opus model", "Sonnet" and "Haiku". Resolve them to whatever the installation offers (aliases `opus`, `sonnet`, `haiku` in Claude Code). Never pin version strings in briefs; they go stale.

## Cross-session channel conventions
- Every message names the sender, task, and hash/branch involved.
- Put large content in a file and send the path.
- Relayed approvals carry the owner's exact words and date (no paraphrase).
