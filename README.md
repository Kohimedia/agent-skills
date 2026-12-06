# Kohi Agent Skills

Free, open-source Agent Skills for Malaysian businesses. Each skill is a small,
installable set of instructions for an AI agent: a workflow, the inputs it needs,
an output format, failure handling, and evaluation cases.

Built and maintained by [Kohi Media](https://kohimedia.my) (Kohimedia on GitHub).
MIT licensed. Use them, fork them, adapt them.

## Install

Copy a skill folder into your agent's skills directory. These skills work
with Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/<skill>` | `.claude/skills/<skill>` |
| OpenAI Codex | `~/.agents/skills/<skill>` | `.agents/skills/<skill>` |
| OpenCode | `~/.config/opencode/skills/<skill>` | `.opencode/skills/<skill>` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

```bash
# Claude Code
git clone https://github.com/Kohimedia/<skill>.git ~/.claude/skills/<skill>

# OpenAI Codex
git clone https://github.com/Kohimedia/<skill>.git ~/.agents/skills/<skill>

# OpenCode
git clone https://github.com/Kohimedia/<skill>.git ~/.config/opencode/skills/<skill>
```

Older Codex builds read `~/.codex/skills/<skill>` instead. If Codex does not
detect a skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

Each repo follows the Agent Skills standard and contains `SKILL.md` at the root.

## Skills

### GTM strategy and research

| Skill | What it does |
|---|---|
| [icp-builder](https://github.com/Kohimedia/icp-builder) | Builds a commercially actionable ICP for Malaysian B2B teams: segment ranking, buying committee, triggers, and disqualifiers. |
| [account-research-brief](https://github.com/Kohimedia/account-research-brief) | One-page, sourced pre-contact account brief for Malaysian B2B reps, separating public fact from inference and unknown. |
| [buyer-language-miner](https://github.com/Kohimedia/buyer-language-miner) | Mines buyer phrases, objections, and trigger words from your own notes into a tagged, traceable phrase bank. |
| [competitor-positioning-map](https://github.com/Kohimedia/competitor-positioning-map) | Map competitors on buyer-relevant dimensions and choose a defensible position, separating claims from evidence. |

### Outbound and sales

| Skill | What it does |
|---|---|
| [cold-email-sequence](https://github.com/Kohimedia/cold-email-sequence) | Writes a three-email cold outreach sequence with personalisation fields for Malaysian B2B teams, in BM and English. |
| [whatsapp-sales-scripts](https://github.com/Kohimedia/whatsapp-sales-scripts) | Writes short, consent-first WhatsApp sales conversation flows in BM and English for Malaysian businesses selling through chat. |
| [discovery-call-prep](https://github.com/Kohimedia/discovery-call-prep) | Turns a booked discovery call into a short brief with agenda, labelled assumptions, and questions for Malaysian sellers. |

### CRM and revenue operations

| Skill | What it does |
|---|---|
| [crm-data-cleanup](https://github.com/Kohimedia/crm-data-cleanup) | One-off, reversible CRM cleanup for Malaysian teams: merge duplicates, standardise values, fix ownership gaps, with a human-approved change log. |
| [weekly-gtm-report-card](https://github.com/Kohimedia/weekly-gtm-report-card) | Turns your weekly GTM sync into one consistent report card: headline, funnel, changes, drivers, risks, and actions. |
| [call-notes-to-crm](https://github.com/Kohimedia/call-notes-to-crm) | Turns raw post-call notes or transcripts into a structured CRM update draft with fields, next step, task, and redaction flags. |

### Content and marketing

| Skill | What it does |
|---|---|
| [bm-content-localiser](https://github.com/Kohimedia/bm-content-localiser) | Adapts existing copy into natural Malaysian business BM or clean English, preserving claims and intent with a glossary and change log. |
| [case-study-builder](https://github.com/Kohimedia/case-study-builder) | Builds evidence-based case studies from real client engagements, with consent and verified figures as gates. |

### Web and app delivery

| Skill | What it does |
|---|---|
| [accessibility-review](https://github.com/Kohimedia/accessibility-review) | WCAG 2.2 based accessibility review that lists prioritised barriers with success criteria, evidence, and remediation for Malaysian teams. |

### AI automation

| Skill | What it does |
|---|---|
| [automation-opportunity-mapper](https://github.com/Kohimedia/automation-opportunity-mapper) | Ranks automation opportunities for Malaysian SMEs by value, cost, and risk so the first automation pays back fastest. |
| [ai-agent-spec](https://github.com/Kohimedia/ai-agent-spec) | Spec an LLM agent's job, tools, autonomy, guardrails, and human approval points before build. |
| [ai-eval-set-builder](https://github.com/Kohimedia/ai-eval-set-builder) | Builds small, reviewable eval sets for AI agents and workflows before launch. |

### Malaysia compliance

| Skill | What it does |
|---|---|
| [cross-border-transfer-check](https://github.com/Kohimedia/cross-border-transfer-check) | A checklist that maps cross-border personal data transfers for Malaysian businesses, covering what moves, where, to whom, why, and safeguards. |
| [e-invoice-readiness](https://github.com/Kohimedia/e-invoice-readiness) | Readiness checklist that maps invoicing flow, checks master data, systems, and recordkeeping, and scores e-Invoice gaps for Malaysian businesses. |

### Agency and client delivery

| Skill | What it does |
|---|---|
| [client-onboarding-checklist](https://github.com/Kohimedia/client-onboarding-checklist) | Structured client onboarding checklist for Malaysian agencies: handoff, kickoff, roles, access, metrics, 30/60/90 plan, risk log, and billing. |

## What is an Agent Skill?

A skill is procedural knowledge for an agent, not a prompt template. It tells the
agent when to activate, what to ask for, how to work, what to produce, and how to
fail safely. This collection is model-agnostic and follows the Agent Skills standard.

## Evaluation

Each skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. Published skills
passed the case gate with an independent judge. See each repo's `evals/` folder.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
