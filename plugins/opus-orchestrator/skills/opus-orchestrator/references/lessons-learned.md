# Lessons learned (generalized)

1. **Built on the wrong base and dropped safety commits.** A branch cut before a hardening release was audited on its own diff and almost shipped, which would have removed live protections. Fix: ancestry check against live in every brief, again at release; the auditor checks it too.
2. **Relayed approvals.** A session passed on "the owner agreed" and work proceeded on that. Approvals must be the owner's own words, verbatim, scoped to the action. Standing approvals are recorded in the owner's words.
3. **Scanner exited 0 on hits.** A secret scanner printed `hits 1` yet returned success, so a `scan || exit; push` chain pushed. Gate on the literal "hits 0" output (and fix the exit code), and inspect any hit.
4. **Gate list silently shrank.** A regression gate list rebuilt from globs lost several test files; equal line counts hid it. Derive from the previous exact list plus additions and compare file and test totals.
5. **Misleading UI labels found only in acceptance testing.** Tests passed while a label told users something untrue. Verify live in the real UI with the user's acceptance criteria, not only in unit tests.
6. **Over-claiming "fixed".** Items reported fixed that were only in code or review were found broken by the owner's QA. "Done" means deployed and verified live; report the rest as remaining.
7. **Parallel Opus fan-out.** Many Opus builders/reviewers hit usage limits within an hour and also exhausted local ports. Cap builders, cheap models, one subagent, no Workflow.
8. **Unbounded context.** A coordinator session that grew huge re-sent its context every turn. Hand off early.
9. **Substituted review.** A reviewer subagent was used when the auditor was unreachable and fourteen commits shipped unaudited. If the gate is unreachable, tell the owner; don't substitute.
10. **Endless review rounds.** Unlimited low-severity findings delayed delivery for days. Agree with the owner: block on regressions and defects in flows acceptance exercises; put rare-case hardening on a written follow-up list.
11. **Mocks mistaken for acceptance.** Mock tests don't replace real-dependency acceptance. Say which level of verification each claim has.
12. **Losing track of sessions.** With dozens of sessions, memory-based routing sent work to the wrong owners and started duplicates of work that already had an owner. A registry file (one row per session: id, purpose, status, next step, date), checked before every start and routing turn, fixes it.
13. **Messages sent to stale sessions.** Relays went to sessions that were finished or archived, or addressed by a guessed or shortened id, and vanished. Check status in the registry, use the full id from the live list, and archive closed sessions promptly so the list stays truthful.
14. **Release hash churn.** Several release candidates appeared in an hour and sessions kept referencing old ones; an audit PASS was nearly attached to the wrong hash. One hash of record at a time, old ones marked SUPERSEDED, and the hash of record repeated in every relay.
15. **Loosened gates by suggestion.** A peer proposed relaxing a standing gate to save time. Gates change only by the owner's own words; keep the gate, say so, and escalate the question.
16. **Lost context after compaction.** Acting on a compacted summary re-did or contradicted earlier decisions. After compaction, re-read registry and handoff and re-list sessions first.
