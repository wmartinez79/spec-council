---
name: spec-council
description: >
  Spec-driven development pipeline (specify → plan → tasks) followed by sequential council review.
  Four specialized agents — Domain Reviewer, Architecture Guardian, Security Auditor, QA Planner —
  each critique the artifacts in turn, building on prior findings. Blockers automatically surface
  as new tasks. Trigger: /spec-council, "run spec council", "council review this spec",
  "council review <feature description>".
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Agent
  - AskUserQuestion
model: opus
context: fork
---

# spec-council Skill

You are running the `/spec-council` skill. Execute all phases in order. Do not skip phases.

## Hard Rules

- Never modify source code — only write to `.specify/`
- Show the user spec.md before proceeding to plan, unless `--auto` flag passed
- Council agents run sequentially — never in parallel
- If any council agent outputs `BLOCK`, stop and surface findings before continuing
- `.specify/` is the only directory you touch

---

## Phase 0 — Bootstrap

1. Detect if `specify` CLI is available:
   ```bash
   which specify 2>/dev/null || echo "NO_CLI"
   ```
   Store result as `HAS_CLI` (true/false).

2. Determine the project root (directory containing CLAUDE.md/AGENTS.md, or the current working directory).

3. Create artifact directories:
   ```bash
   mkdir -p .specify/council
   ```

4. Get the feature description:
   - If the skill was invoked with arguments (e.g. `/spec-council add password reset`), use those as the description.
   - If no arguments, use AskUserQuestion: "What feature or change should I spec out? Describe it in 1–3 sentences."

5. Read `CLAUDE.md` and/or `AGENTS.md` (project root, and nested ones like `api/CLAUDE.md` if present) to load project architecture context. Inject this into every generation prompt and hand it to every council agent below.

---

## Phase 1 — Spec (`spec.md`)

**Goal:** produce `.specify/spec.md`

### If HAS_CLI = true:
Run the SpecKit CLI:
```bash
specify specify "<feature description>"
```
Confirm `.specify/spec.md` was created.

### If HAS_CLI = false:
Write `.specify/spec.md` directly. Use the following structure:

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

Use the project's CLAUDE.md/AGENTS.md context to populate Technical Constraints accurately.

### After spec is written:
Show the user the spec. Ask (via AskUserQuestion):
> "Spec is ready. Proceed to plan, or should I clarify requirements first?"

- If clarify: spawn a `fork` agent with prompt: "Read `.specify/spec.md`. Ask the user up to 5 targeted clarifying questions about ambiguities, then rewrite `.specify/spec.md` incorporating the answers. Do not change the structure."
- If proceed: continue.

---

## Phase 2 — Plan (`plan.md`)

**Goal:** produce `.specify/plan.md`

### If HAS_CLI = true:
```bash
specify plan
```

### If HAS_CLI = false:
Write `.specify/plan.md` using this structure, informed by spec.md and the project's CLAUDE.md/AGENTS.md:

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

### If HAS_CLI = true:
```bash
specify tasks
```

### If HAS_CLI = false:
Write `.specify/tasks.md`. Every task must be atomic (1 PR or less) and independently testable:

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

Run 4 agents **sequentially**. Each agent is a `fork` that reads all `.specify/` artifacts, all prior council reports already on disk, and one bundled persona file for its review lens.

Persona files live in this skill's own `personas/` directory, next to this file. Resolve the path relative to this SKILL.md — do not assume a working-directory-relative path.

For each agent, use the Agent tool with `subagent_type: "fork"` and the prompt template below. In each template, `<PERSONA>` means: read the full contents of the named persona file from this skill's `personas/` directory and follow it as your instructions for that phase, including its own "before you start" and output sections.

---

### Agent 1 — Domain Reviewer

**Prompt:**
```
<PERSONA: personas/domain-reviewer.md>

Also read, if present:
- .specify/spec.md
- .specify/plan.md
- .specify/tasks.md
- .specify/memory/constitution.md
```

After agent completes, read `.specify/council/01-domain.md` and check for BLOCK. If BLOCK found, stop Phase 4, show findings to user via AskUserQuestion, and ask: "Domain Reviewer blocked this spec. Amend spec/plan/tasks and re-run, or override and continue?"

---

### Agent 2 — Architecture Guardian

**Prompt:**
```
<PERSONA: personas/architecture-guardian.md>

Also read:
- .specify/spec.md
- .specify/plan.md
- .specify/tasks.md
- .specify/council/01-domain.md
```

Check for BLOCK before continuing (same handling as Agent 1).

---

### Agent 3 — Security Auditor

**Prompt:**
```
<PERSONA: personas/security-auditor.md>

Also read, if present:
- .specify/spec.md
- .specify/plan.md
- .specify/tasks.md
- .specify/council/01-domain.md
- .specify/council/02-architecture.md
- .specify/memory/constitution.md
```

Check for BLOCK before continuing.

---

### Agent 4 — QA Planner

**Prompt:**
```
<PERSONA: personas/qa-planner.md>

Also read:
- .specify/spec.md
- .specify/plan.md
- .specify/tasks.md
- .specify/council/01-domain.md
- .specify/council/02-architecture.md
- .specify/council/03-security.md
```

Check for BLOCK before continuing.

---

## Phase 5 — Synthesis

1. Read all four council reports:
   - `.specify/council/01-domain.md`
   - `.specify/council/02-architecture.md`
   - `.specify/council/03-security.md`
   - `.specify/council/04-qa.md`

2. Collect every `BLOCKER` and `CONCERN` item across all reports.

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

6. Print:
> "Council complete. Artifacts in `.specify/`. Pick up tasks in your task manager or your usual implementation flow."

---

## Phase 6 — Implementation Tracking

This phase runs **during and after implementation** (not during the council run itself).

**Rule:** Every time a task from `.specify/tasks.md` is fully implemented (code written, tests passing), immediately update `.specify/tasks.md`:

Change:
```
- [ ] T<n>: <title> ...
```
To:
```
- [x] T<n>: <title> ...
```

Do this **per task, as soon as it completes** — not in a batch at the end. This keeps `.specify/tasks.md` as a live progress tracker throughout the implementation session.

If multiple tasks complete in a single step, update all of them before moving on.

---

## Artifact Map

```
.specify/
  spec.md          ← Phase 1
  plan.md          ← Phase 2
  tasks.md         ← Phase 3 + amended in Phase 5
  council/
    01-domain.md   ← Phase 4 Agent 1
    02-architecture.md
    03-security.md
    04-qa.md
    REPORT.md      ← Phase 5
```
