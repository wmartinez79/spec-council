# spec-council

*English | [Español](README.es.md)*

**[Spec Kit](https://github.com/github/spec-kit) tells you what to build. It doesn't tell you what's wrong with your plan before you build it.**

spec-council runs the same spec → plan → tasks pipeline — using the `specify` CLI when it's installed, or writing the same artifacts directly when it isn't — then adds four adversarial reviewers (Domain, Architecture, Security, QA) that read the plan and try to break it before any code exists. Each one assumes its area is broken until the artifacts prove otherwise. Blockers surface automatically as new tasks, not just prose you have to remember to act on.

### See it catch something

> TODO: replace with a real transcript excerpt — a spec/plan that looked done, and the specific `BLOCKER` a reviewer actually found in it. Not written yet; don't publish this section with a fabricated example.

**The honest tradeoff:** four extra review passes cost more tokens than skipping review entirely — that's the price of catching a missing tenant-scope check or an untested edge case before you ship it, not after. Running the council sequentially, which is what happens on Cursor since it has no isolated-subagent primitive, costs *more* than that, not less: each reviewer carries the whole growing thread instead of starting fresh the way Claude Code's forked subagents do. If someone tells you sequential review saves tokens, they're wrong — isolation is the efficiency win, not the sequencing.

## Supported agents

One skill, one install target — `.claude/skills/spec-council/` — works natively in both:

- **Claude Code** — its own skill format.
- **Cursor** — Cursor's Skills feature reads the same `SKILL.md` format, including `.claude/skills/` as a documented legacy discovery path. Confirmed working end-to-end (2026-08-29): Cursor discovered the skill, read the bundled personas, and executed Phase 0 correctly against a real project.

No separate Cursor-specific adapter exists — there was one earlier (a self-contained custom command with everything inlined), but it turned out to be solving a problem Cursor's native Skills feature doesn't actually have. Removed in favor of the one shared skill.

The one confirmed capability gap: Cursor has no equivalent to Claude Code's forked-subagent tool, so the four council reviews run sequentially in the same thread there instead of as isolated subagents — same findings, less context isolation between them. Everything else (shell-out, plain-text clarifying questions, structured multi-choice questions) is confirmed working identically on both.

## How it works

1. **Spec** — writes `.specify/spec.md` from your feature description.
2. **Plan** — writes `.specify/plan.md`.
3. **Tasks** — writes `.specify/tasks.md`, one atomic task per line.
4. **Council** — four reviewers read the artifacts in sequence and each write a report:
   - Domain Reviewer
   - Architecture Guardian
   - Security Auditor
   - QA Planner

   Every reviewer is adversarial by design — each persona is instructed to assume its area is broken until the artifacts prove otherwise (domain rules, architecture fit, security/isolation, test coverage). There's no separate "devil's advocate" role; skepticism is the default posture for all four, not a bolt-on.

   Any reviewer can `BLOCK`; a block pauses the run and surfaces the finding before continuing.
5. **Synthesis** — merges findings into `.specify/council/REPORT.md` and appends council-raised blockers to `tasks.md` as new tasks.

Nothing outside `.specify/` is touched.

## Install

### Claude Code

Local/dev install — clone this repo and point Claude Code at it:
```
claude --plugin-dir /path/to/spec-council
```

Marketplace install: this repo doubles as its own marketplace.
```
claude plugin marketplace add wmartinez79/spec-council
claude plugin install spec-council@spec-council
```

### Cursor

Either:
- **Remote Rule** — Customize → Rules → Add Rule → Remote Rule (GitHub), point it at this repo.
- **Local copy** — copy `.claude/skills/spec-council/` into your project's own `.claude/skills/` (or `.cursor/skills/`) directory.

## Customizing the reviewers

The four review personas ship with generic checklists in [`personas/`](personas/). They're deliberately stack-agnostic — each one reads your project's `CLAUDE.md` (or `AGENTS.md`) for the specifics (stack, tenancy model, money-handling rules, etc.) rather than assuming them. Replace or extend a persona file to tune the review lens for your project.

`personas/` at the repo root is the canonical copy — edit it. `.claude/skills/spec-council/personas/*.md` is a duplicate bundled inside the skill package so it installs self-contained (a plugin/skill installer isn't guaranteed to pull files from outside the skill's own directory). If you change a persona, copy it into both places.

## License

[MIT](LICENSE)
