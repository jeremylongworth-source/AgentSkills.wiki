# Compatibility Matrix

Use this page to compare where each host expects skills, project instructions, and MCP configuration.

The portable skill content stays the same. Host adapters decide where that content lives.

| Host | User skills | Project skills | Project instructions | MCP format | Verify |
|---|---|---|---|---|---|
| Codex | `~/.codex/skills` | `.agents/skills` | `AGENTS.md` | `~/.codex/config.toml` TOML | check skills list or invoke `$skill-name` |
| GitHub Copilot | `~/.copilot/skills` | `.agents/skills` or `.github/skills` | `.github/copilot-instructions.md`, `AGENTS.md` | host-dependent | ask for a task matching the skill |
| Cursor | `~/.cursor/skills` | `.agents/skills` | root `AGENTS.md`, `.cursor/rules/*.mdc` | `.cursor/mcp.json` JSON | `cursor-agent mcp list` for MCP |
| Claude Code | `~/.claude/skills` | `.claude/skills` | `CLAUDE.md` | `claude mcp add ...` or Claude settings | `/memory`, then invoke `/skill-name` |
| Gemini CLI | `~/.gemini/skills` | `.agents/skills` or `.gemini/skills` | `GEMINI.md` | `.gemini/settings.json` or `gemini mcp add ...` | `gemini skills list`, `/memory show` |

## Notes

- `gh skill install` is useful for atomic skills.
- The local skillset installer currently targets Codex.
- Project instruction files route work; they do not replace skill files.
- MCP presets may need translation for non-Codex hosts.
- Host-specific behavior can change; verify against the host docs before relying on exact paths.

## Source Docs

- [Compatibility doc](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/docs/compatibility.md)
- [Host setup](Host-Setup)
- [MCP presets](MCP-Presets)
