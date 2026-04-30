# Authoring Bundles

Use this page when a recurring workflow needs several skills to work together.

In AgentSkills, bundles are skillset manifests under `skillsets/`.

## When to Add a Bundle

Add a bundle when:

- a recurring workflow spans multiple atomic skills
- users need a clear install target such as `game-dev` or `creator-content-engine`
- the skills share routing guidance, MCP needs, context templates, or validation scenarios
- the bundle produces reviewable artifacts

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

Required fields:

- `name`: must match the filename without `.yaml`
- `description`: one sentence explaining who should install it
- `skills`: ordered list of existing skill directories

Optional fields:

- `mcp_presets`: preset names from `mcp/presets/`
- `agents_file`: routing template from `agents/`

## Bundle Briefs

Use the bundle brief template before adding a new role-based bundle:

- [Bundle brief template](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/templates/bundles/bundle-brief.md)
- [Expansion proposal map](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/templates/bundles/expansion-proposal-map.md)

Completed briefs live under [`docs/bundles/`](https://github.com/jeremylongworth-source/AgentSkills/tree/v0.2.1/docs/bundles).

## Skill Order

Order skills by how the agent should usually route work:

1. orchestration or planning skills
2. domain implementation skills
3. evidence, research, or analytics skills
4. QA, accessibility, release, and writing skills

## Routing Templates

`v0.2.1` includes many per-bundle routing templates under `agents/`.

Use a dedicated `agents/AGENTS.<bundle>.md` when the bundle needs distinct routing. Reuse `AGENTS.full.md`, `AGENTS.game-dev.md`, or another existing template when a dedicated file would add noise.

If a host does not read `AGENTS.md`, provide a thin host wrapper such as `CLAUDE.md`, `GEMINI.md`, Cursor rules, or Copilot instructions that points back to the portable routing guidance.

## Ready Checklist

A bundle is ready when:

- the manifest name matches the filename
- every listed skill exists and has a valid `SKILL.md`
- every MCP preset and server snippet exists
- the routing template exists and matches the workflow
- the bundle brief defines user, workflow, safety, context, pilot metrics, and acceptance criteria
- route coverage scenarios exist for meaningful routing decisions
- dry-run install shows the expected plan
- release checks pass

## Common Pitfalls

- Adding a bundle for a single narrow task instead of improving one skill.
- Encoding host-specific behavior in a portable manifest.
- Referencing missing skills, MCP presets, server snippets, or routing templates.
- Letting README tables drift from actual skillset manifests.
- Adding a new routing template when an existing one would be clearer.
- Claiming alpha bundles are proven without real-input packet evidence.

## Source Docs

- [Bundle authoring guide](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/bundle-authoring-guide.md)
- [Bundle briefs](Bundle-Briefs)
- [Bundle expansion map](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/bundle-expansion-map.md)
- [Bundle expansion decisions](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/bundle-expansion-decisions.md)
