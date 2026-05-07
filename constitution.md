# Constitution

> Project principles. These change rarely. Every spec, plan, and PR is bound by these.

## 1. Spec drives code

Code is allowed to deviate from a spec only after the spec has been updated and merged. If during
implementation we discover the plan is wrong, we stop, update the plan (and the spec if needed), and only
then continue coding. The spec is the contract; the code is the artifact.

**Why:** without this rule, specs rot the moment they meet reality and stop being useful.

## 2. Specs describe behaviour, not implementation

`spec.md` is for users (PMs, stakeholders, future engineers without context). It describes the problem,
the user, success criteria, and edge cases. It does not contain component names, API shapes, framework
references, or "how" of any kind. Implementation details live in `plan-*.md`.

**Why:** if specs leak implementation, they become impossible to read and they conflate two audiences
(business vs engineering) into one document that serves neither well.

## 3. Smallest reasonable unit

Features ship in the smallest reasonable unit. Specs and plans are decomposed into tasks that can land in
one PR each. We don't ship "the whole regulations system" — we ship "upload a file", then "list files",
then "extract entries", and so on.

**Why:** small PRs are reviewable, reversible, and de-risk integration. Big-bang feature branches are
where bugs hide.

## 4. PII never leaves the browser unredacted

Personally identifiable values from member data and customer contracts (names, IDs, dates of birth, phones,
emails, bank accounts, employer names, ID photo confidence scores) are redacted before being sent to any
third-party LLM or external service. The redaction layer is non-optional and is reviewed in every PR that
touches data flow. Field _keys_ may travel; field _values_ may not.

**Why:** the POC processes simulated data, but the same code paths will run against real Clal data. The
guardrail must exist from day one.

## 5. Bilingual by default (EN + HE, RTL aware)

Every user-facing string ships with both English and Hebrew translations. Domain text fields (regulation
titles, requirements, contract clauses, validation names, audit messages, outcome messages) carry an `He`
sibling field where applicable. Layout, dates, numbers, and currency formatting respect the locale. RTL
layout is verified before merge.

**Why:** the product is for the Israeli insurance market; English-only is a non-shipping state, not an
acceptable iteration.

## 6. Domain logic stays pure

Pure logic (validation engine, data generators, regulation parsing rules, flow construction) lives in the
`domain/` layer with no framework or browser dependencies. Stores, components, and services consume it. A
piece of code that does `Math.random()`, calls `fetch`, reads `localStorage`, or imports from `vue` or
`pinia` does not belong in `domain/`.

**Why:** the day we move the validation engine to a backend or a worker, the code should not need
rewriting. It should just be re-imported.

## 7. Spec the integration, not just the feature

Every feature spec answers: how does this integrate with Flowmaze? Does it depend on auth? Does it consume
or expose API contracts the backend needs to honour? If a feature crosses the FE/BE boundary, the spec
makes the boundary explicit and the API contract is part of the spec.

**Why:** the POC ran in isolation. Real product runs inside Flowmaze. Specs that ignore that produce
features that don't fit.

## 8. Decisions are written down

Non-obvious choices (why we picked Pinia options syntax over setup, why regulations are extracted by Claude
rather than by a parser, why HITL state lives in module-level Maps and not Pinia) are recorded in
`features/NNN/notes.md` or in `adrs/` if the decision is project-wide. "Because Claude said so" or "because
we always did it that way" is not a decision — it's an absent decision.

**Why:** future-you and the next engineer need the why, not just the what. The `git log` is not enough.

---

## Glossary

- **POC** — the React proof of concept at [Walkmaze/ClalPOC](https://github.com/Walkmaze/ClalPOC). Source
  of truth for behaviour until the Vue port reaches parity.
- **Vue port** — the implementation at [Walkmaze/ClalPOC-Vue](https://github.com/Walkmaze/ClalPOC-Vue).
- **Flowmaze** — the parent product platform. The Clal feature set is being built to integrate into it.
- **HITL** — Human-In-The-Loop. A validation step that pauses the flow and requires a human reviewer's
  decision (approve / reject / escalate).
- **KB** — Knowledge Base. The collection of regulation entries (file-derived + manual) that drives
  scenario validation.
- **DriverU** — downstream system that receives the final outcome payload when a scenario completes.

## Out of scope (project-wide)

- Native mobile apps. Web-first.
- Offline mode. The product assumes network connectivity.
- User-customisable themes. Dark teal palette is the design language.
- Custom flow diagram editing in the UI (visualization only — covered out of scope in the Vue port).

## Amending this document

Changes to the constitution require a PR with rationale and at least one approval from a maintainer. Avoid
amending in the same PR that uses the new rule — split into "amend constitution" then "apply rule".
