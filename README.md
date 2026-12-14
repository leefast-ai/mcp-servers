# Leefast MCP Servers

[![Official MCP Registry](https://img.shields.io/badge/MCP_Registry-Official-10b981)](https://registry.modelcontextprotocol.io)
[![Live Demos](https://img.shields.io/badge/Demos-leefast.com%2Fdemos-0ea5e9)](https://leefast.com/demos)
[![Free Tools](https://img.shields.io/badge/Free_Browser_Tools-No_Login-6366f1)](https://leefast.com/tools)
[![License: MIT](https://img.shields.io/badge/License-MIT-gray)](./LICENSE)

**Production-ready Remote (Streamable HTTP) and Local (stdio) Model Context Protocol (MCP) servers for AI coding agents — Claude Code, Cursor, VS Code Copilot, Windsurf, and Claude Desktop.**

> Zero-install Remote MCP servers: paste a URL and start calling **42 live production tools** immediately. Both **Vela** (286 MIT React 19 + Tailwind v4 components) and **Audit** (Security + Technical SEO + GEO AI Search audit) work out of the box with **zero authentication**.

---

## Remote MCP Servers (Streamable HTTP — Zero Install)

| Server | Live Endpoint | Tools | Auth | Free Tier / Pricing | Docs |
| --- | --- | :---: | --- | --- | --- |
| **[Vela](./servers/vela/README.md)** — React 19 + Tailwind v4 UI Design System | `https://vela.leefast.com/mcp` | **17** | **None** (Pro optional) | **286 MIT free** components/blocks/templates · Pro $79/yr or $149 Lifetime | [vela.leefast.com](https://vela.leefast.com) |
| **[Audit](./servers/audit/README.md)** — Security, Technical SEO & GEO Auditor | `https://audit.leefast.com/mcp` | **5** | **None** (quick scan) | **Free live URL scan** · Auto-Fix Kits $19 / Monitors $29/mo | [audit.leefast.com](https://audit.leefast.com) |
| **[Crawl](./servers/crawl/README.md)** — Web-to-Markdown Scraper & Site Mapper | `https://crawl.leefast.com/mcp` | **5** | Optional API key | Free trial · Never-expiring page packs & Non-AGPL self-host | [crawl.leefast.com](https://crawl.leefast.com) |
| **[Parse](./servers/parse/README.md)** — Layout-Aware PDF, Table, Math & OCR | `https://parse.leefast.com/mcp` | **5** | `prs_` API key | **30 free pages/mo** · Never-expiring packs from $19 / 5,000 pages | [parse.leefast.com](https://parse.leefast.com) |
| **[Vox](./servers/vox/README.md)** — L4 GPU Transcribe, Diarize & 15-Lang Dubbing | `https://vox.leefast.com/mcp` | **5** | `vox_` API key | **180s free on signup** · Never-expiring packs from $15 / 10h | [vox.leefast.com](https://vox.leefast.com) |
| **[Pixel](./servers/pixel/README.md)** — L4 GPU Bg-Removal, 4x Upscale & Mockups | `https://pixel.leefast.com/mcp` | **5** | `pxl_` API key | Never-expiring GPU credit packs & 15-lang store mockup factory | [pixel.leefast.com](https://pixel.leefast.com) |

---

## 10-Second Quick Start

### Claude Code (CLI)

Try **Vela** and **Audit** immediately with **zero signup and zero API keys**:

```bash
claude mcp add --transport http vela https://vela.leefast.com/mcp
claude mcp add --transport http audit https://audit.leefast.com/mcp
claude mcp add --transport http crawl https://crawl.leefast.com/mcp
```

Add GPU / Document pipelines (`Parse`, `Vox`, `Pixel`):

```bash
claude mcp add --transport http parse https://parse.leefast.com/mcp
claude mcp add --transport http vox https://vox.leefast.com/mcp
claude mcp add --transport http pixel https://pixel.leefast.com/mcp
```

### Cursor / Windsurf / VS Code (`mcp.json`)

```json
{
  "mcpServers": {
    "leefast-vela": {
      "url": "https://vela.leefast.com/mcp"
    },
    "leefast-audit": {
      "url": "https://audit.leefast.com/mcp"
    },
    "leefast-crawl": {
      "url": "https://crawl.leefast.com/mcp"
    },
    "leefast-parse": {
      "url": "https://parse.leefast.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_PRS_API_KEY"
      }
    }
  }
}
```

### Try These Prompts Right Away

- **With Vela**: *"Search Vela free components for an enterprise data table and command palette, then generate standalone React 19 + Tailwind v4 source."*
- **With Audit**: *"Run `audit_url` on `https://example.com` and check our security headers, AI crawler robots.txt permissions, and `/llms.txt` compliance."*
- **With Crawl**: *"Scrape `https://docs.example.com` into clean Markdown with `crawl_scrape` and show the raw HTML vs Markdown token savings."*

---

## Local-First CLI & Stdio MCP Tools

Install cross-platform single-binary CLIs via Homebrew or curl:

```bash
brew tap leefast-ai/tap
```

| Tool | Local MCP Command | What It Does | Site |
| --- | --- | --- | --- |
| **Gate** | `gate` (MCP proxy/ACL) | 15MB Go AI Agent & MCP gateway with real-time cost circuit breakers, PII redaction, and tamper-evident audit logs | [gate.leefast.com](https://gate.leefast.com) |
| **Deck** | `deck mcp` | Cross-agent local control plane for skills, MCP configs, idle context token budgets, and static security audits | [deck.leefast.com](https://deck.leefast.com) |
| **Snap** | `snap mcp` | Extract live webpage colors, typography, and radii into Tailwind v4 `@theme` and `SKILL.md` with zero upload | [snap.leefast.com](https://snap.leefast.com) |
| **Reel** | `reel mcp --workspace .` | Declarative `reel.yaml` → 1080p MP4/GIF product demo director using Chrome CDP + FFmpeg | [reel.leefast.com](https://reel.leefast.com) |
| **Eval** | `leefast-eval mcp --workspace .` | Local-first prompt, skill, and MCP regression test runner with YAML suites and CI exit-code gates | [eval.leefast.com](https://eval.leefast.com) |

---

## Free Zero-Login Browser Utilities

100% client-side, zero upload, zero login at **[leefast.com/tools](https://leefast.com/tools)**:

- [MCP Config Builder & Token Overhead Estimator](https://leefast.com/tools/mcp-config)
- [Agent Token & Multi-Model Cost Calculator](https://leefast.com/tools/token-cost)
- [Tailwind v4 & Vela Theme Token Generator](https://leefast.com/tools/theme-tokens)
- [SaaS & MoR Pricing Net-Revenue Calculator](https://leefast.com/tools/mor-fees)

## Benchmarks, Demos & Links

- **Live Demos Gallery**: https://leefast.com/demos
- **Engineering Benchmarks**:
  - [Claude Code & MCP Cost Control](https://leefast.com/blog/claude-code-mcp-cost-control)
  - [PDF to Markdown RAG Benchmark](https://leefast.com/blog/pdf-to-markdown-rag-benchmark)
  - [Single-Binary Go + SQLite + React 19 SaaS Architecture](https://leefast.com/blog/single-binary-go-react-saas-architecture)
- **System Status**: https://status.leefast.com
- **LLMs Index**: https://leefast.com/llms.txt
- **Support**: support@leefast.com

## Glama MCP Connectors & Online Inspector

All 6 hosted Leefast Streamable HTTP servers are indexed on [Glama MCP Connectors](https://glama.ai/mcp/connectors) so you can browse tool schemas, inspect independent quality scores, and test live endpoints in [Glama MCP Inspector](https://glama.ai/mcp/inspector) before configuring your IDE:

| Server | Auth | Glama Score & Inspector |
| --- | --- | --- |
| **Vela** (`io.github.leefast-ai/vela`) | Zero-auth (`🔓`) | [![Vela MCP connector](https://glama.ai/mcp/connectors/io.github.leefast-ai/vela/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.leefast-ai/vela) |
| **Audit** (`io.github.leefast-ai/audit`) | Zero-auth (`🔓`) | [![Audit MCP connector](https://glama.ai/mcp/connectors/io.github.leefast-ai/audit/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.leefast-ai/audit) |
| **Crawl** (`io.github.leefast-ai/crawl`) | Zero-auth (`🔓`) | [![Crawl MCP connector](https://glama.ai/mcp/connectors/io.github.leefast-ai/crawl/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.leefast-ai/crawl) |
| **Parse** (`io.github.leefast-ai/parse`) | Free tier / API key | [![Parse MCP connector](https://glama.ai/mcp/connectors/io.github.leefast-ai/parse/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.leefast-ai/parse) |
| **Vox** (`io.github.leefast-ai/vox`) | Free tier / API key | [![Vox MCP connector](https://glama.ai/mcp/connectors/io.github.leefast-ai/vox/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.leefast-ai/vox) |
| **Pixel** (`io.github.leefast-ai/pixel`) | Free tier / API key | [![Pixel MCP connector](https://glama.ai/mcp/connectors/io.github.leefast-ai/pixel/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.leefast-ai/pixel) |
