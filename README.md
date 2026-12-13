# Terlihat AEO — Open-Source AI Search & GEO Audit Skill

Free, open-source MIT Agent Skill (`SKILL.md`) and Cursor Plugin for Claude Code, Cursor, Codex, and MCP-compatible agents to audit websites for AI search visibility across ChatGPT Search, Google AI Overviews, Google AI Mode, Perplexity, Gemini, Claude, and Microsoft Copilot.

Powered by Terlihat.com's free, zero-auth, read-only MCP endpoint: **`https://terlihat.com/mcp`**.

## Quick Install

Install via Vercel's `skills` CLI (indexed live on [`skills.sh`](https://skills.sh/yudistiraashadi/terlihat-aeo-skill/terlihat-aeo)):

```bash
npx skills add yudistiraashadi/terlihat-aeo-skill
```

### Connect the Read-Only MCP Server
- **Claude Code:** `claude mcp add --transport http terlihat https://terlihat.com/mcp`
- **Cursor (`.cursor/mcp.json`):** `{ "mcpServers": { "terlihat": { "url": "https://terlihat.com/mcp" } } }`
- **Codex (`~/.codex/config.toml`):** `[mcp_servers.terlihat]` / `url = "https://terlihat.com/mcp"`

## What It Audits
- Declared `robots.txt` policy across 4 distinct crawler roles: search indexers (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot`), user-directed fetchers (`ChatGPT-User`, `Claude-User`, `Perplexity-User`), verifiers (`Cloudflare-Verifier`), and training crawlers (`GPTBot`, `ClaudeBot`, `Google-Extended`)
- XML sitemap health, redirects, canonicals, and `noindex`/`nosnippet` traps
- Inline JSON-LD Schema.org (`Organization`, `WebSite`, `Service`, `Product`, `Article`, `Dataset`, `FAQPage`) with strict entity separation
- Live Ahrefs Domain Rating (DR3 & DR4, when configured on server) and versioned benchmark summaries (`get_benchmark_summary`)

## Links
- Website: https://terlihat.com/en (Bahasa Indonesia: https://terlihat.com)
- First-Party Benchmark (CC-BY-4.0): https://terlihat.com/en/research/indonesia-ai-search-visibility-benchmark
- 23 Free AI Search & SEO Tools: https://terlihat.com/en/free-tools
- Public MCP Endpoint: https://terlihat.com/mcp
- Permanent DOIs: [Zenodo](https://doi.org/10.5281/zenodo.24924102) · [EUDAT B2SHARE](https://b2share.eudat.eu/records/v4eqh-rer48) · [Harvard Dataverse](https://doi.org/10.7910/DVN/NX6G5B)
- License: MIT ([LICENSE](./LICENSE))
