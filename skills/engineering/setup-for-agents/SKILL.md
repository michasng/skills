---
name: setup-for-agents
description: "Set up this repo for agents: seed the domain glossary and create or merge instructions, the issue tracker and triage labels. Run once per repo."
disable-model-invocation: true
---

# Setup for Agents

Scaffold the per-repo agent instructions and `docs/` that engineering skills and general agents assume:

- **`AGENTS.md`**: repo instructions and pointers to `docs/`
- **Domain glossary**: `GLOSSARY.md` (or `GLOSSARY-MAP.md`) via `domain-modeling`, plus `docs/domain.md`
- **Issue tracker and triage labels**: `docs/issue-tracker.md` and (when `triage` is installed) `docs/triage-labels.md`
- **Coding standards, Git, and testing instructions**: `docs/coding-standards.md`, `docs/git.md`, and `docs/testing.md`

This is a prompt-driven skill, not a deterministic script. Explore, present what you found, confirm with the user, then write.

## Process

### 1. Explore

Look at the current repo to understand its starting state. Read whatever exists; don't assume:

- `git remote -v` and `.git/config`: is this a GitHub or GitLab repo? Which one?
- `AGENTS.md` at the repo root: does it exist, and what instructions does it already contain?
- `GLOSSARY.md` and `GLOSSARY-MAP.md` at the repo root, plus `docs/adr/` and any `src/*/docs/adr/` directories
- `docs/`: does prior setup output already exist?
- `.scratch/`: a sign that a local-markdown issue tracker convention is already in use
- Is the `triage` skill installed? (a `triage` skill folder alongside this one, or `triage` in your available skills.) This decides whether the Triage labels section runs at all.
- Monorepo signals: a `pnpm-workspace.yaml`, a `workspaces` field in `package.json`, or a populated `packages/*` with its own `src/`. These are present only in a genuinely large multi-package repo; their absence means single-context, which is almost every repo.
- Repo context: project overview, tech stack, whether it contains library code, application code, or both, and test setup (from README, manifests, scripts, and existing files).

### 2. Domain glossary

If neither `GLOSSARY.md` nor `GLOSSARY-MAP.md` exists yet, call the Skill tool with `domain-modeling` to establish the initial glossary before continuing.

### 3. Present findings and ask

Summarise what's present and what's missing. Call the Skill tool with `asking` to ask about every applicable section.

Give a one-line explainer only when the choice genuinely branches; skip a section entirely when exploration already settled it (Triage labels when `triage` isn't installed, Domain docs when there's no monorepo).

**Section A: Template placeholders.** Draft values for any bracketed placeholders in the templates from what exploration found. Ask if the repo is empty or anything is missing or unclear.

**Section B: Issue tracker.**

> Explainer: The "issue tracker" is where issues live for this repo. Skills like `to-tickets`, `triage`, and `to-spec` read from and write to it. They need to know whether to call `gh issue create`, write a markdown file under `.scratch/`, or follow some other workflow you describe. Pick the place you actually track work for this repo.

Default posture: these skills were designed for GitHub. If a `git remote` points at GitHub, propose that. If a `git remote` points at GitLab (`gitlab.com` or a self-hosted host), propose GitLab. Otherwise (or if the user prefers), offer:

- **GitHub**: issues live in the repo's GitHub Issues (uses the `gh` CLI)
- **GitLab**: issues live in the repo's GitLab Issues (uses the [`glab`](https://gitlab.com/gitlab-org/cli) CLI)
- **Local markdown**: issues live as files under `.scratch/<feature>/` in this repo (good for solo projects or repos without a remote)
- **Other** (Jira, Linear, etc.): ask the user to describe the workflow in one paragraph; the skill will record it as freeform prose

Record the choice in `docs/issue-tracker.md`. The GitHub and GitLab templates carry a "PRs as a request surface" flag, defaulted **off**. Leave it off and don't raise it: a user who wants external PRs in the triage queue can flip the flag in the file later.

A GitHub or GitLab tracker needs a reachable repo. When the user picks one and no `git remote` points at that host, get the repo URL from them and wire it up (`git init` if needed, `git remote add origin <url>`) before going further. Done when `gh repo view` / `glab repo view` prints the project from inside this directory; if it can't, stop and tell the user what's missing.

**Section C: Triage label vocabulary.** Skip this section entirely if the `triage` skill isn't installed (exploration told you), since an uninstalled skill needs no labels.

If it is installed, ask exactly one question:

> Do you want to keep the default triage labels? (recommended: **yes**)

The defaults are the five canonical roles, each label string equal to its name: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. On **yes**, write them as-is. Only if the user says no, usually because their tracker already uses other names (e.g. `bug:triage` for `needs-triage`), collect the overrides so `triage` applies existing labels instead of creating duplicates.

**Section D: Domain docs.** Default to **single-context** (one `GLOSSARY.md` + `docs/adr/` at the repo root). This fits almost every repo; write it without asking.

Offer **multi-context** (a root `GLOSSARY-MAP.md` pointing to per-context `GLOSSARY.md` files) only when exploration found monorepo signals. Then confirm which layout they want.

**Section E: Tech stack, project kind, and testing.** Never skip `docs/testing.md` silently. If exploration couldn't determine the tech stack (for example, an empty or nearly empty repo), ask the user which tech stack they plan to use, whether the repo contains library code, application code, or both, and whether it will have automated tests.

**Section F: Contradictions with existing `AGENTS.md`.** If `AGENTS.md` already exists and any existing instruction contradicts [agent-instructions.md](./agent-instructions.md), list each contradiction and ask the user how to resolve it via `asking`.

### 4. Confirm

Show the user a draft of `AGENTS.md` (or the merged changes if it already exists) and each file to write under `docs/`. Let them edit before writing.

### 5. Write

For every template in this skill folder that applies, fill in any bracketed placeholders, resolve conditional blocks and inline instructions in HTML comments (`<!-- ... -->`) based on exploration and the choices above, and strip all such comments from the written files.

**`AGENTS.md`** (from [agent-instructions.md](./agent-instructions.md)):

- On GitLab, add "Write merge request (MR) descriptions with the `pr` skill." to the `docs/issue-tracker.md` line.
- If `AGENTS.md` already exists, edit it in-place rather than overwriting: merge in missing sections from the template, preserve non-contradicting existing rules, and apply the resolutions agreed in Section F for any contradictions.

**`docs/` files:**

- `docs/issue-tracker.md`: from the matching tracker template ([GitHub](./issue-tracker-github.md), [GitLab](./issue-tracker-gitlab.md), [local](./issue-tracker-local.md)), or written from scratch for "other".
- `docs/triage-labels.md`: from [triage-labels.md](./triage-labels.md) (only if `triage` is installed), with the agreed labels filled in. When Section C ran on GitHub or GitLab, create each configured label the tracker lacks (`gh label create` / `glab label create`).
- `docs/domain.md`: from [domain.md](./domain.md), keeping only the layout chosen in Section D.
- `docs/coding-standards.md`: from [coding-standards.md](./coding-standards.md).
- `docs/git.md`: from [git.md](./git.md), keeping external issue-tracker rules for GitHub, GitLab, or Other and dropping them for Local markdown.
- `docs/testing.md`: from [testing.md](./testing.md) (omit only when the user confirmed the repo won't have tests). Keep only the stack section(s) matching the repo's tech stack; if the stack isn't listed, replace the stack block with a concise section akin to the listed ones.

### 6. Done

Tell the user setup is complete. Mention they can edit `AGENTS.md` and `docs/*.md` directly later; re-running this skill is only necessary if they want to switch issue trackers or restart from scratch.
