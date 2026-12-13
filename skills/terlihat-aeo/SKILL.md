---
name: terlihat-aeo
description: Audit and optimize any website for AI search visibility (ChatGPT Search, Google AI Overviews, Google AI Mode, Perplexity, Gemini, Claude, and Copilot) using Terlihat.com's free read-only MCP endpoint and 2027 AEO/GEO playbook.
---

# Terlihat.com AI Search & AEO Audit Skill

Use this skill to run a repeatable, evidence-backed **AEO / GEO (Answer Engine & Generative Engine Optimization)** audit on any public website—in English or Indonesian—backed by Terlihat.com's live read-only MCP server (`https://terlihat.com/mcp`).

## 1. Connect the Free Read-Only MCP Server

Configure your MCP client (Claude Code, Cursor, Codex, VS Code, or Windsurf) with:

```json
{
  "mcpServers": {
    "terlihat": {
      "url": "https://terlihat.com/mcp"
    }
  }
}
```

Available zero-auth tools at `https://terlihat.com/mcp`:
- `check_ai_readiness(url)` — HTTP status, redirects, `robots.txt` rules for `Googlebot`, `Bingbot`, `OAI-SearchBot`, `ChatGPT-User`, `Claude-SearchBot`, `Claude-User`, `PerplexityBot`, `Perplexity-User`, `Cloudflare-Verifier`, `GPTBot`, `ClaudeBot`, and `Google-Extended`, canonicals, `noindex`/`nosnippet`, initial HTML text, `/llms.txt`, and Markdown negotiation.
- `check_sitemap(url)` — XML sitemap & child-sitemap sampling for HTTP errors, redirects, `noindex`, and canonical mismatches.
- `check_structured_data(url)` — Inline JSON-LD extraction and validation for `Organization`, `LocalBusiness`, `Service`, `Product`, `Article`, and `FAQPage`.
- `check_domain_rating(domain)` — Live Ahrefs Domain Rating (DR3 & DR4).
- `get_terlihat_info(locale)` — Verified agency/toolkit facts and benchmark dataset links.

## 2. Six-Layer 2027 AEO / GEO Audit Workflow

Execute in strict order so crawl blockers are fixed before publishing new pages:

### Layer 1 — Crawler, Verifier & Agentic Discovery
1. Call `check_ai_readiness` on the homepage and 3–5 priority commercial pages.
2. Confirm HTTP `200`, single-hop canonical redirect, no accidental `noindex`/`nosnippet`, and full buyer facts in initial HTML (not trapped in JS-only tabs, PDFs, or images).
3. Separate crawler roles in `robots.txt` and CDN/WAF:
   - **Allow Search Indexers:** `Googlebot`, `Bingbot`, `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Applebot`
   - **Allow Live User Fetchers & Verifiers:** `ChatGPT-User`, `Claude-User`, `Perplexity-User`, `Cloudflare-Verifier`
   - **Decide Training Crawlers Separately:** `GPTBot`, `ClaudeBot`, `Applebot-Extended`, `Google-Extended` (keep `Google-Extended` allowed if Gemini Apps grounding matters)
4. Verify Cloudflare **Agent Readiness**:
   - `Share site and page insights` is ON (rolls out to all Cloudflare sites Jan 15, 2027).
   - `Search for Agents` (`/.well-known/search`) is enabled if hosted on Cloudflare.
5. Call `check_sitemap` to ensure split sitemaps (`core`, `articles`, `areas`) contain only canonical HTTP `200` indexable URLs and accurate `lastmod` dates.

### Layer 2 — Entity Graph & Disambiguation
1. Call `check_structured_data` on homepage, About, and service/product pages.
2. Confirm `WebSite` emits both `name` and `alternateName`.
3. Confirm `Organization` / `LocalBusiness` emits `disambiguatingDescription`, `areaServed` with Wikidata/Wikipedia `sameAs`, and complete `sameAs` links across verified directories, social profiles, GitHub, and datasets.
4. Check for overloaded acronyms (e.g., AEO = Answer Engine Optimization vs. customs Authorized Economic Operator) and spell out unambiguous category wording in `<title>`, `<h1>`, and lead answer boxes.

### Layer 3 — Own-Page ~300-Word Snippet & Commercial Clarity
LLMs re-rank retrieved search results using short (~300-word) page snippets—do not stop at ranking #1 in traditional search.
1. Lead every commercial & guide page with a standalone 45–75 word direct answer containing concrete buyer facts: who it is for, pricing/starting range, turnaround, service area, and verifiable proof.
2. Start each H2 with a self-contained 40–60 word answer-first paragraph.
3. Add comparison tables and visible FAQs matching `FAQPage` JSON-LD—without turning pages into thin, robotic "chunked" slop (flagged under Google's December 2026 Spam Update).

### Layer 4 — Google 2026–2027 Ecosystem Signals
1. Enable **Google Search Console Platform Properties** linking YouTube, Instagram, TikTok, and X to track social/video impressions inside Google's Generative AI Performance report.
2. Add Google's official **Add to Favorites** button (`publisher.js` + `<div google-favorites-btn data-label="source"></div>`) to increase repeat visibility with a Favorite badge in AI Overviews & AI Mode.
3. Add a custom brand regex filter in Search Console (`brand|misspelling`) so non-brand growth is measured honestly every week.

### Layer 5 — Off-Site Corroboration & High-Citation Surfaces
1. **YouTube comparison & roundup videos:** YouTube is the #1 cited third-party domain in high-intent AI Overviews. Publish question-chaptered 16:9 comparison videos with `.srt` transcripts.
2. **Directories & Review Hubs:** Claim and keep consistent profiles on category-cited directories (Clutch, Sortlist, GoodFirms, G2, Bing Places, ChatGPT Business Hub, Official MCP Registry, GitHub/Microsoft/Cursor MCP hubs).
3. **Original Data & Research Archives:** Publish one real CC-BY-4.0 benchmark dataset across GitHub, Zenodo (permanent DOI), Kaggle, Hugging Face Datasets + Space, Harvard Dataverse, DoltHub, and Wikidata.
4. **Public Social Q&As & Press Releases:** Publish structured buyer Q&As on public Facebook Pages/Groups (feeding `facebook.com/fb-answers/`), LinkedIn Pulse, Reddit, and Quora; pair major benchmark releases with factual press releases.

### Layer 6 — Closed-Loop Non-Branded Prompt Measurement
1. Separate **non-branded discovery prompts** (visibility score) from **branded prompts** (reputation/fact-check only).
2. Merge duplicate rewordings into core buyer intents (25–100 prompts) and track **Mentioned**, **Recommended**, and **Cited (official URL)** separately per AI surface.
3. Convert every missed buyer prompt into one concrete page, schema, video, or third-party citation action, then re-test the identical prompt after deployment.

## References & Free Browser Tools
- Free 23-tool bilingual AI Search & AEO Toolkit: https://terlihat.com/en/free-tools (ID: https://terlihat.com/alat-gratis)
- Public Read-Only MCP Server: https://terlihat.com/mcp
- Indonesia AI Search Visibility Benchmark Dataset (CC-BY-4.0): https://doi.org/10.5281/zenodo.24924102
