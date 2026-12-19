# opus-orchestrator

A Claude Code skill for running a multi-session project the low-usage way: an Opus **coordinator** plans, briefs and gives verdicts but never builds; a separate Opus **auditor** gates every release; each task runs in its own fresh **Sonnet** session (max 3 at once), with **Haiku** for mechanical checks. No Workflow tool, one subagent at a time.

It packages: role definitions, session briefs with an ancestry check, message routing rules (no polling, no laundered approvals), release discipline (single hash, audit PASS on that hash, backup, quiet window, post-checks, rollback), plain-language owner reporting, a usage-budget playbook, five templates and a list of generalized failure modes.

## Install

**Claude Code (plugin, recommended for teams):**
```bash
claude plugin marketplace add dsiddiq786/opus-orchestrator
```
```bash
claude plugin install opus-orchestrator@opus-orchestrator
```
Update later with `claude plugin update opus-orchestrator@opus-orchestrator`.

**claude.ai / Claude Desktop:** download `opus-orchestrator` from `plugins/opus-orchestrator/skills/`, zip the folder (the folder name must stay `opus-orchestrator`), then upload it under Customize → Skills → Upload a skill. Team/Enterprise owners can add it for everyone under Organization settings → Plugins & skills.

**Manual (personal skill):** copy `plugins/opus-orchestrator/skills/opus-orchestrator` to `~/.claude/skills/`.

Then ask for something like "set up an orchestrator and builders for this project" or "gate this release with an audit". The skill loads when the request matches its description.

## Example session layout

```
Terminal / session 1  opus    coordinator   plans, briefs, relays, reports to you
Terminal / session 2  opus    auditor       reviews exact hashes; PASS gates deploy
Terminal / session 3  sonnet  builder A     task-a branch (own worktree)
Terminal / session 4  sonnet  builder B     task-b branch (own worktree)
Terminal / session 5  haiku   helper        test runs, log pulls, read-only checks
repo/HANDOFF.md                 current state and approvals (kept fresh)
repo/docs/SESSION-REGISTRY.md    one row per started session (id, purpose, status, next step)
repo/.orchestrator/             briefs, reports, audit packets (untracked)
```
Desktop apps with session tools can start and message these sessions directly; in the plain CLI use terminals, git worktrees and files (see `references/portability.md`).

## Layout of this repo

`plugins/opus-orchestrator/skills/opus-orchestrator/` holds `SKILL.md` (core workflow) and `references/` (roles, long-project rules, briefs, messaging, release discipline, owner reporting, usage budget, portability, templates, lessons learned).

## Limits

- It is a process, not automation: it tells Claude how to coordinate, but cannot start sessions where your client has no way to.
- The audit gate is only as independent as you keep it: the auditor must not be the builder.
- Release steps assume you have git, backups and a rollback path; adapt the checklists to your stack.
- Usage numbers are rules of thumb from one project; tune the session caps to your plan's limits.
- Not for single bug fixes or one-file edits; it adds overhead that only pays off on multi-task work.

## License

MIT, see `LICENSE`.
