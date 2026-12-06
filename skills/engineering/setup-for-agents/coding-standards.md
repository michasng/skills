# Coding Standards

## General

- **YAGNI**: Implement only required features
- Match the codebase's established paradigms and patterns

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

## Coding Rules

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
- Do not suppress static analysis
- Avoid type casts; if unavoidable, explain why in a short comment

## Documentation

- Documentation is instructive, not descriptive
- Keep up-to-date and concise
- Keep documentation free of references to specific code
