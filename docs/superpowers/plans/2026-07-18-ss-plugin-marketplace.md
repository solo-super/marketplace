# Solopreneur Superpowers Marketplace (v1) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up `solo-super/marketplace` — a public Claude Code plugin marketplace (name `solo-super`) containing three white-labelled plugins: `voice-superpowers`, `decision-superpowers`, `spain-ai-kit` — validated and push-ready, nothing pushed or published without Jim's approval.

**Architecture:** Monorepo. Root `.claude-plugin/marketplace.json` catalogs three plugins referenced by relative `./plugins/<name>` sources. `voice-superpowers` and `decision-superpowers` bundle copied-and-scrubbed skills + slash commands. `spain-ai-kit` bundles no code — its `plugin.json` declares four `mcpServers` run via `npx` against already-published `@spain-ai-kit/*` npm packages.

**Tech Stack:** Markdown skills/commands, JSON manifests, `claude plugin validate` for testing, git.

## Global Constraints

- Marketplace `name`: `solo-super` (kebab-case; NOT a reserved name). Verbatim.
- Branding — SS-branded + credit Jim. Every `owner`/`author` object: `{ "name": "Solopreneur Superpowers", "email": "hello@jimchristian.net" }`. Verbatim.
- `homepage` on every plugin: `https://solopreneursuperpowers.com`. Verbatim.
- README credit line (every README): `Built by Jim Christian · [Solopreneur Superpowers](https://solopreneursuperpowers.com)`. Verbatim.
- LICENSE: MIT, `Copyright (c) 2026 Jim Christian / Solopreneur Superpowers`.
- Plugin versions: `voice-superpowers` `1.0.0`, `decision-superpowers` `1.0.0`, `spain-ai-kit` `0.1.0`.
- Plugin `name` values (kebab-case, public): `voice-superpowers`, `decision-superpowers`, `spain-ai-kit`.
- White-label scrub — remove ALL personal coupling from every copied file. Forbidden substrings (case-insensitive): `cerebro`, `~/Sync`, `/Users/jameschristian`, `.claude/`, `Notion`, `Obsidian`/`vault`, `Signal Over Noise`/`SoN`, `daily note`, `claude-mem`, any Jim-personal project name. "Jim" appears ONLY in the intentional credit line, nowhere else in body copy.
- Repo lives at `~/Dev/solo-super-marketplace` (already created; contains `docs/` and `brand/`).
- NO `git push`, NO `npm publish`, NO GitHub repo creation in this plan. Local commits only. Push happens later with explicit approval.
- Source of truth for skills: `~/.claude/skills/<name>/SKILL.md`. For commands: `~/.claude/commands/<name>.md`. All 7 skills are single `SKILL.md` files (no subdirs).

---

## File Structure

```
~/Dev/solo-super-marketplace/
├── .claude-plugin/marketplace.json      # Task 5: catalog of 3 plugins
├── README.md                            # Task 5: marketplace landing + install
├── LICENSE                              # Task 1: MIT
├── .gitignore                           # Task 1
├── brand/                               # (exists) avatar PNGs + sources
├── docs/superpowers/{specs,plans}/      # (exists) this plan + spec
└── plugins/
    ├── voice-superpowers/               # Task 2
    │   ├── .claude-plugin/plugin.json
    │   ├── README.md
    │   ├── skills/{writing-quality,voice-analyzer,voice-editor,voice-refresh,draft-message}/SKILL.md
    │   └── commands/{voice-analyzer,voice-editor,voice-refresh,draft-message}.md
    ├── decision-superpowers/            # Task 3
    │   ├── .claude-plugin/plugin.json
    │   ├── README.md
    │   ├── skills/{wisdom,think-first}/SKILL.md
    │   └── commands/{wisdom-clarify,wisdom-cognitive-bias-scan,wisdom-ground,wisdom-mindful-pause,
    │                 wisdom-stoic-dichotomy,wisdom-stoic-memento-mori,wisdom-stoic-premeditation,
    │                 wisdom-strategic-five-rings,wisdom-strategic-timing}.md
    └── spain-ai-kit/                     # Task 4
        ├── .claude-plugin/plugin.json    # mcpServers via npx (no code)
        └── README.md
```

---

### Task 1: Repo skeleton + git init

**Files:**
- Create: `~/Dev/solo-super-marketplace/LICENSE`
- Create: `~/Dev/solo-super-marketplace/.gitignore`
- Create: `~/Dev/solo-super-marketplace/plugins/.gitkeep`

- [ ] **Step 1: Create dirs**
```bash
cd ~/Dev/solo-super-marketplace
mkdir -p .claude-plugin plugins
touch plugins/.gitkeep
```

