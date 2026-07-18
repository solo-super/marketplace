---
name: voice-refresh
description: Update and maintain your VOICE.md style guide. Use for monthly check-ins, quarterly overhauls, or when your voice has evolved and the guide feels stale.
use_when: User wants to update their voice profile, refresh a stale VOICE.md, do a monthly voice check-in, or run a quarterly voice overhaul.
user-invocable: true
---

<objective>
Keep your voice profile accurate as your writing evolves. This skill implements Step 5 (Maintain and Evolve) from "Stop Sounding Like Everyone Else: The AI Voice Authenticity Guide."

Style guides aren't static. Your voice evolves. When the guide doesn't evolve with you, it becomes a constraint instead of a tool—you start rewriting 60-70% of content instead of the expected 30-40%.
</objective>

<quick_start>
**Monthly check (15 min):**
```
/voice-refresh monthly
```
- Reviews 3 recent pieces
- Checks if they still sound like you
- Suggests minor updates

**Quarterly overhaul (1 hour):**
```
/voice-refresh quarterly [new samples]
```
- Analyzes new writing samples
- Compares to existing VOICE.md
- Identifies evolved patterns
- Generates updated guide

**Problem-driven refresh:**
```
/voice-refresh diagnose [problematic content]
```
- Analyzes why content feels off
- Identifies guide gaps
- Suggests specific fixes
</quick_start>

<warning_signs>
**Your guide needs refreshing when:**

- AI output consistently feels "off" even with the guide
- You're rewriting more than 50% of AI content
- Your natural writing doesn't match the guide anymore
- You've developed new phrases or patterns AI doesn't know
- You're avoiding topics because the guide doesn't handle them
- Voice starts strong but drifts by the end of long pieces
- Readers comment that recent work "doesn't sound like you"
</warning_signs>

<monthly_check_process>
<step number="1" name="Gather Recent Work">
Pull 3 pieces you've written in the last month using the style guide. Ideally:
- One that felt right
- One that required heavy editing
- One you're unsure about
</step>

<step number="2" name="Read Aloud Test">
Read each piece aloud. For each one, note:
- Does it sound like you talking?
- Where do you stumble?
- What phrases feel forced?
- What's missing that you usually include?
</step>

<step number="3" name="Compare to Guide">
Check the content against your VOICE.md:
- Are sentence patterns matching?
- Is formality level consistent?
- Are your characteristic phrases appearing?
- Is the forbidden list being respected?
</step>

<step number="4" name="Minor Updates">
Based on findings, update VOICE.md with:
- New phrases you've started using
- Patterns that have shifted
- Additional forbidden phrases discovered
- Refined descriptions of existing patterns
</step>

<step number="5" name="Test the Updates">
Generate a short paragraph using the updated guide. Does it sound more like you now?
</step>
</monthly_check_process>

<quarterly_overhaul_process>
<step number="1" name="Gather Fresh Samples">
Collect 3-5 new writing samples from the past quarter that feel distinctly "you." These should be:
- Written recently (last 3 months)
- Pieces you're proud of
- Representative of your current voice (not historical)
</step>

<step number="2" name="Re-run Voice Analysis">
Analyze the new samples using the voice-analyzer framework:
- Sentence patterns
- Vocabulary fingerprint
- Rhythm and flow
- Tone markers
- Structural habits
- Opinion expression
</step>

<step number="3" name="Compare Analyses">
Put the new analysis next to your existing VOICE.md:
- What's the same? (Core voice - keep)
- What's different? (Evolution - update)
- What's new? (Growth - add)
- What's missing? (Abandoned patterns - remove)
</step>

<step number="4" name="Identify Evolution Patterns">
Common evolutions to look for:
- **Formality shift:** More casual or more professional over time
- **Confidence growth:** Less hedging, stronger opinions
- **Vocabulary expansion:** New terms, phrases, or references
- **Structural changes:** Different paragraph lengths, list usage
- **Tone maturation:** Evolved humor style, reader relationship
</step>

<step number="5" name="Update the Guide">
Revise VOICE.md with:
- Updated pattern descriptions
- New characteristic phrases
- Revised forbidden list
- Fresh examples from recent work
- Updated testing prompts
</step>

<step number="6" name="Version Control">
Keep track of guide evolution:
```markdown
## Version History
- v1.0 (2024-01): Initial guide
- v1.1 (2024-04): Added [specific updates]
- v2.0 (2024-07): Major refresh - [key changes]
```
</step>
</quarterly_overhaul_process>

<diagnostic_process>
**When content consistently feels wrong:**

<step number="1" name="Collect Problem Content">
Gather 3-5 pieces where the output felt off despite using the guide.
</step>

