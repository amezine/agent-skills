# skillset

My personal collection of reusable AI Agent Skills.

---

## Available Skills

| Skill | Description | Entrypoint |
|-------|-------------|------------|
| **[`prompt-rewriter`](./prompt-rewriter/)** | Rewrites, diagnoses, and adapts rough ideas or underperforming prompts into precise, self-contained prompts tailored to chat LLMs, native reasoning models, coding/IDE agents, browser agents, multimodal media engines, and workflow tools. | [`prompt-rewriter/SKILL.md`](./prompt-rewriter/SKILL.md) |

---

## Repository Layout

```text
skillset/
├── prompt-rewriter/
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
- **Claude.ai Web**: Zip a skill subfolder (`zip -r prompt-rewriter.zip prompt-rewriter`) and upload under **Settings / Plugins -> Skills -> Add Skill**

Example for `prompt-rewriter`:

```bash
git clone https://github.com/amezine/skillset.git /tmp/amezine-skillset
mkdir -p .agents/skills
cp -R /tmp/amezine-skillset/prompt-rewriter .agents/skills/prompt-rewriter
rm -rf /tmp/amezine-skillset
```

---

## Attribution & Credits

- **`prompt-rewriter`**: Authored by **A. Mezine** (`amezine/skillset`), expanding the original `prompt-rewriter` skill. Multi-domain platform routing scope and progressive-disclosure `references/` layout were inspired by **Nidhin Joseph Nelson's [`prompt-master`](https://github.com/nidhinjs/prompt-master)** (MIT License, Copyright (c) 2026 Nidhin Joseph Nelson), re-architected from scratch in original prose, templates, and examples. Co-designed and adapted with assistance from **Gemini Carbon**.

---

## License

Released under the [MIT License](LICENSE) — Copyright (c) 2026 A. Mezine.
