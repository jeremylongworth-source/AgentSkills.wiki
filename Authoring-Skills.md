# Authoring Skills

Use this page when you want to create or improve one atomic skill.

An atomic skill should change workflow quality. It should not only restate generic advice.

## Required Files

Each skill should use this shape:

```text
skill-name/
  SKILL.md
  agents/openai.yaml
  references/checklist.md
```

`SKILL.md` is the portable skill contract. `agents/openai.yaml` is host adapter metadata for current Codex and OpenAI surfaces.

## `SKILL.md` Requirements

Include:

- YAML frontmatter with `name` and `description`
- a concise core workflow
- domain-specific priorities
- a deliverable shape or output contract
- a references section
- a freshness rule when external facts change quickly

## Naming

Use lowercase letters, digits, and hyphens.

Good names:

- `qa-test-strategy`
- `product-analytics-instrumentation`
- `game-threejs-development`

Avoid names that are vague, host-bound, or too broad for one skill.

## Quality Bar

A skill is ready when it:

- triggers precisely from the frontmatter description
- has a workflow another agent can follow
- includes a deliverable shape
- has at least one reference checklist
- avoids generic advice a model already knows
- includes freshness rules for current docs, legal, platform, model, or API claims
- validates with the repository checks
- appears in routing guidance when globally relevant

## Authoring Pattern

1. Define the user task and the skill boundary.
2. Write the `description` so an agent can trigger it accurately.
3. Add the smallest useful workflow.
4. Add one reference checklist that makes quality review concrete.
5. Add host adapter metadata.
6. Validate the skill.
7. Add routing only if the skill should be globally available.

## Common Pitfalls

- Writing generic advice instead of a workflow that changes agent behavior.
- Using a vague `description` that causes poor triggering.
- Missing `agents/openai.yaml`.
- Missing a reference checklist.
- Forgetting freshness rules for API, model, legal, platform, or current-doc claims.
- Putting host-specific setup into portable skill logic.

## Source Docs

- [Skill authoring guide](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/authoring-guide.md)
- [Skill quality bar](https://github.com/jeremylongworth-source/AgentSkills/blob/main/docs/skill-quality-bar.md)
- [Validation and release](Validation-and-Release)
- [Portability](Portability)
