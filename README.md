# spec-council

Spec-driven development pipeline — spec → plan → tasks — followed by a sequential council review. Four specialized reviewers (Domain, Architecture, Security, QA) each critique the artifacts in turn, building on prior findings. Blockers surface automatically as new tasks.

Works with [GitHub's Spec Kit](https://github.com/github/spec-kit) `specify` CLI when it's installed, and falls back to writing the same artifacts directly when it isn't.

## Supported agents

- **Claude Code** — installable as a skill/plugin, invoked via `/spec-council`.
- **Cursor** — installable as a custom command, invoked the same way. (Council reviewers run sequentially inline rather than as isolated subagents — see [Cursor support](#cursor-support) below.) Shell-out, plain-text clarifying questions, and structured multi-choice questions were all confirmed working from a custom command via smoke test (2026-08-29).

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

Copy `cursor/commands/spec-council.md` into your project's `.cursor/commands/` directory.

## Customizing the reviewers

The four review personas ship with generic checklists in [`personas/`](personas/). They're deliberately stack-agnostic — each one reads your project's `CLAUDE.md` (or `AGENTS.md`) for the specifics (stack, tenancy model, money-handling rules, etc.) rather than assuming them. Replace or extend a persona file to tune the review lens for your project.

`personas/` at the repo root is the canonical copy — edit it. Two other copies exist and need manual sync when you change a persona:
- `claude/skills/spec-council/personas/*.md` — bundled inside the Claude skill package so the plugin installs self-contained.
- `cursor/commands/spec-council.md` — the checklists are inlined directly into the command file itself (not a separate file) since Cursor's install is "copy this one file" and relative-path resolution to sibling files from a custom command is unverified.

## Cursor support

Confirmed via smoke test on a custom command (2026-08-29):
- **Shell-out** — works. Verified with an unguessable command (random value + timestamp), not just a plausible-looking guess.
- **Plain-text clarifying questions** — works. The agent genuinely pauses and resumes only after a reply.
- **Structured multi-choice questions** — works. A real clickable picker (options + Skip/Continue) rendered from a custom command, functionally equivalent to Claude's `AskUserQuestion`.

The one real gap: Cursor has no equivalent to Claude Code's forked-subagent tool. The Cursor command runs all four council reviewers sequentially in the same thread instead of as isolated subagents — same findings, less context isolation between them.

## License

[MIT](LICENSE)
