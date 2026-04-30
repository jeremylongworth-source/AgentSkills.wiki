# Glossary

Use this page when AgentSkills terms are unclear.

## Agent Host

The AI coding environment that reads and uses skills.

Examples include Codex, GitHub Copilot, Cursor, Claude Code, and Gemini CLI.

## Atomic Skill

A focused, reusable instruction package for one kind of work.

In this repository, each atomic skill lives under `skills/<skill-name>/` and includes a `SKILL.md` file. Many skills also include reference checklists, scripts, or host adapter metadata.

## Bundle

Another name for a skillset. Use `skillset` when referring to the manifest files in this repository.

## Host Adapter

Host-specific files or setup steps that help a particular agent host consume the portable skill content.

Examples include:

- `skills/*/agents/openai.yaml`
- `agents/AGENTS.*.md`
- files under `templates/hosts/`
- setup guides under `docs/setup/`
- installer scripts under `scripts/`

## MCP

Model Context Protocol. AgentSkills uses MCP presets to describe tool groups that an agent host can connect to.

## MCP Preset

A reusable group of MCP server snippets.

Examples in this repository include:

- `docs-research` for documentation and API research
- `browser-qa` for browser automation, screenshots, and inspection
- `full` for broad workflows that need the available MCP tool groups

## Official Skill Validator

The validator used by the repository to check skill structure and metadata before release.

## Portable Core

The part of AgentSkills that should stay useful across agent hosts.

The portable core includes:

- `skills/*/SKILL.md`
- `skills/*/references/`
- `skills/*/scripts/`
- `skillsets/*.yaml`
- `mcp/presets/*.toml`

## Project Instructions

Host-readable guidance placed in a project so an agent knows how to route requests.

Examples include `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, Cursor rules, and GitHub Copilot instructions.

## Reference Checklist

A supporting Markdown file that gives a skill a concrete quality bar.

Checklists keep skills from becoming generic advice and make reviews easier.

## Release Gate

The set of checks that should pass before a public release.

In this repository, `scripts/release-check.ps1` is the standard release gate.

## Routing Template

An instruction file that tells an agent when to use each skill.

In this repository, routing templates live under `agents/`.

## Skill Description

The `description` field in a skill's frontmatter.

The description should make the skill easy for an agent to trigger when the user's request matches the skill's scope.

## Skillset

A curated multi-skill bundle defined by a YAML manifest under `skillsets/`.

A skillset can include:

- ordered skills
- MCP presets
- a routing template

## Scenario Test

A Markdown task example under `tests/scenarios/` with expected routing behavior defined in `tests/expected-routing.yaml`.

## Source of Truth

The repository content that should be treated as authoritative.

The wiki is a guide and navigation layer. The source files in the repository define the actual skills, manifests, scripts, and docs.
