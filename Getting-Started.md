# Getting Started

Use this page when you are new to AgentSkills and need to decide what to install first.

AgentSkills has two main install paths:

- Install one atomic skill when you need one focused workflow.
- Install a skillset when you want a curated bundle for a broader job.

The repository remains the source of truth. This wiki helps you choose the right path quickly.

## Before You Install

Check that you have:

- a target agent host, such as Codex, GitHub Copilot, Cursor, Claude Code, or Gemini CLI
- GitHub CLI 2.90.0 or later if you want to use `gh skill install`
- a cloned copy of the repository if you want to run local skillset scripts
- enough time to preview the instructions before letting an agent use them

## Option 1: Install One Skill

Use this path when your task clearly matches one skill.

Preview the skill first:

```powershell
gh skill preview jeremylongworth-source/AgentSkills game-threejs-development
```

Install the skill into your host:

```powershell
gh skill install jeremylongworth-source/AgentSkills game-threejs-development --agent codex --scope user
```

Use the host-specific setup guide if you are installing into a different agent:

- [Codex setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/codex.md)
- [GitHub Copilot setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/github-copilot.md)
- [Cursor setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/cursor.md)
- [Claude Code setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/claude-code.md)
- [Gemini CLI setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/gemini-cli.md)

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

The local PowerShell installer currently targets Codex. For other hosts, use the skillset manifest as a list of skills to install or copy into the host-supported skill location.

## Pick a First Skillset

If you are unsure where to start:

- Choose `game-dev` for broad game design, implementation, QA, and launch work.
- Choose `html5-game-publishing` for browser games, Phaser, Three.js, itch.io, and browser QA.
- Choose `engineering-delivery` for issue planning, PR review, regression checks, release risk, QA, and launch readiness.
- Choose `frontend-product` for React, Tailwind, UX, accessibility, analytics, QA, and release work.
- Choose `product-research` for feedback synthesis, PRDs, customer evidence, competitive research, experiments, and analytics.
- Choose `support-success` for ticket triage, customer replies, escalations, and KB drafts.
- Choose `revenue-growth` for account research, approved outreach, campaigns, funnel work, pricing, and experiments.
- Choose `sales-marketing` for GTM, positioning, outbound, lifecycle, paid media, pricing, and launch work.
- Choose `analytics-finance` for KPI narratives, variance commentary, close checklists, metric definitions, and reviewed reporting.
- Choose `research-validation` for customer research, competitor research, experiments, analytics, and validation.
- Choose `llm-skill-authoring` when you are creating or improving reusable agent skills.
- Choose `all` only when you intentionally want every included skill and MCP preset.

For more detail, see [Choose a Skillset](Choose-a-Skillset).

## Verify the Install

After installing:

1. Restart or reload the agent host if it does not detect new skills immediately.
2. Ask for a task that clearly matches the installed skill.
3. Confirm the agent reads the relevant `SKILL.md`.
4. If the skill does not trigger, check [Troubleshooting](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/troubleshooting.md).

## Next Step

Choose a skillset, preview it, and run a small task before relying on it for production work.
