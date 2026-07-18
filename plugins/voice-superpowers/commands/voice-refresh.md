---
description: Update and maintain your VOICE.md style guide (monthly/quarterly/diagnostic)
argument-hint: "[monthly | quarterly <samples> | diagnose <problem-content>]"
allowed-tools: Skill(voice-refresh), Skill(voice-analyzer), Read, Write, Glob
---

Invoke the voice-refresh skill to maintain your voice profile.

$ARGUMENTS

**Modes:**
- `monthly` - Quick 15-min check of recent work
- `quarterly [samples]` - Full 1-hour overhaul with new samples
- `diagnose [content]` - Figure out why content feels off

Look for VOICE.md in:
1. `./.claude/VOICE.md` (project-specific)
2. `~/.claude/voice/VOICE.md` (user-wide)

Output updated VOICE.md with version history and change summary.
