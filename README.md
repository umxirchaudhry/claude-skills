# Claude Skills — Vibe Coding Resource List

> A curated list of publicly available Claude Code skills for better vibe coding.
> Maintained at [umxir.com/claude-skills](https://umxir.com/claude-skills) — auto-synced on every update.

## What are Claude Skills?

Claude Code skills are slash commands that extend Claude Code's capabilities. Each skill is a specialised agent or workflow you can invoke with `/skill-name` inside a Claude Code session.

```bash
# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Run any skill
claude
> /blog write "my post topic"
```

---

## Skills (20 total)

### 💻 Coding

| Skill | Description | Tags |
|-------|-------------|------|
| `/claude-api` [source](https://github.com/anthropics/claude-code-skills) | Build, debug, and optimize Claude API / Anthropic SDK apps with prompt caching. Handles model migrations and advanced features like tool use, batch, and citations. | `anthropic` `api` `sdk` `claude` |
| `/review` [source](https://github.com/anthropics/claude-code-skills) | Review a pull request with detailed analysis of code quality, security, and best practices. | `pr` `review` `git` `code-quality` |
| `/security-review` [source](https://github.com/anthropics/claude-code-skills) | Complete a security review of pending changes on the current branch. Checks for OWASP top 10, injection vulnerabilities, and insecure patterns. | `security` `owasp` `audit` `vulnerability` |
| `/api-store` [source](https://github.com/nuhgid/essential-claude-skills) | Guide for storing API keys securely in .env files with git protection. Integrates external services without exposing credentials. | `api` `security` `env` `credentials` |
| `/banana` [source](https://github.com/AgriciDaniel/banana-claude) | AI image generation for SEO assets and blog content via Gemini. Generates OG preview images, hero images, and inline illustrations. | `images` `ai` `gemini` `og-image` `seo` |
| `/ui-ux-pro-max` [source](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | AI-powered design intelligence tool that generates professional UI/UX systems. Features 161 reasoning rules, 67 UI styles, 161 color palettes, 57 font pairings, and supports 15 frameworks including React, Next.js, Astro, Flutter, and SwiftUI. | `ui` `ux` `design-system` `components` `tailwind` |

### ✍️ Writing

| Skill | Description | Tags |
|-------|-------------|------|
| `/blog` [source](https://github.com/anthropics/claude-code-skills) | Full-lifecycle blog engine with 21 commands, 12 content templates, 5-category 100-point scoring, and 4 specialized agents. Optimized for Google rankings and AI citations. | `blogging` `seo` `content` `writing` |
| `/article-to-blog` [source](https://github.com/nuhgid/essential-claude-skills) | Publish markdown articles with images to GitHub Pages using Quartz v4. Handles automated deployment of finished articles. | `publishing` `github-pages` `markdown` `quartz` |
| `/article-to-html` [source](https://github.com/nuhgid/essential-claude-skills) | Convert published blog articles to HTML for Substack, Medium, or LinkedIn. Repurposes content across platforms with a single command. | `publishing` `html` `substack` `repurpose` |
| `/blog` [source](https://github.com/AgriciDaniel/claude-blog) | Blog writing and optimization skill aligned with SEO findings. Works alongside the claude-seo skill for end-to-end content and ranking workflows. | `blogging` `seo` `content` `writing` |
| `/ai-marketing-claude` [source](https://github.com/zubair-trabzada/ai-marketing-claude) | Copywriting, emails, social content, ads, and conversion optimization. Community-contributed skill for full marketing workflow post-SEO audit. | `marketing` `copywriting` `email` `social` `ads` |

### 🔍 Seo

| Skill | Description | Tags |
|-------|-------------|------|
| `/seo` [source](https://github.com/anthropics/claude-code-skills) | Comprehensive SEO analysis for any website. Full site audits, technical SEO, schema markup, Core Web Vitals, E-E-A-T, and GEO for AI Overviews. | `seo` `audit` `technical` `schema` |
| `/seo-audit` [source](https://github.com/anthropics/claude-code-skills) | Full website SEO audit with parallel subagent delegation. Crawls up to 500 pages, detects business type, and generates health score. | `seo` `audit` `crawl` `health-score` |
| `/seo` [source](https://github.com/AgriciDaniel/claude-seo) | Comprehensive SEO analysis skill with 20+ sub-skills covering technical SEO, on-page analysis, content quality (E-E-A-T), schema markup, Core Web Vitals, local SEO, and GEO for AI Overviews. | `seo` `audit` `technical` `e-e-a-t` `schema` |

### ⚡ Productivity

| Skill | Description | Tags |
|-------|-------------|------|
| `/init` [source](https://github.com/anthropics/claude-code-skills) | Initialize a new CLAUDE.md file with codebase documentation, architecture notes, and project conventions. | `setup` `documentation` `claude.md` |
| `/update-config` [source](https://github.com/anthropics/claude-code-skills) | Configure the Claude Code harness via settings.json. Manages hooks, permissions, env vars, and automated behaviors. | `config` `hooks` `settings` `permissions` |
| `/loop` [source](https://github.com/anthropics/claude-code-skills) | Run a prompt or slash command on a recurring interval. Great for polling, repeated tasks, or scheduled operations within a session. | `automation` `loop` `recurring` `scheduling` |
| `/schedule` [source](https://github.com/anthropics/claude-code-skills) | Create, update, list, or run scheduled remote agents on a cron schedule. Automates recurring tasks outside of active sessions. | `cron` `scheduling` `automation` `agents` |
| `/google-workspace-credential` [source](https://github.com/nuhgid/essential-claude-skills) | Guide through creating OAuth credentials in Google Cloud Console. Helps obtain Client ID and Secret for Google API access. | `google` `oauth` `credentials` `setup` |
| `/google-workspace-auth` [source](https://github.com/nuhgid/essential-claude-skills) | Authenticate Google Workspace accounts using OAuth and store credentials securely. Covers Gmail, Calendar, Drive, and Forms API access. | `google` `oauth` `authentication` `workspace` |

---

## How to Contribute

1. Open an issue describing the skill you want added.
2. Or open a PR against the [website repo](https://github.com/umxirchaudhry/umxir.com) editing `src/data/skills.json`.
3. The README here is auto-generated — do not edit it directly.

---

*Auto-generated from [umxir.com/claude-skills](https://umxir.com/claude-skills). Last updated: 2026-04-26*
