# Pixel by Leefast — Remote MCP Server

> NVIDIA L4 GPU background removal, 4x Real-ESRGAN upscaling, and 15-language App Store/Product Hunt mockup factory.

- **Live Endpoint (Streamable HTTP)**: `https://pixel.leefast.com/mcp`
- **Website & Docs**: https://pixel.leefast.com
- **Authentication**: GPU image processing jobs use a pxl_ API key from https://pixel.leefast.com.
- **Pricing**: Pay-as-you-go never-expiring GPU image credits & Mockup Pro

## Quick Setup

### Claude Code
```bash
claude mcp add --transport http pixel https://pixel.leefast.com/mcp
```

### Cursor / Windsurf / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "leefast-pixel": {
      "url": "https://pixel.leefast.com/mcp"
    }
  }
}
```

## Available Tools (5)

| Tool | Description |
| --- | --- |
| `pixel_rmbg` | Queue an L4 GPU background removal job from PNG/JPEG/WebP image bytes |
| `pixel_upscale` | Queue a 2x or 4x Real-ESRGAN GPU super-resolution job |
| `pixel_mockup` | Generate App Store, Chrome Store, Product Hunt, OG, or X Card mockups across 15 languages |
| `pixel_job_status` | Check GPU job progress, result manifest, and download URL |
| `pixel_credits_balance` | Check GPU image credit balance, Mockup Pro status, and worker health |

---
Part of [Leefast MCP Servers](../../README.md) · [Live Demos](https://leefast.com/demos) · [Support](mailto:support@leefast.com)
