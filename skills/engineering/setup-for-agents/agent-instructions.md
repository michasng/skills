# AGENTS

## Project

[one sentence to describe the project]

## Working Agreements

- Ask when requirements are unclear or contradict each other
- **YAGNI**: Implement only required features
- Match the codebase's established paradigms and patterns
- Follow the domain glossary (or glossaries) in everything you write and name
- Be extremely concise in everything you write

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
[Most important commands (lint, format, type-check and run tests)]
```

- Do not suppress static analysis
- Avoid type casts; if unavoidable, explain why in a short comment

## Documentation

- Documentation is instructive, not descriptive
- Keep up-to-date and concise
- Keep documentation free of references to specific code

<!-- with-testing -->

- Follow `docs/testing.md` when writing or reviewing tests

<!-- /with-testing -->

- Follow `docs/git.md` when interacting with Git
- Follow `docs/domain.md` when exploring the codebase
- Follow `docs/issue-tracker.md` when reading, creating, or updating issues

<!-- with-triage -->

- Follow `docs/triage-labels.md` when triaging or labelling issues

<!-- /with-triage -->
