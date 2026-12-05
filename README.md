# spec-council

*by [MarCor Solutions](https://marcorsolutions.com/en/?ref=spec-council)*

![spec-council overview](assets/spec-council-overview.jpg)

*English | [Español](README.es.md)*

**[Spec Kit](https://github.com/github/spec-kit) tells you what to build. It doesn't tell you what's wrong with your plan before you build it.**

spec-council runs the same spec → plan → tasks pipeline — handing off to Spec Kit's own skills when your project has them, or writing the same artifacts directly when it doesn't — then adds four adversarial reviewers (Domain, Architecture, Security, QA) that read the plan and try to break it before any code exists. Each one assumes its area is broken until the artifacts prove otherwise. Reviewers run one after another (each builds on the last) or all at once with a Devil's Advocate to merge and challenge them. Blockers surface automatically as new tasks, not just prose you have to remember to act on, and the findings you reject are remembered so the next run doesn't repeat them.

### See it catch something

Reviewers verify claims against your actual source, not just the prose in front of them. Example of the kind of thing that surfaces: a plan says a field is rendered "verbatim," copying a pattern from elsewhere in the codebase — the Security Auditor checks the actual template-rendering code, finds it doesn't auto-escape, confirms the precedent the plan claims to follow escapes every interpolated value with zero exceptions, and blocks: real XSS path, not a theoretical one. The fix (an explicit escaping requirement plus an injection test case) is spelled out in the same report. A fixed BLOCKER gets a fresh run of the same reviewer to verify the fix against source before the run continues — not a re-read of the new wording.

**The honest tradeoff:** four extra review passes (five in parallel mode) cost more tokens than skipping review entirely — that's the price of catching a missing tenant-scope check or an untested edge case before you ship it, not after. In Claude Code every reviewer runs as a forked subagent, so each one starts fresh instead of carrying the whole growing thread. Use it for features where a wrong plan is expensive (money, permissions, data migrations, multi-repo work); a one-line bug fix doesn't need a council.

## Usage

```
/spec-council add password reset by email
/spec-council --mode parallel multi-currency invoices
/spec-council --auto export quotes to PDF
```

| Flag | Effect |
|---|---|
| *(none)* | Sequential review, pauses to show you the spec, asks about findings at the end |
| `--mode parallel` | Four reviewers at once, then the Devil's Advocate |
| `--auto` | No pauses or questions; findings are saved as *unreviewed* lessons |

Natural language works too: "run spec council on …", "council review this spec".

**Which mode?** Sequential when one lens should shape another (a security rule that QA must test). Parallel for big specs where speed and independent opinions matter more.

## How it works

1. **Spec** — writes `specs/<NNN>-<feature-slug>/spec.md`. If [GitHub Spec Kit](https://github.com/github/spec-kit) is installed in the project (and its own agent-native `speckit-specify` skill is present), this phase delegates to it entirely — real numbering, real git-branch hooks, real quality-checklist validation, not reimplemented. Otherwise this skill resolves its own fresh `specs/NNN-slug/` directory and writes a generic template — never a flat, collision-prone path.
2. **Plan** — writes `plan.md` into the same feature directory, same delegate-if-present logic.
3. **Tasks** — writes `tasks.md`, one atomic task per line, same logic.
4. **Council** — four reviewers read the artifacts and each write a report:
   - Domain Reviewer
   - Architecture Guardian
   - Security Auditor
   - QA Planner

   Every reviewer is adversarial by design — each persona is instructed to assume its area is broken until the artifacts prove otherwise (domain rules, architecture fit, security/isolation, test coverage).

   **Sequential (default):** each reviewer reads the earlier reports and builds on them. Any reviewer can `BLOCK`; a block pauses the run and surfaces the finding before continuing.

   **Parallel (`--mode parallel`):** the four reviewers run at once without seeing each other (faster, no anchoring on the first reviewer's framing). A fifth reviewer, the **Devil's Advocate**, then merges duplicates, resolves conflicts, and attacks what all four agreed on. All blocks are surfaced together at the end.
5. **Synthesis** — merges findings into the feature directory's `council/REPORT.md` and appends council-raised blockers to `tasks.md` as new tasks.
6. **Lessons** — asks which findings were wrong for your project and why, and saves them to `specs/council-lessons.md`. Every later run hands that list to the reviewers, so they stop repeating known false positives. Findings you don't judge (you skip the question, or run with `--auto`) are saved as *unreviewed*: reviewers see them as context, never as a reason to stay quiet, and the next run asks about them again. This is the only "memory" the skill has: a plain file you can read, edit, and commit.

Nothing outside the feature's own `specs/<NNN>-<slug>/` directory is touched (plus `council/` inside it, which this skill owns even when Spec Kit generated everything else), except the shared `specs/council-lessons.md`. Source code is never modified.

## Supported agents

One skill, one install target — `.claude/skills/spec-council/` — works natively in both:

- **Claude Code** — its own skill format.
- **Cursor** — Cursor's Skills feature reads the same `SKILL.md` format, including `.claude/skills/` as a documented legacy discovery path.

Council reviewers run as real isolated subagents on both — Claude Code's `Agent` tool (`subagent_type: "fork"`) and Cursor's `Task` tool (`subagent_type: "generalPurpose"`, no pre-registration needed) — confirmed to genuinely isolate each reviewer from the rest of the conversation on both platforms. Parallel mode spawns the four reviewers in a single step; it hasn't been verified on Cursor yet.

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

The five review personas (the four reviewers plus the Devil's Advocate used in parallel mode) ship with generic checklists in [`personas/`](personas/). They're deliberately stack-agnostic — each one reads your project's `CLAUDE.md` (or `AGENTS.md`) for the specifics (stack, tenancy model, money-handling rules, etc.) rather than assuming them. Replace or extend a persona file to tune the review lens for your project.

`personas/` at the repo root is the canonical copy — edit it. `.claude/skills/spec-council/personas/*.md` is a duplicate bundled inside the skill package so it installs self-contained (a plugin/skill installer isn't guaranteed to pull files from outside the skill's own directory). If you change a persona, copy it into both places.

## Changelog

[CHANGELOG.md](CHANGELOG.md)

## Who's behind it

Built by [MarCor Solutions](https://marcorsolutions.com/en/?ref=spec-council). We use Spec Council to plan every feature of [MarCor ERP](https://marcorerp.com/?ref=spec-council), our multi-tenant ERP for small manufacturing and print businesses, before any code is written.

## License

[MIT](LICENSE)
