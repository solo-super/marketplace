---
description: Edit content to match your voice profile using 6-pass workflow
argument-hint: "[content to edit] [optional: profile name or path to VOICE.md]"
allowed-tools: Skill(voice-editor), Skill(writing-quality), Read, Write, Glob
---

Invoke the voice-editor skill to transform this content to match the voice profile.

$ARGUMENTS

## Profile Selection

**Single source of truth:** one `VOICE.md` profile (create it with `/voice-analyzer`).

**Surface hint** (optional first argument — informs which sections of VOICE.md the editor leans on, not which file to load):
- `newsletter` — email newsletter issues
- `blog` — long-form blog or essay posts
- `linkedin` — LinkedIn long-form
- `consulting` — client-facing deliverables
- `casual` or `community` — informal/social posts

All surfaces use the same `VOICE.md`; the hint only changes emphasis (e.g., consulting leans on the substitution table; casual leans on rhythm and warmth).

**Explicit path** (if argument looks like a file path):
- Use the specified VOICE.md file

**No profile specified** — check these locations in order:
1. `./.claude/VOICE.md` (project-specific)
2. `~/.claude/voice/VOICE.md` (user-wide)

If no voice profile exists anywhere, suggest running `/voice-analyzer` first.

## Usage Examples

```
/voice-editor newsletter [paste content]
/voice-editor linkedin [paste content]
/voice-editor consulting [paste content]
/voice-editor casual [paste content]
/voice-editor [paste content]  ← uses unified VOICE.md
```

## Workflow

Apply the 6-pass editing workflow and provide:
1. Fully edited content
2. Edit summary with change percentage
3. List of slop removed
4. Voice elements added
5. VOICE.md update suggestions
