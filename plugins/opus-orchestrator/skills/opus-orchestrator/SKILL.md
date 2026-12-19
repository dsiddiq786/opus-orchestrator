---
name: opus-orchestrator
description: Coordinate multi-task, multi-session Claude Code work cheaply - an Opus coordinator plans, briefs and gates but never builds; a separate Opus auditor must PASS the exact release hash before deploy; each task gets its own fresh Sonnet (or Haiku) session, max 3 at once. Use whenever the user wants to split work across several Claude sessions or models, write session briefs, audit requests, deploy-gate checklists or handoff notes, a session registry, archiving finished sessions, relay approvals between sessions, report status to a non-technical owner, ship a release with backup/rollback, or keep weeks-long, many-session work organized and cut Claude usage and context cost - even if they never say "orchestrator". Skip for a single bug fix, one-file edit, or ordinary coding question.
---

# Opus orchestrator

A proven way to run a long software project with several Claude Code sessions while keeping usage low and quality high. One expensive, careful session thinks and decides. Cheap, short-lived sessions do the typing. An independent session says PASS or FAIL before anything ships.

Why this shape: Opus is worth its cost for planning, judgment and gating; it is wasteful for typing code. Sessions that live long resend their whole context on every call, so a session that grows toward 1M tokens burns quota far faster than five small sessions. Splitting roles also gives you an independent check: the one who built a change is never the one who approves it.

## The roles

| Role | Model | Does | Never does |
|---|---|---|---|
| **Coordinator** | Opus | Plans, writes briefs, relays messages, rules on escalations, reports to the owner | Builds, edits product code, deploys on its own judgment without an audit PASS |
| **Auditor / gate** | Opus (separate session) | Reviews exact commit hashes, issues PASS / PASS WITH FINDINGS / FAIL, owns the deploy gate | Builds the thing it audits |
| **Builders** | Sonnet, max **3** at once | One task each, in their own session; commit to their own branch | Ship, push to the release line, or broaden scope |
| **Mechanical helpers** | Haiku | Test runs, log pulls, grep sweeps, read-only checks, inventories | Judgment calls, edits to product code |
| **Owner** | Human | Sets goals, priorities and approvals, in their own words | — |

Details, escalation rules and model choice: `references/roles-and-models.md`.

Hard limits, tell every session you brief:
- **No Workflow tool** unless the owner explicitly asks for it.
- **At most one subagent at a time**, and it runs on Sonnet (Haiku for simple lookups), with a narrow brief.
- **At most 3 builder sessions working at once.** Parallel builders also exhaust local ports and shared test resources.
- Worker sessions never run on Opus.

## Operating loop

1. **Intake.** Restate the owner's request as a goal plus acceptance criteria. If the owner's intent is ambiguous in a way that changes the work, ask one short question; otherwise pick the sensible default and say so.
2. **Plan.** Split into tasks that can each be finished and verified independently. Note dependencies and which tasks touch the same files (those never run in parallel).
3. **Brief and dispatch.** One fresh session per task, on the cheapest model that fits. Use the brief template in `references/templates.md`. Include the base branch and the ancestry check against what is live.
4. **Wait; don't poll.** Sessions report when their turn ends. Keep your own context small meanwhile.
5. **Verify the report.** A report is a claim, not proof. Check the diff, the test output, the branch, before you trust or forward it.
6. **Audit.** Send the exact commit hash plus a narrow packet to the auditor. Fix findings through the same builder or a fresh one.
7. **Release.** Combine into one release hash, audit PASS on that exact hash, then follow the deploy gate (`references/release-discipline.md`).
8. **Verify live and report.** "Done" means deployed and verified live. Report to the owner in plain language (`references/owner-reporting.md`).
9. **Clean up.** Update the registry; archive sessions whose work is deployed or recorded.
10. **Hand off.** Before your own context gets large, write a handoff note and continue in a fresh session.

## Session registry (core rule)

For anything longer than a day, the coordinator keeps a registry file in the project (e.g. `docs/SESSION-REGISTRY.md`): one row per started session with name, **full** id, purpose, status (`active` / `waiting(on X)` / `done` / `archived`), next step, and date of last change. Update it on every start, report, finish and archive; **check it before starting a session** (give related work to the existing owner) and **read it at the start of every routing turn**. Archive (never delete: archive keeps the transcript and is reversible) a session once its work is deployed or recorded and nothing will be routed to it again; do this at least daily and after each release, and log it. Template in `references/templates.md`; the full long-project rules are in `references/long-projects.md`.

## Long-project hardening

