## Project

Agent-agnostic skills for software engineering and productivity.

## Working Agreements

- Ask when requirements are unclear or contradict each other
- **YAGNI**: Implement only required features
- Match the codebase's established paradigms and patterns
- Follow the domain glossary in everything you write and name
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

## Design Principles

Design modules and contracts by these principles. Name them to discuss trade-offs.

- **Separation of Concerns**: Cut by both technical concerns (I/O at the edges) and domain context
- **Deep Modules**: Hide complexity behind simple contracts
- **Single Responsibility**: Each class or function has one cohesive reason to change
- **Composition**: Avoid inheritance
- **Don't Repeat Yourself**: All knowledge (including behavior) has one source of truth
- **Open/Closed Principle**: Extend behavior without modifying existing code
- **Dependency Inversion**: Depend on abstractions at boundaries
- **Inversion of Control**: Inject dependencies rather than instantiating concretions directly (except trivial helpers or value objects)
- **Interface Segregation**: Depend on the smallest contract you need

## Coding Principles

- **Encapsulation**: Hide internal state; prefer local over global scope
- **Command-Query Separation**: A function either changes state or returns data, not both
- **Flat Control Flow**: Use early returns over nesting
- **Self-Documenting Code**
  - Expressive, unabbreviated names
  - Consistent language and domain terminology
  - Boolean values as adjectives without `is`/`has`/`can` prefixes (`disabled`, `valid`, `loading`)
  - Functions start with verbs (`findUser`, `isValid`)
  - Include units and formats (`durationSeconds`, `payloadJson`)
- **No Magic Values**: Extract named constants or enums to provide context; self-explanatory literals are fine
- **Comment Sparingly**
  - Write comments only to explain _why_, never _what_; skip docstrings unless they add non-obvious context
  - Keep comments free of references to specific code
- Remove dead code, commented-out blocks, and leftover `TODO`s

## Verification

```bash
pnpm format:check
pnpm check-frontmatter
```

- Do not suppress static analysis
- Avoid type casts; if unavoidable, explain why in a short comment

## Documentation

- Documentation is instructive, not descriptive
- Keep up-to-date and concise
- Keep documentation free of references to specific code
- Follow `docs/git.md` when interacting with Git
- Follow `docs/domain.md` when exploring the codebase
- Follow `docs/issue-tracker.md` when reading, creating, or updating issues
- Follow `docs/triage-labels.md` when triaging or labelling issues
