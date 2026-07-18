---
name: draft-message
description: Generate 2-3 draft versions of communications for user selection. Per Arman Hezarkhani's "recognition over recall" pattern - react to drafts rather than composing from scratch.
use_when: User needs to write an email, LinkedIn message, client response, Slack message, or any communication where multiple approaches are valid.
user-invocable: true
tools: Read, Write, AskUserQuestion, mcp__local-llm__local_draft, Skill
---

# Draft Message Skill

Generate multiple draft versions of a communication for user selection. The pattern: recognition over recall.

---

## Philosophy

Per Arman Hezarkhani's draft-based workflow:
- **Recognition > Recall** - It's easier to choose from options than compose from blank page
- **Multiple perspectives** - Different approaches surface different trade-offs
- **Decision capture** - Log why user chose X over Y for future patterns

## When to Use

- Email responses requiring tone consideration
- LinkedIn messages (connection, outreach, response)
- Client communications
- Slack/Discord messages where wording matters
- Any communication with multiple valid approaches

---

## Workflow

### Step 1: Gather Context

Collect:
1. **Communication type** - Email, LinkedIn, Slack, etc.
2. **Recipient context** - Who are they? Relationship status?
3. **Goal** - What outcome do you want?
4. **Tone constraints** - Formal, casual, professional, friendly?
5. **Background** - Any relevant history, attachments, prior messages?

### Step 2: Generate 3 Drafts

Create drafts with distinct approaches:

| Draft | Approach | Style |
|-------|----------|-------|
| A | Direct | Get to the point, minimal preamble |
| B | Warm | Relationship-focused, conversational |
| C | Strategic | Frames the ask carefully, manages expectations |

**Use local LLM for initial generation:**
```
mcp__local-llm__local_draft
task: [communication type]
context: [gathered context]
format: [email/message format]
tone: [specified tone]
```

**Generate 3 variants with different prompts:**
- Draft A: "Write a direct, concise version..."
- Draft B: "Write a warm, relationship-focused version..."
- Draft C: "Write a strategic, carefully framed version..."

### Step 3: Present Options

Display all three drafts with labels:

```markdown
## Draft Options

### Option A: Direct
[Draft A content]

**Best for:** Quick response, clear relationship, simple request

---

### Option B: Warm
[Draft B content]

**Best for:** New relationship, delicate topic, maintaining rapport

---

### Option C: Strategic
[Draft C content]

**Best for:** Important ask, negotiation, managing expectations

---

Which works best? (A/B/C/edit/combine)
```

### Step 4: User Selection

Use AskUserQuestion to capture choice:

```yaml
questions:
  - question: "Which draft captures what you want to say?"
    header: "Draft"
    options:
      - label: "A: Direct"
        description: "Concise, to the point"
      - label: "B: Warm"
        description: "Relationship-focused, friendly"
      - label: "C: Strategic"
        description: "Carefully framed"
      - label: "Combine/Edit"
        description: "I'll mix elements or modify"
```

### Step 5: Refine Selected Draft

Apply voice profile if available:
```
Skill(voice-editor) [selected draft] [platform]
```

Platform-specific adjustments:
- **Email**: Check length, greeting, sign-off
- **LinkedIn**: Keep under 300 chars for connection requests
- **Slack**: More casual, emoji-acceptable if appropriate

### Step 6: Record Decision (optional)

Optionally record the choice wherever you keep your notes:

```markdown
### Message to [Recipient]
**Type:** [Email/LinkedIn/etc]
**Draft chosen:** [A/B/C]
**Rationale:** [User's reason, or inferred from choice]
**Outcome:** [Track later if important]
```

---

## Decision Patterns

Track patterns for future drafts:

| Recipient Type | Typical Choice | Learned Preference |
|----------------|----------------|-------------------|
| New client inquiry | B (Warm) | Relationship first |
| Existing client update | A (Direct) | They value brevity |
| Partnership outreach | C (Strategic) | Careful framing |
| Colleague request | A (Direct) | Internal = efficient |

---

## Examples

### Email Response

**Input:**
```
/draft-message
Email to potential client who requested info about consulting services
Goal: Move to discovery call
Context: They found me via LinkedIn, mentioned AI implementation challenges
```

**Output:**
```
### Option A: Direct
Hi [Name],

Thanks for reaching out. Your AI implementation challenges sound like a good fit for what I do.

Let's set up a 30-minute discovery call this week. Does Thursday 3pm CET work?

Best,
Jim

**Best for:** Busy executives, clear next step

---

### Option B: Warm
Hi [Name],

Great to hear from you! I saw your message about the AI implementation challenges you're facing – sounds like you're at an interesting inflection point.

I'd love to learn more about what you're working through. Would a discovery call work? I'm thinking 30 minutes to understand your situation and see if there's a fit.

[Available times] or let me know what works for you.

Looking forward to it,
Jim

**Best for:** Building rapport, new relationship

---

### Option C: Strategic
Hi [Name],

Thank you for reaching out. AI implementation challenges are where I spend most of my consulting time – it's common to find that the technology is the easy part.

Before diving in, I'd like to understand your specific situation. A 30-minute discovery call would help me assess whether my approach aligns with what you need. No commitment – just a conversation.

Would any of these times work? [Options]

Best regards,
Jim

**Best for:** Positioning expertise, managing expectations
```

---

## Constraints

- NEVER send without user confirmation
- Apply slop detection before presenting drafts
- Preserve Jim's voice - direct, no corporate-speak
- For important client communications, default to careful review
- Log decisions for pattern learning

---

## Integration

**With voice-editor:**
Run `Skill(voice-editor) [draft] [platform]` for final polish.

**With writing-quality:**
Run `Skill(writing-quality)` on the chosen draft to catch AI tells before you send it.
