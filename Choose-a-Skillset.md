# Choose a Skillset

Use this page when you know the kind of work you want an agent to do, but you are not sure which AgentSkills bundle to install.

A skillset is a curated group of atomic skills, MCP presets, and routing instructions. Choose the smallest skillset that matches the work.

## Quick Recommendation

- Building or designing games: `game-dev`
- Publishing browser games: `html5-game-publishing`
- Shipping frontend product work: `frontend-product`
- Handling support and customer success workflows: `support-success`
- Planning sales and marketing work: `sales-marketing`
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
