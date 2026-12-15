---
name: phased-planning
description: Write or revise repository-backed Markdown execution plans in Albada's PH checklist format. Use for release roadmaps, single-feature plans, and additions or refinements to existing phases. Use the plan to guide implementation only when implementation is separately requested.
---

# Phased planning

Produce a Markdown checklist a coding agent can execute one numbered subphase
at a time. Give it the decisions, file-level changes and test expectations
needed to complete the work with a limited context window.

Use this file and its companion [format reference](references/plan-format.md)
in any coding agent that can read repository files. OpenCode can load this
skill by name. Agents without skill discovery can read both files directly.
The workflow requires no specific model, agent role, tooling or JOI checkout.

## Establish scope from evidence

1. Read the product's `AGENTS.md`, existing TODO index and affected phase files.
   Read versioning and release policy for a version plan. Read architecture,
   setup and domain docs for changes to behavior or persistence. Treat past
   plans and attached documents as format or source evidence. Apply only the
   product requirements authorized for the current request.
2. Trace each feature through its actual entry points, typed API, native
   command, domain and storage layers as applicable. Inspect direct callers,
   tests, migrations, locale catalogs and packaging where the change reaches
   them. Distinguish existing paths and symbols from proposed ones. Reuse the
   current contract when it fits. Verify platform or dependency claims from
   source or primary docs and name the runtime checks still needed.
3. Capture the accepted outcome, exclusions, ordering and dependencies.
   Settle routine design choices using repository evidence and write the
   concrete prescription into the checklist. Record rationale in the
   changelog. Give an owner-held decision a visible blocker, the input needed
   and the smallest safe handoff. Keep independent work actionable. For an
   actual platform unknown, name the probe, inputs, expected observations,
   and what result permits each follow-on path.

## Choose the deliverable

- **Small feature or fix.** One `ph_NN-short-slug.md` is enough. Start with
  one numbered work group and include its verification in the same group.
  Split if needed. Use the established feature directory or requested location.
- **Add or refine a phase.** Extend the current TODO in place. Keep verified
  boxes, stable IDs and relevant history. Give a new phase the next free ID,
  then link it in the intended execution order. When an authorized reorder
  renumbers phases, update filenames, headings, dependencies, README and TOC
  links together. Keep final verification after all included feature work.
- **Plan a version.** Read the release policy and compare version sources
  (for Albada, package and Tauri manifests, Cargo package, locks, release notes
  and available Git tags). Record discrepancies and distinguish the current
  source version from the latest verified release. Use the user's explicit
  target if it fits project policy. Otherwise select the next applicable
  SemVer increment and record the baseline and reason. In Albada's pre-1.0
  policy a compatible correction is PATCH (`0.1.1` → `0.1.2`) and a
  coherent user-facing change is MINOR (`0.1.1` → `0.2.0`). Reserve
  `1.0.0` for the deliberate compatibility milestone.
  Version numbers, phase IDs and SQLite migration numbers advance separately.
  Create or revise `docs/todo/vMAJOR.MINOR.PATCH/README.md` and its phase
  files. State included and deferred work, dependencies, acceptance gates,
  owner blockers and the execution order. Include baseline work when needed.
  Put verification, upgrade and release preparation last.

An instruction to write a plan authorizes its documentation changes. Treat
feature implementation, manifest bumps, commits, pushes, tags and publication
as separate actions governed by the user's request and repository policy.

## Write the checklist

Read [the format reference](references/plan-format.md) for the exact file
shape, an implementation-ready example and the completion audit.

- Use `ph_NN-short-slug.md` and `# PH N — Title`. Put the phase objective and
  starting point first. Use `## N.M — Title` for every implementation or
  verification group. Give each group an objective, inputs, ordered boxes
  and an observable `Done when`. Keep phase overview headings unnumbered.
- Make each box executable in the current codebase. Specify the files and
  symbols, the requested edit, the resulting interface or behavior, and the
  edge cases needed for correctness. Use indented steps, compact snippets,
  SQL, JSON or expected-value tables when they remove interpretation.
  A lone “define,” “decide,” “maintain,” or “verify” needs the concrete
  operation, evidence and result that satisfy it.
- Keep each subphase runnable in a bounded session. Aim for about 300–500
  lines of substantive detail for a substantial implementation phase. A
  quick feature or a phase pending owner input can be shorter. Split at a
  dependency or test boundary when a phase becomes unwieldy. For Albada,
  plan subphases below the 300,000-token session ceiling.
- Use optional routing roles only where the repo uses them. Label the work
  by expertise and let the local environment map roles to models. The
  steps themselves must be complete enough for a single coding agent.

## Keep the plan resumable

Use open boxes for pending work and check only work supported by observed
execution. Preserve unrelated changes. Update the phase links, the version
README and `docs/todo/main.md` as applicable. Record material decisions,
scope changes, PR/merge outcomes, checks actually run and the next unchecked
step in the dated product changelog. Record decisions there once and link
them when useful. Keep phases focused on the current execution instructions.

Before delivery, walk the box order as a new implementer. Confirm that every
box has the inputs, code anchor and success condition needed to execute it.
Validate relative links, IDs, scope and the documentation diff. Leave
unexecuted application checks as pending.
