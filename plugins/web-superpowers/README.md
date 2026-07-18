# web-superpowers

**Ship a better website.**

Three skills to make the site you run measurably better — accessible, findable, and fast — and to fix what's broken, not just report it.

## Install

```
/plugin marketplace add solo-super/marketplace
/plugin install web-superpowers@solo-super
```

## Skills

| Skill | What it does |
|-------|--------------|
| `a11y-audit` | Audit pages and components against **WCAG 2.1 AA** — semantic HTML, ARIA, colour contrast, keyboard navigation, screen-reader support — and fix the failures. |
| `seo-preflight` | Add and validate **SEO metadata**, **Open Graph** / Twitter cards, and **JSON-LD** structured data for static sites. |
| `web-perf` | Measure **Core Web Vitals** (LCP, INP, CLS) plus supplementary metrics, pinpoint what's slow, and recommend fixes. |

## Requirements

- `a11y-audit` and `seo-preflight` work out of the box.
- **`web-perf` needs the Chrome DevTools MCP.** Add it once:
  ```
  claude mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest
  ```
  The skill checks for it on start and tells you if it isn't configured.

---

Built by Jim Christian · [Solopreneur Superpowers](https://solopreneursuperpowers.com)
