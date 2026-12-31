# agent-guard-ops (OpenCode plugin)

Safety guards for Claude Code, three PreToolUse hooks that ask before the riskiest operations and stay silent on everyday work: irreversible deletion, takeover of the host or of the guards themselves, and secrets leaving the machine. One hook for Bash, one for MCP tools, one for the file tools. Asks and never forbids; a command that only has to be written clearer goes back to the agent without a prompt, and every prompt is explained by the agent in the language the user writes in. The host's own production paths, trusted domains and API hosts are set once in the plugin options, nothing is built into the code.

## Install

Copy this directory's contents into your project (or `~/.config/opencode/` for a global install):

```bash
cp -r .opencode opencode.json AGENTS.md /path/to/your-project/
```

Skills under `.opencode/skills/` are discovered natively by OpenCode (native skill support, Feb 2026) — no manual registration needed.

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/agent-guard-ops
