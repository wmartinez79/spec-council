# Changelog

All notable changes to this project are documented here. Format loosely follows [Keep a Changelog](https://keepachangelog.com/); this project doesn't yet follow strict semver pre-1.0 conventions since 1.0.0 is the first tagged release.

## [1.0.0] — 2026-08-30

First tagged release. Spec → plan → tasks pipeline plus four-agent adversarial council review (Domain, Architecture, Security, QA), installable as a Claude Code plugin and a Cursor Skill from the same `.claude/skills/spec-council/` directory.

- Real GitHub Spec Kit integration: delegates to Spec Kit's own agent-native skills (`speckit-specify`/`speckit-plan`/`speckit-tasks`) when installed, including real per-feature numbering (`specs/NNN-slug/`) and git-branch hooks; falls back to its own templates under the same safe numbered-directory convention when Spec Kit isn't present. Never writes to a flat, collision-prone path.
- Four review personas (`personas/`), stack-agnostic — each reads the target project's own `CLAUDE.md`/`AGENTS.md` for specifics rather than assuming them.
- Council reviewers run as genuinely isolated subagents on both platforms — Claude Code's `Agent`/`fork`, Cursor's `Task`/`generalPurpose` — confirmed via direct testing, not assumed.
- A fixed BLOCKER triggers a fresh run of the same reviewer to verify the fix against source; a fixed CONCERN gets a one-line addendum on its origin report rather than silently going stale.
- Installable via `claude --plugin-dir` (local/dev), `claude plugin marketplace add` (this repo doubles as its own marketplace), or Cursor's Remote Rule / local Skills copy.
