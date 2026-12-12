# Terlihat AEO — Open-Source AI Search & GEO Audit Skill

Free, open-source Agent Skill (`SKILL.md`) for Claude Code, Cursor, Codex, and MCP-compatible agents to audit any website for AI search visibility across ChatGPT Search, Google AI Overviews, Google AI Mode, Perplexity, Gemini, Claude, and Microsoft Copilot.

Powered by Terlihat.com's free, zero-auth, read-only MCP endpoint: **`https://terlihat.com/mcp`**.

## Quick Install

Once published to GitHub (e.g., `yudistiraashadi/terlihat-aeo-skill` or inside `yudistiraashadi/terlihat-mcp-server`):

```bash
npx skills add yudistiraashadi/terlihat-aeo-skill
```

Or copy [`SKILL.md`](./SKILL.md) into your agent's skills directory and connect the MCP server:

```json
{
  "mcpServers": {
    "terlihat": {
      "url": "https://terlihat.com/mcp"
    }
  }
}
```

## What It Audits
- AI search crawlers (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Googlebot`, `Bingbot`), live user fetchers (`ChatGPT-User`, `Claude-User`, `Perplexity-User`), and Cloudflare's Jan 2027 `Cloudflare-Verifier`
- XML sitemap health, redirects, canonicals, and `noindex`/`nosnippet` traps
- Inline JSON-LD Schema.org (`Organization`, `WebSite`, `Service`, `Product`, `Article`, `FAQPage`)
- Live Ahrefs Domain Rating (DR3 & DR4)
- 2027 Google AI Search features (Favorites button, Search Console Platform Properties) & off-site citation strategy

## Links
- Website: https://terlihat.com/en (Bahasa Indonesia: https://terlihat.com)
- 23 Free AI Search & SEO Tools: https://terlihat.com/en/free-tools
- Public MCP Endpoint: https://terlihat.com/mcp
- Open Benchmark Dataset (DOI): https://doi.org/10.5281/zenodo.24924102
- License: MIT
