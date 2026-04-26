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

## Skills (42 total)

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
| `/seo` [source](https://github.com/AgriciDaniel/claude-seo) | Main SEO orchestrator skill with routing table and core rules. Entry point for all 22 sub-skills in the claude-seo ecosystem. | `seo` `orchestrator` `audit` `routing` |
| `/seo-audit` [source](https://github.com/AgriciDaniel/claude-seo) | Full site SEO audit with up to 15 parallel subagents. Crawls the entire site, detects business type, and generates a prioritised health score. | `seo` `audit` `crawl` `parallel-agents` |
| `/seo-page` [source](https://github.com/AgriciDaniel/claude-seo) | Deep single-page SEO analysis covering on-page elements, content quality, technical meta tags, schema, images, and performance. | `seo` `on-page` `analysis` `single-page` |
| `/seo-technical` [source](https://github.com/AgriciDaniel/claude-seo) | Technical SEO audit across 9 categories: crawlability, indexability, security, URL structure, mobile, Core Web Vitals, structured data, JS rendering, and IndexNow. | `seo` `technical` `cwv` `crawlability` `indexability` |
| `/seo-content` [source](https://github.com/AgriciDaniel/claude-seo) | E-E-A-T and content quality analysis. Evaluates readability, depth, AI citation readiness, and thin content detection. | `seo` `e-e-a-t` `content-quality` `readability` |
| `/seo-schema` [source](https://github.com/AgriciDaniel/claude-seo) | Schema.org detection, validation, and generation. Produces JSON-LD structured data for rich results in Google Search. | `seo` `schema` `json-ld` `structured-data` `rich-results` |
| `/seo-sitemap` [source](https://github.com/AgriciDaniel/claude-seo) | XML sitemap analysis or generation with industry templates. Validates format, URLs, and structure for Cloudflare Pages and static hosts. | `seo` `sitemap` `xml` `indexing` |
| `/seo-images` [source](https://github.com/AgriciDaniel/claude-seo) | Image SEO covering on-page audit, SERP image analysis, alt text, file size, format conversion (WebP/AVIF), and IPTC/XMP metadata injection. | `seo` `images` `alt-text` `webp` `image-optimization` |
| `/seo-geo` [source](https://github.com/AgriciDaniel/claude-seo) | Generative Engine Optimization for AI search. Optimizes content for Google AI Overviews, ChatGPT, and Perplexity with passage-level citability scoring. | `seo` `geo` `ai-overviews` `perplexity` `chatgpt` |
| `/seo-local` [source](https://github.com/AgriciDaniel/claude-seo) | Local SEO analysis covering Google Business Profile, NAP consistency, citations, reviews, local schema, and multi-location SEO. | `seo` `local` `gbp` `citations` `map-pack` |
| `/seo-maps` [source](https://github.com/AgriciDaniel/claude-seo) | Maps intelligence including geo-grid rank tracking, GBP profile auditing, review intelligence, cross-platform NAP verification, and competitor radius mapping. | `seo` `maps` `geo-grid` `gbp` `local-rank` |
| `/seo-plan` [source](https://github.com/AgriciDaniel/claude-seo) | Strategic SEO planning by industry. Generates topic clusters, content calendars, and implementation roadmaps tailored to business type. | `seo` `strategy` `planning` `content-calendar` |
| `/seo-programmatic` [source](https://github.com/AgriciDaniel/claude-seo) | Programmatic SEO analysis and planning for pages generated at scale. Covers template engines, URL patterns, thin content safeguards, and index bloat prevention. | `seo` `programmatic` `scale` `template-pages` |
| `/seo-competitor-pages` [source](https://github.com/AgriciDaniel/claude-seo) | Generates SEO-optimized competitor comparison and alternatives pages including X vs Y layouts, feature matrices, schema markup, and conversion optimization. | `seo` `competitor` `comparison-pages` `vs-pages` |
| `/seo-hreflang` [source](https://github.com/AgriciDaniel/claude-seo) | International SEO and hreflang audit, validation, and generation. Detects common mistakes and validates language/region codes. | `seo` `hreflang` `international` `i18n` `multilingual` |
| `/seo-google` [source](https://github.com/AgriciDaniel/claude-seo) | Google SEO APIs integration: Search Console, PageSpeed Insights, CrUX field data with 25-week history, Indexing API, and GA4 organic traffic. | `seo` `google` `search-console` `pagespeed` `ga4` |
| `/seo-backlinks` [source](https://github.com/AgriciDaniel/claude-seo) | Backlink profile analysis using free and paid sources. Covers referring domains, anchor text distribution, toxic link detection, and competitor gap analysis. | `seo` `backlinks` `link-building` `anchor-text` `toxic-links` |
| `/seo-cluster` [source](https://github.com/AgriciDaniel/claude-seo) | SERP-based semantic clustering and content architecture. Groups keywords by intent and builds hub-and-spoke topic cluster structures. | `seo` `clustering` `topic-cluster` `keyword-intent` |
| `/seo-sxo` [source](https://github.com/AgriciDaniel/claude-seo) | Search Experience Optimization with page-type analysis. Bridges SEO and UX by evaluating intent match, content layout, and conversion signals. | `seo` `sxo` `ux` `conversion` `search-experience` |
| `/seo-drift` [source](https://github.com/AgriciDaniel/claude-seo) | SEO drift monitoring and baseline comparison. Detects ranking drops, traffic shifts, and content decay over time. | `seo` `monitoring` `drift` `ranking` `content-decay` |
| `/seo-ecommerce` [source](https://github.com/AgriciDaniel/claude-seo) | E-commerce SEO with product schema, category page optimization, and marketplace data integration for Shopify, WooCommerce, and similar platforms. | `seo` `ecommerce` `product-schema` `shopify` `woocommerce` |
| `/seo-dataforseo` [source](https://github.com/AgriciDaniel/claude-seo) | Live SEO data via DataForSEO MCP. Covers SERP analysis, keyword research, backlink profiles, on-page analysis, and AI visibility checks. | `seo` `dataforseo` `serp` `keyword-research` `live-data` |
| `/seo-image-gen` [source](https://github.com/AgriciDaniel/claude-seo) | AI image generation for SEO assets via Gemini. Audits OG/social preview images and generates blog hero images, schema images, and product photography. | `seo` `image-gen` `og-image` `gemini` `social-preview` |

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
