# Parse by Leefast — Remote MCP Server

> Layout-aware PDF, table, math formula, and OCR document parser producing LLM-ready Markdown and JSON.

- **Live Endpoint (Streamable HTTP)**: `https://parse.leefast.com/mcp`
- **Website & Docs**: https://parse.leefast.com
- **Authentication**: Free metadata/cost estimation tools need no auth; document parsing uses a prs_ API key (30 free pages/month included).
- **Pricing**: 30 free pages/month; never-expiring credit packs from $19 / 5,000 pages

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http parse https://parse.leefast.com/mcp
```

### Cursor / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "leefast-parse": {
      "url": "https://parse.leefast.com/mcp"
    }
  }
}
```

## Available Tools (5)

| Tool | Description |
| --- | --- |
| `list_supported_formats` | List supported document types, size limits, output formats, and page-credit pricing |
| `estimate_parse_cost` | Estimate page-credit packs required for a given page count |
| `check_parse_credits` | Return authenticated account wallet balance (requires prs_ API key) |
| `parse_document` | Queue a layout-aware PDF/OCR parse job from base64 bytes (requires prs_ API key) |
| `get_parse_job` | Retrieve job status and parsed Markdown/JSON output (requires prs_ API key) |

---
Part of [Leefast MCP Servers](../../README.md) · [Live Demos](https://leefast.com/demos) · [Support](mailto:support@leefast.com)
