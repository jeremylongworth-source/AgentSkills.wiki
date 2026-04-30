# Choose a Skillset

Use this page when you know the kind of work you want an agent to do, but you are not sure which AgentSkills bundle to install.

A skillset is a curated group of atomic skills, MCP presets, and routing instructions. Choose the smallest skillset that matches the work.

## Quick Recommendation

- Building or designing games: `game-dev`
- Publishing browser games: `html5-game-publishing`
- Planning and reviewing engineering delivery: `engineering-delivery`
- Shipping frontend product work: `frontend-product`
- Synthesizing product evidence into specs and decisions: `product-research`
- Handling support and customer success workflows: `support-success`
- Running revenue growth workflows: `revenue-growth`
- Planning sales and marketing work: `sales-marketing`
- Writing analytics and finance narratives for review: `analytics-finance`
- Validating ideas with evidence: `research-validation`
- Creating new skills or improving existing ones: `llm-skill-authoring`
- Testing the full catalog: `all`

## `game-dev`

Use `game-dev` for broad game work across design, implementation, assets, audio, publishing, validation, QA, and launch readiness.

Good fit:

- 3D gameplay systems
- Three.js browser games
- Phaser 2D games
- level, quest, story, and UI design
- sprites, models, characters, audio, and cutscenes
- multiplayer and social systems
- playtesting, accessibility, analytics, QA, and release planning

Install:

```powershell
.\scripts\install-skillset.ps1 game-dev
```

## `html5-game-publishing`

Use `html5-game-publishing` for browser-playable games and itch.io publishing workflows.

Good fit:

- Phaser games
- Three.js games
- sprite and UI polish
- browser QA
- itch.io packaging
- accessibility, analytics, QA, and release readiness

Install:

```powershell
.\scripts\install-skillset.ps1 html5-game-publishing
```

Choose `game-dev` instead if you also need broad game design, 3D asset planning, multiplayer, story, music, or cinematic work.

## `engineering-delivery`

Use `engineering-delivery` for issue planning, PR review, regression checks, release risk, QA, and launch readiness.

Good fit:

- turning issues into scoped implementation plans
- reviewing pull requests for defects and missing tests
- checking regression risk before release
- summarizing release risk and readiness
- writing concise engineering handoff notes

Install:

```powershell
.\scripts\install-skillset.ps1 engineering-delivery
```

## `frontend-product`

Use `frontend-product` for product-facing frontend work.

Good fit:

- product shaping before implementation
- React and Next.js performance
- Tailwind design systems
- visual UI and UX audits
- accessibility reviews
- analytics instrumentation
- QA and release planning

Install:

```powershell
.\scripts\install-skillset.ps1 frontend-product
```

## `product-research`

Use `product-research` for product discovery, evidence synthesis, PRDs, and product decision support.

Good fit:

- synthesizing feedback into themes and opportunities
- writing or reviewing product specs
- customer research and demand validation
- competitive research
- experiments and analytics planning
- turning evidence into concise product recommendations

Install:

```powershell
.\scripts\install-skillset.ps1 product-research
```

## `support-success`

Use `support-success` for support and customer success operations.

Good fit:

- support ticket triage
- safe customer reply drafts
- escalation summaries
- knowledge base articles from resolved issues
- customer evidence and support metrics

Install:

```powershell
.\scripts\install-skillset.ps1 support-success
```

## `sales-marketing`

Use `sales-marketing` for revenue, GTM, positioning, lifecycle, paid acquisition, and launch work.

Good fit:

- GTM plans
- ICP and positioning work
- sales pipeline and enablement
- prospecting and outbound
- SEO, paid media, lifecycle email, and ABM
- pricing, experimentation, analytics, QA, and release readiness

Install:

```powershell
.\scripts\install-skillset.ps1 sales-marketing
```

## `revenue-growth`

Use `revenue-growth` for revenue workflows that combine strategy, account research, approved outreach, campaigns, lifecycle, pricing, analytics, and experiments.

Good fit:

- account research and ABM planning
- positioning and campaign briefs
- approved prospecting and outreach workflows
- sales conversion support
- lifecycle, paid media, pricing, and attribution planning
- experiment-backed revenue recommendations

Install:

```powershell
.\scripts\install-skillset.ps1 revenue-growth
```

Choose `sales-marketing` if you want the broader legacy sales and marketing bundle. Choose `revenue-growth` for a more focused growth workflow.

## `analytics-finance`

Use `analytics-finance` for read-first analytics and finance workflows that need reviewed, evidence-grounded reporting.

Good fit:

- KPI narratives
- variance commentary
- finance close checklists
- metric definitions
- data quality checks
- pricing, attribution, and experiment context for reporting

Install:

```powershell
.\scripts\install-skillset.ps1 analytics-finance
```

## `research-validation`

Use `research-validation` when decisions need evidence before implementation.

Good fit:

- customer interviews and demand validation
- competitive research
- product experiments
- product analytics
- game playtesting
- marketing attribution analysis
- concise research summaries

Install:

```powershell
.\scripts\install-skillset.ps1 research-validation
```

## `llm-skill-authoring`

Use `llm-skill-authoring` when you are creating, testing, or improving reusable agent skills.

Good fit:

- writing new `SKILL.md` files
- creating skill references and checklists
- evaluating whether a skill triggers correctly
- improving skill quality
- keeping instructions portable across hosts

Install:

```powershell
.\scripts\install-skillset.ps1 llm-skill-authoring
```

## `all`

Use `all` when you intentionally want the full catalog.

Good fit:

- repository maintainers
- broad local testing
- validating routing across many domains
- experimenting with the full AgentSkills portfolio

Install:

```powershell
.\scripts\install-skillset.ps1 all
```

Do not use `all` as the default for a focused project. Smaller skillsets make routing easier to inspect.

## If You Are Still Unsure

Start with the smallest likely match and run a task that clearly fits it. If the agent needs another domain, install that additional skill or choose a broader skillset.
