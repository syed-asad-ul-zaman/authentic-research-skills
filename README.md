# Authentic Research Skills

[![Install authentic-research-method on Skills Hub](https://skills-hub.ai/api/badges/skill/authentic-research-method)](https://skills-hub.ai/skills/authentic-research-method)
[![Install research-verification-audit on Skills Hub](https://skills-hub.ai/api/badges/skill/research-verification-audit)](https://skills-hub.ai/skills/research-verification-audit)
[![Install social-platform-trend-research on Skills Hub](https://skills-hub.ai/api/badges/skill/social-platform-trend-research)](https://skills-hub.ai/skills/social-platform-trend-research)
[![Install clear-research-documentation on Skills Hub](https://skills-hub.ai/api/badges/skill/clear-research-documentation)](https://skills-hub.ai/skills/clear-research-documentation)


**Stop AI hallucinations, fake citations, off-topic research drift, and robotic AI writing.**

A zero-dependency, open-standard suite of **4 modular Agent Skills (`SKILL.md`)** for **Claude Code, OpenAI Codex CLI, Google Antigravity CLI/IDE, Gemini CLI, Cursor, Windsurf, and GitHub Copilot**.

Most AI research workflows fail in three predictable ways:
1. **Scope drift:** The AI wanders into interesting side-facts and misses the actual question.
2. **Hallucinated citations:** The AI invents plausible DOIs, misquotes studies, or treats weak blogs as primary evidence.
3. **Bloated AI prose:** The final report is full of jargon, filler, and robotic transitions (*"delve"*, *"crucial"*, *"testament to"*) that nobody enjoys reading.

This repository gives any compatible AI coding agent a complete, repeatable 4-stage pipeline: **Research -> Verify -> Discover Trends -> Document Clearly**.

---

## Included Skills

| Skill Folder | Trigger Purpose | Core Frameworks Built In |
| --- | --- | --- |
| [`skills/authentic-research-method`](skills/authentic-research-method/SKILL.md) | Categorizes any research request and executes a scoped, primary-source workflow | Scope Anchor, FINER, PICO/PEO/SPIDER, Lateral Reading, SIFT, Triangulation |
| [`skills/research-verification-audit`](skills/research-verification-audit/SKILL.md) | Audits collected notes, data, and AI references against the original objective | Objective Fit Gate, CRAAP + Transparency, 3-Step Citation Check, SCAM Chart Audit |
| [`skills/social-platform-trend-research`](skills/social-platform-trend-research/SKILL.md) | Maps what real users search across Google, GitHub, YouTube, TikTok, Instagram, and Facebook | Platform Intent Matrix, Query Clustering, Repo & Content Discoverability |
| [`skills/clear-research-documentation`](skills/clear-research-documentation/SKILL.md) | Turns verified facts into clear, human-sounding reports readable from age 10 to expert | Progressive Disclosure (3 Layers), 7 Cs of Communication, Feynman Technique, Anti-AI Writing Rules |

---

## Quick Installation (Works Across All Major AI Tools)

Because every skill follows the open `SKILL.md` standard (YAML frontmatter + Markdown instructions) with **zero external scripts or API keys**, installation takes seconds.

### Option 1: Install via Skills Hub CLI

```bash

npx @skills-hub-ai/cli install authentic-research-method
npx @skills-hub-ai/cli install research-verification-audit
npx @skills-hub-ai/cli install social-platform-trend-research
npx @skills-hub-ai/cli install clear-research-documentation

```

### Option 2: Universal CLI Installer (`npx skills`)

```bash
npx skills add syed-asad-ul-zaman/authentic-research-skills
```

### Option 3: Manual Clone (Global or Project-Level)

```bash
git clone https://github.com/syed-asad-ul-zaman/authentic-research-skills.git
```

Copy the four folders inside `skills/` into your agent's skill directory:

| Tool / Agent | Global Path (All Projects) | Project Path (Single Repo) |
| --- | --- | --- |
| **Universal / Multi-Agent** | `~/.agents/skills/` | `.agents/skills/` |
| **Claude Code / Claude Agent** | `~/.claude/skills/` | `.claude/skills/` |
| **OpenAI Codex CLI / ChatGPT** | `~/.codex/skills/` | `.codex/skills/` |
| **Antigravity CLI / IDE / Gemini CLI** | `~/.gemini/antigravity/skills/` | `.agent/skills/` |
| **Cursor / Windsurf / Copilot** | `~/.cursor/skills/` | `.github/skills/` or `.cursor/skills/` |

---

## How to Use (Example Prompts)

Once installed, invoke a skill directly (`/skill-name` in Claude Code/Cursor, `$skill-name` in Codex) or describe your task naturally:

1. **Run Scoped Research:**
   > "Use `authentic-research-method` to investigate whether local RAG reduces legal citation errors compared to standard LLMs. Keep it strictly scoped to 2024-2026 peer-reviewed benchmarks."
2. **Audit Before Publishing:**
   > "Run `research-verification-audit` on these research notes. Check if every citation is real and whether the findings actually satisfy my original goal."
3. **Find Search & Social Demand:**
   > "Use `social-platform-trend-research` to find what developers and creators search on Google, GitHub, YouTube, and TikTok for AI fact-checking tools."
4. **Write a Crystal-Clear Report:**
   > "Document these verified findings using `clear-research-documentation` so a 10-year-old child and a senior engineer can both understand it without any AI writing tells."

---

## Repository Architecture

```text
authentic-research-skills/
├── README.md                                       # Master guide, SEO overview, and install instructions
├── LICENSE                                         # MIT License (free for personal & commercial use)
├── skills/                                         # Installable SKILL.md packages
│   ├── authentic-research-method/
│   │   └── SKILL.md
│   ├── research-verification-audit/
│   │   └── SKILL.md
│   ├── clear-research-documentation/
│   │   └── SKILL.md
│   └── social-platform-trend-research/
│       └── SKILL.md
├── docs/                                           # Reference research & methodology guides
│   ├── 01-ecosystem-and-topic-research.md
│   ├── 02-search-engine-keyword-research.md
│   ├── 03-social-platform-trend-research.md
│   └── 04-competitor-and-gap-research.md
└── examples/                                       # Sample prompt chains and output templates
    └── end-to-end-research-workflow.md
```

---

## Contributing & License

Issues and pull requests are welcome. If you spot a new AI hallucination pattern, verification check, or readability rule, open a PR against the relevant `SKILL.md` file.

Released under the [MIT License](LICENSE).
