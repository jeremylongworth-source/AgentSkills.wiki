# Compatibility Matrix

Use this page to compare where each host expects skills, project instructions, and MCP configuration.

The portable skill content stays the same. Host adapters decide where that content lives.

| Host | User skills | Project skills | Project instructions | MCP format |
|---|---|---|---|---|
| Codex | `~/.codex/skills` | `.agents/skills` | `AGENTS.md` | `~/.codex/config.toml` TOML |
| GitHub Copilot | `~/.copilot/skills` | `.agents/skills` or `.github/skills` | `.github/copilot-instructions.md`, `AGENTS.md` | host-dependent |
| Cursor | `~/.cursor/skills` | `.agents/skills` | root `AGENTS.md`, `.cursor/rules/*.mdc` | `.cursor/mcp.json` JSON |
| Claude Code | `~/.claude/skills` | `.claude/skills` | `CLAUDE.md` | `claude mcp add ...` or Claude settings |
| Gemini CLI | `~/.gemini/skills` | `.agents/skills` or `.gemini/skills` | `GEMINI.md` | `.gemini/settings.json` or `gemini mcp add ...` |

## Verification

Use the host's own skill or MCP listing command when available. When a host does not expose a list, ask for a task that clearly matches one installed skill and confirm the agent reads the right `SKILL.md`.

## Notes

- `gh skill install` is useful for atomic skills.
- The local skillset installer currently targets Codex.
- Project instruction files route work; they do not replace the skill files.
- MCP presets may need translation for non-Codex hosts.

## Source Docs

- [Compatibility doc](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/compatibility.md)
- [Host setup](Host-Setup)
- [MCP presets](MCP-Presets)
