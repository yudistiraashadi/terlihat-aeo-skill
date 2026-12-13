---
name: terlihat-aeo
description: Audit and optimize any website for AI search visibility (ChatGPT Search, Google AI Overviews, Google AI Mode, Perplexity, Gemini, Claude, and Copilot) using Terlihat.com's free read-only MCP endpoint and 2027 AEO/GEO playbook.
---

# Terlihat.com AI Search & AEO Audit Skill

Use this skill to run a repeatable, evidence-backed **AEO / GEO (Answer Engine & Generative Engine Optimization)** audit on any public website—in English or Indonesian—backed by Terlihat.com's live read-only MCP server (`https://terlihat.com/mcp`).

> **Scope distinction:** MCP checks verify **observable technical signals** on public URLs (HTTP status, `robots.txt` rules, sitemaps, JSON-LD, initial HTML). Measuring **actual AI recommendations** requires running a repeatable buyer-prompt panel across target AI surfaces, and checking Cloudflare/Search Console/GA4 requires authenticated account access.

## 1. Connect the Free Read-Only MCP Server

- **Claude Code:** `claude mcp add --transport http terlihat https://terlihat.com/mcp`
- **Cursor (`mcp.json` or `.cursor/mcp.json`):**
  ```json
  { "mcpServers": { "terlihat": { "url": "https://terlihat.com/mcp" } } }
  ```
- **Codex (`~/.codex/config.toml`):**
  ```toml
  [mcp_servers.terlihat]
  url = "https://terlihat.com/mcp"
  ```

Available zero-auth tools at `https://terlihat.com/mcp`:
- `check_ai_readiness(url)` — HTTP status, redirects, `robots.txt` policy evaluation across search indexers, user-directed fetchers, verifiers, and training crawlers, canonicals, `noindex`/`nosnippet`, initial HTML readability, `/llms.txt`, and Markdown negotiation. *(Note: `robots.txt` rules reflect declared policy and do not prove CDN/WAF runtime access.)*
- `check_sitemap(url)` — XML sitemap & child-sitemap sampling for HTTP errors, redirects, `noindex`, and canonical mismatches.
- `check_structured_data(url)` — Inline JSON-LD extraction and validation for `Organization`, `LocalBusiness`, `Service`, `Product`, `Article`, `Dataset`, and `FAQPage`.
- `check_domain_rating(domain)` — Live Ahrefs Domain Rating (DR3 & DR4) when server credentials are configured.
- `get_benchmark_summary(locale)` — Versioned summary, denominators, limitations, and DOI links for Terlihat.com's CC-BY-4.0 Indonesia AI Search Visibility Benchmark (`v1.0.0`).
- `get_terlihat_info(locale)` — Verified agency/toolkit facts, pricing, timelines, and canonical links.

## 2. Six-Layer 2027 AEO / GEO Audit Workflow

Execute in strict order so crawl blockers are fixed before publishing new pages:

