# spec-council

*English | [Español](README.es.md)*

**[Spec Kit](https://github.com/github/spec-kit) tells you what to build. It doesn't tell you what's wrong with your plan before you build it.**

spec-council runs the same spec → plan → tasks pipeline — using the `specify` CLI when it's installed, or writing the same artifacts directly when it isn't — then adds four adversarial reviewers (Domain, Architecture, Security, QA) that read the plan and try to break it before any code exists. Each one assumes its area is broken until the artifacts prove otherwise. Blockers surface automatically as new tasks, not just prose you have to remember to act on.

### See it catch something

First real dogfood run (2026-08-30), against an actual Trello task in a production ERP frontend — not a synthetic demo. The council caught 3 real, source-verified issues across the 4 reviewers, one per reviewer role except Architecture Guardian. Here's the Security Auditor one, condensed from the real report:

> The spec said the document should show the quote's `notes` field "verbatim." The plan copied an existing PDF-builder pattern that looked complete. Security Auditor read the actual `renderTemplate.ts` source, found its doc comment states *"Values should already be HTML-escaped when inserted into markup"* — it does not escape automatically — and confirmed the precedent this plan claimed to follow escapes all 16 of its interpolated values with zero exceptions, while this plan's spec never made that requirement explicit anywhere. `notes` is free-text tenant input rendered directly into a document via `iframe.srcdoc`. That's a real DOM-based XSS path, not a theoretical one — verdict `BLOCK`, with the exact fix required (an explicit escaping requirement plus a `<script>`-payload test case) spelled out in the same report.
>
> The spec was amended, the same reviewer re-ran against the fix, verified it against source rather than trusting the new wording, and changed its verdict to `APPROVE`.

The other two: Domain Reviewer caught a plan that copied a single-currency precedent for a multi-currency entity (missing FX/conversion display entirely); QA Planner caught that the project's own constitution mandates integration-test coverage for this category of change, and the task list had none. All three followed the same block → amend → re-verify-against-source cycle, not just a re-read of the new text.

**The honest tradeoff:** four extra review passes cost more tokens than skipping review entirely — that's the price of catching a missing tenant-scope check or an untested edge case before you ship it, not after. One of the benefits of using the skill in Claude Code is that your reviewers run as forked subagents, so each one starts fresh instead of carrying the whole growing thread. Claude says isolation wins over sequencing — give it a try and see for yourself.

## Supported agents

One skill, one install target — `.claude/skills/spec-council/` — works natively in both:

- **Claude Code** — its own skill format.
- **Cursor** — Cursor's Skills feature reads the same `SKILL.md` format, including `.claude/skills/` as a documented legacy discovery path. Confirmed working end-to-end (2026-08-29): Cursor discovered the skill, read the bundled personas, and executed Phase 0 correctly against a real project.

No separate Cursor-specific adapter exists — there was one earlier (a self-contained custom command with everything inlined), but it turned out to be solving a problem Cursor's native Skills feature doesn't actually have. Removed in favor of the one shared skill.

The one confirmed capability gap: Cursor has no equivalent to Claude Code's forked-subagent tool, so the four council reviews run sequentially in the same thread there instead of as isolated subagents — same findings, less context isolation between them. Everything else (shell-out, plain-text clarifying questions, structured multi-choice questions) is confirmed working identically on both.

## How it works

1. **Spec** — writes `specs/<NNN>-<feature-slug>/spec.md`. If [GitHub Spec Kit](https://github.com/github/spec-kit) is installed in the project (and its own agent-native `speckit-specify` skill is present), this phase delegates to it entirely — real numbering, real git-branch hooks, real quality-checklist validation, not reimplemented. Otherwise this skill resolves its own fresh `specs/NNN-slug/` directory and writes a generic template — never a flat, collision-prone path.
2. **Plan** — writes `plan.md` into the same feature directory, same delegate-if-present logic.
3. **Tasks** — writes `tasks.md`, one atomic task per line, same logic.
4. **Council** — four reviewers read the artifacts in sequence and each write a report:
   - Domain Reviewer
   - Architecture Guardian
   - Security Auditor
   - QA Planner

   Every reviewer is adversarial by design — each persona is instructed to assume its area is broken until the artifacts prove otherwise (domain rules, architecture fit, security/isolation, test coverage). There's no separate "devil's advocate" role; skepticism is the default posture for all four, not a bolt-on.

   Any reviewer can `BLOCK`; a block pauses the run and surfaces the finding before continuing. A fixed BLOCKER gets a fresh run of the same reviewer to verify the fix against source, not just a re-read of the new prose.
5. **Synthesis** — merges findings into the feature directory's `council/REPORT.md` and appends council-raised blockers to `tasks.md` as new tasks.

Nothing outside the feature's own `specs/<NNN>-<slug>/` directory is touched (plus `council/` inside it, which this skill owns even when Spec Kit generated everything else).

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
