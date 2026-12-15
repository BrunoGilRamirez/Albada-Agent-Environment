# Phase checklist format

## Files and identifiers

- Existing TODOs supply naming, index and priority conventions.
- A version directory uses `docs/todo/v0.2.0/` or the project's existing
  equivalent. Its README lists the release baseline, target, included and
  deferred outcomes, ordered links to phases, blockers and version exit
  gates. The development index points to the active work and dated handoff.
- A single feature can be one standalone Markdown file. In a new Albada
  feature plan with no established destination, use
  `docs/todo/features/<feature-slug>/ph_01-<feature-slug>.md`.
- Each phase file uses `ph_01-short-slug.md` and heading `# PH 1 — Short title`.
  `## Objective` and `## Starting point` introduce the phase. Number work
  groups `1.1`, `1.2` and so on. A number refers to a specific work slice,
  independent of the feature's SemVer target.
- Use `[ ]` and `[x]` as the work status. Use existing priorities. Albada uses
  P0 for required outcomes or invariants, P1 for maintainability and
  verification work, and P2 for deferrable polish.

## Phase shape

```markdown
# PH 3 — Feature title

## Objective

Describe the user-visible or technical state that the whole phase delivers.

## Starting point

Cite current repository paths, reusable behavior and required earlier
subphases. Add a small routing table here only when the repo uses roles.

## 3.1 — One implementable change

**Objective.** Name the outcome of this subphase.

- [ ] **P0** Introduce or edit the named symbol in the exact file.
  - Specify the behavior, inputs and outputs.
  - Include an exact API shape, code fragment, SQL statement or example
    if it determines how the edit must work.
  - Cover the relevant failure, retry or compatibility path.
- [ ] **P1** Add the named cases to the test file and run the focused check.
  - Give at least one concrete input and expected result.

**Done when** the observable result and the applicable checks pass.

## 3.2 — Follow-on work

Give the next slice its own objective, checkboxes and completion evidence.
```

## Example of an executable slice

This sample illustrates specificity. Use current repository symbols and
requirements when creating a real plan.

```markdown
## 4.1 — Preserve old Analytics links

**Objective.** Open the report under Settings and keep old saved URLs usable.

- [ ] **P0** In `src/App.tsx`, lazy-load the report at
  `/settings/analytics`. Replace the old route's element with a redirect.
  - Use `Navigate` with `replace` so Back returns to the previous screen.
  - Pass through `search` and `hash` from `useLocation()`.
- [ ] **P0** In `src/components/navigation/AppSidebar.tsx`, remove the
  `/analytics` item from `NAV_ITEMS`. Add the canonical link in
  `src/app/settings/page.tsx` next to Notifications.
  - Use the existing Settings link styling and the localized
    `settings.sections.analytics` label.
- [ ] **P1** Add a router test using the same route records as production.
  Start at `/settings`, navigate to `/analytics?ref=old#report` and expect
  `/settings/analytics?ref=old#report`. Going back once must land on
  `/settings`.

**Done when** Settings is the visible entry point and old bookmarks keep
their URL state through a single history replacement.
```

## Adapt detail to the implementation

- For an IPC change, identify frontend wrapper, command and DTO names,
  payload casing, result shape, validation, error mapping and registration.
- For persistence, show the proposed schema or JSON changes when material.
  Name the migration sequence and existing-record mapping, IDs or content
  to preserve, constraints, transaction boundaries, fixtures and expected
  post-upgrade state. Reserve migration numbers against the current branch.
- For a UI change, specify route, placement, enabled state, focus or
  accessibility behavior, localization and the existing interactions to
  preserve. Include an exact UI or integration scenario.
- For a Windows capability, distinguish mocked checks from actual packaged
  behavior. Name the build command, fixture environment, installer or
  runtime, user action and expected OS result.
- For verification and release, give the applicable commands, exact
  version sources, upgrade and install evidence, known blockers and
  maintainer approval point. Verify each supported packaging path.

## Handoff and audit

1. Verify that a fresh agent can execute the first unchecked box using this
   phase, the mentioned code and the latest relevant changelog.
2. Search for vague placeholders, stale paths, duplicated instructions,
   numbering collisions and links broken by a move. Check the phase order
   against dependencies and inspect what would happen if a gate stays open.
3. Confirm that unapproved choices are visibly pending, completed work
   has evidence and the entire diff stays within the requested scope.
4. In the product's dated changelog record phase/subphase IDs, material
   decisions and reasons, accepted/rejected/deferred PR or merge decisions,
   verification actually performed and the next unchecked item. Use the
   product's timezone and established filename convention, normally
   `docs/changelog/YYYY-MM-DD.md` in Albada. Keep personal data, internal
   logs and machine-specific paths out of public materials.
