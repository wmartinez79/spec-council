# Contributing

## Customizing or improving a reviewer persona

`personas/*.md` at the repo root is the canonical copy — edit there first. `.claude/skills/spec-council/personas/*.md` is a duplicate bundled inside the skill package so a plugin/skill install is self-contained (an installer isn't guaranteed to pull files from outside the skill's own directory). **Every change to a persona must be copied into both places** before committing — nothing enforces this automatically yet, so double-check `diff -r personas/ .claude/skills/spec-council/personas/` is empty before you push.

## Changing `SKILL.md`

There's only one copy of `SKILL.md`, at `.claude/skills/spec-council/SKILL.md` — no root-level duplicate to keep in sync.

Keep Phase 4 (council review) tool-agnostic: it needs to work as Claude Code's `Agent`/`fork` and Cursor's `Task`/`generalPurpose` (or whatever future runtimes add), not hardcoded to one platform's tool names. If you're not sure a change holds up on both, say so in the PR rather than asserting it does.

## Validating your changes

```
claude plugin validate .
```

Checks `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` are well-formed and agree with each other. Also runs in CI (`.github/workflows/validate.yml`) on every push/PR to `main`.

For a real functional test (not just manifest shape), install locally and actually run the skill against a real feature in a real project:

```
claude --plugin-dir /path/to/spec-council
```

then trigger `/spec-council` (or your Cursor equivalent) inside a project that has its own `CLAUDE.md`/`AGENTS.md`. A change that passes `plugin validate` but breaks the actual pipeline won't be caught by CI — dogfood it.

## A note on honesty in this repo's own docs and reports

This project's whole premise is reviewers that verify claims against real source instead of trusting prose. Hold changes to `SKILL.md`, the personas, and the README to the same bar: don't claim a capability (a tool exists, a platform behaves a certain way, a fix is verified) without actually checking it. Several real bugs in this repo's history came from exactly that — an assumption stated as fact, then repeated in multiple files before someone actually tested it. If you're not sure, say "unverified" rather than asserting.

## License

Contributions are accepted under the same [MIT license](LICENSE) as the rest of the repo.
