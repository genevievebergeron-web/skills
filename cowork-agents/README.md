# wondelai-skill-advisors

A Claude Cowork plugin with 10 router agents that group the 62 [wondelai/skills](https://github.com/wondelai/skills) book-based skills by domain, so Cowork picks the right skill automatically instead of the user having to know all 62 names.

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

Every skill from the 62-skill catalog is covered by exactly one advisor (`design-everyday-things` is shared between `ux-design-advisor` and `product-innovation-advisor` since it's genuinely relevant to both a UI problem and a product-validation problem — each agent's file notes the overlap and when to defer to the other).

## Routing logic

1. **Whole journey** ("start from nothing," "end to end," "don't know where to begin") → `guided-journey-router`, which picks one of the 12 metaskills.
2. **Point question** in one domain → the matching domain advisor, which picks one (or a short sequence) of that domain's skills.
3. Each domain advisor's file also says which metaskill to suggest if a point question turns out to be journey-scale, and `guided-journey-router` lists which domain advisor to defer to if a journey request turns out to be a point question — so either entry point self-corrects.

## Requirements

These agents invoke skills by name via the `Skill` tool. They assume the underlying `wondelai/skills` skills are installed in the same Cowork/Claude Code environment (e.g. via `/plugin install <collection>@wondelai-skills` from the [wondelai/skills marketplace](https://github.com/wondelai/skills), or by having this repo's skill directories available directly). Installing only this `wondelai-skill-advisors` plugin without the underlying skills will cause the agents' `Skill` invocations to fail.

## Packaging for Cowork

From the `cowork-agents/` directory:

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
│   └── systems-architecture-advisor.md
└── README.md
```
