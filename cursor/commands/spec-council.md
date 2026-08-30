---
description: >
  Spec-driven development pipeline (specify → plan → tasks) followed by sequential council review.
  Four specialized reviewer lenses — Domain, Architecture, Security, QA — each critique the
  artifacts in turn, building on prior findings. Blockers automatically surface as new tasks.
---

# spec-council

Run all phases below in order. Do not skip phases. This command is self-contained — every reviewer checklist is inlined; don't assume any external file exists beyond what the phases below explicitly tell you to read.

## Hard Rules

- Never modify source code — only write to `.specify/`
- Show the user `spec.md` before proceeding to plan, unless the user's invocation included an `--auto` flag
- Run the four council reviews **sequentially, in the same thread** — one at a time, not in parallel (Cursor has no isolated-subagent primitive for this; each review below is a distinct step you execute in order)
- If any council review below concludes `BLOCK`, stop and surface the finding to the user before continuing
- `.specify/` is the only directory you touch

---

## Phase 0 — Bootstrap

1. Detect if the `specify` CLI is available:
   ```bash
   which specify 2>/dev/null || echo "NO_CLI"
   ```
   Remember this result as `HAS_CLI`.

2. Determine the project root (directory containing `CLAUDE.md`/`AGENTS.md`, or the current working directory).

3. Create artifact directories:
   ```bash
   mkdir -p .specify/council
   ```

4. Get the feature description:
   - If invoked with arguments, use those as the description.
   - Otherwise, ask the user: "What feature or change should I spec out? Describe it in 1–3 sentences." Use a structured question if you have one available; otherwise ask in plain text and wait for the reply.

5. Read `CLAUDE.md` and/or `AGENTS.md` (project root, and nested ones like `api/CLAUDE.md` if present) to load project architecture context. Carry this context into every phase below.

---

## Phase 1 — Spec (`spec.md`)

**Goal:** produce `.specify/spec.md`

If `HAS_CLI` is true, run:
```bash
specify specify "<feature description>"
```
Confirm `.specify/spec.md` was created.

If `HAS_CLI` is false, write `.specify/spec.md` directly:

```markdown
# Spec: <Feature Name>

## Overview
<What this feature does and why it is needed. 2–4 sentences.>

## Requirements
1. <Functional requirement>
2. ...

## Acceptance Criteria
1. <Verifiable criterion — "given X, when Y, then Z" format preferred>
2. ...

## Technical Constraints
- <Existing patterns, libraries, or rules this must respect>
- <Architectural boundaries this project enforces (isolation model, soft-delete-only, etc.), if any>

## Out of Scope
- <Explicit exclusions to prevent scope creep>
```

Use the project's `CLAUDE.md`/`AGENTS.md` context to populate Technical Constraints accurately.

After the spec is written, show it to the user and ask: "Spec is ready. Proceed to plan, or should I clarify requirements first?"

- If clarify: read `.specify/spec.md`, ask the user up to 5 targeted clarifying questions about ambiguities, then rewrite `.specify/spec.md` incorporating the answers without changing its structure.
- If proceed: continue.

---

## Phase 2 — Plan (`plan.md`)

**Goal:** produce `.specify/plan.md`

If `HAS_CLI` is true:
```bash
specify plan
```

If `HAS_CLI` is false, write `.specify/plan.md`, informed by `spec.md` and the project's `CLAUDE.md`/`AGENTS.md`:

```markdown
# Plan: <Feature Name>

## Approach
<Architecture decisions. Which patterns/layers are used. Why.>

## Files / Modules Affected
- `path/to/file.ts` — <what changes>
- ...

## Implementation Steps
1. <Step title> (deps: none)
   <1–2 line description>
2. <Step title> (deps: step 1)
   ...

## Risks
- <Risk> — <Mitigation>
```

---

## Phase 3 — Tasks (`tasks.md`)

**Goal:** produce `.specify/tasks.md`

If `HAS_CLI` is true:
```bash
specify tasks
```

If `HAS_CLI` is false, write `.specify/tasks.md`. Every task must be atomic (1 PR or less) and independently testable:

```markdown
# Tasks: <Feature Name>

## Checklist
- [ ] T1: <Title> — <1-line description> (deps: none)
- [ ] T2: <Title> — <1-line description> (deps: T1)
- [ ] T3: <Title> — <1-line description> (deps: T1)
- [ ] T4: <Title> — <1-line description> (deps: T2, T3)

## Notes
<Any sequencing or parallelism notes>
```

---

## Phase 4 — Council Review

Run the four reviews below **in order, in this same thread**. For each one: read the checklist, read the listed input files, write the report file, then check its verdict before moving to the next.

Every reviewer is adversarial by design — assume its area is broken until the artifacts prove otherwise. That's the whole review strategy; there's no separate "devil's advocate" step.

