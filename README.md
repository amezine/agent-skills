# Agent Skills — Precision Playbooks for Coding & AI Agents

A curated collection of production-grade, zero-filler Agent Skills for AI coding assistants, autonomous agents, and frontier LLMs.

---

## Available Skills

| Skill | Title & Scope | Entrypoint |
|-------|---------------|------------|
| **[`prompt-architect`](./prompt-architect/)** | **Prompt Architect — Multi-Platform Prompt Engineering & Diagnostics**: Rewrites, diagnoses, sandboxes, and ports rough ideas or underperforming prompts across chat LLMs, native reasoning models, coding/IDE agents, browser operators, multimodal media engines, and workflow tools. | [`prompt-architect/SKILL.md`](./prompt-architect/SKILL.md) |

---

## Repository Layout

```text
agent-skills/
├── prompt-architect/
│   ├── SKILL.md                  # Main Agent Skill instructions & platform routing
│   ├── references/
│   │   ├── templates.md          # 13 structural prompt blueprints
│   │   └── anti-patterns.md      # 28 prompt failure modes & diagnostic fixes
│   └── README.md                 # Skill guide, installation & credits
├── LICENSE                       # MIT License
└── README.md                     # Skill catalog
```

---

## Quick Installation

Copy any skill subfolder into your agent's skill directory:

- **Google Antigravity**: `.agents/skills/<skill-name>/` (workspace) or `~/.gemini/config/skills/<skill-name>/` (global)
- **Claude Code**: `.claude/skills/<skill-name>/` (workspace) or `~/.claude/skills/<skill-name>/` (global)
- **Claude.ai Web**: Zip a skill subfolder (`zip -r prompt-architect.zip prompt-architect`) and upload under **Settings / Plugins -> Skills -> Add Skill**

Example for `prompt-architect`:

```bash
git clone https://github.com/amezine/agent-skills.git /tmp/amezine-agent-skills
mkdir -p .agents/skills
cp -R /tmp/amezine-agent-skills/prompt-architect .agents/skills/prompt-architect
rm -rf /tmp/amezine-agent-skills
```

---

## Attribution & Credits

- **`prompt-architect`**: Authored by **A. Mezine** ([`amezine/agent-skills`](https://github.com/amezine/agent-skills)), evolving from the original `prompt-rewriter` skill. Multi-domain platform routing scope and progressive-disclosure `references/` layout were inspired by **Nidhin Joseph Nelson's [`prompt-master`](https://github.com/nidhinjs/prompt-master)** (MIT License, Copyright (c) 2026 Nidhin Joseph Nelson), re-architected from scratch in original prose, templates, and examples. Co-designed and adapted with assistance from **Gemini Carbon**.

---

## License

Released under the [MIT License](LICENSE) — Copyright (c) 2026 A. Mezine.
