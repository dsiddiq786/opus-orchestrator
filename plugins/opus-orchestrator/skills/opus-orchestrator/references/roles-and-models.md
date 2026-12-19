# Roles and models

## Contents
- Coordinator
- Auditor
- Builders
- Mechanical helpers
- Subagents and review
- Escalations
- Choosing a model
- Second reviewer (optional)

## Coordinator (Opus)
Plans, briefs, relays, rules, reports. Its output is decisions and messages, not code. It reads small diffs and reports to verify claims, but any non-trivial code change, test authoring, or investigation goes to a builder session. Reasons: its context is the costliest in the system, and a coordinator that builds cannot objectively judge the result.

Keeps a running list of: tasks in flight (session, branch, status), what is live (hash), what is blocked and on whom, owner approvals received (verbatim).

## Auditor (Opus, separate session)
The quality gate. Independent: it did not build what it reviews. It:
- reviews the exact commit hash (or range) it is sent, via the narrow packet;
- returns PASS, PASS WITH FINDINGS (no blocking issue) or FAIL, each finding with severity and evidence;
- holds the deploy gate: no PASS on the release hash, no deploy;
- may route routine diff reviews to a cheaper audit-desk session (Sonnet) and personally rule only on escalations.

If the auditor is unreachable, tell the owner and ask. Do not silently substitute a different review. A reviewer subagent does not replace the audit.

## Builders (Sonnet, max 3 at once)
Each builder session owns one task, one branch. It reads the brief, runs the ancestry check, builds, runs the tests named in the brief, commits to its own branch, and reports: commit hash, files changed, test evidence, open issues. It does not merge into the release line or deploy. It sends one short question to the coordinator if blocked, then ends its turn.

## Mechanical helpers (Haiku)
Test runs, log pulls, inventories, grep sweeps, formatting checks, read-only status snapshots, comparing two lists. Anything where the right answer is mechanically checkable.

## Subagents and review
- No Workflow tool unless the owner asks.
- One subagent at a time, Sonnet (Haiku for simple lookups), scoped to exact files/range.
- Do small reviews yourself by reading the diff; spawn a reviewer subagent only for large diffs.
- Parallel Opus reviewer/builder subagents were the single biggest source of quota burn in practice.

## Escalations (what goes to Opus)
Order/money paths, authentication, credentials, production data writes, deploys, conflicts between sessions, and anything the owner must decide. Everything else gets handled by the cheaper tier.

## Choosing a model
| Task | Model |
|---|---|
| Planning, rulings, final gate, owner communication | Opus |
| Implementing a feature or fix, writing tests, one review subagent | Sonnet |
| Running tests, collecting logs, grep/inventory, diffing lists, read-only live checks | Haiku |
When in doubt start one tier lower; escalate on a concrete failure, not a hunch.

## Second reviewer (optional)
If a different model/vendor reviewer is available, send it a small packet per release batch, only when there is something to ship. If its quota is out, the auditor's PASS plus your own tests remain the gate; say so to the owner.
