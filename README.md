# Awesome Agent Skills (`SKILL.md`) Starter Templates

Curated, token-lean **`SKILL.md`** playbooks compatible with **Claude Code** (`.claude/skills/`), **Cursor / OpenAI Codex** (`.agents/skills/`), and **GitHub Copilot** (`.github/skills/`).

## Free AI Agent & AEO Developer Tools

- **[25 One-Click MCP Server Config Generators (GitHub, Supabase, Postgres, Playwright, Blender, Figma, ElevenLabs)](https://skillmdgenerator.com/mcp-servers-config-directory.html)** — Instant `mcp.json` presets for Claude Desktop, Cursor, VS Code, and Claude Code.
- **[ElevenLabs Voice AI MCP Configurator (Windows + macOS)](https://skillmdgenerator.com/mcp-config-elevenlabs.html)** — One-click `elevenlabs-mcp` config generator with `uvx` PATH troubleshooting.
- **[Interactive SKILL.md Studio & ZIP Packager](https://skillmdgenerator.com/)** — Create, lint YAML frontmatter, measure token budget, and export pure-JS `.zip` packages client-side.
- **[Free Online `llms.txt` Generator (AEO Ready)](https://skillmdgenerator.com/llms-txt-generator.html)** — Generate clean, AI-crawler-ready `llms.txt` files for Answer Engine Optimization.
- **[Online `mcp.json` Config Validator & Windows `npx` Fixer](https://skillmdgenerator.com/mcp-json-config-validator.html)** — Validate MCP client configurations and automatically fix Windows `cmd /c npx` paths.
- **[Claude Skill Humanizer (Write Like a Human)](https://skillmdgenerator.com/claude-skill-humanizer-writing-like-a-human.html)** — Eliminate AI writing tells and robotic phrasing with a drop-in humanizer skill.
- **[Full 52-Skill Searchable Directory](https://skillmdgenerator.com/directory.html)** — Browse, customize, and export 52 production-ready `SKILL.md` templates.

> **More Client-Side Authoring Utilities (Zero Sign-Up):**
> - Convert monolithic `.cursorrules` / `CLAUDE.md` into modular `SKILL.md`: **[.cursorrules Converter](https://skillmdgenerator.com/cursorrules-to-skill-md-converter.html)**
> - Validate lazy-loading trigger recall: **[SKILL.md Linter](https://skillmdgenerator.com/skill-md-validator-linter.html)**

## Featured Starter Skills

| Skill Slug | Purpose | Interactive Builder & ZIP Export |
| :--- | :--- | :--- |
| `unslop-interface-design` ([`SKILL.md`](./skills/unslop-interface-design/SKILL.md)) | Eliminate generic AI-looking UI gradients & spacing | [Customize & Export ZIP](https://skillmdgenerator.com/unslop-ui-design-skill-generator.html) |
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
