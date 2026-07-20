# wondelai-skill-advisors

A Claude Cowork / Claude Code plugin with 11 router agents: 10 that group the 62 [wondelai/skills](https://github.com/wondelai/skills) book-based skills by domain, plus one for a separately-installed ADHD/neurodivergent skill cluster, so Claude picks the right skill automatically instead of the user having to know every skill name.

## Why

`wondelai/skills` ships 62 individual skills plus 12 "metaskill" journeys. That's too many names for a user to keep in their head. Each agent here owns one domain, knows every skill in it (with the exact trigger phrases from that skill's own frontmatter), and invokes the right one via the `Skill` tool — the agent routes, the skill still does the actual work.

## Agents

| Agent | Domain | Skills it routes to |
|---|---|---|
| `guided-journey-router` | Whole build/improve/grow journeys | the 12 metaskills (create/improve/grow × business/website/app, improve-code-quality, remove-technical-debt, design-code-architecture) — entry point that hands off to the 9 advisors below for narrower asks |
| `product-strategy-advisor` | Customer discovery, pricing, metrics, negotiation | jobs-to-be-done, mom-test, monetizing-innovation, lean-analytics, negotiation |
| `ux-design-advisor` | Visual polish, usability, platform conventions, retention, craft review | refactoring-ui, ios-hig-design, ux-heuristics, hooked-ux, improve-retention, web-typography, top-design, design-everyday-things, lean-ux, microinteractions, steve-jobs-design-review |
| `marketing-cro-advisor` | Conversion, messaging, lead-gen funnels, virality, marketing plans | cro-methodology, storybrand-messaging, scorecard-marketing, contagious, one-page-marketing |
| `sales-influence-advisor` | Persuasion, outbound sales, sticky messaging, offers | influence-psychology, predictable-revenue, made-to-stick, hundred-million-offers |
| `product-innovation-advisor` | MVP scoping, validation sprints, product-team process | lean-startup, design-sprint, design-everyday-things, inspired-product, continuous-discovery, 37signals-way |
| `strategy-growth-advisor` | Market-adoption timing, positioning, execution alignment, network effects | crossing-the-chasm, blue-ocean-strategy, traction-eos, obviously-awesome, good-strategy-bad-strategy, cold-start-problem |
| `team-motivation-advisor` | Team motivation and managerial process | drive-motivation, high-output-management |
| `code-craftsmanship-advisor` | Readability, refactoring, module design, domain modeling, legacy code | clean-code, refactoring-patterns, software-design-philosophy, pragmatic-programmer, domain-driven-design, working-with-legacy-code |
| `systems-architecture-advisor` | Databases, distributed systems, architecture layers, resilience, web performance, team topology | ddia-systems, system-design, clean-architecture, release-it, high-perf-browser, team-topologies |
| `neurodivergent-productivity-advisor` | ADHD/neurodivergent planning, task follow-through, product design, project management, founder coaching, and response formatting | adhd-daily-planner, adhd-task-management-skill, adhd-design-expert, project-management-guru-adhd, tech-entrepreneur-coach-adhd, i-have-adhd |

Every skill from the 62-skill catalog is covered by exactly one advisor (`design-everyday-things` is shared between `ux-design-advisor` and `product-innovation-advisor` since it's genuinely relevant to both a UI problem and a product-validation problem — each agent's file notes the overlap and when to defer to the other). `neurodivergent-productivity-advisor` is different from the other 10: it routes skills from a separate, non-wondelai skill pack installed globally at `~/.agents/skills/` rather than this repo's catalog — see "Other skills evaluated" below.

## Other skills evaluated but not integrated

The user's machine has ~203 skills installed globally at `~/.agents/skills/`, well beyond this repo's 62. Most are unrelated to this plugin's scope (book-framework-based product/design/marketing/code advice) — general dev/infra tooling, creative/visual tooling, interview prep, and personal-life skills (grief support, pet memorials, wedding videos, addiction recovery, etc.). Folding all of them into these agents would dilute a system whose value is a small, precisely-curated skill-to-trigger mapping, so only the ADHD cluster (explicitly requested) got a new agent. Cohesive clusters spotted during triage that could warrant a dedicated agent later, if wanted:

| Candidate agent | Skills | Notes |
|---|---|---|
| Infra/backend advisor | caching-strategies, microservices-patterns, database-design-patterns, postgresql-optimization, security-auditor, performance-profiling, logging-observability, docker-containerization, terraform-iac-expert | General software-architecture skills; would complement but not replace `systems-architecture-advisor`, which stays book-based |
| Testing advisor | playwright-e2e-tester, vitest-testing-patterns, test-automation-expert, webapp-testing | Cross-cuts `code-craftsmanship-advisor`'s domain |
| Interview-prep advisor | senior-coding-interview, values-behavioral-interview, hiring-manager-deep-dive, tech-presentation-interview, ml-system-design-interview, anthropic-technical-deep-dive | Career-prep, no overlap with existing agents |
| Design-craft advisor | design-system-creator, dark-mode-design-expert, typography-expert, color-contrast-auditor, design-accessibility-auditor | Overlaps somewhat with `ux-design-advisor`'s refactoring-ui/web-typography; would need explicit boundary notes to avoid duplicate routing |

None of these were built — flagged here in case they're worth adding.

## Routing logic

1. **Whole journey** ("start from nothing," "end to end," "don't know where to begin") → `guided-journey-router`, which picks one of the 12 metaskills.
2. **Point question** in one domain → the matching domain advisor, which picks one (or a short sequence) of that domain's skills.
3. Each domain advisor's file also says which metaskill to suggest if a point question turns out to be journey-scale, and `guided-journey-router` lists which domain advisor to defer to if a journey request turns out to be a point question — so either entry point self-corrects.

## Requirements

These agents invoke skills by name via the `Skill` tool. They assume the underlying skills are installed in the same environment: the 62 wondelai skills (e.g. this repo's directories, or `/plugin install <collection>@wondelai-skills` from the [wondelai/skills marketplace](https://github.com/wondelai/skills)) for the 10 domain/journey advisors, and the ADHD skill cluster at `~/.agents/skills/` for `neurodivergent-productivity-advisor`. An agent whose underlying skills aren't installed will fail its `Skill` invocations.

## Activating locally in Claude Code

This repo isn't owned by the local user, so these agents are activated by copying (not pushing) into Claude Code's global custom-subagent directory:

```bash
cp cowork-agents/agents/*.md ~/.claude/agents/
```

Every agent listed above then becomes immediately callable via the Agent tool in any Claude Code session, without a plugin-install step. Re-run the same `cp` after editing any agent file in this repo to pick up changes.

## Packaging for Cowork (optional)

If distributing this as an installable Cowork plugin instead (or in addition), from the `cowork-agents/` directory:

```bash
zip -r /tmp/wondelai-skill-advisors.plugin . -x "*.DS_Store"
```

Then install the resulting `.plugin` file in Cowork.

## Structure

```
cowork-agents/
├── .claude-plugin/
│   └── plugin.json
├── agents/
│   ├── guided-journey-router.md
│   ├── product-strategy-advisor.md
│   ├── ux-design-advisor.md
│   ├── marketing-cro-advisor.md
│   ├── sales-influence-advisor.md
│   ├── product-innovation-advisor.md
│   ├── strategy-growth-advisor.md
│   ├── team-motivation-advisor.md
│   ├── code-craftsmanship-advisor.md
│   ├── systems-architecture-advisor.md
│   └── neurodivergent-productivity-advisor.md
└── README.md
```
