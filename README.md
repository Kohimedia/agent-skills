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

No skills are published yet. This catalog is updated as repos go live.

## What is an Agent Skill?

A skill is procedural knowledge for an agent, not a prompt template. It tells the
agent when to activate, what to ask for, how to work, what to produce, and how to
fail safely. This collection is model-agnostic and follows the Agent Skills standard.

## Evaluation

Each skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. Published skills
passed the case gate with an independent judge. See each repo's `evals/` folder.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
