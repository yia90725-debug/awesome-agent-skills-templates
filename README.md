# Awesome Agent Skills (`SKILL.md`) Starter Templates

Curated, token-lean **`SKILL.md`** playbooks compatible with **Claude Code** (`.claude/skills/`), **Cursor / OpenAI Codex** (`.agents/skills/`), and **GitHub Copilot** (`.github/skills/`).

> **Free Interactive Online Studio (100% Client-Side, Zero Sign-Up):**
> - Create, lint YAML frontmatter & measure token budget: **[skillmdgenerator.com](https://skillmdgenerator.com/)**
> - Convert monolithic `.cursorrules` / `CLAUDE.md` into modular `SKILL.md`: **[.cursorrules Converter](https://skillmdgenerator.com/cursorrules-to-skill-md-converter.html)**
> - Validate lazy-loading trigger recall: **[SKILL.md Linter](https://skillmdgenerator.com/skill-md-validator-linter.html)**

## Featured Starter Skills

| Skill Slug | Purpose | Interactive Builder & ZIP Export |
| :--- | :--- | :--- |
| `unslop-interface-design` | Eliminate generic AI-looking UI gradients & spacing | [Customize & Export ZIP](https://skillmdgenerator.com/unslop-ui-design-skill-generator.html) |
| `pr-security-auditor` | Audit git diffs for OWASP & secret leaks | [Customize & Export ZIP](https://skillmdgenerator.com/claude-code-skill-creator.html) |
| `mcp-server-architect` | Scaffold & test Model Context Protocol servers | [Customize & Export ZIP](https://skillmdgenerator.com/mcp-server-builder-skill-template.html) |
| `nextjs-tailwind-v4-standards` | Enforce Next.js App Router & Tailwind v4 CSS-first tokens | [Customize & Export ZIP](https://skillmdgenerator.com/nextjs-tailwind-v4-skill-generator.html) |
| `technical-seo-aeo-auditor` | Audit JSON-LD, hreflang, sitemap.xml & llms.txt | [Customize & Export ZIP](https://skillmdgenerator.com/seo-aeo-llms-txt-skill-template.html) |

## Quick Install

Copy any exported skill folder into your repository:

```bash
# Claude Code
cp -r <skill-slug> .claude/skills/

# Universal / Cursor / OpenAI Codex
cp -r <skill-slug> .agents/skills/

# GitHub Copilot
cp -r <skill-slug> .github/skills/
```

## Architecture Guide
- [SKILL.md vs AGENTS.md vs .cursorrules](https://skillmdgenerator.com/skill-md-vs-agents-md-guide.html)
