# Getting Started

Use this page when you are new to AgentSkills and need to decide what to install first.

AgentSkills has two main install paths:

- Install one atomic skill when you need one focused workflow.
- Install a skillset when you want a curated bundle for a broader job.

The repository tag [`v0.2.2`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2) is the source of truth for this wiki pass.

## Before You Install

Check that you have:

- a target agent host, such as Codex, GitHub Copilot, Cursor, Claude Code, or Gemini CLI
- GitHub CLI 2.90.0 or later if you want to use `gh skill install`
- a cloned copy of the repository if you want to run local skillset scripts
- Python on `PATH` for the PowerShell skillset installer
- enough time to preview the instructions before letting an agent use them

## Option 1: Install One Skill

Use this path when your task clearly matches one skill.

Preview the skill first:

```powershell
gh skill preview jeremylongworth-source/AgentSkills game-threejs-development
```

Install and pin the skill to `v0.2.2`:

```powershell
gh skill install jeremylongworth-source/AgentSkills game-threejs-development --agent codex --scope user --pin v0.2.2
```

Change `--agent` and `--scope` for your host and install target.

Common agent values:

- `codex`
- `github-copilot`
- `cursor`
- `claude-code`
- `gemini-cli`

## Option 2: Install a Skillset

Use this path when your work spans several skills.

From a cloned repository, preview the install:

```powershell
.\scripts\install-skillset.ps1 game-dev -DryRun
```

Install the skillset:

```powershell
.\scripts\install-skillset.ps1 game-dev
```

The local PowerShell installer currently targets Codex. For other hosts, use the skillset manifest as a shopping list, then install skills with `gh skill install` or copy them into the host-supported skill location.

## Option 3: Add Project Routing

Project routing tells the agent when to use installed skills.

Use:

- `AGENTS.md` for Codex and hosts that read it
- `.github/copilot-instructions.md` plus nearest `AGENTS.md` for GitHub Copilot
- `.cursor/rules/*.mdc` for Cursor-specific project rules
- `CLAUDE.md` for Claude Code
- `GEMINI.md` for Gemini CLI

Host starter templates live under [`templates/hosts/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2/templates/hosts).

## Pick a First Skillset

If you are unsure where to start:

- Choose `game-dev` or `html5-game-publishing` for game work.
- Choose `executive-command-center`, `founder-fundraising-ir`, `ai-transformation-governance`, `owner-operator-os`, or `operating-cadence` for leadership and operator workflows.
- Choose `business-analysis` for guided discovery, BRDs, stakeholder requirements, process scope, and implementation handoff.
- Choose `engineering-delivery`, `backend-api`, `devops-cloud-release`, `quality-testing`, `technical-documentation`, or `data-analytics-bi` for engineering, docs, release, and data work.
- Choose `creator-content-engine` first for creator content, then add the specific creator bundle that matches sponsorship, analytics, monetization, ops, community, reputation, or AI production work.
- Choose `agentops-evaluation` when you need to prove a skill or bundle improves outputs.
- Choose `skill-security-audit` before installing or publishing risky skills.
- Choose `all` only when you intentionally want every included skill and MCP preset.

For details, see [Choose a Skillset](Choose-a-Skillset) and [Skillset Catalog](Skillset-Catalog).

## Verify the Install

After installing:

1. Restart or reload the agent host if it does not detect new skills immediately.
2. Ask for a task that clearly matches the installed skill.
3. Confirm the agent reads the relevant `SKILL.md`.
4. Confirm MCP servers load if the workflow depends on tools.
5. If the skill does not trigger, check [Troubleshooting](Troubleshooting).

## Next Step

Choose the smallest skillset that matches the work, preview it, and run a low-risk task before relying on it for production work.
