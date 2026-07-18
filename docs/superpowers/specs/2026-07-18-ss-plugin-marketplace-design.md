# Solopreneur Superpowers — Plugin Marketplace (v1) — Design Spec

**Date:** 2026-07-18 (Saturday)
**Status:** Awaiting Jim's spec review → then implementation plan
**Driver:** Share with the Valencia Nomads Community **this weekend**.

---

## 1. Goal

Turn the `solo-super` GitHub org into a public Claude Code **plugin marketplace** for the
Solopreneur Superpowers brand, loaded with a curated, white-labelled v1 lineup, addable via:

```
/plugin marketplace add solo-super/marketplace
```

## 2. Decisions locked (Jim, 2026-07-18)

| Decision | Choice |
|----------|--------|
| Audience | Public / community |
| v1 lineup | `voice-superpowers`, `decision-superpowers`, `spain-ai-kit` |
| Branding | **SS-branded + credit Jim** (author = "Solopreneur Superpowers"; READMEs say "Built by Jim Christian") |
| Structure | **Monorepo** — one repo, plugins in `plugins/<name>/`, relative sources |
| Scope order | Load marketplace → fill org → website page → share |

## 3. Architecture

- **Repo:** `solo-super/marketplace` (public). Working dir: `~/Dev/solo-super-marketplace`.
- **Marketplace name** (public identifier, kebab-case, NOT a reserved name): `solo-super`
  (matches the org for one-word memorability; confirmed not on Anthropic's reserved list).
  Users install e.g. `/plugin install voice-superpowers@solo-super`.
- **Monorepo** — the whole repo is cloned on add, so relative `./plugins/<name>` sources resolve.
- Each plugin has its own `.claude-plugin/plugin.json` with an explicit `version` (so updates
  are intentional, not every-commit).

### Directory layout

```
solo-super-marketplace/
├── .claude-plugin/
│   └── marketplace.json
├── README.md                 # SS-branded landing + install instructions + "Built by Jim Christian"
├── LICENSE                   # MIT
├── docs/superpowers/…        # this spec + the impl plan
└── plugins/
    ├── voice-superpowers/
    │   ├── .claude-plugin/plugin.json
    │   ├── skills/{writing-quality,voice-analyzer,voice-editor,voice-refresh,draft-message}/SKILL.md
    │   └── commands/{voice-analyzer,voice-editor,voice-refresh,draft-message}.md   # convenience slash cmds
    ├── decision-superpowers/
    │   ├── .claude-plugin/plugin.json
    │   ├── skills/{wisdom,think-first}/SKILL.md
    │   └── commands/{wisdom-clarify,wisdom-cognitive-bias-scan,wisdom-ground,wisdom-mindful-pause,
    │                 wisdom-stoic-dichotomy,wisdom-stoic-memento-mori,wisdom-stoic-premeditation,
    │                 wisdom-strategic-five-rings,wisdom-strategic-timing}.md
    └── spain-ai-kit/
        ├── .claude-plugin/plugin.json    # declares 4 mcpServers via npx (no code bundled)
        └── README.md
```

### marketplace.json (shape)

```json
{
  "$schema": "https://anthropic.com/claude-code/marketplace.schema.json",
  "name": "solo-super",
  "description": "Practical Claude Code superpowers for solopreneurs — write in your own voice, decide with clear frameworks, and tap Spain's open government data.",
  "owner": { "name": "Solopreneur Superpowers", "email": "<TBD — see open items>" },
  "plugins": [
    { "name": "voice-superpowers",    "source": "./plugins/voice-superpowers",    "category": "writing",     "description": "…", "version": "1.0.0", "author": { "name": "Solopreneur Superpowers" } },
    { "name": "decision-superpowers", "source": "./plugins/decision-superpowers", "category": "productivity","description": "…", "version": "1.0.0", "author": { "name": "Solopreneur Superpowers" } },
    { "name": "spain-ai-kit",         "source": "./plugins/spain-ai-kit",         "category": "data",        "description": "…", "version": "0.1.0", "author": { "name": "Solopreneur Superpowers" } }
  ]
}
```

## 4. The three plugins

### 4a. `voice-superpowers` (flagship)
- **From:** Jim's published guide *"Stop Sounding Like Everyone Else."*
- **Skills:** `writing-quality` (anti-slop + craft + reading level), `voice-analyzer` (build VOICE.md),
  `voice-editor` (6-pass edit to a voice), `voice-refresh` (maintain VOICE.md), `draft-message` (2–3 drafts to react to).
- **Commands:** slash versions of voice-analyzer/editor/refresh + draft-message for explicit invocation.
- **White-label cleanup:** light. `voice-analyzer`(3), `voice-editor`(1), `draft-message`(2) coupling hits —
  strip Cerebro/vault/`.claude/` path references; keep `VOICE.md` as a generic user artifact.
  `writing-quality`(0) and `voice-refresh`(0) are already clean.

### 4b. `decision-superpowers`
- **Skills:** `wisdom` (routes to the right framework), `think-first` (mental models before big calls).
- **Commands:** the 9 `wisdom-*` entry points (Stoic dichotomy / memento-mori / premeditation,
  Musashi Five Rings + timing, Kahneman bias scan, Socratic clarify, mindful pause).
- **White-label cleanup:** none — 0 coupling across the board; pure public-domain frameworks in Jim's packaging.

### 4c. `spain-ai-kit`
- **What:** thin plugin that mounts 4 already-published MCP servers. No code bundled.
- **Provenance:** Jim's own repo (`aplaceforallmystuff/spain-ai-kit`), MIT, clean-room build
  ("Inspired by estonia-ai-kit" — attributed, not a fork). npm packages live: `@spain-ai-kit/*-mcp-server` v0.1.x.
- **plugin.json `mcpServers`:**
  ```json
  {
    "spain-boe":      { "command": "npx", "args": ["-y", "@spain-ai-kit/boe-mcp-server"] },
    "spain-ine":      { "command": "npx", "args": ["-y", "@spain-ai-kit/ine-mcp-server"] },
    "spain-catastro": { "command": "npx", "args": ["-y", "@spain-ai-kit/catastro-mcp-server"] },
    "spain-aemet":    { "command": "npx", "args": ["-y", "@spain-ai-kit/aemet-mcp-server"],
                        "env": { "AEMET_API_KEY": "${AEMET_API_KEY}" } }
  }
  ```
- **Note:** AEMET needs a free API key. Document "set `AEMET_API_KEY`" in the plugin README; the other
  three need no auth. (Optionally split AEMET into a separately-enabled server so BOE/INE/Catastro work key-free.)
- **Nomad hook:** Spanish law, land registry, statistics, and weather from an AI assistant — directly on-brand
  for a Valencia audience.

## 5. White-labelling checklist (applied per plugin during build)
1. `author` / `owner` → "Solopreneur Superpowers"; homepage → `https://solopreneursuperpowers.com`.
2. README credit line: "Built by Jim Christian · Solopreneur Superpowers".
3. Strip: `~/Sync`, Cerebro, vault, Notion, personal absolute paths, `.claude/` internals, daily-note wiring.
4. Rewrite examples to generic user context (no Jim-specific projects).
5. Secret scan before any push (`grep` for tokens/keys) — no credentials in any file.
6. Each plugin gets a LICENSE (MIT) and a short README.

## 6. Validation / testing
- `claude plugin validate .` (marketplace root) → schema + duplicate-name + source-path checks.
- `claude plugin validate ./plugins/<name>` per plugin → plugin.json + frontmatter checks.
- Local smoke test: `/plugin marketplace add ./` then `/plugin install voice-superpowers@solo-super`,
  confirm a skill/command fires and (for spain) MCP servers register.

## 7. Sequencing to the weekend (workstreams)
1. **Build marketplace v1** (this spec) — the critical path.
2. **White-labelling** — folded into build.
3. **Fill out org** — org profile README (`solo-super/.github`), description, URL, pin `marketplace` repo.
4. **Org policies (quick wins only)** — require 2FA, sane member/base permissions. *Rulesets need GitHub Team
   (org is free) — skip enforced rulesets for now; not a blocker.*
5. **Website page** — on solopreneursuperpowers.com: what the marketplace is, the 3 plugins, `/plugin marketplace add solo-super/marketplace`, AEMET-key note. (After #1.)
6. **Share** with Valencia Nomads.

## 8. Open items (need a quick answer, non-blocking to start)
- **Contact email** for marketplace/plugin `owner`/`author`: `hello@solopreneursuperpowers.com` (does the
  inbox exist?) vs `hello@jimchristian.net` (known-good, used on cheaters-generator). **Default: jimchristian.net until SS inbox confirmed.**
- **AEMET** — bundle in `spain-ai-kit` with a key note, or ship it disabled-by-default? **Default: include, documented, key-gated.**
- **Repo name** — `marketplace` (default) vs `superpowers`.

## 9. Deferred to v2 (explicitly out of scope for the weekend)
- `vet-superpowers` (`osint-profile`) — strong, but not selected for v1.
- `claude-code-superpowers` (`cheaters-generator`, `find-skills`, `publish-guard`, `prep-repo`).
- `creation-guard` (coupling 11) and `sanitize-for-publish` (coupling 10) — too wired into Jim's setup to
  white-label cleanly under deadline.
- Graduating individual plugins to their own repos / hybrid sourcing.
- Anything requiring GitHub Team (enforced org rulesets).
```
