# Claude Desktop extensions (`.mcpb`) — Spain AI Kit

One-click **Claude Desktop** installers for the four Spain AI Kit MCP servers, aimed at the Desktop **Chat** tab. (In the **Code / Cowork** tabs, just install `spain-ai-kit@solo-super` from the plugin marketplace instead — MCP-from-a-plugin runs there natively.)

> **Status:** bundles are schema-valid and packed, but not yet smoke-tested on a live Claude Desktop install. Test one before wide distribution.

## Install (one-click)

Download a `.mcpb` from the latest [release](https://github.com/solo-super/marketplace/releases), then double-click it → Claude Desktop → **Settings → Extensions → Install**.

| Bundle | Server | API key |
|--------|--------|---------|
| `spain-boe.mcpb` | Spanish law + daily gazette (BOE) | none |
| `spain-ine.mcpb` | Statistics (INE) | none |
| `spain-catastro.mcpb` | Land registry (Catastro) | none |
| `spain-aemet.mcpb` | Weather / UV / fire / beaches (AEMET) | free key — prompted on install |

## Manual alternative (power users)

Add to `claude_desktop_config.json` (Claude Desktop → Settings → Developer → Edit Config), then restart:

```json
{
  "mcpServers": {
    "spain-boe":      { "command": "npx", "args": ["-y", "@spain-ai-kit/boe-mcp-server"] },
    "spain-ine":      { "command": "npx", "args": ["-y", "@spain-ai-kit/ine-mcp-server"] },
    "spain-catastro": { "command": "npx", "args": ["-y", "@spain-ai-kit/catastro-mcp-server"] },
    "spain-aemet":    { "command": "npx", "args": ["-y", "@spain-ai-kit/aemet-mcp-server"],
                        "env": { "AEMET_API_KEY": "your-key-here" } }
  }
}
```

## Rebuild

```bash
npx @anthropic-ai/mcpb@latest pack spain-boe dist/spain-boe.mcpb
# repeat per server; outputs are gitignored (distributed as release assets)
```
