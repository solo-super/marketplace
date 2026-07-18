# voice-superpowers

**Write in your own voice — and stop sounding like everyone else.**

A suite of skills for authentic, AI-assisted writing: build a portable voice profile from your own samples, edit any draft to match it, keep the profile fresh, and audit for AI slop before you publish. Based on the guide *"Stop Sounding Like Everyone Else: The AI Voice Authenticity Guide."*

## Install

```
/plugin marketplace add solo-super/marketplace
/plugin install voice-superpowers@solo-super
```

## Skills

| Skill | What it does |
|-------|--------------|
| `voice-analyzer` | Analyze 3–5 of your writing samples and generate a portable `VOICE.md` profile. |
| `voice-editor` | Edit AI-generated or draft content to match your `VOICE.md` using a 6-pass workflow. |
| `voice-refresh` | Keep `VOICE.md` current — monthly check, quarterly overhaul, or diagnose why something feels off. |
| `writing-quality` | Audit any draft for AI tells, weak craft, and readability, then fix them. |
| `draft-message` | Generate 2–3 versions of a message so you choose from good options instead of composing from scratch. |

## Commands

`/voice-analyzer`, `/voice-editor`, `/voice-refresh`, `/draft-message` — explicit entry points for the skills above.

## Typical workflow

1. `/voice-analyzer` on a few samples → creates your `VOICE.md`.
2. Write (or let AI draft), then `/voice-editor` to match your voice.
3. `/writing-quality` for a final anti-slop pass before publishing.
4. `/voice-refresh` monthly to keep the profile sharp.

---

Built by Jim Christian · [Solopreneur Superpowers](https://solopreneursuperpowers.com)
