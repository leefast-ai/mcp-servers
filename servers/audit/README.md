# Audit by Leefast — Remote MCP Server

> Pre-launch Security, Technical SEO, and GEO (AI Search Visibility) site auditor with 5 live MCP tools.

- **Live Endpoint (Streamable HTTP)**: `https://audit.leefast.com/mcp`
- **Website & Docs**: https://audit.leefast.com
- **Authentication**: No authentication required for quick public URL security, SEO, robots.txt AI crawler, and llms.txt audits.
- **Pricing**: Free quick scan (no login); Auto-Fix Kit unlocks $19 / $49; Continuous Monitors $29/mo

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http audit https://audit.leefast.com/mcp
```

### Cursor / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "leefast-audit": {
      "url": "https://audit.leefast.com/mcp"
    }
  }
}
```

## Available Tools (5)

| Tool | Description |
| --- | --- |
| `audit_url` | Run a full 3-pillar Security, Technical SEO, and GEO (AI Search Visibility) audit on any public URL |
| `audit_security_headers` | Inspect HSTS, CSP, X-Frame-Options, Referrer-Policy, Permissions-Policy, and server headers |
| `audit_robots_ai` | Check /robots.txt allow/block status for GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot, and more |
| `audit_llmstxt` | Validate /llms.txt compliance (HTTP 200, Markdown format, H1, blockquote summary, H2 sections) |
| `generate_fix_prompt` | Generate a tailored Cursor/Claude Code Auto-Fix Kit prompt, /llms.txt draft, JSON-LD, and headers |

---
Part of [Leefast MCP Servers](../../README.md) · [Live Demos](https://leefast.com/demos) · [Support](mailto:support@leefast.com)
