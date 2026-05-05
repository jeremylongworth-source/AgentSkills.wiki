# Portability

Use this page when deciding whether content belongs in a portable skill, a skillset manifest, or a host-specific adapter.

AgentSkills should stay useful across agent hosts. Codex, GitHub CLI, Cursor, Claude Code, Gemini CLI, and GitHub Copilot are supported paths, not the portable contract itself.

## Portable Core

Keep reusable workflow logic in:

- `skills/*/SKILL.md`
- `skills/*/references/`
- `skills/*/scripts/`
- `skillsets/*.yaml`
- `mcp/presets/*.toml`

These files should use open, readable formats and avoid host-specific assumptions unless the skill is explicitly about that host.

## Host Adapters

Put host-specific setup in:

- `skills/*/agents/openai.yaml`
- `agents/AGENTS.*.md`
- `templates/hosts/`
- `docs/setup/*`
- installer scripts

Host adapters can name paths, commands, and config formats that only apply to one tool.

## Context Templates

`v0.2.2` includes context template packs under `templates/context/`.

Examples:

- `ai-transformation`
- `analytics-finance`
- `engineering`
- `executive`
- `fundraising`
- `operating-cadence`
- `owner-operator`
- `product`
- `revenue`
- `support`

Context templates help users supply project facts without hard-coding private details into portable skill instructions.

## Documentation Pattern

Keep the portable instruction near the host-specific instruction.

Good pattern:

```text
Use `gh skill install` for host-specific installs, or copy the skill directory manually into a host-supported skill path.
```

Risky pattern:

```text
Use GitHub CLI to install AgentSkills.
```

The risky version makes one host path sound like the only contract.

## MCP Portability

MCP presets describe intent. Server snippets describe host configuration.

For example:

- `docs-research` means documentation and current-source research.
- `browser-qa` means browser automation, screenshots, and inspection.
- Codex snippets are TOML.
- Cursor, Claude Code, Gemini CLI, and other hosts may need JSON or CLI commands.

Do not paste one host's MCP config into another host without translating it.

## Bundle Portability

Skillset manifests should stay small and data-driven.

Avoid:

- host-specific fields without a concrete consumer
- vendor-bound bundle names unless the workflow is truly host-specific
- commands or paths inside manifest descriptions
- making GitHub CLI, Codex, or any one host mandatory for the bundle

## Source Docs

- [Vendor neutrality](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.2/docs/vendor-neutrality.md)
- [Compatibility matrix](Compatibility-Matrix)
- [MCP presets](MCP-Presets)
