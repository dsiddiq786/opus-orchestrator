# Usage budget

Goal: stay inside weekly (and 5-hour) limits without slowing delivery.

## Why usage blows up
- Long sessions resend their whole context every call; a coordinator at hundreds of thousands of tokens costs a lot per turn even when "nothing happens".
- Parallel Opus builders/reviewers/subagents multiply cost. In practice, ten parallel Opus builders hit a 5-hour limit, and parallel Opus review subagents consumed about a sixth of a quota in an hour.

## Concrete rules
1. **Fresh session per task.** Hand off before context gets large; never let a session drift toward 1M tokens.
2. **Cap concurrency:** ≤3 builders (≤1–2 if limits look tight), 1 subagent at a time, no Workflow tool.
3. **Cheapest model that fits:** Haiku for mechanical/read-only, Sonnet for building and review subagents, Opus only for planning, rulings and gating. Builders are never Opus.
4. **Narrow reviews.** Review an exact commit range and the changed files only, never the whole repo. Read small diffs yourself; use one Sonnet subagent for large ones.
5. **Small audit packets.** Hash, range, file list, test evidence, risk notes; link to details.
6. **Don't poll or chat idly.** Wait for reports.
7. **Batch audits.** Audit a combined release rather than every micro-commit, except hotfixes.
8. **Finish before starting.** Prefer closing near-shipped work over opening new tasks.
9. **Keep outputs short.** Ask builders for concise reports; put long logs in files.
10. **Watch the meter.** After a burst of activity check usage; if a window is above roughly half used early, drop to 1–2 sessions and tell the owner.
11. **Tell every session** these rules in its brief; sessions can't see each other's budgets.