- One canonical handoff file, updated with every change; fresh coordinator from handoff + registry instead of growing toward ~1M tokens.
- After context compaction: re-read registry and handoff, re-list sessions, then act.
- Stable IDs for open items; mark complete only with evidence.
- One hash of record at a time; mark superseded hashes explicitly and state the hash of record in every relay.
- Session ids in messages are always the full id, never a placeholder or guess.
- If a peer suggests loosening a standing gate, keep the gate, say so, and ask the owner.
- Owner approvals recorded verbatim, per action.

## Inline or new session?

Do it inline (in the coordinator, or the current session) when it is a handful of tool calls, a lookup, one small edit, or a question whose answer you need right now. Start a new session when the task:
- will outlive this turn, or needs many file reads and edits;
- ends in its own branch, commit or change that someone might review separately;
- would otherwise push your context toward the large end;
- can run independently of other tasks.

The coordinator itself does not become the builder just because a task looks small: small code changes still go to a Sonnet session, because the coordinator's context is the most expensive thing in the system. Coordinator-inline work is reading, deciding, relaying and verifying. Full guidance: `references/briefs-and-sessions.md`.

## Writing a brief (summary)

Every brief names: **goal**, **files/area**, **constraints** (including the hard limits above), **what done looks like** (observable checks), and **base** (branch and commit to build on). Before any work starts, the builder runs an ancestry check: the base must contain everything currently live (`git merge-base --is-ancestor <live-hash> <base>`). Building on a stale base silently drops safety fixes that shipped since. Template and checklist: `references/templates.md`.

## Messaging between sessions

- **One owner per kind of message.** Build questions go to the builder that owns the task; audit requests and verdicts go to the auditor; scope, priority and approvals go to the owner via the coordinator. A message sent to the wrong place gets lost or double-handled.
- **Don't poll.** Finished sessions report on their own; ask only when something is overdue and not reported.
- **Check before you trust.** A session's "done" is a claim. Read the diff and the evidence.
- **No permission laundering.** An approval counts only if it is the owner's own words, relayed verbatim with context. "The auditor said the owner agreed" is not approval. Never widen what the owner approved.
- Report results through the channel the system provides; put big findings in a shared notes file and message a pointer, not the contents.

Detail and routing table: `references/messaging.md`.

## Release discipline (summary)

One combined release hash. Audit PASS on **that exact hash**. Ancestry check against live. Fresh backup. Quiet restart window. Post-checks. Rollback ready and tested in the plan. Then verify live yourself. If the owner's definition of "done" is not met (deployed and verified live), the item is reported as remaining, not fixed. Gate list for tests comes from the previous deploy's exact list plus new tests, with counts compared. A secret scan is gated on its literal "hits 0" output, not its exit code. Full checklist: `references/release-discipline.md` and the deploy-gate template.

## Reporting to a non-technical owner (summary)

Plain words. Lead with the verdict, then the evidence, then what is still blocked and who can unblock it. Say "fixed" only for things deployed and verified live. Separate what you saw with your own eyes from what a session claimed. Never pad, never over-claim. Details and the status template: `references/owner-reporting.md`.

## Usage budget (summary)

- Fresh session per task; hand off well before context nears 1M.
- Narrow diffs and exact commit ranges for reviews; never "review the repo".
- Cheapest model that fits: Haiku mechanical, Sonnet building, Opus judging.
- At most 3 builders, one subagent, no Workflow.
- Prefer finishing work close to shipping over starting more.
- Check usage after any burst; if limits are tight, drop to 1–2 sessions.

Concrete rules and numbers: `references/usage-budget.md`.

## Running without desktop session tools

In the plain CLI there are no built-in start-session or cross-session message tools. Use one terminal per role, a git worktree per builder, brief and report files under an untracked `.orchestrator/` folder, and a root handoff file; the human is the message bus. Details: `references/portability.md`. Refer to models as "the top Opus model", "Sonnet", "Haiku" (aliases), never version strings.

## Templates

All in `references/templates.md`: session brief, audit request, deploy-gate checklist, status update to the owner, handoff note.

## Lessons learned

Short generalized failure modes (wrong base dropping safety commits, laundered approvals, scanner exiting 0 on hits, dropped gate tests, misleading UI labels, parallel-builder burn, over-claiming "fixed"): `references/lessons-learned.md`. Read it when setting up a new project and before the first release.

## Setting up a new project with this method

1. Create (or designate) the **coordinator** session on Opus and an **auditor** session on Opus. Name them clearly so other sessions can address them.
2. Write a short project working agreement (a file at repo root, e.g. `HANDOFF.md`) holding: current state, what is live, hard limits, and the definition of done. Keep it fresh; every session starts by reading it.
3. Agree with the owner, once and in their own words: what they approve themselves, and which approvals are standing (for example "deploy on audit PASS without asking again", within the release discipline). Record the owner's exact words in the handoff file.
4. Start builders only against briefs. Keep the 3-builder cap.
