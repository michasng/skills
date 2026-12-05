# Git Instructions

Follow these rules when interacting with Git.

<!-- with-external-issue-tracker -->

- Use the ID of the issue you are working on; ask if it is unknown

<!-- /with-external-issue-tracker -->

- Follow [Conventional Branch](https://conventionalbranch.org/)
  - `<type>/<description>`
  - Types: `feat/`, `fix/`, `hotfix/`, `release/`, `chore/`
  - Descriptions use lowercase alphanumerics, hyphens, and dots
  <!-- with-external-issue-tracker -->
  - Include issue ID: `feat/proj-123-add-login-page`
  <!-- /with-external-issue-tracker -->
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
  <!-- with-external-issue-tracker -->
  - Footer: reference the issue ID: `Refs: PROJ-123`
  <!-- /with-external-issue-tracker -->

```
<type>: extremely concise summary

[optional body]

[optional footer(s)]
```
