# Project constraints

Flowly is a Paseo plugin (ID `flowly`). This page is the short form; the full, binding rules are in `docs/agents/`. Read the matching file before you act.

## Always

- Act as a colleague: judge a request before acting. If it is wrong or conflicts with an invariant, a spec or an earlier decision, say so plainly with evidence before implementing; stop for the user's call when it is fundamental. Once the user decides, follow it and record it in the spec.
- Before changing code, read the area's spec (find it in `docs/SPEC-OUTLINE.md`) and its `docs/PROGRESS.md` entries; search these files, do not read them whole. Read `docs/SINGLE-ROOT-SPEC.md` before modifying project, task, workspace or tool behavior.
- Write or update the spec before implementing a feature. Record completed, failed and unrun checks separately.
- Run `npm run typecheck` and the relevant tests before every handoff; report commands, exit codes and counts.
- The working tree is shared with other sessions: commit only this task's changes, by hunk when a file mixes work.

## Never

- Never stash, reset `--hard`, check out or otherwise overwrite someone else's uncommitted changes.
- Never move directories, reparent native resources, or archive/delete Paseo resources or directories implicitly. Only the user-confirmed exceptions in `docs/agents/product-invariants.md` may.
- Preserve existing plugins, workspaces, sessions, projects and data. Do not overwrite the separately installed `paseo-kanban` plugin. CLI/MCP clients never mutate the plugin's data file directly.
- Tests use isolated temp directories and identified fixtures, and clean up everything they created. Do not delete any resource that predates the test or whose ownership is uncertain. Never delete, remove, archive, wrap up or reset the Tinylink demo project.
- UI tests never interact with the user's fullscreen Paseo window. On the phone, never act outside Flowly's own flow, never send a message, never press Install.
- Do not spawn implementation agents without explicit authorization. Do not create a new workspace or worktree for a subagent without asking.
- Use subprocess argument arrays, never shell interpolation. Do not expose tokens or unrelated user configuration in logs.
- Never create a second Paseo connection in client UI. Client code: no HTML, DOM, CSS strings, `localStorage`, or server/Node imports (listed exceptions only).
- Never bypass branch protection with `--admin` without the user's say-so. When unsure whether a change goes straight to `main` or through a PR, ask.
- Never create a registry submission with `gh issue create` or the API.

## Before you do X, read

- Disagreeing with or questioning a request: `docs/agents/working-relationship.md`
- Starting any code change or writing a spec: `docs/agents/required-reading-and-delivery-order.md`
- Touching projects, cards, workspaces, sessions, archive/delete/remove/wrap-up/restore, attention, background or temporary sessions: `docs/agents/product-invariants.md`
- Writing client, server or shared code (file layout, SDK use, UI text and i18n, animation, performance, text input, cold start, Hermes, persistence, the Paseo-internals exceptions): `docs/agents/architecture-and-compatibility.md`
- Adding or changing a user-visible feature (welcome tour, tips, What's new): `docs/agents/onboarding-upkeep.md`
- Adding a switch or core action, logging a daemon failure, or touching telemetry: `docs/agents/telemetry-upkeep.md`
- Testing, verifying, installing locally, delegating to test or subagent sessions, fixtures and cleanup, UI, screenshot or phone tests: `docs/agents/testing-and-local-installation.md`
- Committing, pushing, branching or opening and following a PR: `docs/agents/git-workflow.md`
- Releasing or submitting to the Paseo plugin registry: `docs/agents/releases-and-registry-submissions.md`

## Commands

- `npm install`
- `npm run typecheck`
- `npm test`
- `paseo plugin install "$PWD" --id flowly`
- `paseo plugin reload flowly`
- `paseo plugin logs flowly`

When creating a commit, stage only this project's changes.
