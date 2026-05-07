# ClalPOC Specs

Source of truth for the Clal product specs. Implementation lives in
[ClalPOC-Vue](https://github.com/Walkmaze/ClalPOC-Vue) (frontend) and the future backend repo. The original
React proof-of-concept is at [ClalPOC](https://github.com/Walkmaze/ClalPOC).

## Why this repo exists

We use **Spec-Driven Development**: the spec describes what we're building and why; the plan(s) describe how.
Code is allowed to deviate from the spec only after the spec has been updated. This repo is the single source
of truth — both frontend and backend reference it.

## Structure

```
.
├── constitution.md          project principles (changes rarely)
├── README.md                this file
└── features/
    └── NNN-<feature-slug>/
        ├── spec.md          WHAT + WHY — user-facing, no implementation details
        ├── plan-frontend.md HOW on the FE side (Vue/TS)
        ├── plan-backend.md  HOW on the BE side (when applicable)
        ├── tasks.md         ordered checklist of TODOs
        └── notes.md         decisions log, alternatives, open questions
```

Numbering is monotonic (`001`, `002`, …) — once assigned a number, a feature keeps it even if the slug
changes.

## Workflow

For every new feature or non-trivial change:

1. **Spec first.** Open a PR adding/updating `features/NNN-<slug>/spec.md`. Spec describes the user-facing
   behaviour: who needs this, what problem it solves, success criteria. No code references, no API shapes,
   no UI implementation. Goal: someone with no codebase context can read and understand it.
2. **Plan second.** Once spec is merged, write `plan-frontend.md` (and/or `plan-backend.md`). Plans
   reference sections of the spec and specify how they'll be built: data shapes, API contracts, components,
   storage, error paths.
3. **Tasks third.** Decompose plan into ordered tasks in `tasks.md`. Each task should be small enough to land
   in one PR.
4. **Implement.** Each implementation PR in the FE/BE repo references the spec/plan/task.
5. **Drift control.** If during implementation the plan needs to change, update the plan first, then the
   code. Never the other way round.

A feature is "done" when all tasks are checked off and behaviour matches the spec.

## What lives here vs in code repos

- **Here:** problem statements, requirements, data models (TypeScript-style interfaces as documentation),
  API contracts, decisions, ADRs.
- **Not here:** runnable code, CI config, build scripts, design files (those go in design repos), READMEs
  that explain how to run the app (those live in code repos).

## Status

Bootstrap. Constitution and first feature pending.
