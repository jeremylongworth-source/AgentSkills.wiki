# AgentSkills Wiki

AgentSkills packages portable agent skills, skillsets, MCP presets, and routing templates for AI coding agents.

Use this wiki as the entry point for setup, authoring, validation, and release guidance. The repository content remains the source of truth.

## Wiki Paths

- [Getting Started](Getting-Started): choose an install path and verify the first install
- [Choose a Skillset](Choose-a-Skillset): pick the smallest bundle that fits the work
- [Host Setup](Host-Setup): choose a host-specific setup path
- [MCP Presets](MCP-Presets): understand tool presets and host translation
- [Portability](Portability): keep reusable logic separate from host adapters
- [Authoring Skills](Authoring-Skills): create or improve atomic skills
- [Authoring Bundles](Authoring-Bundles): create curated multi-skill skillsets
- [Validation and Release](Validation-and-Release): check quality before publishing
- [Troubleshooting](Troubleshooting): resolve common setup and validation failures
- [Glossary](Glossary): define AgentSkills terms and repository concepts

## Start Here

1. Choose the workflow you want to support.
2. Preview the relevant skill or skillset.
3. Install it into your agent host.
4. Review the installed instructions.
5. Ask your agent for a task that clearly matches the skill description.

## Common Installs

Install from GitHub CLI:

```powershell
gh skill install jeremylongworth-source/AgentSkills
```

Install one pinned skill:

```powershell
gh skill install jeremylongworth-source/AgentSkills game-threejs-development --pin v0.1.1
```

Install a local Codex skillset from a cloned repo:

```powershell
.\scripts\install-skillset.ps1 game-dev
```

Preview a local install first:

```powershell
.\scripts\install-skillset.ps1 game-dev -DryRun
```

## Skillsets

| Skillset | Best for |
|---|---|
| `game-dev` | Game design, implementation, QA, and launch workflows |
| `html5-game-publishing` | Phaser, Three.js, itch.io packaging, and browser QA |
| `engineering-delivery` | Issue planning, PR review, regression checks, and release risk |
| `support-success` | Support triage, reply drafting, escalations, and KB drafts |
| `revenue-growth` | Account research, approved outreach, campaigns, and funnel work |
| `sales-marketing` | GTM, positioning, paid media, lifecycle, and sales workflows |
| `frontend-product` | React, Tailwind, UX, accessibility, and product delivery |
| `product-research` | Feedback synthesis, PRDs, customer evidence, experiments, and analytics |
| `analytics-finance` | KPI narratives, variance commentary, close checklists, and reporting |
| `research-validation` | Competitive research, customer research, experiments, and analytics |
| `llm-skill-authoring` | Creating, validating, and improving reusable agent skills |
| `all` | Every included skill and MCP preset |

## Repository Map

- [`skills/`](https://github.com/jeremylongworth-source/AgentSkills/tree/main/skills): atomic portable skills
- [`skillsets/`](https://github.com/jeremylongworth-source/AgentSkills/tree/main/skillsets): curated multi-skill bundles
- [`mcp/`](https://github.com/jeremylongworth-source/AgentSkills/tree/main/mcp): MCP presets and server snippets
- [`agents/`](https://github.com/jeremylongworth-source/AgentSkills/tree/main/agents): routing templates for agent instruction files
- [`templates/`](https://github.com/jeremylongworth-source/AgentSkills/tree/main/templates): host and context starter templates
- [`scripts/`](https://github.com/jeremylongworth-source/AgentSkills/tree/main/scripts): install, validation, listing, and release helpers
- [`tests/`](https://github.com/jeremylongworth-source/AgentSkills/tree/main/tests): routing expectations and scenario tests
- [`docs/`](https://github.com/jeremylongworth-source/AgentSkills/tree/main/docs): setup, compatibility, examples, authoring, and release docs

## Key Guides

- [Setup guides](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/setup/README.md)
- [Compatibility matrix](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/compatibility.md)
- [Examples](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/examples/README.md)
- [Skill authoring guide](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/authoring-guide.md)
- [Bundle authoring guide](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/bundle-authoring-guide.md)
- [MCP setup](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/mcp-setup.md)
- [Troubleshooting](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/troubleshooting.md)
- [Release process](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/release-process.md)

## Contribution Paths

Good first contributions include:

- Add or improve setup instructions for an agent host.
- Add examples that show before and after agent behavior.
- Improve validation scripts.
- Add tests for routing behavior.
- Propose new skillsets.
- Tighten existing skill instructions.

## Project Principles

AgentSkills keeps portable workflow logic in Markdown skills, skillset manifests, MCP presets, and routing templates. Host-specific setup belongs in setup guides, templates, and adapter scripts.

