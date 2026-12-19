# Briefs and sessions

## Contents
- When to start a session
- Brief anatomy
- Ancestry check
- Naming and tracking
- Handing off before context grows
- Brief anti-patterns

## When to start a session
Inline: a handful of tool calls, a lookup, a one-line fix, reading to decide.
New session: a task of its own (outlives the turn, ends in a branch/commit, reviewable apart, independent of other work). One session per task; never a grab-bag session.
A piece of the current task (reading widely, testing what you just built) runs inline or as the single subagent, not as a session.

## Brief anatomy
A brief is the only context the builder has. Write it so a stranger could execute it.
1. **Goal**: the outcome in one or two sentences, and why it matters.
2. **Files/area**: where to look; known entry points; what not to touch.
3. **Constraints**: limits (no Workflow, one subagent at a time on Sonnet, no deploys, no pushes to the release line, no secrets in files), compatibility, style.
4. **Done looks like**: observable checks: exact tests to run and expected result, behavior to demonstrate, evidence to report.
5. **Base**: branch and commit to build on, plus the live hash, and the ancestry check to run first.
6. **Report format**: commit hash, changed files, test counts, open issues; end the turn after reporting.
Synthesize what you know; never write "based on the findings" and leave the builder to rediscover them.

## Ancestry check
Before building (builder) and again before release (coordinator/auditor):
```
git merge-base --is-ancestor <live-hash> <base-or-candidate>  && echo OK
```
Non-zero means the candidate is missing something live, usually a hardening commit that shipped after the branch was cut. Stop, rebase or merge from live, re-test. Never "fix" by forcing.

## Naming and tracking
Give each session a short name tied to the task. Keep a table in the coordinator: session, model, branch, state, last verified claim. Mention the session name in every message so it is unambiguous.

## Handing off before context grows
When your context is large, or a task is done and a new phase begins, write a handoff note (template) into the project handoff file and continue in a fresh session that reads it. Don't wait for 1M. A fresh session with a 2-page handoff is cheaper and more accurate than a huge one.

## Anti-patterns
- Brief with no definition of done.
- Builder told to "figure out the base".
- Two builders on the same files.
- Builders that deploy, merge to the release line or approve their own work.
- Re-briefing from memory instead of from the handoff file.
