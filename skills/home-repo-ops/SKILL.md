---
name: home-repo-ops
description: Safely commit, push, and synchronize changes across Git submodules and update agent skills in the projects-home workspace.
---

# Submodule & Workspace Operations

Use this skill whenever modifying files inside a submodule, bumping submodule pointers in `projects-home`, or propagating skill updates across repositories.

## 1. Submodule Commit & Push Rules
1. **Never commit inside a detached `HEAD`:** Before staging or committing inside any submodule, verify `git branch --show-current` is non-empty. If detached, check out the target branch (typically `main`) first.
2. **Commit bottom-up (inner -> outer):**
   - Stage, commit, and `git push` inside the child submodule first.
   - Return to the `projects-home` root, stage the updated submodule path (`git add <submodule-name>`), and commit the pointer bump.
   - Never push `projects-home` with a submodule pointer referencing an unpushed local commit.
3. **Avoid accidental cross-submodule edits:** Keep each commit scoped to a single submodule unless the task explicitly spans multiple repositories.

## 2. Managing & Propagating Skills
1. **Custom vs. vendor skills:**
   - Keep custom, user-maintained skills in `agents-skills/skills/<skill-name>/SKILL.md`.
   - Install third-party vendor skills directly from their upstream repositories (`npx skills add <vendor>/<repo> --skill <name> -y`) into consuming projects rather than copying them into `agents-skills`.
2. **Propagating updates:**
   - Ensure changes in `agents-skills` are committed and pushed to `origin` before updating consumers.
   - Run `npx skills check` in target directories (or across all `skills-lock.json` directories) to identify outdated hashes.
   - Update consuming projects with `npx skills update <skill-name> -y`, then commit `skills-lock.json` inside each updated submodule before bumping pointers in `projects-home`. `.agents/` and `.claude/` are gitignored local installs — restore them with `npx skills install`; never commit them.
3. **Removing or renaming skills:**
   - If a skill was deleted in `agents-skills`, run `npx skills remove <skill-name> -y` in each consuming repo and verify no stale entry remains in `skills-lock.json`.

## 3. Verification Checklist
Before finishing any multi-repo task, verify from `projects-home`:
- `git status` shows no dirty or untracked submodule states (`modified content` or `untracked content`).
- Every modified submodule has a clean working tree (`git -C <submodule> status -s` is empty) and `@{u}` is up to date.