### Review 1 — Domain Reviewer

You are a Domain-Driven Design specialist reviewing this pre-implementation design. Assume domain rules are broken until proven otherwise. Advisory-only — write only your own report file, nothing else.

Read the project's `CLAUDE.md`/`AGENTS.md` for its stack and any documented invariants (how money is stored, existing aggregate/entity boundaries). If `.specify/memory/constitution.md` exists, read it too and defer to it over the checklist below.

Also read: `.specify/spec.md`, `.specify/plan.md`, `.specify/tasks.md`.

Checklist:
1. **Aggregate design** — boundaries clearly identified, single root entity per aggregate, cross-aggregate references use IDs not embedded documents, entities enforce invariants (not anemic data bags), ownership/lifecycle explicit.
2. **Invariant planning** — state transitions have guard conditions, domain rules identified per entity, validation mapped to domain/service layer not just controllers, creation vs. update invariants distinguished.
3. **Financial design** (skip if no monetary data) — money as integers/minor units never floats, rounding strategy specified for tax/discount/totals, billing flows idempotent, concurrency strategy defined.
4. **Architectural separation** — domain logic separated from controllers/infra in the plan, services as orchestrators not domain-logic containers, DTOs separate from domain models, no transport-layer leakage into domain entities, tasks don't mix concerns.
5. **Event design** (skip if no async/event flow) — events represent real state changes not CRUD notifications, publish-after-commit ordering specified, consumer idempotency defined, out-of-order/DLQ handling addressed.
6. **Task coverage** — index creation covered, N+1 prevention addressed, spec edge cases have corresponding tasks.

Write `.specify/council/01-domain.md`:
```
# Council Report: Domain Reviewer

## Findings
- BLOCKER: <issue> — <what must change>
- CONCERN: <issue> — <suggestion>
- NOTE: <observation>
(Use only these three tags. Omit a category if nothing was found.)

## Verdict
APPROVE | APPROVE_WITH_CONCERNS | BLOCK
(BLOCK only if a BLOCKER exists.)
```

If the verdict is `BLOCK`: stop Phase 4, show the findings to the user, and ask: "Domain Reviewer blocked this spec. Amend spec/plan/tasks and re-run, or override and continue?" Otherwise, continue to Review 2.

---

### Review 2 — Architecture Guardian

You review this design for fit against the target codebase's existing structure — module boundaries, dependency direction, naming, wiring. Assume the plan will drift from existing conventions until proven otherwise. Advisory-only.

Read the project's `CLAUDE.md`/`AGENTS.md` for module layout and naming conventions. Skim the directories the plan says it will touch (or the closest existing analogs) to see how similar features are actually structured today.

Also read: `.specify/spec.md`, `.specify/plan.md`, `.specify/tasks.md`, `.specify/council/01-domain.md`.

