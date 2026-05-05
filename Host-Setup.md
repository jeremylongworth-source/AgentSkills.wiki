# Host Setup

Use this page when you need to install AgentSkills into a specific AI coding agent.

The wiki gives the decision path. The repository setup docs hold the exact host commands and paths for `v0.2.2`.

## Choose an Install Path

Use one of these paths:

- Install one skill with `gh skill install` when the task maps to a single skill.
- Install a local skillset when you want a curated bundle, especially for Codex.
- Add project routing when the host needs an instruction file or rule file.
- Add MCP presets when the workflow needs current docs, browser QA, or tool-backed inspection.

## Install One Skill

Preview first:

```powershell
gh skill preview jeremylongworth-source/AgentSkills concise-technical-writing
```

Install and pin to `v0.2.2`:

```powershell
gh skill install jeremylongworth-source/AgentSkills concise-technical-writing --agent codex --scope user --pin v0.2.2
```

Change `--agent` for your host:

- `codex`
- `github-copilot`
- `cursor`
- `claude-code`
- `gemini-cli`

## Install a Skillset

Preview first:

```powershell
.\scripts\install-skillset.ps1 frontend-product -DryRun
```

Install:

```powershell
.\scripts\install-skillset.ps1 frontend-product
```

The local PowerShell installer is a Codex adapter. Non-Codex hosts should use manifests as a shopping list plus `gh skill install` or manual copy.

## Add Project Routing

Project routing tells the agent when to use each skill.

| Host | Project routing |
|---|---|
| Codex | root `AGENTS.md` |
| GitHub Copilot | `.github/copilot-instructions.md` plus nearest `AGENTS.md` for agent routing |
| Cursor | root `AGENTS.md` or `.cursor/rules/*.mdc` |
| Claude Code | `CLAUDE.md`, often as a wrapper around `AGENTS.md` |
| Gemini CLI | `GEMINI.md`, often as a wrapper around `AGENTS.md` |

Starter templates live under [`templates/hosts/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/templates/hosts), including `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, Cursor rules, and Copilot instructions.

## Verify Setup

After installing:

1. Reload or restart the host if needed.
2. Ask for a task that clearly matches an installed skill.
3. Confirm the agent reads the relevant `SKILL.md`.
4. Confirm project routing appears in the agent context.
5. Confirm MCP servers load if the workflow depends on tools.

Host-specific verification examples:

- Codex: check the skills list or invoke `$skill-name`.
- Cursor: use `cursor-agent mcp list` for MCP.
- Claude Code: use `/memory`, then invoke `/skill-name`.
- Gemini CLI: run `gemini skills list` and use `/memory show`.

If setup fails, see [Troubleshooting](Troubleshooting).

## Source Docs

- [Setup guides](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/docs/setup)
- [Compatibility matrix](Compatibility-Matrix)
- [MCP presets](MCP-Presets)
