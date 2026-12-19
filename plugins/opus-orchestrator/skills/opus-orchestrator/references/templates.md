# Templates

## Contents
1. Session brief
2. Audit request
3. Deploy-gate checklist
4. Status update to the owner
5. Handoff note
6. Session registry

---
## 1. Session brief
```
Task: <short name>
Model: <Sonnet|Haiku>   Session name: <name>

Goal: <outcome, and why it matters>
Files/area: <paths, entry points, off-limits areas>
Base: build on <branch>@<hash>. Live is <hash>.
  First run: git merge-base --is-ancestor <live-hash> <base> ; stop and report if it fails.
Constraints:
 - No Workflow tool. At most ONE subagent at a time, model sonnet, narrow scope.
 - Do not deploy, push to the release line, or touch other branches. Work on <your-branch>.
 - No secrets in files, logs or commits.
 - <task-specific limits>
Done looks like:
 - <test command> passes with <counts>
 - <observable behavior / evidence>
Report (then end your turn): commit hash, files changed, test counts, open issues, anything you could not verify.
If blocked: send ONE short question to <coordinator>, then end your turn.
```

## 2. Audit request
```
To: auditor
Release/commit: <exact hash>   Range: <live>..<hash>   Branch: <branch>
Ancestry vs live (<live-hash>): <OK/not OK>
Summary: <2-3 lines, plain>
Changed files: <list>   Risk areas: <order path/auth/data/etc.>
Evidence: tests <files/total vs previous gate>, secret scan "hits 0", manual checks
Not included / known gaps: <list>
Verdict wanted: PASS | PASS WITH FINDINGS | FAIL, each finding with severity and evidence.
```

## 3. Deploy-gate checklist
```
[ ] Release hash recorded: <hash>; built from <branches>
[ ] Ancestry: live <hash> is ancestor of release hash
[ ] Gate list = previous exact list + new tests; files <n> (prev <n>), tests <n> (prev <n>), 0 failed, drops explained
[ ] Secret scan output contains literal "hits 0"
[ ] Audit PASS on this exact hash (quote verdict + time)
[ ] Owner approval in place (verbatim quote or standing rule reference)
[ ] Fresh backup taken, verified restorable: <id/time>
[ ] Quiet window confirmed (gaps respected; nothing mid-flight)
[ ] Rollback ready: previous hash <hash>, steps written
[ ] Deployed; reported version = release hash
[ ] Post-checks: service up / key flows / logs clean / jobs resumed
[ ] Verified live by us: <what was opened/checked>
[ ] Receipts sent to auditor and owner
```

## 4. Status update to the owner
```
Status: <Shipped and verified | Built, not live | Blocked | Needs your decision>
What changed for you: <1-3 plain lines>
How I know: <what I checked myself; what a session told me>
Still not done / blocked: <item - why - who can unblock>
Decision needed: <one question, my recommendation, cost of each choice>   (omit if none)
Details: <link to handoff/notes>
```

## 5. Handoff note
```
Date/time:
Current state: <what is live (hash), what is in flight>
Done this session: <items with evidence; mark implemented / tested / live-verified>
Sessions: <name - model - branch - state>
Open items (stable IDs): <ID - status - next concrete action>
Blockers: <what, who>
Owner decisions/approvals (verbatim, dated):
Safe runtime state / resume requirements:
Next action:
(No secrets, passwords, tokens, or raw backups here; record only where they are kept.)
```

---
## 6. Session registry
Keep in the project (for example `docs/SESSION-REGISTRY.md`). Use the FULL session id from the client's list, never a placeholder.
```
# Session registry
Rules: one row per started session; status = active | waiting(<on what>) | done | archived;
check this file before starting a session; read it at the start of each routing turn;
update on every start/report/finish/archive; archive (never delete) when deployed or recorded and nothing will be routed there again.
Hash of record: <hash>   Superseded: <old hash> (<date>, replaced by <hash>)
Last updated: <date/time> (<who>)

## Active and waiting
| Name | Session id (full) | Model | Purpose | Status | Next step | Changed |
|---|---|---|---|---|---|---|
| <task-name> | <full id from session list> | Sonnet | <one line> | active | <next concrete step> | <date> |
| <task-name> | <full id> | Sonnet | <one line> | waiting(<on what/who>) | <what unblocks it> | <date> |

Peers not started by me: <auditor name + full id>, <relay name + full id>

## Done / archived
| Name | Session id (full) | Outcome and where recorded | Archived (date) |
|---|---|---|---|
| <task-name> | <full id> | <result; branch/commit/report> | <date> |
```