- [ ] **Step 2: Write LICENSE** — standard MIT text, first lines:
```
MIT License

Copyright (c) 2026 Jim Christian / Solopreneur Superpowers
```
(full MIT body below the copyright line)

- [ ] **Step 3: Write .gitignore**
```
.DS_Store
node_modules/
*.log
```

- [ ] **Step 4: git init + first commit**
```bash
cd ~/Dev/solo-super-marketplace
git init -b main
git add LICENSE .gitignore plugins/.gitkeep docs/ brand/
git commit -m "chore: scaffold marketplace repo skeleton"
```
Expected: commit succeeds on branch `main`.

---

### Task 2: `voice-superpowers` plugin

**Files:**
- Create: `plugins/voice-superpowers/.claude-plugin/plugin.json`
- Create: `plugins/voice-superpowers/README.md`
- Copy+scrub: 5 skills → `plugins/voice-superpowers/skills/<name>/SKILL.md`
- Copy+scrub: 4 commands → `plugins/voice-superpowers/commands/<name>.md`

**Interfaces:**
- Produces: marketplace entry `voice-superpowers` at `./plugins/voice-superpowers` (consumed by Task 5).

- [ ] **Step 1: Copy skill + command sources**
```bash
cd ~/Dev/solo-super-marketplace
P=plugins/voice-superpowers
mkdir -p $P/.claude-plugin $P/skills $P/commands
for s in writing-quality voice-analyzer voice-editor voice-refresh draft-message; do
  mkdir -p "$P/skills/$s"; cp ~/.claude/skills/$s/SKILL.md "$P/skills/$s/SKILL.md"
done
for c in voice-analyzer voice-editor voice-refresh draft-message; do
  cp ~/.claude/commands/$c.md "$P/commands/$c.md"
done
```

- [ ] **Step 2: White-label scrub — find coupling**
```bash
grep -rinE "cerebro|~/Sync|/Users/jameschristian|\.claude/|notion|obsidian|vault|signal over noise|\bSoN\b|daily note|claude-mem" plugins/voice-superpowers
```
Expected: a list of hit lines. For EACH hit, edit the file: delete vault/Notion-wiring lines outright; rewrite personal examples into neutral user context (e.g. "your VOICE.md", "your writing samples"); keep the skill's method intact. Re-run the grep until it returns **zero** hits (the only allowed "Jim" is none — this plugin's body must not name Jim).

- [ ] **Step 3: Write `plugin.json`**
```json
{
  "name": "voice-superpowers",
  "description": "Write in your own voice and kill AI slop: build a portable voice profile, edit any draft to match it, and audit for AI tells before you publish.",
  "version": "1.0.0",
  "author": { "name": "Solopreneur Superpowers", "email": "hello@jimchristian.net" },
  "homepage": "https://solopreneursuperpowers.com",
  "license": "MIT",
  "keywords": ["writing", "voice", "anti-slop", "editing", "content"]
}
```

- [ ] **Step 4: Write `README.md`** — H1 `# voice-superpowers`, one-paragraph pitch, "Skills" list (writing-quality, voice-analyzer, voice-editor, voice-refresh, draft-message) each with one line, "Install" block:
```
/plugin marketplace add solo-super/marketplace
/plugin install voice-superpowers@solo-super
```
Footer credit line (verbatim from Global Constraints).

- [ ] **Step 5: Validate**
```bash
claude plugin validate ~/Dev/solo-super-marketplace/plugins/voice-superpowers
```
Expected: no errors (frontmatter of all 5 skills + 4 commands parses; plugin.json valid).

- [ ] **Step 6: Commit**
```bash
git add plugins/voice-superpowers
git commit -m "feat: add voice-superpowers plugin (white-labelled)"
```

---

### Task 3: `decision-superpowers` plugin

**Files:**
- Create: `plugins/decision-superpowers/.claude-plugin/plugin.json`
- Create: `plugins/decision-superpowers/README.md`
- Copy+scrub: 2 skills → `skills/{wisdom,think-first}/SKILL.md`
- Copy+scrub: 9 commands → `commands/wisdom-*.md`

**Interfaces:**
- Produces: marketplace entry `decision-superpowers` at `./plugins/decision-superpowers` (consumed by Task 5).

- [ ] **Step 1: Copy sources**
```bash
cd ~/Dev/solo-super-marketplace
P=plugins/decision-superpowers
mkdir -p $P/.claude-plugin $P/skills $P/commands
for s in wisdom think-first; do
  mkdir -p "$P/skills/$s"; cp ~/.claude/skills/$s/SKILL.md "$P/skills/$s/SKILL.md"
done
for c in wisdom-clarify wisdom-cognitive-bias-scan wisdom-ground wisdom-mindful-pause \
         wisdom-stoic-dichotomy wisdom-stoic-memento-mori wisdom-stoic-premeditation \
         wisdom-strategic-five-rings wisdom-strategic-timing; do
  cp ~/.claude/commands/$c.md "$P/commands/$c.md"
done
```

