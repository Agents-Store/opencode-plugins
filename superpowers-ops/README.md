# superpowers-ops (OpenCode plugin)

A development process on top of the superpowers plugin: TDD chosen by the kind of work without asking, reviews by size and risk, a re-review only after a Critical finding, the tests of what changed while working and the whole run once at the end, a quick lane for small edits, and a code-reviewer agent on `opus`. Adds a short summary of the rules to every session and reminds the rules right after a superpowers skill loads.

## Install

Copy this directory's contents into your project (or `~/.config/opencode/` for a global install):

```bash
cp -r .opencode opencode.json AGENTS.md /path/to/your-project/
```

Skills under `.opencode/skills/` are discovered natively by OpenCode (native skill support, Feb 2026) — no manual registration needed.

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/superpowers-ops
