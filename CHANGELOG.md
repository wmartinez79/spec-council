# Changelog

All notable changes to this project are documented here. Format loosely follows [Keep a Changelog](https://keepachangelog.com/); this project doesn't yet follow strict semver pre-1.0 conventions since 1.0.0 is the first tagged release.

## [1.2.0] — 2026-11-29

- Lessons default save: findings the user doesn't judge (question skipped, dismissed, or `--auto`) are saved under `## Unreviewed` in `specs/council-lessons.md` instead of being lost. Later runs pass them to reviewers as context only, never to suppress a finding, and offer them again for judging. Only findings the user explicitly rejects go under `## Rejected`.

## [1.1.0] — 2026-11-29

- `--mode parallel`: the four reviewers run at once without seeing each other, then a new Devil's Advocate reviewer (`personas/devils-advocate.md`) merges duplicates, resolves conflicts, and challenges the consensus. Sequential stays the default.
- Domain Reviewer no longer assumes money must be integer cents; it checks the project's own documented representation (decimal projects were getting false BLOCKERs).
- Lessons: after synthesis, the user marks findings that were wrong for the project; they're saved to `specs/council-lessons.md` and passed to every reviewer on later runs so known false positives stop coming back.

## [1.0.0] — 2026-08-30

First tagged release. Spec → plan → tasks pipeline plus four-agent adversarial council review (Domain, Architecture, Security, QA), installable as a Claude Code plugin and a Cursor Skill from the same `.claude/skills/spec-council/` directory.

- Real GitHub Spec Kit integration: delegates to Spec Kit's own agent-native skills (`speckit-specify`/`speckit-plan`/`speckit-tasks`) when installed, including real per-feature numbering (`specs/NNN-slug/`) and git-branch hooks; falls back to its own templates under the same safe numbered-directory convention when Spec Kit isn't present. Never writes to a flat, collision-prone path.
- Four review personas (`personas/`), stack-agnostic — each reads the target project's own `CLAUDE.md`/`AGENTS.md` for specifics rather than assuming them.
- Council reviewers run as genuinely isolated subagents on both platforms — Claude Code's `Agent`/`fork`, Cursor's `Task`/`generalPurpose` — confirmed via direct testing, not assumed.
- A fixed BLOCKER triggers a fresh run of the same reviewer to verify the fix against source; a fixed CONCERN gets a one-line addendum on its origin report rather than silently going stale.
- Installable via `claude --plugin-dir` (local/dev), `claude plugin marketplace add` (this repo doubles as its own marketplace), or Cursor's Remote Rule / local Skills copy.
