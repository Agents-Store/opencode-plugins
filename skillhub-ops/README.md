# skillhub-ops (OpenCode plugin)

Operate a SkillHub skills registry with the agents-store CLI: publish a skill from any project folder through the skills repository, keep every project in sync with the library, add a library skill to a project, give a person a read-only key, and check what is installed and what can be updated.

## Install

Copy this directory's contents into your project (or `~/.config/opencode/` for a global install):

```bash
cp -r .opencode opencode.json AGENTS.md /path/to/your-project/
```

Skills under `.opencode/skills/` are discovered natively by OpenCode (native skill support, Feb 2026) — no manual registration needed.

## Source

Canonical: https://github.com/agents-store/claude-public-plugins/tree/main/plugins/skillhub-ops
