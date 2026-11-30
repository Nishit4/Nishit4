# Installed skills

Skills in `.claude/skills/` and where they came from. All are instruction-only
(Markdown); none add hooks or run scripts on their own.

## Business growth

Chosen for a B2B AI agency (LegacyModern AI / SmartOps AI): one human CEO, AI agents
doing delivery, low-volume personal outbound to CTOs in the US, Canada and UK.

**From [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) @ `2bf95ed`** (30)

| Area | Skills |
|---|---|
| Start here | `product-marketing` (writes the positioning/ICP context the others read) |
| Finding and winning clients | `prospecting`, `cold-email`, `sales-enablement`, `offers`, `pricing`, `revops`, `referrals`, `co-marketing`, `events` |
| Copy and email | `copywriting`, `copy-editing`, `emails`, `lead-magnets`, `marketing-psychology` |
| Strategy and research | `marketing-plan`, `marketing-ideas`, `customer-research`, `competitors`, `competitor-profiling`, `launch` |
| Visibility | `content-strategy`, `social`, `public-relations`, `seo-audit`, `ai-seo`, `schema`, `site-architecture`, `cro` |
| Keeping clients | `churn-prevention` |

**From [growthenginenowoslawski/coldoutboundskills](https://github.com/growthenginenowoslawski/coldoutboundskills) @ `0392af6`** (6)

`campaign-strategy`, `campaign-copywriting`, `lead-magnet-brainstorm`, `spam-word-checker`,
`personalization-subagent-pattern`, `experiment-design`.

These mention Smartlead/Clay as the next step; that step is optional. The rest of that
repo was skipped because it needs paid API keys (Smartlead, Prospeo, Zapmail, Clay,
MillionVerifier), runs TypeScript scripts, or is built for high-volume sending.

## Business building, sales and AI agents (top 10)

| Skill | What it's for | Source |
|---|---|---|
| `founder-board` | Stress-tests a business idea or model with a three-member board | [Jakeschincariol/founder-skill](https://github.com/Jakeschincariol/founder-skill) @ `fd9385b` |
| `founder-cfo` | Unit economics before spending (has a local Python calculator) | same |
| `founder-plan` | Compiles the founder skills' output into a business plan (has a local Python compiler) | same |
| `proposal-generation` | Proposals, SOWs, NDAs, MSAs for closing deals | [shawnpang/startup-founder-skills](https://github.com/shawnpang/startup-founder-skills) @ `4ad31b4` |
| `lead-scoring` | ICP definition, lead qualification, pipeline stages | same |
| `partnership-outreach` | BD and partnership pitches (referral partners, integrators) | same |
| `startup-context` | Shared startup context file the shawnpang skills read | same |
| `founder-led-sales` | Coaching for first sales calls, champions, closing first clients | [AIDevGTM/gtm-cofounder](https://github.com/AIDevGTM/gtm-cofounder) @ `0e020ec` |
| `skill-creator` | Build, test and improve your own agent skills (Anthropic official) | [anthropics/skills](https://github.com/anthropics/skills) @ `e4bb5d9` |
| `mcp-builder` | Build MCP servers that connect agents to outside services (Anthropic official) | same |

The two founder-skill Python helpers only read and write local JSON/Markdown files; no
network calls. `skill-creator`'s eval scripts run `claude -p` to test skills.
Not installed from founder-skill: `founder-offer`, `founder-pricing`, `founder-competitors`,
`founder-marketing`, `founder-launch`, `founder-brand`, `founder-ops`, `founder-consumer`
(overlap with marketingskills above). `founder-plan` works without them but will note
their sections as missing.

## Other

- `find-skills` — vercel-labs/skills
- `egm-*` (8) — google/elephant-goldfish-model, skills only (not the full plugin)