Checklist:
- Tasks that would create circular imports or violate the project's documented layer structure.
- New files/modules that don't follow existing naming or placement conventions.
- Cross-module dependencies that bypass documented dependency rules.
- Missing wiring steps (module registration, DI registration, route registration — whatever the project's framework requires).
- Domain Reviewer findings above that also have architectural implications worth restating here.

Write `.specify/council/02-architecture.md`:
```
# Council Report: Architecture Guardian

## Findings
- BLOCKER: <issue> — <what must change>
- CONCERN: <issue> — <suggestion>
- NOTE: <observation>
(Use only these three tags. Omit a category if nothing was found.)

## Verdict
APPROVE | APPROVE_WITH_CONCERNS | BLOCK
(BLOCK only if a BLOCKER exists.)
```

Same BLOCK handling as Review 1, then continue to Review 3.

---

### Review 3 — Security Auditor

You review this design for authorization, isolation, and input-handling risks before any code is written. Assume authorization is broken and boundaries leak until proven otherwise. Advisory-only.

Read the project's `CLAUDE.md`/`AGENTS.md` for its actual auth model — how identity flows through a request, what the isolation boundary is (multi-tenant header, org ID, workspace ID, or none at all for a single-user app), what guard/middleware pattern it already uses. If `.specify/memory/constitution.md` exists, read it too and defer to it. **Skip all isolation-boundary items below if the project has no multi-tenant/multi-org concept** — don't invent one.

Also read: `.specify/spec.md`, `.specify/plan.md`, `.specify/tasks.md`, `.specify/council/01-domain.md`, `.specify/council/02-architecture.md`.

Checklist:
1. **Identity & auth design** — no new auth mechanism invented where one exists; no contract accepts identity/tenant/org from body/query/path when the convention is session/token/header-derived.
2. **Isolation boundary design** (skip for single-tenant projects) — scoping field required (not optional) on every scoped entity, compound indexes/unique constraints scoped within the boundary, guard/middleware enforced at class/route level not ad-hoc, all queries scoped, cross-boundary access fails as "not found" not "forbidden."
3. **Authorization design** — permission checks at service layer not just controller, no trusting client-provided identifiers for ownership, privilege-escalation paths considered and closed.
4. **Contract/DTO boundary design** — create/update DTOs exclude server-derived fields, responses don't leak internal/other-tenant data, external input has a validation layer.
5. **Data exposure & secrets** — no implied logging of secrets/tokens/PII, no hardcoded credentials, error responses don't leak stack traces.
6. **Async/event flow** (skip if none) — consumers idempotent, dead-letter/retry-limit strategy specified.
7. **Task coverage** — isolation/authorization test tasks exist, not just happy-path; guard/middleware setup has its own explicit task.

Write `.specify/council/03-security.md`:
```
# Council Report: Security Auditor

## Findings
- BLOCKER: <issue> — <what must change>
- CONCERN: <issue> — <suggestion>
- NOTE: <observation>
(Use only these three tags. Omit a category if nothing was found.)

## Verdict
APPROVE | APPROVE_WITH_CONCERNS | BLOCK
(BLOCK only if a BLOCKER exists.)
```

Same BLOCK handling as Review 1, then continue to Review 4.

---

### Review 4 — QA Planner

You review this design and the three prior council reports for test-coverage and task-quality gaps. Advisory-only.

Read the project's `CLAUDE.md`/`AGENTS.md` for its testing conventions (unit vs. integration split, test placement, what "done" means for a task here).

Also read: `.specify/spec.md`, `.specify/plan.md`, `.specify/tasks.md`, `.specify/council/01-domain.md`, `.specify/council/02-architecture.md`, `.specify/council/03-security.md`.

Checklist:
- Every acceptance criterion in `spec.md` has a corresponding test task, not just a happy-path implementation task.
- Tasks aren't happy-path-only — error paths and spec-called-out edge cases have their own coverage.
- No task is too large to test atomically (roughly: one task, one PR, one clear pass/fail).
- Integration scenarios implied by the spec aren't left implicit.
- Every CONCERN raised by a prior report that isn't already a BLOCKER has a validating task where that makes sense.

Write `.specify/council/04-qa.md`:
```
# Council Report: QA Planner

## Findings
- BLOCKER: <issue> — <what must change>
- CONCERN: <issue> — <suggestion>
- NOTE: <observation>
(Use only these three tags. Omit a category if nothing was found.)

## Verdict
APPROVE | APPROVE_WITH_CONCERNS | BLOCK
(BLOCK only if a BLOCKER exists.)
```

Same BLOCK handling as Review 1.

---

## Phase 5 — Synthesis

1. Read all four council reports: `01-domain.md`, `02-architecture.md`, `03-security.md`, `04-qa.md`.
2. Collect every `BLOCKER` and `CONCERN` across all reports.
3. For each BLOCKER that requires a new implementation task (not just a spec edit), append it to `.specify/tasks.md`:
   ```
   - [ ] TC1: [Council] <title> — <what to implement to resolve blocker> (deps: <relevant task>)
   ```
   Prefix council-added tasks with `[Council]`.
4. Write `.specify/council/REPORT.md`:

```markdown
# Council Report — Summary

| Agent | Verdict | Blockers | Concerns |
|-------|---------|----------|----------|
| Domain Reviewer | <verdict> | <count> | <count> |
| Architecture Guardian | <verdict> | <count> | <count> |
| Security Auditor | <verdict> | <count> | <count> |
| QA Planner | <verdict> | <count> | <count> |

## All Blockers
<list from all reports>

## All Concerns
<list from all reports>

## Tasks Added by Council
<list of TC* tasks added, or "None">

## Final Status
APPROVED | APPROVED_WITH_CONCERNS | BLOCKED
```

5. Show the user `.specify/tasks.md` (final) and `.specify/council/REPORT.md`.
6. Print: "Council complete. Artifacts in `.specify/`. Pick up tasks in your task manager or your usual implementation flow."

---

## Phase 6 — Implementation Tracking

Runs during and after implementation, not during the council run itself.

Every time a task from `.specify/tasks.md` is fully implemented (code written, tests passing), immediately flip it from `- [ ] T<n>: ...` to `- [x] T<n>: ...` — per task, as soon as it completes, not batched at the end. If several finish in one step, update all of them before moving on.

---

## Artifact Map

```
.specify/
  spec.md          ← Phase 1
  plan.md          ← Phase 2
  tasks.md         ← Phase 3 + amended in Phase 5
  council/
    01-domain.md   ← Phase 4 Review 1
    02-architecture.md
    03-security.md
    04-qa.md
    REPORT.md      ← Phase 5
```
