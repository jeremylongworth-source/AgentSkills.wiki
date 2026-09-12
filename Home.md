# AgentSkills Wiki

AgentSkills is a portable library of agent skills, curated skillsets, MCP
presets, routing templates, and evaluation guidance for AI coding agents.

Use the repository README for the shortest path to installation. Use this wiki
when you need to choose a workflow, compare hosts, understand portability, or
author and validate new skills.

## Release Status

The latest published release is `v0.2.2`. It is the stable distribution
baseline:

| Published baseline | Count |
|---|---:|
| Validated skill files | 166 |
| Validated skillsets | 33 |
| Routing scenarios | 123 |
| Expanded bundle briefs | 26 |

The default branch currently contains an unreleased development preview with
`167` skills, `34` skillsets, `124` routing scenarios, and a new
`creator-youtube-local-production` bundle. Treat those additions as subject to
change until they are included in a tagged release.

Start with [v0.2.2 Release](Release-v0.2.2) for published-release scope and
with [Validation and Release](Validation-and-Release) before publishing
changes.

## Start Here

1. Read [Getting Started](Getting-Started) for the install decision path.
2. Use [Choose a Skillset](Choose-a-Skillset) to find the smallest useful bundle.
3. Use [Skillset Catalog](Skillset-Catalog) for descriptions and skill counts.
4. Use [Host Setup](Host-Setup) and [Compatibility Matrix](Compatibility-Matrix)
   for host-specific paths.
5. Read [Security and Governance](Security-and-Governance) before installing
   skills with scripts, MCP servers, or high-impact workflows.

## Workflow Families

- [Creator Workflows](Creator-Workflows): content, sponsorship, analytics,
  monetization, operations, community, reputation, and AI production.
- [Executive and Operator Workflows](Executive-and-Operator-Workflows):
  leadership, fundraising, governance, owner operations, cadence, and
  business analysis.
- [Engineering, Technical, and Data Workflows](Engineering-Technical-and-Data-Workflows):
  engineering delivery, backend, DevOps, testing, documentation, frontend,
  analytics, and BI.
- [Security and Governance](Security-and-Governance): threat modeling,
  prompt-injection review, data handling, script review, supply chain, and
  install safety.

## Common Installs

Preview one skill before installing it:

```powershell
gh skill preview jeremylongworth-source/AgentSkills game-threejs-development
```

Install a pinned published skill:

```powershell
gh skill install jeremylongworth-source/AgentSkills game-threejs-development --agent codex --scope user --pin v0.2.2
```

Preview and install a local Codex skillset:

```powershell
.\scripts\install-skillset.ps1 game-dev -DryRun
.\scripts\install-skillset.ps1 game-dev
```

The local installer is a Codex adapter. For other hosts, use the manifest as a
shopping list and follow [Host Setup](Host-Setup).

## Repository Map

- `skills/`: [atomic portable skills](https://github.com/jeremylongworth-source/AgentSkills/tree/main/skills)
- `skillsets/`: [curated multi-skill bundles](https://github.com/jeremylongworth-source/AgentSkills/tree/main/skillsets)
- `mcp/`: [MCP presets and server snippets](https://github.com/jeremylongworth-source/AgentSkills/tree/main/mcp)
- `agents/`: [routing templates](https://github.com/jeremylongworth-source/AgentSkills/tree/main/agents)
- `templates/`: [host, bundle, and context starters](https://github.com/jeremylongworth-source/AgentSkills/tree/main/templates)
- `scripts/`: [install, validation, listing, and release helpers](https://github.com/jeremylongworth-source/AgentSkills/tree/main/scripts)
- `tests/`: [routing scenarios and expected-routing validation](https://github.com/jeremylongworth-source/AgentSkills/tree/main/tests)
- `docs/`: [setup, examples, authoring, evaluation, security, and release docs](https://github.com/jeremylongworth-source/AgentSkills/tree/main/docs)

## Key Links

- [AgentSkills repository](https://github.com/jeremylongworth-source/AgentSkills)
- [Repository README](https://github.com/jeremylongworth-source/AgentSkills/blob/main/README.md)
- [Published v0.2.2 tag](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.2)
- [Changelog](https://github.com/jeremylongworth-source/AgentSkills/blob/main/CHANGELOG.md)
- [Examples](https://github.com/jeremylongworth-source/AgentSkills/tree/main/docs/examples)
- [Bundle briefs](https://github.com/jeremylongworth-source/AgentSkills/tree/main/docs/bundles)
- [Evaluation proof layer](https://github.com/jeremylongworth-source/AgentSkills/tree/main/docs/evaluation)

## Project Principles

Keep reusable workflow logic portable. Put host-specific paths and commands in
setup guides, templates, installer scripts, or adapter metadata. Preview skills
before installation, keep high-impact actions human-reviewed, and distinguish
scenario validation from proof of real-world adoption.
