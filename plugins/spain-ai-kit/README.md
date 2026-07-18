# spain-ai-kit

**Spain's open government data, straight from your AI assistant.**

Four MCP servers that connect Claude Code to Spanish government open-data APIs — no scraping, no SOAP wrangling, no translating JSON-stat by hand. Ask about a law, a statistic, a property, or tomorrow's weather in plain language.

## Install

```
/plugin marketplace add solo-super/marketplace
/plugin install spain-ai-kit@solo-super
```

Installing registers four MCP servers (run on demand via `npx`, so they auto-update):

| Server | What it does | Data source | API key |
|--------|--------------|-------------|---------|
| `spain-boe` | National + regional legislation and the daily gazette | Boletín Oficial del Estado | None |
| `spain-ine` | Demographics, economics, employment, housing, tourism | Instituto Nacional de Estadística | None |
| `spain-catastro` | Address, cadastral reference, and property lookups | Dirección General del Catastro | None |
| `spain-aemet` | Municipal forecasts, observations, UV, fire risk, beaches | AEMET (state meteorology) | **Free key** |

## AEMET API key (optional)

`spain-boe`, `spain-ine`, and `spain-catastro` work out of the box with **no key**. Only `spain-aemet` needs one — it's free:

1. Request a key at **https://opendata.aemet.es/centrodedescargas/altaUsuario** (arrives by email).
2. When you install/enable this plugin, Claude Code prompts you for your **AEMET API key** — paste it there. It's stored securely in your OS keychain (never written to a file), and you can leave it blank to skip AEMET.

Without a key, `spain-boe`, `spain-ine`, and `spain-catastro` still work — only AEMET's weather tools stay idle. To set or change the key later, reconfigure the plugin via `/plugin`.

## Requirements

- Node.js 20+ (for `npx`).

---

Inspired by [estonia-ai-kit](https://github.com/stefanoamorelli/estonia-ai-kit) by Stefano Amorelli.

Built by Jim Christian · [Solopreneur Superpowers](https://solopreneursuperpowers.com)