- [ ] **Step 2: White-label scrub** — same procedure as Task 2 Step 2, on `plugins/decision-superpowers`. Re-run grep to zero hits.
```bash
grep -rinE "cerebro|~/Sync|/Users/jameschristian|\.claude/|notion|obsidian|vault|signal over noise|\bSoN\b|daily note|claude-mem" plugins/decision-superpowers
```

- [ ] **Step 3: Write `plugin.json`**
```json
{
  "name": "decision-superpowers",
  "description": "Think clearly under pressure: Stoic, strategic (Musashi), and cognitive-science frameworks plus a mental-models gate to pressure-test big decisions before you commit.",
  "version": "1.0.0",
  "author": { "name": "Solopreneur Superpowers", "email": "hello@jimchristian.net" },
  "homepage": "https://solopreneursuperpowers.com",
  "license": "MIT",
  "keywords": ["decision-making", "stoicism", "strategy", "mental-models", "productivity"]
}
```

- [ ] **Step 4: Write `README.md`** — H1 `# decision-superpowers`, pitch, "Skills" (wisdom, think-first) + "Commands" (list the 9 `wisdom-*` with one line each), Install block (`decision-superpowers@solo-super`), credit footer.

- [ ] **Step 5: Validate**
```bash
claude plugin validate ~/Dev/solo-super-marketplace/plugins/decision-superpowers
```
Expected: no errors.

- [ ] **Step 6: Commit**
```bash
git add plugins/decision-superpowers
git commit -m "feat: add decision-superpowers plugin (white-labelled)"
```

---

### Task 4: `spain-ai-kit` plugin (MCP servers)

**Files:**
- Create: `plugins/spain-ai-kit/.claude-plugin/plugin.json`
- Create: `plugins/spain-ai-kit/README.md`

**Interfaces:**
- Produces: marketplace entry `spain-ai-kit` at `./plugins/spain-ai-kit` (consumed by Task 5).
- Consumes: published npm packages `@spain-ai-kit/{boe,ine,catastro,aemet}-mcp-server`.

- [ ] **Step 1: Create dir + plugin.json**
```bash
cd ~/Dev/solo-super-marketplace
mkdir -p plugins/spain-ai-kit/.claude-plugin
```
```json
{
  "name": "spain-ai-kit",
  "description": "Spain's open government data in your AI assistant: national + regional law (BOE), statistics (INE), land registry (Catastro), and weather/UV/fire/beach forecasts (AEMET).",
  "version": "0.1.0",
  "author": { "name": "Solopreneur Superpowers", "email": "hello@jimchristian.net" },
  "homepage": "https://solopreneursuperpowers.com",
  "repository": "https://github.com/aplaceforallmystuff/spain-ai-kit",
  "license": "MIT",
  "keywords": ["spain", "mcp", "open-data", "boe", "ine", "catastro", "aemet"],
  "mcpServers": {
    "spain-boe":      { "command": "npx", "args": ["-y", "@spain-ai-kit/boe-mcp-server"] },
    "spain-ine":      { "command": "npx", "args": ["-y", "@spain-ai-kit/ine-mcp-server"] },
    "spain-catastro": { "command": "npx", "args": ["-y", "@spain-ai-kit/catastro-mcp-server"] },
    "spain-aemet":    { "command": "npx", "args": ["-y", "@spain-ai-kit/aemet-mcp-server"],
                        "env": { "AEMET_API_KEY": "${AEMET_API_KEY}" } }
  }
}
```

- [ ] **Step 2: Write `README.md`** — H1 `# spain-ai-kit`, one-paragraph pitch, a table of the 4 servers (name · what it does · auth), an **"AEMET API key"** section stating: BOE/INE/Catastro need no key; AEMET needs a free key — sign up at `https://opendata.aemet.es/centrodedescargas/altaUsuario`, then set it before launching Claude Code:
```bash
export AEMET_API_KEY="your-key-here"
```
Note the plugin reads `AEMET_API_KEY` from the environment; without it the other three servers still work. Attribution line: "Inspired by estonia-ai-kit by Stefano Amorelli." Credit footer.

- [ ] **Step 3: Validate**
```bash
claude plugin validate ~/Dev/solo-super-marketplace/plugins/spain-ai-kit
```
Expected: no errors (plugin.json + mcpServers valid).