<step number="2" name="Pattern Analysis">
For each piece, identify:
- What specifically feels wrong?
- Where does voice break down? (Opening? Middle? End?)
- What's present that shouldn't be?
- What's missing that should be there?
</step>

<step number="3" name="Root Cause Identification">
Common causes:

**Guide gaps:**
- Missing patterns that matter to you
- Forbidden list incomplete
- Not enough examples

**Prompting issues:**
- Not referencing guide in prompts
- Vague instructions overriding guide
- Wrong context for the content type

**Context limitations:**
- Long pieces losing voice over time
- Guide doesn't cover this content type
- Topic outside your documented patterns
</step>

<step number="4" name="Targeted Fixes">
Based on root cause:

**For guide gaps:**
- Add missing patterns with examples
- Expand forbidden list
- Add content-type-specific guidance

**For prompting issues:**
- Create prompt templates that reference guide
- Add explicit voice reminders in prompts
- Break long pieces into guided chunks

**For context limitations:**
- Add guidance for new content types
- Include long-form specific instructions
- Expand examples across topics
</step>
</diagnostic_process>

<voice_evolution_patterns>
**Normal evolution (update the guide):**
- Gradual formality shifts
- New vocabulary from current work/interests
- Refined opinions becoming more nuanced
- Humor style maturing
- Sentence rhythm changes

**Situational variation (add context-specific guidance):**
- Different voice for different audiences
- Topic-specific tone adjustments
- Platform-appropriate variations
- Professional vs. personal contexts

**Concerning drift (investigate deeper):**
- Voice becoming more generic over time
- Losing distinctive characteristics
- Sounding more like AI, less like you
- Readers noticing change negatively

**The fix for concerning drift:** Return to authentic writing (without AI) for a few pieces, then re-analyze. Your guide might be training you toward generic rather than capturing your actual voice.
</voice_evolution_patterns>

<output_format>
**For monthly check:**
```markdown
## Monthly Voice Check - [Date]

### Pieces Reviewed
1. [Title] - [Assessment: On voice / Slight drift / Needs work]
2. [Title] - [Assessment]
3. [Title] - [Assessment]

### Findings
- [Key observation 1]
- [Key observation 2]

### Updates Made to VOICE.md
- [Change 1]
- [Change 2]

### Next Month Focus
- [Area to watch]
```

**For quarterly overhaul:**
```markdown
## Quarterly Voice Refresh - [Quarter/Year]

### New Samples Analyzed
- [Sample 1] ([word count])
- [Sample 2] ([word count])
- [Sample 3] ([word count])

### Evolution Detected
| Aspect | Previous | Current | Change Type |
|--------|----------|---------|-------------|
| [Aspect] | [Old pattern] | [New pattern] | [Growth/Shift/Refinement] |

### Major Updates to VOICE.md
1. [Significant change and rationale]
2. [Significant change and rationale]

### Patterns Retired
- [Pattern no longer relevant]

### Patterns Added
- [New pattern discovered]

### Testing Results
- Test prompt 1: [Pass/Needs adjustment]
- Test prompt 2: [Pass/Needs adjustment]

### Version
Updated to v[X.X]
```
</output_format>

<integration_notes>
**Workflow integration:**
```
[Monthly]
  → Quick review of recent work
  → Minor VOICE.md tweaks
  → Update forbidden list as needed

[Quarterly]
  → Fresh sample analysis via voice-analyzer
  → Compare to existing VOICE.md
  → Major guide revision
  → Version increment

[Problem-driven]
  → Collect failing content
  → Diagnose root cause
  → Targeted guide updates
  → Test fixes immediately
```

**Related skills:**
- `voice-analyzer`: Initial guide creation, quarterly re-analysis
- `voice-editor`: Uses guide, surfaces patterns needing updates
- `writing-quality`: Identifies patterns to add to forbidden list
</integration_notes>

<success_criteria>
Refresh is complete when:
- [ ] Recent work has been reviewed against current guide
- [ ] Evolution patterns have been identified
- [ ] VOICE.md has been updated with changes
- [ ] Forbidden list reflects current patterns to avoid
- [ ] Test prompts validate the updated guide
- [ ] Version history has been updated
- [ ] Next review date is scheduled

**Quality check:** AI output using the refreshed guide should require less editing than before the refresh.
</success_criteria>

<core_principle>
Your voice isn't static—it evolves with your experience, your audience, your confidence, and your craft. A style guide that doesn't evolve becomes a cage that traps you in an outdated version of yourself.

The goal isn't to freeze your voice in amber. It's to keep the guide accurate enough that AI assistance amplifies who you are now, not who you were when you first created the guide.

Monthly maintenance prevents drift. Quarterly overhauls capture evolution. Problem-driven refreshes fix specific issues. Together, they keep your voice profile as a living document that grows with you.
</core_principle>
