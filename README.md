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
| [gtm-systems-audit](https://github.com/Kohimedia/gtm-systems-audit) | One-off GTM systems audit that finds where leads fall through and returns a prioritised fix list for Malaysian B2B teams. |
| [malaysia-market-entry-brief](https://github.com/Kohimedia/malaysia-market-entry-brief) | Go/no-go and route-to-market brief for entering Malaysia or a new Malaysian segment, grounded in official sources. |
| [kohi-gtm-starter](https://github.com/Kohimedia/kohi-gtm-starter) | Founder-led go-to-market starter for the first 100 customers; discovery and sales queues, warm introductions, founder-reviewed outreach drafts, follow-up tracking, morning queues, and weekly reviews. |

### Outbound and sales

| Skill | What it does |
|---|---|
| [cold-email-sequence](https://github.com/Kohimedia/cold-email-sequence) | Writes a three-email cold outreach sequence with personalisation fields for Malaysian B2B teams, in BM and English. |
| [whatsapp-sales-scripts](https://github.com/Kohimedia/whatsapp-sales-scripts) | Writes short, consent-first WhatsApp sales conversation flows in BM and English for Malaysian businesses selling through chat. |
| [reply-classifier](https://github.com/Kohimedia/reply-classifier) | Classifies inbound sales replies into a label, reason, and next step, with an editable draft reply and opt-out flag. |
| [follow-up-cadence](https://github.com/Kohimedia/follow-up-cadence) | Plans a short email, WhatsApp, and call follow-up cadence with a purpose and stop rule for each touch. |
| [discovery-call-prep](https://github.com/Kohimedia/discovery-call-prep) | Turns a booked discovery call into a short brief with agenda, labelled assumptions, and questions for Malaysian sellers. |
| [proposal-drafter](https://github.com/Kohimedia/proposal-drafter) | Drafts client-ready proposals from discovery notes, putting the buyer's problem first and keeping scope honest. |
| [objection-handling-playbook](https://github.com/Kohimedia/objection-handling-playbook) | A playbook that turns real buyer objections into consistent, practised responses for Malaysian sales teams. |

### CRM and revenue operations

| Skill | What it does |
|---|---|
| [crm-data-cleanup](https://github.com/Kohimedia/crm-data-cleanup) | One-off, reversible CRM cleanup for Malaysian teams: merge duplicates, standardise values, fix ownership gaps, with a human-approved change log. |
| [weekly-gtm-report-card](https://github.com/Kohimedia/weekly-gtm-report-card) | Turns your weekly GTM sync into one consistent report card: headline, funnel, changes, drivers, risks, and actions. |
| [lead-scoring-designer](https://github.com/Kohimedia/lead-scoring-designer) | Design a transparent, editable lead scoring model with fit and intent signals, weights, thresholds, and MQL/SQL definitions. |
| [lead-routing-rules](https://github.com/Kohimedia/lead-routing-rules) | Design explicit lead routing rules: assignment, territory, round-robin, named accounts, SLA, and audit trail. |
| [call-notes-to-crm](https://github.com/Kohimedia/call-notes-to-crm) | Turns raw post-call notes or transcripts into a structured CRM update draft with fields, next step, task, and redaction flags. |
| [pipeline-hygiene-review](https://github.com/Kohimedia/pipeline-hygiene-review) | Recurring pipeline hygiene audit that scores CRM records and assigns fixes to owners. |
| [funnel-dashboard-spec](https://github.com/Kohimedia/funnel-dashboard-spec) | Writes a funnel measurement spec so builders and readers share one definition of every metric. |

### Content and marketing

| Skill | What it does |
|---|---|
| [bm-content-localiser](https://github.com/Kohimedia/bm-content-localiser) | Adapts existing copy into natural Malaysian business BM or clean English, preserving claims and intent with a glossary and change log. |
| [threads-post-writer](https://github.com/Kohimedia/threads-post-writer) | Writes new Threads posts in Malaysian conversational BM with a hook-first, human voice for SME founders and marketers. |
| [facebook-page-post-writer](https://github.com/Kohimedia/facebook-page-post-writer) | Drafts Facebook Page posts for Malaysian SMEs with scannable copy, one clear CTA, hashtags, and a visual direction. |
| [case-study-builder](https://github.com/Kohimedia/case-study-builder) | Builds evidence-based case studies from real client engagements, with consent and verified figures as gates. |
| [seo-content-brief-my](https://github.com/Kohimedia/seo-content-brief-my) | Creates SEO content briefs for Malaysian BM and English searches, covering intent, clusters, outline, and schema. |
| [landing-page-copy](https://github.com/Kohimedia/landing-page-copy) | Writes conversion-focused landing page copy for Malaysian SMEs and agencies, covering hero, proof, benefits, objections, FAQ, and CTAs in BM or English. |
| [infographic-brief](https://github.com/Kohimedia/infographic-brief) | Turns a message, dataset, or verified case study into an executable infographic brief with sourced data, layout, chart choice, copy, and accessibility notes. |

### Web and app delivery

| Skill | What it does |
|---|---|
| [website-audit](https://github.com/Kohimedia/website-audit) | Page-by-page website audit for Malaysian businesses: conversion, UX, content, and trust findings with a prioritised fix list. |
| [technical-seo-audit](https://github.com/Kohimedia/technical-seo-audit) | Diagnoses technical SEO defects on Malaysian sites: robots, sitemaps, indexation, canonicals, redirects, hreflang, and structured data. |
| [accessibility-review](https://github.com/Kohimedia/accessibility-review) | WCAG 2.2 based accessibility review that lists prioritised barriers with success criteria, evidence, and remediation for Malaysian teams. |
| [web-performance-review](https://github.com/Kohimedia/web-performance-review) | Diagnoses why a site is slow using Core Web Vitals concepts and produces a prioritised cause list with evidence and fixes. |
| [mobile-app-prd](https://github.com/Kohimedia/mobile-app-prd) | Turns a vague app idea into a buildable, testable PRD with identified requirements and acceptance signals for Malaysian teams. |
| [launch-checklist](https://github.com/Kohimedia/launch-checklist) | Release gate and first-24-hours checklist for Malaysian teams launching a website, app, or major feature. |

### AI automation

| Skill | What it does |
|---|---|
| [automation-opportunity-mapper](https://github.com/Kohimedia/automation-opportunity-mapper) | Ranks automation opportunities for Malaysian SMEs by value, cost, and risk so the first automation pays back fastest. |
| [n8n-workflow-spec](https://github.com/Kohimedia/n8n-workflow-spec) | Turns a chosen deterministic process into a reviewable n8n build spec with triggers, data contracts, approvals, and failure handling. |
| [ai-agent-spec](https://github.com/Kohimedia/ai-agent-spec) | Spec an LLM agent's job, tools, autonomy, guardrails, and human approval points before build. |
| [rag-knowledge-base-builder](https://github.com/Kohimedia/rag-knowledge-base-builder) | Designs the knowledge layer for a RAG assistant: corpus, access rules, chunks, citations, freshness, and refusal. |
| [ai-eval-set-builder](https://github.com/Kohimedia/ai-eval-set-builder) | Builds small, reviewable eval sets for AI agents and workflows before launch. |
| [workflow-monitoring-runbook](https://github.com/Kohimedia/workflow-monitoring-runbook) | Operating runbook for live workflows and agents: monitoring, alerts, first response, kill switch, and rollback. |

### Malaysia compliance

| Skill | What it does |
|---|---|
| [pdpa-outreach-check](https://github.com/Kohimedia/pdpa-outreach-check) | Preventive PDPA review of outreach contact data: origin, notice, opt-out, retention, and vendors, with a risk checklist. |
| [pdpa-breach-response](https://github.com/Kohimedia/pdpa-breach-response) | Calm, structured triage for suspected personal data breaches in Malaysian organisations, from containment to notification questions. |
| [processor-agreement-checklist](https://github.com/Kohimedia/processor-agreement-checklist) | Clause checklist that marks expected data processor contract terms present, unclear, or missing and turns gaps into questions for a lawyer. |
| [cross-border-transfer-check](https://github.com/Kohimedia/cross-border-transfer-check) | A checklist that maps cross-border personal data transfers for Malaysian businesses, covering what moves, where, to whom, why, and safeguards. |
| [e-invoice-readiness](https://github.com/Kohimedia/e-invoice-readiness) | Readiness checklist that maps invoicing flow, checks master data, systems, and recordkeeping, and scores e-Invoice gaps for Malaysian businesses. |

### Agency and client delivery

| Skill | What it does |
|---|---|
| [project-scope-and-sow](https://github.com/Kohimedia/project-scope-and-sow) | Draft a written scope of work for Malaysian agencies: deliverables, standards, timelines, client inputs, and exclusions. |
| [client-onboarding-checklist](https://github.com/Kohimedia/client-onboarding-checklist) | Structured client onboarding checklist for Malaysian agencies: handoff, kickoff, roles, access, metrics, 30/60/90 plan, risk log, and billing. |
| [monthly-client-report](https://github.com/Kohimedia/monthly-client-report) | Turns a month of retainer work into a short, honest client-facing report: delivered, results, risks, decisions, next month. |
| [partner-program-designer](https://github.com/Kohimedia/partner-program-designer) | Designs referral, reseller, affiliate, and alliance partner programs for Malaysian agencies and software firms. |
| [retainer-pricing-calculator](https://github.com/Kohimedia/retainer-pricing-calculator) | Cost-plus retainer pricing in RM with visible labour, overhead, margin, and scenarios for Malaysian agencies. |

## What is an Agent Skill?

A skill is procedural knowledge for an agent, not a prompt template. It tells the
agent when to activate, what to ask for, how to work, what to produce, and how to
fail safely. This collection is model-agnostic and follows the Agent Skills standard.

## Evaluation

Each skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. Published skills
passed the case gate with an independent judge. See each repo's `evals/` folder.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
