# Glossary

Use this page when AgentSkills terms are unclear.

## Adapter Metadata

Host-specific metadata that helps a host display, wire, or load a skill. In this repository, `skills/*/agents/openai.yaml` is adapter metadata.

## Agent Host

The AI coding environment that reads and uses skills. Examples include Codex, GitHub Copilot, Cursor, Claude Code, and Gemini CLI.

## Alpha Bundle

A bundle included for scenario-tested alpha use. Alpha bundles need real or anonymized input packet evidence before they should be described as proven workflows.

## Atomic Skill

A focused, reusable instruction package for one kind of work. Each atomic skill lives under `skills/<skill-name>/` and includes `SKILL.md`.

## Before/After Report

An evaluation artifact comparing baseline output against skill-enabled output.

## Bundle Brief

A document under `docs/bundles/` that defines the target user, workflow, safety rules, context templates, pilot metrics, and acceptance criteria for a role-based bundle.

## Context Template

A starter file under `templates/context/` that helps users provide project-specific facts safely and consistently.

## Expected Routing

The skill or skill sequence a scenario should trigger. Expected routing lives in `tests/expected-routing.yaml`.

## Fresh Codex Home Smoke Test

A release check that installs representative skillsets into a temporary clean Codex home to prove install behavior outside a developer's normal environment.

## Host Wrapper

A thin host-specific instruction file such as `CLAUDE.md`, `GEMINI.md`, Cursor rules, or Copilot instructions that points back to portable routing guidance.

## MCP

Model Context Protocol. AgentSkills uses MCP presets to describe tool groups that an agent host can connect to.

## MCP Preset

A reusable group of MCP server snippets, such as `docs-research`, `browser-qa`, or `full`.

## MCP Server Snippet

A host-specific MCP server config fragment. In `v0.2.1`, snippets under `mcp/servers/` are Codex TOML.

## Pilot Metric

A lightweight measure used to decide whether a bundle is useful enough to keep, revise, defer, merge, split, or retire.

## Portable Core

The part of AgentSkills that should stay useful across agent hosts: `SKILL.md`, references, scripts, skillset manifests, and MCP presets.

## Prerelease

A release state used when the release is public but still carries alpha or evidence-boundary caveats.

## Normal Release

A release state used when the public distribution, install, validation, and documentation paths are stable. In `v0.2.1`, normal release status does not mean every expanded role-based bundle is proven beyond alpha.

## Project Instructions

Host-readable guidance placed in a project so an agent knows how to route requests.

## Proof Packet

A public-safe or real-input packet used to evaluate whether a skill or bundle improves a concrete artifact.

## Publish Dry Run

`gh skill publish --dry-run`, used to check publish readiness without publishing.

## Quality Rubric

The rubric used to score skill or bundle outputs during evaluation.

## Real-Input Packet

An anonymized or private-local packet based on realistic source material, used to test whether a skillset works beyond synthetic scenarios.

## Reference Checklist

A supporting Markdown file that gives a skill a concrete quality bar.

## Release Gate

The set of checks that should pass before a public release. In this repository, `scripts/release-check.ps1` is the standard release gate.

## Route Coverage

The set of scenarios that prove agent routing selects the intended skills.

## Routing Template

An instruction file under `agents/` that tells an agent when to use each skill.

## Safe Install Recommendation

A security-review outcome that says whether a skill or MCP setup is safe to install, needs changes, should be scoped, or should be blocked.

## Scenario Test

A Markdown task example under `tests/scenarios/` with expected routing behavior.

## Security Review

A review of prompt-injection, data exfiltration, scripts, secrets, dependencies, MCP scope, and safe-install behavior.

## Skill Description

The `description` field in a skill's frontmatter. It should make the skill easy for an agent to trigger when the user's request matches the skill's scope.

## Skillset

A curated multi-skill bundle defined by a YAML manifest under `skillsets/`.

## Skillset Alias

A user-facing mapping from a broad request to an existing canonical skillset instead of creating a new bundle.

## Source of Truth

The repository content that should be treated as authoritative. This wiki is a guide and navigation layer.

## Vendor Neutrality

The principle that portable skill logic should not depend on one host, vendor, command, or config format unless that is the skill's explicit scope.
