# Long projects: registry, cleanup, hardening

For work that runs weeks and spans dozens of sessions. The coordinator's memory is not reliable at that scale; files are.

## Contents
- Session registry
- Archive vs delete, and cleanup cadence
- Canonical handoff file
- Context hygiene and compaction recovery
- Stable IDs for open items
- One release hash at a time
- Relay hygiene
- Standing gates and approvals

## Session registry (core rule)
The coordinator keeps one registry file in the project (for example `docs/SESSION-REGISTRY.md`), the source of truth for every session it started. Live state comes from the client's session list; the registry records what the client does not: purpose, owner-facing outcome, next step.

- **One row per session**: name, full id, purpose, status (`active`, `waiting(<on what>)`, `done`, `archived`), next step, date of last change.
- **Update it on every start, report, finish and archive**, in the same turn as the event, not "later".
- **Check it before starting a session.** If a session already owns the topic, send the related work there instead of starting a duplicate; the owner already has the context.
- **Read it at the start of every routing turn**, before deciding where a message goes.
- Record peers you did not start (auditor, relay) in a separate line so you can address them.
- Template: `templates.md` (session registry).

## Archive vs delete, and cleanup cadence
- **Archive** hides a session from the active list but keeps its transcript, branch and history; it can be restored and its report re-read. **Delete** destroys the transcript and any chance to answer "why did we do that?" later. Archive, never delete.
- Archive a session when its work is deployed, verified or otherwise recorded (handoff, report, merged branch) **and nothing will be routed to it again**. A session still waiting on something stays `waiting(...)`.
- Log every archive in the registry (date, outcome, where the result is recorded). Archive only on the owner's standing instruction or where the work is plainly closed; ask when unsure.
- Cadence: at least daily, and after each release. A clean list is what keeps routing correct.

## Canonical handoff file
One file at the repo root (for example `HANDOFF.md`) is the canonical current state: what is live (hash), what is in flight, open items, blockers, owner decisions verbatim. Update it **in the same change** as completed work and before ending a session. Dated notes are history, not a command queue. Never put secrets in it; record where private material lives, not the material.

## Context hygiene and compaction recovery
- Don't let the coordinator grow toward ~1M tokens. Before that, start a fresh coordinator whose first act is reading the handoff file and the registry.
- After context compaction or a restart: (1) re-read the registry, (2) re-read the handoff file, (3) re-list live sessions and reconcile against the registry, (4) only then act. Never route from a compacted summary alone.

## Stable IDs for open items
Give every open item a permanent ID (`ITEM-017`) the first time it is recorded. Reference the ID in briefs, audit requests and reports. Mark complete only with evidence, and distinguish implemented, locally tested, hosted, and verified live. Retired IDs are never reused.

## One release hash at a time
- Exactly one **hash of record** for the current release. When a new candidate replaces it, mark the old one **SUPERSEDED** in the handoff file and registry, with the date and the replacement hash.
- Rapid candidate churn (several in an hour) leaves sessions holding old hashes. Counter it by stating the hash of record in every relay and checking that any hash a session reports matches it.
- Audit PASS applies to the hash it names only.

## Relay hygiene
- **State the hash of record in every relay** and the branch it lives on.
- **Session ids are always the full id** from the client's list. Never a placeholder, a shortened form or a name guessed from memory. Look it up in the registry or the live list.
- A message to an archived or stale session is lost work. Check status in the registry before sending.

## Standing gates and approvals
- If an auditor or relay peer suggests loosening a standing gate (skipping the backup, shortening the window, accepting a fail), **keep the gate and say so**, and take the question to the owner. Only the owner changes a standing rule.
- Record owner approvals **verbatim, per action**, with date and scope, in the handoff file. A new action needs its own approval unless a recorded standing rule covers it exactly.
