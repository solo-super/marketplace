# vet-superpowers

**Verify who's really in your inbox.**

An unknown DM, a cold email, a partnership pitch, a would-be hire, or an autonomous agent hitting your repo or site — before you reply warmly, hire, sign, invest, or endorse, run a structured OSINT check and get a sourced verdict you can act on.

## Install

```
/plugin marketplace add solo-super/marketplace
/plugin install vet-superpowers@solo-super
```

## What it does

Feed it a name, a company, and whatever URLs you have. It runs a 6-phase investigation and returns a verdict with receipts:

1. **Domains** — WHOIS/DNS age, registrar, shared infrastructure across "separate" brands (`whois` / `dig`).
2. **Web footprint** — the person + company across search, data-broker echoes, and company registries.
3. **Rendered site** — the front they built: real named people vs placeholder "team", grandiose metrics, "patent-pending" everything.
4. **Social layer** — LinkedIn dated work history vs the headline claim *(optional — needs the Apify MCP)*.
5. **Claims vs reality** — the claimed persona next to corroborated facts; the gap is the finding.
6. **Verdict** — real + accurate · real + inflated · real + fabricated · synthetic/bot · shell — with a confidence level.

## Requirements

- Built-in **`WebSearch`** + **`WebFetch`** — no setup.
- **`whois`** / **`dig`** — standard on macOS and Linux.
- **Optional:** the [Apify](https://apify.com) MCP for the social-profile layer (LinkedIn/X/IG/FB behind login walls). Everything else works without it.

## Authorized use

Defensive verification of an entity that has engaged with you or that you're evaluating, using **public sources only**. Not for surveillance, stalking, or building dossiers on private individuals with no business nexus to you. When sharing findings publicly, anonymize the person and name the *pattern*.

Built on the public tool taxonomy from *OSINT Techniques* (Michael Bazzell & Jason Edison, IntelTechniques).

---

Built by Jim Christian · [Solopreneur Superpowers](https://solopreneursuperpowers.com)
