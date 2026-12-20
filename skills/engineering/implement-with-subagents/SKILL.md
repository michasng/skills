---
name: implement-with-subagents
description: Implement agreed changes with parallel subagents on one integration branch. Use when the user wants the changes discussed in the conversation built by subagents, or when another skill delegates a graph of work items to subagents.
---

Before starting, read and follow the repo's **coding standards**, **testing instructions**, **Git instructions**, and **domain docs** (if available).

The input is a set of **work items**. Unless the caller provides them, the changes agreed in the conversation are the spec, and each feature is one work item.

The goal is every work item implemented on a single **integration branch**.

Work items form a **task graph** with blocking relationships. Infer the blockers from the conversation. There is always a **frontier** of items ready to be grabbed.

Start every subagent with a fresh context window.

Communicate with subagents sparsely. Explain to each **implementer subagent** only what it needs: its feature's goal, the agreed decisions that bear on it, and the domain terms involved. If the caller provides context pointers (spec, tickets, notes), pass those instead. Everything else the implementer finds itself.

**Implementer subagents** should be run in the background where possible for maximum concurrency.

## Steps

1. List the work items and their blockers. Note the commit the integration branch starts from: the **base**.

2. (optional) Use an **exploration subagent** for any exploration the items require: relevant codebase files or external documentation. Ensure it can save files: it saves its markdown notes in a directory outside the repo, accessible by all future subagents. This lets implementers focus on implementation.

3. Create the integration branch.

4. Use a fresh **implementer subagent** for each work item, each in its own worktree on its own branch. Each implementer subagent:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - calls the Skill tool with `tdd` to build the item, following the repo's testing instructions;
   - merges the integration branch tip into its own branch before reporting done.

5. Once an implementer completes, merge its work to the integration branch with a **merger subagent**.

6. If this changes the frontier, kick off more implementers for the new items.

7. Once all items are complete, call the Skill tool with `code-review` on the integration branch since the base. Describe the agreed changes in full in the prompt as the spec.

8. Triage the review's findings against the agreed changes. Drop findings that flag work the user agreed to. Fix the rest in a single fresh implementer subagent.

9. Report the integration branch, then clean up all implementer worktrees.
