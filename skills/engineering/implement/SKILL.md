---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Before starting, read and follow the repo's **coding standards**, **testing instructions**, **Git instructions**, **domain docs**, and **issue tracker** (if available).

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, call the Skill tool with `asking`.

Call the Skill tool with `tdd` where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with `code-review` to review the work. Commit any fixes on top.
