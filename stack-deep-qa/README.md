# stack-deep-qa (OpenCode plugin)

Deep autonomous QA and security testing of an application: web, Android, APIs and security, iOS (simulator when a Mac is available, static otherwise), MCP servers, command-line and terminal programs, and Telegram bots (their offline layers, with Mini Apps). Derives user flows from the code and the live interface, runs them as a user would, tests security inside a human-written scope, and leaves plain regression tests behind. Heavy work runs in a remote session on a leased Docker host. Open-source engines; every action above observing is checked, rate-limited and logged by a stdlib guard.

## Install

Copy this directory's contents into your project (or `~/.config/opencode/` for a global install):

```bash
cp -r .opencode opencode.json AGENTS.md /path/to/your-project/
```

Skills under `.opencode/skills/` are discovered natively by OpenCode (native skill support, Feb 2026) — no manual registration needed.

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/stack-deep-qa
