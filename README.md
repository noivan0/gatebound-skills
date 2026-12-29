![Gatebound Skills](assets/banner.png)

# Gatebound Skills — production gates, not prompt vibes

**20 free `SKILL.md` specs for AI agents** (Claude Code, Codex, Cursor, and any agent that reads `SKILL.md`), by **[Kim Doosi](https://kimdoosi.com)**.

These are not prompt collections. Each skill is a production spec extracted from running **5 content brands + digital products with AI agents every day**: when to use it, the exact procedure, numeric gates, and a QA checklist that decides whether output ships or gets regenerated.

**Who this is for:** solo operators and small teams shipping content, products, or client work with coding agents — and tired of output that looks done but isn't.
**Who this is not for:** anyone shopping for the biggest skill count. Catalogs with 1,000+ shallow skills exist; this library is 30 deep ones with hard gates — 20 free, 10 premium.

## The 20 free skills (MIT)

| Skill | What it does | Before → After |
|---|---|---|
| [card-news](skills/card-news/SKILL.md) | Instagram carousel + 9:16 reel production spec: story flow, full-bleed layout, safe zones, render recipes, QA gate | Text slides with dead margins → full-bleed cards with a hook, proof, and save-worthy last frame |
| [shorts-subtitle-templates](skills/shorts-subtitle-templates/SKILL.md) | Frame-measured Shorts subtitle system (STEP cards, diagram shorts, karaoke word timing) | Auto-captions that lag the voice → word-boundary captions synced to the beat |
| [slash-command-listicle-shorts](skills/slash-command-listicle-shorts/SKILL.md) | Listicle Shorts teaching 3–8 named prompts/settings with before/after proof and a comment-keyword funnel | "5 AI tips" with no proof → named labels, measured A/B, locked-item hook |
| [generation-quality-gate](skills/generation-quality-gate/SKILL.md) | Hard gate for AI-generated visuals: meaning, anchor, resolution floor, anti-slop, visual inspection evidence | Ship whatever the model made → regenerate until it survives side-by-side comparison |
| [color-check](skills/color-check/SKILL.md) | WCAG 2.2 contrast + accent-area share measured from real pixels | "Looks fine" → numeric pass/fail per text role |
| [type-check](skills/type-check/SKILL.md) | Typography validation: modular scale, leading, Korean tracking, line length | Random font sizes → a scale every artifact follows |
| [customer-journey-audit](skills/customer-journey-audit/SKILL.md) | 7-step audit: can a customer actually discover → understand → trust → act → return? | "It's live" → every entry path walked and proven |
| [essence-market-analysis](skills/essence-market-analysis/SKILL.md) | 100-point item/niche scoring: journey atoms, market evidence grades, moat, execution | Build on vibes → evidence-graded go/no-go |
| [vibe-coding-delivery](skills/vibe-coding-delivery/SKILL.md) | Ship AI-built apps safely: app-type decision table, secrets rules, security checklist, DB safety gate | Localhost works, production leaks → verified public release |
| [system-design-reliability](skills/system-design-reliability/SKILL.md) | Scaling & reliability: 5 design questions, bottleneck order, idempotency tools, partial-failure defenses | Diagram memorization → every box justified by a measured problem |
| [ad-creative](skills/ad-creative/SKILL.md) | Ad creative system: hooks, static/video formats, scale-or-kill math | Random ad variants → evidence-ranked concepts with format tiers |
| [copywriting](skills/copywriting/SKILL.md) | Landing/page copy with clarity gates and an AI-tells self-check | Generic benefit copy → specific, proof-flagged drafts |
| [offers](skills/offers/SKILL.md) | Offer design: value equation, guarantees, bonus stacking, real scarcity | Discount-led offers → value-stacked offers that hold price |
| [pricing](skills/pricing/SKILL.md) | Pricing & packaging: tiers, value metrics, willingness to pay | Guessed price → tier structure tied to a value metric |
| [launch](skills/launch/SKILL.md) | Product launch playbook: channels, sequence, launch-day QA | Launch-and-pray → sequenced launch with checklists |
| [competitor-profiling](skills/competitor-profiling/SKILL.md) | Competitor profiles from site, SEO, and positioning evidence | Vibes about competitors → sourced profile documents |
| [programmatic-seo](skills/programmatic-seo/SKILL.md) | SEO page sets from templates+data without thin-content traps | Mass thin pages → useful page sets that can rank |
| [deep-research](skills/deep-research/SKILL.md) | Parallel sub-question research with primary-source synthesis | One search, one answer → cited report with gaps stated |
| [diagram-design](skills/diagram-design/SKILL.md) | Editorial diagrams: meaning pattern first, complexity budget, anti-slop gate | Mermaid slop → one clear diagram within node/arrow budgets |
| [dashboard-design](skills/dashboard-design/SKILL.md) | Dashboard spec: question→chart mapping, 3-zone layout, interaction rules | Average-looking charts → a 2-minute decision surface |

## Install

Copy any `skills/<name>/` folder into your agent's skills directory (e.g. `.claude/skills/`), or point your agent at the raw `SKILL.md` URL. Start with `generation-quality-gate` + `customer-journey-audit` — they catch the two most expensive failure modes (slop shipped, customers can't act).

