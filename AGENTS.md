## Project

Agent-agnostic skills for software engineering and productivity.

## Working Agreements

- Ask when requirements are unclear or contradict each other
- Be extremely concise in everything you write

## Repo Rules

Skills are organized into bucket folders under `skills/`:

- `engineering/`: daily code work
- `productivity/`: daily non-code workflow tools

Every skill must have a reference in the top-level `README.md` and in its bucket folder's `README.md`, with the skill name linked to its `SKILL.md` and a one-line description. Both the top-level `README.md` and each bucket `README.md` group entries into **User-invoked** and **Model-invoked**.

Every `SKILL.md` is either user-invoked (`disable-model-invocation: true`, reachable only by the human) or model-invoked (model- or user-reachable). See [.agents/invocation.md](./.agents/invocation.md).

[`ask-skills`](./skills/engineering/ask-skills/SKILL.md) is the router that maps every user-reachable skill and how they relate. Whenever you add, rename, remove, or change how a user-reachable skill fits the flows, re-read `ask-skills`'s `SKILL.md` and update it so the map stays accurate: a new skill it never mentions, or a stale one it still routes to, is a router that lies.

No em-dashes anywhere in this repo's prose (`SKILL.md` files, `README.md`, ADRs, code comments). Where a sentence reaches for one, rewrite it instead with a comma, colon, period, parentheses, or a conjunction, whichever the sentence actually wants; never do a blind character substitution.

Every skill that dispatches a subagent says to start it with a fresh context window. Some harnesses fork the parent conversation by default, and a fork inherits the parent's context, which is what the subagent was meant to escape.

Whenever you need to ask the user anything, call the Skill tool with `asking`. Every skill that asks the user anything calls the Skill tool with `asking` too.

Default to `pnpm` for package manager commands and examples in this repo.

## Documentation

Read and follow the respective documentation pages as needed:

- **Domain docs** (`docs/domain.md`): when exploring, planning, or writing code, docs, or issues
- **Coding standards** (`docs/coding-standards.md`): when planning, making, or reviewing changes to the codebase
- **Git instructions** (`docs/git.md`): when interacting with Git
- **Issue tracker** (`docs/issue-tracker.md`): when reading, creating, or updating issues
- **Triage labels** (`docs/triage-labels.md`): when triaging or labelling issues
