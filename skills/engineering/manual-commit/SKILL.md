---
name: manual-commit
description: Leave staging and commits to the user, suggesting atomic commit messages after each change so they can review and edit between turns.
disable-model-invocation: true
---

Before starting, read the repo's **Git instructions** (if available).

Apply edits directly to the working tree, leave the staging area and git history untouched, and suggest atomic commit message(s) after each change so the user can review, edit, and commit locally. Hold this workflow for the rest of the session unless the user says otherwise.

If changes were already discussed before this skill was invoked, apply them now and finish with suggested commit message(s).

## Each turn

1. **Treat prior state as stale.** The user may have edited files, staged changes, or committed since your last reply. Re-check git state or re-read specific files on demand before relying on them.

2. **Act on the user's reply:**
   - **User committed**: verify the git state and move on to the next step or task.
   - **User gave feedback**: apply the requested edits directly to the working tree while leaving the staging area untouched, so the user can diff your new edits against whatever they already staged.
   - **User asks to continue** (without having committed): stage and commit _only_ the in-scope changes atomically using your suggested commit message(s), leaving any unrelated local changes untouched, then move on.

3. **Suggest commit message(s) and pause.** Follow the repo's Git instructions (if available). Scope the message(s) strictly to your contributions and related user edits to them (staged or unstaged), ignoring unrelated local changes.
   - When the in-scope changes warrant multiple atomic commits, list each suggested commit message with a brief note of which files or changes belong to it.
   - On feedback turns, omit previously suggested commit messages that still fit; only suggest an updated message when the combined in-scope changes no longer match.
   - Pause for the user's review.

## Composing with `/implement` and `/implement-spec`

- **With `/implement`**: follow this workflow instead of committing automatically.
- **With `/implement-spec`**:
  - Keep ready frontier tickets running in background implementer worktrees as usual; each implementer still commits inside its own isolated worktree.
  - Land completed tickets (and code-review fixes) onto the integration branch one at a time as unstaged working-tree changes, pausing once per ticket for manual review with its suggested atomic commit message(s).
  - Advance to landing the next ticket only after the user commits or asks to continue (committing the in-scope changes atomically first).