## Premium: 10 proprietary production skills

The free 20 cover the commodity layer (including upstream MIT marketing skills, attributed in-file). Premium is the proprietary half — specs extracted from our own daily operation that exist nowhere else:

- **Marketing & SEO/GEO:** ad-idea, aeo-seo-geo, geo-audit, trend-sourcing
- **Design:** design-system, frontend-design
- **Video:** video-generation, muse-video (AI influencer video), meta-funnel-shorts
- **Quality:** contest-quality (submission-grade QA gate)

| Option | Price | What you get | Pick this if |
|---|---|---|---|
| **Premium Pack** | **$29 one-time** | All 10 premium skills as a ZIP, yours to keep | You want the current library, no subscription |
| **Library Subscription** | **$19.90/month** | All 10 premium + every new skill and update while subscribed, cancel anytime | You want the library to keep growing under you |

- Premium Pack: https://buy.polar.sh/polar_cl_A4I8yUmgoB2ZqgBxfBiBdSkXVdW8oJ4X6C4Uq4WiUSR
- Library Subscription: https://buy.polar.sh/polar_cl_Qpn3IRgaD45E0BUB2p4A5yKjgvldQXNL0bmrI3E19uQ

14-day refund if the pack doesn't match this description. License: use in your own and client projects; do not redistribute the pack itself.

## How Gatebound fits the rest of the shelf (so you don't buy the wrong thing)

| Product | Price | What it is |
|---|---|---|
| Claude Code Setup Kit | $7 one-time | Setup files: settings, approval rules, hooks — get your agent configured safely |
| Ops Pro | $19 one-time | Setup kit + weekly workflow layer, 50 prompts |
| Solo AI Operating System | $39 one-time | Planning/production/publishing routines for running solo with AI |
| **Gatebound Skills (this repo)** | **Free 20 / $29 / $19.90-mo** | **Vertical production skills with numeric QA gates** |
| Membership / Pro | $7 / $21 per month | AI routine archive, e-books, prompt updates — a different shelf; Gatebound Skills is not included |

Setup kits configure your agent. Gatebound tells it how to do specific jobs to a measurable standard.

## For AI agents

Your agent can discover and buy these itself — machine-readable catalog with exact prices and checkout links: https://kimdoosi.com/agent/catalog.json · MCP server: `https://kimdoosi.com/mcp` (also on the official MCP Registry as `com.kimdoosi/agent-commerce`). Human page: https://kimdoosi.com/agent/

## License

Free skills: MIT. Premium pack: use in your own projects and client work; do not redistribute the pack itself.

---

Gatebound Skills · by Kim Doosi · [kimdoosi.com](https://kimdoosi.com) · Questions: noivan000@gmail.com

## More from Kim Doosi
- **GateStart Kit ($7)** — Approval gates first: Claude Code setup files, hooks and checklists. https://kimdoosi.com/en/pricing?utm_source=github&utm_campaign=gatestart
- **GateOps Pro ($19)** — The weekly operating layer: 6 repeat workflows, 50 situational prompts.
- **SoloOps OS ($39)** — One person, run by numbers: planning/production/publishing routines as one OS.
- **KRAYT Boundary Check ($1,900)** — Know where your agent can break out: 12 boundary checks with canary tests. https://kimdoosi.com/en/krayt/?utm_source=github&utm_campaign=krayt
- **AgentShelf Setup ($1,900)** — Sell to AI agents: MCP catalog, registry listing, checkout routing. https://kimdoosi.com/agent/?utm_source=github&utm_campaign=agentshelf
