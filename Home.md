# AgentSkills Wiki

AgentSkills packages portable agent skills, skillsets, MCP presets, routing templates, evaluation artifacts, and host setup guidance for AI coding agents.

This wiki is the orientation layer for the published `v0.2.0` release. The repository tag remains the source of truth.

## v0.2.0 Snapshot

`v0.2.0` was published on April 30, 2026 as a large prerelease portfolio expansion.

| Area | Count |
|---|---:|
| Validated skill files | 158 |
| Validated skillsets | 32 |
| Routing scenarios | 113 |
| New role-based alpha bundles | 25 |

The release gate includes skill validation, skillset validation, scenario validation, docs validation, all-skillset dry runs, fresh Codex home smoke tests, secret and local-path scans, and `gh skill publish --dry-run`.

Start with [v0.2.0 Release](Release-v0.2.0) for scope, alpha boundaries, and evidence status.

## Start Here

1. Read [Getting Started](Getting-Started) if you are installing AgentSkills for the first time.
2. Use [Choose a Skillset](Choose-a-Skillset) to pick a workflow family.
3. Use [Skillset Catalog](Skillset-Catalog) for the full `v0.2.0` catalog.
4. Use [Host Setup](Host-Setup) and [MCP Presets](MCP-Presets) for installation details.
5. Use [Evaluation Proof Layer](Evaluation-Proof-Layer) before claiming a bundle is proven beyond alpha.

## Workflow Families

- [Creator Workflows](Creator-Workflows): content, sponsorship, analytics, monetization, ops, community, reputation, and AI production.
- [Executive and Operator Workflows](Executive-and-Operator-Workflows): executive briefs, founder fundraising, AI governance, owner operations, and operating cadence.
- [Engineering, Technical, and Data Workflows](Engineering-Technical-and-Data-Workflows): engineering delivery, backend API, DevOps, quality, documentation, data, and BI.
- [Security and Governance](Security-and-Governance): skill security, MCP package risk, prerelease boundaries, and approval gates.

## Common Installs

Install a discoverable skill with GitHub CLI:

```powershell
gh skill install jeremylongworth-source/AgentSkills
```

Install one pinned skill from `v0.2.0`:

```powershell
gh skill install jeremylongworth-source/AgentSkills game-threejs-development --pin v0.2.0
```

Install a local Codex skillset from a cloned repo:

```powershell
.\scripts\install-skillset.ps1 game-dev
```

Preview a local install first:

```powershell
.\scripts\install-skillset.ps1 game-dev -DryRun
```

## High-Use Skillsets

| Skillset | Best for |
|---|---|
| `game-dev` | Game design, implementation, QA, and launch |
| `html5-game-publishing` | Phaser, Three.js, itch.io, and browser QA |
| `executive-command-center` | Executive briefs, decisions, risks, and action tracking |
| `founder-fundraising-ir` | Investor updates, fundraising narrative, data rooms, and diligence |
| `ai-transformation-governance` | AI use cases, pilots, governance, vendors, and adoption |
| `engineering-delivery` | Issue planning, PR review, regression, and release risk |
| `agentops-evaluation` | Skill benchmarks, scenarios, before/after reports, and scoring |
| `skill-security-audit` | Review-only skill install and publish security checks |
| `technical-documentation` | READMEs, API docs, release notes, changelogs, and migrations |
| `creator-content-engine` | Content pillars, hooks, scripts, calendars, captions, and repurposing |
| `creator-reputation-risk` | Disclosure, rights, AI labeling, brand safety, and response review |
| `all` | Every included skill and MCP preset |

See [Skillset Catalog](Skillset-Catalog) for all 32 skillsets.

## Repository Map

- [`skills/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.0/skills): 158 atomic portable skills
- [`skillsets/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.0/skillsets): 32 curated multi-skill bundles
- [`mcp/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.0/mcp): MCP presets and server snippets
- [`agents/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.0/agents): routing templates for agent instruction files
- [`templates/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.0/templates): host, bundle, and context starter templates
- [`scripts/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.0/scripts): install, validation, listing, docs, and release helpers
- [`tests/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.0/tests): routing scenarios and expected-routing validation
- [`docs/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.0/docs): setup, compatibility, examples, authoring, evaluation, and release docs

## Key Source Docs

- [README](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/README.md)
- [Changelog](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/CHANGELOG.md)
- [v0.2.0 release notes](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/docs/release-notes/v0.2.0.md)
- [Bundle briefs](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.0/docs/bundles)
- [Evaluation proof layer](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.0/docs/evaluation)
- [Release handoff](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/docs/v0.2-release-handoff.md)
- [Release owner checklist](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.0/docs/release-owner-checklist.md)

## Project Principles

AgentSkills keeps portable workflow logic in Markdown skills, references, scripts, skillset manifests, MCP presets, and routing templates. Host-specific setup belongs in adapter metadata, setup guides, templates, and installer scripts.
