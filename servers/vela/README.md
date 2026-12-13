# Vela Design System — Remote MCP Server

> React 19 + Tailwind CSS v4 design system MCP with 17 tools and 286 free MIT UI components, blocks, and templates.

- **Live Endpoint (Streamable HTTP)**: `https://vela.leefast.com/mcp`
- **Website & Docs**: https://vela.leefast.com
- **Authentication**: No authentication required for 286 MIT-free components, blocks, and templates. Optional Authorization: Bearer header unlocks 201 Pro enterprise blocks and templates.
- **Pricing**: Free MIT tier ($0 for 286 standalone assets); Pro $79/yr or $149 Lifetime

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http vela https://vela.leefast.com/mcp
```

### Cursor / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "leefast-vela": {
      "url": "https://vela.leefast.com/mcp"
    }
  }
}
```

## Available Tools (17)

| Tool | Description |
| --- | --- |
| `list_packages` | List all 7 Vela packages (@vela/ui, ai, charts, observe, dashboard, growth, blocks) with versions and free/pro counts |
| `search_components` | Search 386+ components, 89 blocks, and 26 templates by English or Chinese keyword |
| `get_design_tokens` | Return Tailwind CSS v4 theme tokens (colors, surfaces, typography, shadows, motion) |
| `get_component_docs` | Return catalog docs, minimal example, and props signature for any component |
| `get_component_source` | Fetch standalone MIT source code for any free component |
| `list_blocks` | List domain blocks with tier and live preview URLs |
| `get_block` | Fetch standalone MIT source code for any free block |
| `list_templates` | List full-site templates with file counts and preview URLs |
| `get_template` | Fetch files and assembly prompt for any free template |
| `get_agent_prompt` | Get an agent-ready assembly prompt for any component, block, or template |
| `resolve_standalone_bundle` | Resolve transitive standalone file closure as pure JSON |
| `setup_vela_standalone` | Get 5-step standalone React 19 + Tailwind v4 setup instructions |
| `get_i18n_guidelines` | Get 15-language LTR locale and cookie sync guidelines |
| `get_console_guidelines` | Get enterprise console UI layout and AppShell rules |
| `check_vela_updates` | Compare installed @vela-source fingerprints with registry updates |
| `get_component_diff` | Inspect unified diff against latest standalone source |
| `report_vela_bug` | Submit a bug report directly from your coding agent |

---
Part of [Leefast MCP Servers](../../README.md) · [Live Demos](https://leefast.com/demos) · [Support](mailto:support@leefast.com)
