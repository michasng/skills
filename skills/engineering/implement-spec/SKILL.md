---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

Before starting, read and follow the repo's **issue tracker** (if not configured, tell the user to run `/setup-for-agents`), plus its **coding standards**, **testing instructions**, **Git instructions**, and **domain docs** (if available).

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them.

## Steps

1. Read the spec and tickets to understand the task graph.

2. Call the Skill tool with `implement-with-subagents`, with each ticket as a work item and the blocking relationships as the graph. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers. Use its exploration step when the tickets need it. Apply these deviations:
   - Open a draft PR after the first merge in its step 5 (a branch with no commits ahead of main can't open one), if the issue tracker closes work through PRs or the user asks for one. Mark it as closing the spec and tickets.
   - Fix every issue the code review raises in its step 8; skip the triage.
   - Replace its step 9 with step 3 below.

3. If a draft PR exists, comment the code review's reports on it and mark it ready for review. Otherwise, resolve each ticket the way the issue tracker closes work, and report the integration branch. Clean up all implementer worktrees.
