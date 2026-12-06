# Kohi Agent Skills

Free, open-source Agent Skills for Malaysian businesses. Each skill is a small,
installable set of instructions for an AI agent: a workflow, the inputs it needs,
an output format, failure handling, and evaluation cases.

Built and maintained by [Kohi Media](https://kohimedia.my) (Kohimedia on GitHub).
MIT licensed. Use them, fork them, adapt them.

## Install

Copy a skill folder into your agent's skills directory.

```bash
# Claude Code
git clone https://github.com/Kohimedia/<skill>.git ~/.claude/skills/<skill>

# OpenCode
git clone https://github.com/Kohimedia/<skill>.git ~/.config/opencode/skills/<skill>
```

Each repo follows the Agent Skills standard and contains `SKILL.md` at the root.

## Skills

### GTM strategy and research

| Skill | What it does |
|---|---|
| [icp-builder](https://github.com/Kohimedia/icp-builder) | Builds a commercially actionable ICP for Malaysian B2B teams: segment ranking, buying committee, triggers, and disqualifiers. |

### Outbound and sales

| Skill | What it does |
|---|---|
| [whatsapp-sales-scripts](https://github.com/Kohimedia/whatsapp-sales-scripts) | Writes short, consent-first WhatsApp sales conversation flows in BM and English for Malaysian businesses selling through chat. |

### CRM and revenue operations

| Skill | What it does |
|---|---|
| [weekly-gtm-report-card](https://github.com/Kohimedia/weekly-gtm-report-card) | Turns your weekly GTM sync into one consistent report card: headline, funnel, changes, drivers, risks, and actions. |

## What is an Agent Skill?

A skill is procedural knowledge for an agent, not a prompt template. It tells the
agent when to activate, what to ask for, how to work, what to produce, and how to
fail safely. This collection is model-agnostic and follows the Agent Skills standard.

## Evaluation

Each skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. Published skills
passed the case gate with an independent judge. See each repo's `evals/` folder.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
