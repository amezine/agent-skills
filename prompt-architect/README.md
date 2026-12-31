# Prompt Architect — Multi-Platform Prompt Engineering & Diagnostics

An original, multi-platform prompt-engineering Agent Skill (`/prompt-architect`) for rewriting vague drafts, diagnosing failure modes, and architecting first-try prompts across chat LLMs, native reasoning models, autonomous coding/IDE agents, browser operators, multimodal media engines, and workflow automation tools.

---

## Core Philosophy

Most prompt tools inflate short ideas into verbose essays. `prompt-architect` enforces four strict engineering rules:

1. **Preserve Author Intent & Constraints**: Every goal, preference, and boundary stated by the author survives intact—never silently altered.
2. **Zero-Filler Compression**: Pleasantries, hedging, meta-commentary, and speculative prompting gimmicks are stripped so every token is load-bearing.
3. **Explicit `[placeholders]` Over Fabrication**: Ambiguities are resolved only when inferable; uninferable specifics become clean bracketed placeholders (`[deadline]`, `[target_audience]`, `[file_path]`) instead of invented facts.
4. **Native Surface Ergonomics**: Every prompt is shaped to the exact mechanics of its destination tool—XML/grounded contracts for frontier LLMs, zero-CoT specs for native reasoning models, file-locked sandboxes with human stop gates for coding agents, and delta-only or cinematography specs for media engines.

---

## Skill Layout

```text
prompt-architect/
├── SKILL.md                      # Main Agent Skill instructions, 9-factor matrix & platform routing
├── references/
│   ├── templates.md              # 13 structural blueprints loaded on demand
│   └── anti-patterns.md          # 28 prompt failure modes with symptoms, root causes & fixes
└── README.md                     # Skill documentation, setup instructions & attribution
```

---

## Supported AI Platforms

- **Frontier Chat & API LLMs**: Anthropic Claude, OpenAI GPT (ChatGPT & Responses/Chat API), Google Gemini, xAI Grok, Qwen, MiniMax, and local/open-weight models (Ollama, Llama, Mistral)
- **Native Internal-Reasoning Models**: OpenAI `o`-series, DeepSeek-R1, Qwen thinking mode (enforcing zero step-by-step scaffolding)
- **Autonomous Coding, IDE & UI Agents**: Antigravity, Claude Code, Codex CLI/IDE, Cursor, Windsurf, Cline, GitHub Copilot, Devin/SWE-agent, Bolt, v0, Lovable, Figma Make, Google Stitch
- **Research & Browser/Computer-Use Agents**: Perplexity, Deep Research, Manus, live browser/desktop automation harnesses
- **Multimodal Media, 3D & Voice**: Midjourney, DALL-E, Stable Diffusion, SeeDream, ComfyUI (Positive/Negative node split), reference image editing, Sora, Runway, Kling, Luma, LTX Video, Meshy, Tripo, Rodin, Unity AI, Blender scripting, ElevenLabs
- **Workflow Automation**: Zapier, Make, n8n
- **Prompt Audit, Split & Cross-Tool Porting**: Quarantined analysis, compression, multi-stage splitting, and syntax porting of existing prompts

---

## Installation

### Google Antigravity
Copy the `prompt-architect` directory into your workspace `.agents/skills/` folder or global `~/.gemini/config/skills/` folder:

```bash
git clone https://github.com/amezine/agent-skills.git /tmp/amezine-agent-skills
mkdir -p .agents/skills
cp -R /tmp/amezine-agent-skills/prompt-architect .agents/skills/prompt-architect
rm -rf /tmp/amezine-agent-skills
```

### Claude Code / Claude.ai
- **Claude Code**: Copy `prompt-architect/` into `~/.claude/skills/prompt-architect` (global) or `.claude/skills/prompt-architect` (workspace).
- **Claude.ai Web**: Zip the `prompt-architect/` folder (`zip -r prompt-architect.zip prompt-architect`) and upload it under **Settings / Plugins -> Skills -> Add Skill**.

### Cursor / Windsurf / Codex / Chat LLMs
Reference `prompt-architect/SKILL.md` (and `references/` as needed) in `.agents/skills/prompt-architect/SKILL.md`, workspace rules, or attach `SKILL.md` directly in a chat session when rewriting prompts.

---

## Usage Examples

Invoke naturally or via `/prompt-architect`:

```text
/prompt-architect Rewrite this vague prompt for Gemini:
"Can you summarize the attached contract and tell me if anything looks risky?"
```

```text
/prompt-architect Write a Claude Code prompt to migrate `services/billing` from Express to Fastify without touching database migrations or `.env`.
```

```text
/prompt-architect I have an existing architectural render. Write an image-editing prompt to change midday overcast lighting to warm dusk without altering the building geometry.
```

```text
/prompt-architect Audit this overloaded one-shot prompt, strip any unsafe patterns, and split it into sequential stages for Cursor:
[paste existing prompt]
```

---

## Attribution & Credits

- **Author & Repository**: Created and maintained by **A. Mezine** in [`amezine/agent-skills`](https://github.com/amezine/agent-skills) under the MIT License, evolving from the original `prompt-rewriter` foundation.
- **Architectural Inspiration**: Multi-domain platform routing breadth, progressive-disclosure `references/` organization, and diagnostic coverage were inspired by **Nidhin Joseph Nelson's [`prompt-master`](https://github.com/nidhinjs/prompt-master)** (released under the MIT License, Copyright (c) 2026 Nidhin Joseph Nelson). All prose, taxonomies, structural blueprints, diagnostic entries, and examples in `amezine/agent-skills` are independently authored from scratch with zero verbatim copying, in full compatibility with the MIT License.
- **AI Design & Adaptation Credit**: Co-designed, structured, and adapted with assistance from **Gemini Carbon**.

---

## License

Released under the [MIT License](../LICENSE) — Copyright (c) 2026 A. Mezine.
