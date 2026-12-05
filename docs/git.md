# Git Instructions

Follow these rules when interacting with Git.

- Follow [Conventional Branch](https://conventionalbranch.org/)
  - `<type>/<description>`
  - Types: `feat/`, `fix/`, `hotfix/`, `release/`, `chore/`
  - Descriptions use lowercase alphanumerics, hyphens, and dots
- Commit in atomic units
- Never bypass or disable checks (e.g. `--no-verify`)
- Do not push, merge, or rewrite Git history unless explicitly asked
- Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
  - Types (append `!` for a breaking change):
    - `feat`: new user-facing capability or public API
    - `fix`: bug fix in shipped code (not broken tests, CI, or docs)
    - `refactor`: restructures code while preserving external behavior (never breaking)
    - `perf`: improves performance while preserving external behavior
    - `chore`: maintenance, tooling, config, or dependencies with no shipped behavior change
    - `docs`, `test`, `ci`, `build`: changes scoped strictly to that area
  - Body: Explain context briefly

```
<type>: extremely concise summary

[optional body]

[optional footer(s)]
```
