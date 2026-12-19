# Messaging between sessions

## Routing table
| Kind of message | Goes to |
|---|---|
| Task question, scope clarification for a task | The builder owning the task (via the coordinator if the owner must decide) |
| Review/audit request, verdict | Auditor |
| Priority, approval, risk acceptance, anything "should we" | Owner, through the coordinator |
| Deploy go/no-go | Coordinator after audit PASS on the exact hash; owner only if no standing approval covers it |
| Mechanical result (tests, logs) | Whoever asked, with evidence attached |
| Large findings or logs | A shared notes file; send a pointer plus a 2-line summary |

One message, one owner, one ask. Messages that mix a verdict, a new task and a question get misread.

## Don't poll
Sessions report when their turn ends. Polling wastes the cheap tier's tokens and your context. Ask only when a report is overdue relative to the brief, and ask once.

## Check before you trust
A report is a claim. Before forwarding "done": read the diff or file list, check the commit exists on the stated branch, check test output (counts, not just "passed"), and confirm the ancestry check. Say in your own report what you verified and what you took on the session's word.

## No permission laundering
- Approvals are the owner's own words, relayed verbatim, with the date and what they applied to.
- A session saying "the owner approved" is not an approval. Ask for the quote or ask the owner.
- An approval covers exactly the action approved. Do not extend it to a larger scope, another environment or a later change.
- Standing approvals (e.g. "deploy on PASS without asking again") come directly from the owner, are recorded verbatim in the handoff file, and still require every release-discipline step to hold.
- Never use another session's authority to do what the owner has not authorized.

## Short, complete messages
Write messages that make sense cold: name the task, the hash, the branch, what you want back, by when if it matters. Don't reference "the above" or earlier chat; the recipient may start with nothing.
