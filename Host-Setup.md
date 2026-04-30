# Host Setup

Use this page when you need to install AgentSkills into a specific AI coding agent.

The wiki gives the decision path. The repository setup docs hold the exact host commands and paths.

## Choose an Install Path

Use one of these paths:

- Install one skill with `gh skill install` when the task maps to a single skill.
- Install a local skillset when you want a curated bundle, especially for Codex.
- Add project routing when the host needs an instruction file such as `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, or a Cursor rule.
- Add MCP presets when the workflow needs current docs, browser QA, or tool-backed inspection.

## Install One Skill

Use this path for focused workflows.

Example:

```powershell
gh skill install jeremylongworth-source/AgentSkills qa-test-strategy --agent codex --scope user
```

Change `--agent` for the host you use:

- `codex`
- `github-copilot`
- `cursor`
- `claude-code`
- `gemini-cli`

## Install a Skillset

Use this path for curated bundles.

Preview first:

```powershell
.\scripts\install-skillset.ps1 frontend-product -DryRun
```

Install:

```powershell
.\scripts\install-skillset.ps1 frontend-product
```

The local PowerShell installer currently acts as a Codex adapter. For other hosts, use the skillset manifest as the list of skills to install or copy.

## Add Project Routing

Project routing tells the agent when to use each skill.

Common routing files:

- `AGENTS.md` for Codex and other agents that read it
- `.github/copilot-instructions.md` for GitHub Copilot
- `.cursor/rules/*.mdc` for Cursor
- `CLAUDE.md` for Claude Code
- `GEMINI.md` for Gemini CLI

Use the routing templates under `agents/` and `templates/hosts/` as starting points.

## Host Guides

- [Codex setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/codex.md)
- [GitHub Copilot setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/github-copilot.md)
- [Cursor setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/cursor.md)
- [Claude Code setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/claude-code.md)
- [Gemini CLI setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/gemini-cli.md)

## Verify Setup

After installing:

1. Reload or restart the host if needed.
2. Ask for a task that clearly matches an installed skill.
3. Confirm the agent reads the relevant `SKILL.md`.
4. Confirm MCP servers load if the workflow depends on tools.

If setup fails, see [Troubleshooting](Troubleshooting).
