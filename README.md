<div align="center">

# ⚡ Solopreneur Superpowers — Claude Code Marketplace

**Practical superpowers for solopreneurs, built as Claude Code plugins.**

Write in your own voice, decide with clear frameworks, and tap Spain's open government data — installable in two lines.

</div>

## Quick start

```
/plugin marketplace add solo-super/marketplace
/plugin install voice-superpowers@solo-super
```

Then install any of the plugins below with `/plugin install <name>@solo-super`.

## Plugins

| Plugin | What it gives you | Install |
|--------|-------------------|---------|
| **voice-superpowers** | Build a voice profile, edit drafts to match it, and audit for AI slop before you publish. | `/plugin install voice-superpowers@solo-super` |
| **decision-superpowers** | Stoic, strategic, and cognitive-science frameworks to pressure-test big decisions. | `/plugin install decision-superpowers@solo-super` |
| **spain-ai-kit** | Spanish law (BOE), statistics (INE), land registry (Catastro), and weather (AEMET) via MCP. | `/plugin install spain-ai-kit@solo-super` |

> **Note:** `spain-ai-kit`'s AEMET weather server needs a free API key — see the [plugin README](./plugins/spain-ai-kit/README.md#aemet-api-key-optional). BOE, INE, and Catastro need no key.

## What is a plugin marketplace?

A marketplace is a catalog Claude Code can install plugins from. Add this one once with `/plugin marketplace add solo-super/marketplace`, then install and update any plugin above. See Anthropic's [plugin marketplace docs](https://code.claude.com/docs/en/plugin-marketplaces).

## License

MIT — see [LICENSE](./LICENSE).

---

Built by Jim Christian · [Solopreneur Superpowers](https://solopreneursuperpowers.com)