- [ ] **Step 4: Commit**
```bash
git add plugins/spain-ai-kit
git commit -m "feat: add spain-ai-kit plugin (MCP servers via npx)"
```

---

### Task 5: Marketplace catalog + top-level README + full validation

**Files:**
- Create: `.claude-plugin/marketplace.json`
- Create: `README.md`

- [ ] **Step 1: Write `marketplace.json`**
```json
{
  "$schema": "https://anthropic.com/claude-code/marketplace.schema.json",
  "name": "solo-super",
  "description": "Practical Claude Code superpowers for solopreneurs — write in your own voice, decide with clear frameworks, and tap Spain's open government data.",
  "owner": { "name": "Solopreneur Superpowers", "email": "hello@jimchristian.net" },
  "plugins": [
    { "name": "voice-superpowers",    "source": "./plugins/voice-superpowers",    "description": "Write in your own voice and kill AI slop.", "version": "1.0.0", "category": "writing",      "author": { "name": "Solopreneur Superpowers" } },
    { "name": "decision-superpowers", "source": "./plugins/decision-superpowers", "description": "Think clearly under pressure with proven frameworks.", "version": "1.0.0", "category": "productivity", "author": { "name": "Solopreneur Superpowers" } },
    { "name": "spain-ai-kit",         "source": "./plugins/spain-ai-kit",         "description": "Spain's open government data (BOE, INE, Catastro, AEMET) in your AI assistant.", "version": "0.1.0", "category": "data",     "author": { "name": "Solopreneur Superpowers" } }
  ]
}
```

- [ ] **Step 2: Write top-level `README.md`** — H1 `# Solopreneur Superpowers — Claude Code Marketplace`, one-paragraph what-it-is, **Quick start**:
```
/plugin marketplace add solo-super/marketplace
/plugin install voice-superpowers@solo-super
```
A table of the 3 plugins (name · what · install command). An "AEMET key" one-liner pointing to the spain-ai-kit README. Credit footer (verbatim).

- [ ] **Step 3: Validate the whole marketplace**
```bash
claude plugin validate ~/Dev/solo-super-marketplace
```
Expected: no errors; no "Duplicate plugin name"; no source-path errors. (A "No marketplace description" warning must NOT appear — description is set.)

- [ ] **Step 4: Local smoke test (no network needed for relative sources)**
```bash
claude plugin marketplace add ~/Dev/solo-super-marketplace
claude plugin marketplace list | grep solo-super
```
Expected: `solo-super` appears. Then remove to leave a clean state:
```bash
claude plugin marketplace remove solo-super
```

- [ ] **Step 5: Final scrub gate (secrets + coupling, whole repo)**
```bash
cd ~/Dev/solo-super-marketplace
grep -rinE "tsk-|sk-|ghp_|gho_|AKIA|BEGIN .*PRIVATE KEY|api[_-]?key\s*[:=]\s*['\"]?[A-Za-z0-9]{16,}" plugins README.md || echo "NO SECRETS"
grep -rinE "cerebro|~/Sync|/Users/jameschristian|notion|obsidian|signal over noise|\bSoN\b|daily note" plugins README.md || echo "NO COUPLING"
```
Expected: `NO SECRETS` and `NO COUPLING`.

- [ ] **Step 6: Commit**
```bash
git add .claude-plugin/marketplace.json README.md
git commit -m "feat: add marketplace catalog and landing README"
```

- [ ] **Step 7: Hand off** — report repo path, `git log --oneline`, validation output. STOP. Do not create the GitHub repo, push, or publish. Present the push/create-repo steps for Jim's explicit approval.

---

## Self-Review

**Spec coverage:** §3 architecture → Tasks 1,5. §4a voice → Task 2. §4b decision → Task 3. §4c spain-ai-kit (npx mcpServers, AEMET key note) → Task 4. §5 white-label checklist → Tasks 2/3 Step 2 + Task 5 Step 5. §6 validation → per-task validate + Task 5. Branding/email/homepage → Global Constraints, applied every task. AEMET "instructions not bundled key" (Jim's update) → Task 4 Step 2. No-push/no-publish → Global Constraints + Task 5 Step 7. All covered.

**Placeholder scan:** No TBD/TODO. Scrub procedure is a concrete grep-to-zero loop, not "handle appropriately." READMEs specify exact sections. plugin.json/marketplace.json are complete literals.

**Type/name consistency:** Plugin `name` values and `source` paths match between each plugin.json (Tasks 2-4) and marketplace.json (Task 5). Versions consistent (voice/decision 1.0.0, spain 0.1.0). Email/author/homepage identical everywhere.

**Deferred (not in this plan):** vet-superpowers, claude-code-superpowers, creation-guard, sanitize-for-publish, org profile/policies, website page — separate future work.
