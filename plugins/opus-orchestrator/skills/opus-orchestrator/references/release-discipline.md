# Release discipline

## Contents
- Principles
- Gate sequence
- Regression gate list
- Secret scan
- Restart window
- Post-checks and rollback
- Done means

## Principles
- **One combined release hash.** Builders' branches merge into a single release branch; what is audited, tested and deployed is the same hash.
- **Audit PASS on that exact hash.** A PASS on an earlier hash is void after any change. Hotfixes are audited too (fast, but audited).
- **Ancestry.** The release hash must descend from what is live. A branch cut from an old base can silently remove later hardening.
- **Reversible.** You must be able to roll back before you start.

## Gate sequence
1. Merge builder branches into the release branch; record the hash.
2. Ancestry check against live.
3. Full regression gate (see below); record counts.
4. Secret scan over the release range; require the literal "hits 0".
5. Send the auditor the packet: hash, range, changed files, test evidence, risks. Wait for PASS (or PASS WITH FINDINGS with no blocker).
6. Confirm approvals are in place (standing or fresh, verbatim).
7. Fresh backup, verified (restorable, checksum or counts), taken immediately before deploy.
8. Deploy in the quiet window.
9. Post-checks. 10. Verify live. 11. Report with receipts. Template: `templates.md` (deploy-gate checklist).

## Regression gate list
Build each gate's test file list as (previous deploy's exact list) ∪ (new test files). Never re-derive from globs. Record file count and total test count and compare to the previous gate; any drop must be explained. Same line count can hide swapped files, so compare the lists themselves (`sort -u`, `comm`) and the totals.

## Secret scan
Treat the scan's printed result as the gate. Capture output and push/deploy only when it contains the literal line `hits 0`; do not rely on exit code alone, since many scanners exit 0 on hits. Inspect any hit; a known test fixture is allowlisted explicitly by exact identifier, not by pattern. Never put credentials, tokens or operating databases in the repo or in handoff files.

## Restart window
Restart or deploy only in a quiet window: not near events the system must serve (e.g. peak traffic, scheduled jobs, market open/close, batch runs). Define minimum gaps before and after such events in the project handoff file (for example "at least N min after, at least M min before the next"). Never restart while a long operation is mid-flight.

## Post-checks and rollback
Post-checks: service up, version/hash reported equals the release hash, key flows work, logs show no new error classes, background jobs resumed. Rollback plan written before deploy: previous hash, how to redeploy it, how to restore the backup, who decides. If post-checks fail, roll back first, investigate after.

## Done means
An item is done only when it is fixed, deployed, and verified live by us (browser and/or read-only production checks) with no known remaining defect. Code-only, test-only, or "in review" is reported as remaining, with the reason. If the owner's acceptance depends on someone else's QA, done = every reported item verified live against their acceptance criteria. Rare-case hardening goes to a written follow-up list rather than blocking delivery, unless the owner says otherwise.
