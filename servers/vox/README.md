# Vox by Leefast — Remote MCP Server

> NVIDIA L4 GPU audio/video transcription, speaker diarization, and 15-language AI subtitle & dubbing MCP server.

- **Live Endpoint (Streamable HTTP)**: `https://vox.leefast.com/mcp`
- **Website & Docs**: https://vox.leefast.com
- **Authentication**: Locale/pricing discovery needs no auth; GPU transcription and dubbing jobs use a vox_ API key (180s free on signup).
- **Pricing**: 180s free on signup; never-expiring hour packs $15 (10h) / $39 (40h) / $99 (150h)

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http vox https://vox.leefast.com/mcp
```

### Cursor / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "leefast-vox": {
      "url": "https://vox.leefast.com/mcp"
    }
  }
}
```

## Available Tools (5)

| Tool | Description |
| --- | --- |
| `vox_supported_locales` | List 15 supported dubbing locales, allowed audio/video formats, limits, and hour packs |
| `vox_credits_balance` | Check remaining integer-second audio balance and live L4 GPU queue status |
| `vox_transcribe` | Queue an L4 GPU audio/video transcription and speaker diarization job |
| `vox_dub` | Queue an L4 GPU 15-language AI dubbing and optional subtitle burn-in job |
| `vox_job_status` | Fetch job progress, result metadata, and download URL (auto-refunds on failure) |

---
Part of [Leefast MCP Servers](../../README.md) · [Live Demos](https://leefast.com/demos) · [Support](mailto:support@leefast.com)
