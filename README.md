# spec-council

Spec-driven development pipeline — spec → plan → tasks — followed by a sequential council review. Four specialized reviewers (Domain, Architecture, Security, QA) each critique the artifacts in turn, building on prior findings. Blockers surface automatically as new tasks.

Works with [GitHub's Spec Kit](https://github.com/github/spec-kit) `specify` CLI when it's installed, and falls back to writing the same artifacts directly when it isn't.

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

Marketplace install (once listed): add this repo as a marketplace source, then install from it:
```
/plugin marketplace add wmartinez79/spec-council
/plugin install spec-council@spec-council
```
This repo doesn't ship a `.claude-plugin/marketplace.json` yet — only `plugin.json`, which is enough for the local/dev path above. Marketplace listing is a separate step, not yet done.

### Cursor

Either:
- **Remote Rule** — Customize → Rules → Add Rule → Remote Rule (GitHub), point it at this repo.
- **Local copy** — copy `.claude/skills/spec-council/` into your project's own `.claude/skills/` (or `.cursor/skills/`) directory.

## Customizing the reviewers

The four review personas ship with generic checklists in [`personas/`](personas/). They're deliberately stack-agnostic — each one reads your project's `CLAUDE.md` (or `AGENTS.md`) for the specifics (stack, tenancy model, money-handling rules, etc.) rather than assuming them. Replace or extend a persona file to tune the review lens for your project.

`personas/` at the repo root is the canonical copy — edit it. `.claude/skills/spec-council/personas/*.md` is a duplicate bundled inside the skill package so it installs self-contained (a plugin/skill installer isn't guaranteed to pull files from outside the skill's own directory). If you change a persona, copy it into both places.

## License

[MIT](LICENSE)
