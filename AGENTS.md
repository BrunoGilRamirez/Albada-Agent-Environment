# Albada Agent Environment Instructions

This repository contains the public, versioned AI-assisted development
environment used by the creator of Albada. It is designed to be cloned as
Albada's `.opencode` directory.

## Rules

- Keep all configuration and documentation in English.
- Never add credentials, tokens, sessions, private databases, personal
  records, journal or therapy content, real conversation logs, or secrets.
- Keep project-specific product rules in Albada's public `AGENTS.md`; this
  repository may reference them but must not replace them.
- Treat model selection, routing, permissions, and skills as auditable
  configuration. Explain material changes in the changelog.
- Prefer the smallest configuration change that solves the problem.
- Preserve working configurations with Git tags before experimental changes.
- Do not make Albada depend on OpenCode or any specific model to build or test.

## Albada Repository Workflow

When an agent is working in an Albada checkout, it must also read and follow
the checkout's public `AGENTS.md` and the repository policies in
`docs/versioning.md`, `docs/branching.md`, and `docs/releasing.md`.

- Use short-lived `feature/*`, `fix/*`, or `docs/*` branches for coherent work
  and Pull Requests into `main`, unless a small documentation change is
  explicitly handled directly on `main`.
- A push or merge is not a release. Do not create a release merely because a
  commit reached `main`.
- Select application versions according to the Albada SemVer policy and keep
  `package.json`, `src-tauri/tauri.conf.json`, and matching release notes
  synchronized when a version changes.
- Create an annotated `vMAJOR.MINOR.PATCH` tag only for an explicitly approved
  release. Never reuse, move, force-update, or delete a tag attached to a
  published release.
- Do not publish or modify a GitHub Release, create a public tag, or trigger a
  distribution workflow without explicit user authorization. Prepare changes
  and commands for review when publication has not been requested.

## Phased plans

For a version roadmap, feature plan or change to an existing phase, load
the `phased-planning` skill. Agents without skill discovery can read
[`skills/phased-planning/SKILL.md`](skills/phased-planning/SKILL.md) from
this directory and follow its reference.

## Review checklist

- Is the change free of private content and secrets?
- Does it preserve the public Albada contribution boundary?
- Are model, permission, and retention implications documented?
- Is the rollback path clear?
- Has the relevant configuration been checked for syntax and consistency?
