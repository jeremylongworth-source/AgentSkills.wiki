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

- YAML frontmatter with `name`, `description`, and `license: MIT`
- a concise core workflow
- domain-specific priorities
- a deliverable shape or output contract
- a references section
- a freshness rule when external facts change quickly

## References, Scripts, and Risk

Use references for checklists, rubrics, and stable supporting guidance.

Use scripts only when automation materially improves the skill. Scripts increase install and execution risk, so review permissions, dependencies, network behavior, and filesystem behavior before publishing.

For risky skills, run a [skill security audit](Security-and-Governance) and capture findings with the evaluation templates.

## Scenario and Proof Coverage

For behavior that matters across releases:

- add a scenario under `tests/scenarios/`
- add expected routing in `tests/expected-routing.yaml`
- use before/after reports for meaningful quality changes
- use skill output scoring when claims need evidence
- use prompt regression tests when routing or output can drift

## Quality Bar

A skill is ready when it:

- triggers precisely from the frontmatter description
- has a workflow another agent can follow
- includes a deliverable shape
- has at least one reference checklist
- avoids generic advice a model already knows
- includes freshness rules for current docs, legal, platform, model, or API claims
- validates with repository checks
- appears in routing guidance when globally relevant

## Common Pitfalls

- Writing generic advice instead of a workflow that changes agent behavior.
- Using a vague `description` that causes poor triggering.
- Missing `license: MIT`.
- Missing `agents/openai.yaml`.
- Missing a reference checklist.
- Forgetting freshness rules for API, model, legal, platform, or current-doc claims.
- Putting host-specific setup into portable skill logic.
- Adding scripts without reviewing install and execution risk.

## Source Docs

- [Skill authoring guide](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/authoring-guide.md)
- [Skill quality bar](https://github.com/jeremylongworth-source/AgentSkills/blob/v0.2.1/docs/skill-quality-bar.md)
- [Evaluation proof layer](Evaluation-Proof-Layer)
- [Security and governance](Security-and-Governance)
