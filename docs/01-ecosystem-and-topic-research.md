# Ecosystem & Topic Research: Open Agent Skills Landscape

**Research Category:** Topic & Ecosystem Research
**Scope Anchor:** Understand how the cross-platform `SKILL.md` ecosystem operates in 2026 and identify gaps in research and verification workflows.

## Layer 1: The Big Picture (10-Year-Old Level)

Imagine having one universal recipe card that every chef in the world can read, whether they cook on a gas stove, an electric oven, or an air fryer. In AI coding tools (such as Claude Code, Codex, Antigravity, Cursor, and GitHub Copilot), a `SKILL.md` file acts like that universal recipe card. Write the instructions once, place the file in the right folder, and any compatible AI agent follows the exact same workflow.

## Layer 2: Guided Walkthrough

- **Open Standard Adoption:** The `SKILL.md` format (YAML frontmatter containing `name` and `description`, followed by Markdown instructions) works across Claude Code, OpenAI Codex CLI, Google Antigravity CLI/IDE, Gemini CLI, Cursor, Windsurf, and GitHub Copilot.
- **Standard Discovery Folders:** Agents automatically load skills from `.agents/skills/` or `.agent/skills/`, as well as tool-specific directories (`.claude/skills/`, `.codex/skills/`, `.github/skills/`, `.gemini/antigravity/skills/`).
- **Current Research Skill Gap:** While thousands of skills exist for frontend UI, DevOps, and web scraping, research workflows remain fragmented:
  - Scraping skills gather raw pages without verification rules.
  - Fact-checking skills verify claims without structuring the initial research plan or simplifying the final report.
  - Combining scoped research, verification auditing, trend discovery, and 7Cs plain-language documentation fills a clear end-to-end gap.

## Layer 3: Evidence & Verification Vault

- **Primary Sources:** Public skill specification repositories (`VoltAgent/claude-code-skills`, `skillsdirectory.com`) confirm cross-agent portability of `SKILL.md` and `.agent/skills/` directory conventions.
- **Verification Verdict:** Satisfied. Compatibility paths and invocation behaviors are verified directly from public ecosystem documentation.