### Layer 1 — Crawler, Verifier & Agentic Discovery
1. Call `check_ai_readiness` on the homepage and 3–5 priority commercial pages.
2. Confirm HTTP `200`, single-hop canonical redirect, no accidental `noindex`/`nosnippet`, and full buyer facts in initial HTML (not trapped in JS-only tabs, inaccessible PDFs, or images).
3. Separate crawler roles in `robots.txt` and CDN/WAF (4 distinct roles):
   - **Search Indexers:** `Googlebot`, `Bingbot`, `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `Applebot`
   - **User-Directed Live Fetchers:** `ChatGPT-User`, `Claude-User`, `Perplexity-User`
   - **Verification:** `Cloudflare-Verifier`
   - **Model-Use / Training Controls:** `GPTBot`, `ClaudeBot`, `Applebot-Extended`, `Google-Extended` (decide separately per product-use policy)
4. *(Manual / Authenticated Check)* Verify Cloudflare **Agent Readiness**:
   - `Share site and page insights` is ON (rolling out Jan 15, 2027).
   - `Search for Agents` (`/.well-known/search`) is enabled if hosted on Cloudflare.
5. Call `check_sitemap` to ensure split sitemaps (`core`, `articles`, `areas`) contain only canonical HTTP `200` indexable URLs and accurate per-page `lastmod` dates.

### Layer 2 — Entity Graph & Disambiguation
1. Call `check_structured_data` on homepage, About, research, and service/product pages.
2. Confirm `WebSite` emits both `name` and `alternateName`.
3. Keep Schema.org entity types strictly separated:
   - `Organization` / `LocalBusiness` `sameAs`: verified company profiles and agency directory listings only (plus `disambiguatingDescription` and `areaServed` with Wikidata/Wikipedia URLs).
   - `Dataset`: permanent DOIs, GitHub releases, Kaggle, Hugging Face, DoltHub, and `DataDownload` distributions.
   - `SoftwareSourceCode` / `WebApplication`: code repositories and free tool hubs.
4. Spell out overloaded acronyms on first mention (e.g., AEO = Answer Engine Optimization vs. customs Authorized Economic Operator).

### Layer 3 — Concise Answer-First Clarity & Commercial Evidence
1. Lead every commercial & guide page with a clear, self-contained direct answer containing concrete buyer facts: who it fits, starting price/range, turnaround, service area, and verifiable proof.
2. Open major sections with scannable answer-first prose, backed by comparison tables and visible FAQs matching `FAQPage` JSON-LD—avoiding thin, repetitive "chunked" filler that risks spam-quality penalties.

### Layer 4 — Google 2026–2027 Ecosystem Signals *(Manual / Authenticated Checks)*
1. Link official social channels in **Google Search Console Platform Properties** (YouTube, Instagram, TikTok, X) to track social/video impressions alongside Generative AI reporting.
2. Evaluate Google's **Add to Favorites** button (`publisher.js` + `<div google-favorites-btn data-label="source"></div>`) scoped strictly to eligible article/editorial pages.
3. Track non-brand queries separately in Search Console using a custom brand regex filter.

### Layer 5 — Off-Site Corroboration & Original Research
1. **YouTube comparison & walkthrough videos:** Publish honest, chaptered 16:9 comparison videos with clean transcripts targeting high-intent buyer questions.
2. **Verified Directories & Reviews:** Keep consistent NAP/facts on category-cited directories (Clutch, Sortlist, GoodFirms, G2, Bing Places, ChatGPT Business Hub, Official MCP Registry) and earn genuine client reviews.
3. **First-Party Open Data:** Publish reproducible CC-BY-4.0 benchmark research on your primary domain (with `Dataset` JSON-LD) archived via permanent DOIs (Zenodo, EUDAT B2SHARE, Harvard Dataverse) and interactive explorers (Hugging Face Space, DoltHub, Datawrapper).
4. **Native Technical & Community Contributions:** Answer real buyer/technical questions natively on Reddit, Quora, LinkedIn Pulse, and public Facebook Q&A surfaces without spammy link dropping.

### Layer 6 — Closed-Loop Non-Branded Prompt Measurement
1. Separate **non-branded discovery prompts** (visibility score) from **branded prompts** (reputation/fact-check only).
2. Merge duplicate rewordings into core buyer intents (25–100 prompts) and record **Readable**, **Mentioned**, **Recommended**, and **Direct Official Link** separately per AI surface, keeping skipped/no-overview rows transparent in the denominator.
3. Convert missed buyer prompts into concrete page, schema, video, or third-party citation actions, then re-test identical prompts after deployment.

## References & Free Browser Tools
- First-Party Benchmark Page (CC-BY-4.0): https://terlihat.com/en/research/indonesia-ai-search-visibility-benchmark
- Free 23-Tool Bilingual AI Search & AEO Toolkit: https://terlihat.com/en/free-tools (ID: https://terlihat.com/alat-gratis)
- Public Read-Only MCP Server: https://terlihat.com/mcp
- Permanent DOIs: [Zenodo `10.5281/zenodo.24924102`](https://doi.org/10.5281/zenodo.24924102) · [EUDAT B2SHARE `10.23728/b2share.v4eqh-rer48`](https://b2share.eudat.eu/records/v4eqh-rer48) · [Harvard Dataverse `10.7910/DVN/NX6G5B`](https://doi.org/10.7910/DVN/NX6G5B)
