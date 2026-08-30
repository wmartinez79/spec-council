# spec-council

Spec-driven development pipeline — spec → plan → tasks — followed by a sequential council review. Four specialized reviewers (Domain, Architecture, Security, QA) each critique the artifacts in turn, building on prior findings. Blockers surface automatically as new tasks.

Works with [GitHub's Spec Kit](https://github.com/github/spec-kit) `specify` CLI when it's installed, and falls back to writing the same artifacts directly when it isn't.

## Supported agents

- **Claude Code** — installable as a skill/plugin, invoked via `/spec-council`.
- **Cursor** — installable as a custom command, invoked the same way. (Council reviewers run sequentially inline rather than as isolated subagents — see [Cursor support](#cursor-support) below.)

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

```
/plugin install wmartinez79/spec-council
```

### Cursor

Copy `cursor/commands/spec-council.md` into your project's `.cursor/commands/` directory.

## Customizing the reviewers

The four review personas ship with generic checklists in [`personas/`](personas/). They're deliberately stack-agnostic — each one reads your project's `CLAUDE.md` (or `AGENTS.md`) for the specifics (stack, tenancy model, money-handling rules, etc.) rather than assuming them. Replace or extend a persona file to tune the review lens for your project.

`personas/` at the repo root is the canonical copy — edit it. `claude/skills/spec-council/personas/` is a duplicate bundled inside the Claude skill package so the plugin installs self-contained (Claude's plugin installer isn't guaranteed to pull files from outside the skill's own directory). If you change a persona, copy it into both places.

## Cursor support

Cursor has no equivalent to Claude Code's forked-subagent tool or its structured `AskUserQuestion` UI. The Cursor command runs all four reviewers sequentially in the same thread instead of as isolated subagents, and clarifying questions are asked as plain chat text instead of a structured picker. Functionally equivalent, less isolated.

## License

MIT
