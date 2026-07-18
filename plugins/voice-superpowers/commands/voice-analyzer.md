---
description: Analyze writing samples and create a portable voice profile (VOICE.md)
argument-hint: "[paste samples or provide file paths]"
allowed-tools: Skill(voice-analyzer), Read, Write, Glob
---

Invoke the voice-analyzer skill to analyze writing samples and create a voice profile.

$ARGUMENTS

If file paths are provided, read each file first. If samples are pasted directly, analyze them as provided.

Output a complete VOICE.md file that captures:
- Voice characteristics across all dimensions
- A personalized forbidden phrases list
- Validation prompts for testing
- Maintenance schedule guidance
