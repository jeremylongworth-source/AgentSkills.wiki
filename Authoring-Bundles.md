# Authoring Bundles

Use this page when a recurring workflow needs several skills to work together.

In AgentSkills, bundles are skillset manifests under `skillsets/`.

## When to Add a Bundle

Add a bundle when:

- a recurring workflow spans multiple atomic skills
- users need a clear install target such as `game-dev` or `support-success`
- the skills share routing guidance, MCP needs, or validation scenarios

Do not add a bundle for one narrow task. Improve or add an atomic skill instead.

## Manifest Shape

Skillset manifests use this shape:

```yaml
name: example-bundle
description: Short description of the workflow this bundle supports.
skills:
  - product-brainstorming-planning
  - qa-test-strategy
mcp_presets:
  - docs-research
agents_file: agents/AGENTS.full.md
```

Use the bundle brief template before adding a new bundle:

- [Bundle brief template](https://github.com/jeremylongworth-source/AgentSkills/blob/main/templates/bundles/bundle-brief.md)

Required fields:

- `name`: must match the filename without `.yaml`
- `description`: one sentence explaining who should install it
- `skills`: ordered list of existing skill directories

Optional fields:

- `mcp_presets`: preset names from `mcp/presets/`
- `agents_file`: routing template from `agents/`

## Skill Order

Order skills by how the agent should usually route work:

1. orchestration or planning skills
2. domain implementation skills
3. evidence, research, or analytics skills
4. QA, accessibility, release, and writing skills

## MCP Presets

Use existing presets when possible:

- `docs-research` for current documentation and API research
- `browser-qa` for browser screenshots and UI inspection
- `full` for both

Add a new MCP preset only when no existing preset describes the needed tool group.

## Routing Templates

Reuse existing routing templates unless the bundle needs distinct routing rules.

Common templates:

- `agents/AGENTS.full.md` for broad product, frontend, research, and authoring bundles
- `agents/AGENTS.game-dev.md` for game and browser-game bundles
- `agents/AGENTS.sales-marketing.md` for revenue and GTM bundles

Add a new `agents/AGENTS.<bundle>.md` only when reuse would be noisy or misleading.

## Ready Checklist

A bundle is ready when:

- the manifest name matches the filename
- every listed skill exists and has a valid `SKILL.md`
- every MCP preset and server snippet exists
- the routing template exists and matches the workflow
- a dry-run install shows the expected plan
- release checks pass

## Common Pitfalls

- Adding a bundle for a single narrow task instead of improving one skill.
- Encoding host-specific behavior in a portable manifest.
- Referencing missing skills, MCP presets, server snippets, or routing templates.
- Letting README tables drift from actual skillset manifests.
- Adding a new routing template when an existing one would be clearer.

## Source Docs

- [Bundle authoring guide](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/bundle-authoring-guide.md)
- [MCP presets](MCP-Presets)
- [Validation and release](Validation-and-Release)
- [Portability](Portability)
