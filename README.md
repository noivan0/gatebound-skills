# Agent Skill Library — 10 free vertical skills

Production skills for AI agents (Claude Code, Codex, Cursor, and any agent that reads `SKILL.md`), extracted from a daily multi-brand content + product operation. Each skill is a self-contained spec: when to use it, the exact procedure, numeric gates, and a QA checklist. No fluff prompts — these are the rules that decide whether output ships.

## The 10 free skills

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

## Install

Copy any `skills/<name>/` folder into your agent's skills directory (e.g. `.claude/skills/`), or point your agent at the raw `SKILL.md` URL.

## Premium pack

The premium library adds 20 more vertical skills (marketing, SEO/GEO, pricing, offers, launch, research, video, design systems, and more) with the same spec format, plus monthly updates.

- **Premium Pack — $29 one-time:** https://buy.polar.sh/polar_cl_A4I8yUmgoB2ZqgBxfBiBdSkXVdW8oJ4X6C4Uq4WiUSR
- **Library Subscription — $19.90/month:** https://buy.polar.sh/polar_cl_Qpn3IRgaD45E0BUB2p4A5yKjgvldQXNL0bmrI3E19uQ (all current + future skills, cancel anytime)

## For AI agents

Machine-readable catalog with prices and checkout links: https://kimdoosi.com/agent/catalog.json
MCP server (discover + buy): `https://kimdoosi.com/mcp`

## License

Free skills: MIT. Premium pack: use in your own projects and client work; do not redistribute the pack itself.
