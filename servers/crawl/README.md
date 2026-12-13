# Crawl by Leefast — Remote MCP Server

> Fast web-to-Markdown scraper, site mapper, and deterministic structured extractor for LLM and RAG pipelines.

- **Live Endpoint (Streamable HTTP)**: `https://crawl.leefast.com/mcp`
- **Website & Docs**: https://crawl.leefast.com
- **Authentication**: Supports public playground/trial calls and optional Authorization: Bearer API key for higher quotas and full site crawls.
- **Pricing**: Free trial credits; never-expiring page credit packs & Non-AGPL self-host license

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http crawl https://crawl.leefast.com/mcp
```

### Cursor / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "leefast-crawl": {
      "url": "https://crawl.leefast.com/mcp"
    }
  }
}
```

## Available Tools (5)

| Tool | Description |
| --- | --- |
| `crawl_scrape` | Scrape a URL into clean LLM-ready Markdown with OpenGraph, JSON-LD, links, and token savings |
| `crawl_map` | Discover up to 500 same-origin URLs via robots.txt Sitemaps, /sitemap.xml, and homepage links |
| `crawl_site` | Run a bounded same-origin BFS crawl across multiple pages and return clean Markdown |
| `crawl_extract` | Deterministically extract meta, OpenGraph, JSON-LD, headings, links, and Markdown sections |
| `crawl_credits_balance` | Check remaining never-expiring page credits and usage summary |

---
Part of [Leefast MCP Servers](../../README.md) · [Live Demos](https://leefast.com/demos) · [Support](mailto:support@leefast.com)
