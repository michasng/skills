# Coding Standards

## General

- **YAGNI**: Implement only required features
- Match the codebase's established paradigms and patterns
- Use American English

## Design Principles

Design modules and contracts by these principles. Name them to discuss trade-offs.

- **Separation of Concerns**: Cut by both technical concerns (I/O at the edges) and feature
- **Deep Modules**: Hide complexity behind simple contracts
- **Single Responsibility**: Each class or function has one cohesive reason to change
- **Composition**: Avoid inheritance
- **Don't Repeat Yourself**: All knowledge (including behavior) has one source of truth; duplicating 1-2 lines is fine
- **Open/Closed Principle**: Extend behavior without modifying existing code
- **Dependency Inversion**: Depend on abstractions at boundaries
- **Inversion of Control**: Pass dependencies explicitly as parameters (constructor, method, or function injection); avoid singletons, service locators, and calling or instantiating concretions directly (except trivial helpers or value objects)
- **Interface Segregation**: Depend on the smallest contract you need

## Coding Rules <!-- adapt to the repo's language(s): substitute concrete syntax for examples and drop rules that don't apply -->

- One primary export per file, named after it; co-locate only its tightly coupled types, constants, or private helpers instead of creating trivial single-constant or single-type files
- **Encapsulation**: Hide internal state; prefer local over global scope
- **Command-Query Separation**: A function either changes state or returns data, not both
- **Flat Control Flow**: Use early returns over nesting
- **Self-Documenting Code**
  - Expressive, unabbreviated names
  - Consistent language and domain terminology
  - Boolean values as adjectives without `is`/`has`/`can` prefixes (`disabled`, `valid`, `loading`)
  - Functions start with verbs (`findUser`, `isValid`)
  - Include units and formats (`durationSeconds`, `payloadJson`)
- **Magic Values**: Keep literals inline when the call site explains their role; extract constants to the most local scope for reuse or to provide non-obvious context
- Remove dead code, commented-out blocks, and leftover `TODO`s
- Use strict typing and null-safety (avoid untyped escapes and non-null assertions)
- Do not suppress static analysis or linter checks
- Use `async`/`await` and `try`/`catch` over promise/future callback chains
- Use functional transforms (e.g. `.map`, comprehensions) for pure data transformations
- Use `for` loops over `forEach` to perform side effects
- Avoid type casts; if unavoidable, explain why in a short comment
- **Comment Sparingly**
  - Only comment to give non-obvious context
  - Explain _why_ something exists, not restate _what_ it does
  - Keep comments free of references to specific code

<!-- for-libraries -->

- Describe public library APIs briefly in doc comments

<!-- /for-libraries -->
<!-- for-applications -->

- Do not use doc comments in application code

<!-- /for-applications -->

## Documentation

- Keep up-to-date and concise
- Keep documentation free of references to specific code
- Documentation is instructive, not descriptive
