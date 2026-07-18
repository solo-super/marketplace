---
name: writing-quality
description: Unified writing quality skill covering AI slop detection, writing craft, reading level, and grammar credibility. Merges the-antislop + craft-rules + reading level enforcement into a single audit-and-fix workflow. Use when reviewing any draft for quality before publishing — checks for AI tells, structural craft, sentence mechanics, reader psychology, and accessibility. Trigger on "check writing quality", "audit this draft", "review for slop", "improve this writing", "make this tighter", or any request to detect/fix writing problems.
use_when: User wants to audit or fix draft quality — AI pattern detection, structural craft, sentence mechanics, reading level, grammar credibility. Covers everything except voice alignment (use voice-editor for that).
user-invocable: true
tools: [Read, Edit, Write]
---

# Writing Quality

Unified writing quality audit and fix. Combines AI slop detection, evidence-based craft rules, reading level enforcement, and grammar credibility into one skill with one checklist and one scoring system.

**What this covers:** Everything about writing quality that isn't author-specific voice.
**What this doesn't cover:** Voice alignment — that's `voice-editor` with VOICE.md.

**Workflow:**
```
[Draft] -> writing-quality -> voice-editor -> [Final]
            |                    |
      Fix quality issues    Match author voice
```

---

## The 30-Second Test

**The Horoscope Test:**

> "Could anyone have written this, for anyone?"

If yes, it's slop. Like a horoscope — technically applicable to everyone, resonant with no one.

**What fails:**
- Vague claims without specific examples
- Advice that applies universally without context
- Content missing the author's distinct perspective
- Writing that could have any byline

**What passes:**
- Specific tools, dates, outcomes mentioned
- Personal observations grounded in experience
- Opinions that not everyone would agree with
- Details only this author would know

---

## Part 1: Slop Detection

### Tier 1: Almost Always AI (Remove Immediately)

These phrases are so strongly associated with AI that their presence alone suggests unedited output.

| Pattern | Example | Fix |
|---------|---------|-----|
| Delve | "Let's delve into..." | Remove or replace with direct statement |
| Game-changer | "This game-changing approach..." | Describe the actual impact |
| Revolutionary | "A revolutionary new method..." | State what it actually does |
| Unlock potential | "Unlock your potential..." | Remove entirely |
| Leverage (as verb) | "Leverage these insights..." | "Use" |
| It's worth noting | "It's worth noting that..." | Just state the thing |
| Significance preface | "Here's the part I keep coming back to..." / "And this part's worth sitting with..." / "Here's the thing that should keep everyone honest..." | Cut it — state the point and let it land |
| Moreover/Furthermore | "Moreover, this approach..." | Remove or use "Also" |
| Today's digital landscape | "In today's digital landscape..." | Remove |
| Cutting-edge | "Cutting-edge solutions..." | Remove |
| Pivotal moment | "Marking a pivotal moment in..." | State what happened |
| Tapestry (abstract) | "A rich tapestry of influences..." | Remove or be specific |
| Intricate/intricacies | "The intricacies of..." | "Details of" or remove |
| Showcase (as verb) | "Showcasing their commitment..." | "Shows" or describe what happened |
| Vibrant | "A vibrant community of..." | Remove or use specific detail |
| Interplay | "The interplay between X and Y..." | "How X and Y affect each other" |
| Garner | "Garnering attention from..." | "Got attention from" or be specific |
| Align with | "Aligning with broader trends..." | State the actual relationship |

**Research evidence:**
- Finnish study (56,878 essays): "delve" usage increased 10.45x post-ChatGPT
- Georgia Tech (168.3M articles): "delve" went from 0.31 to 7.9 per 1,000 papers in Q1 2024
- Biomedical study: co-usage of "delve," "realm," "underscore" increased up to 85x in 2023-2024

### Tier 2: Suspicious When Repeated

Problematic when overused or clustered.

| Pattern | Example | Fix |
|---------|---------|-----|
| Here's the thing | Used repeatedly | Keep first, vary subsequent |
| At the end of the day | "At the end of the day..." | Remove |
| The bottom line | "The bottom line is..." | Just state it |
| Let's dive in | "Without further ado, let's dive in" | Remove |
| Comprehensive and thorough | Paired adjectives | Pick one |
| Simple and straightforward | Paired adjectives | Pick one |
| In this post, we'll cover | Template opening | Remove |
| By the end of this article | Promise opener | Remove |

### Tier 3: Watch for Clusters

Fine individually, problematic together.

| Pattern | Example | Fix |
|---------|---------|-----|
| However/But | Every paragraph starts this way | Vary transitions |
| Firstly/Secondly/Thirdly | Enumerated points | Use natural flow |
| Moving forward | "Moving forward, we'll..." | Remove |
| Robust/Seamless/Scalable | Corporate buzzwords | Use specific terms |
| Stakeholder | "Key stakeholders..." | Name them or say "people" |

### Content Patterns

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 1 | **Significance inflation** | "marking a pivotal moment in the evolution of..." | "was established in 1989 to collect statistics" |
| 2 | **Notability name-dropping** | "cited in NYT, BBC, FT, and The Hindu" | "In a 2024 NYT interview, she argued..." |
| 3 | **Superficial -ing analyses** | "symbolizing... reflecting... showcasing..." | Remove or expand with actual sources |
| 4 | **Promotional language** | "nestled within the breathtaking region" | "is a town in the Gonder region" |
| 5 | **Vague attributions** | "Experts believe it plays a crucial role" | "according to a 2019 survey by..." |
| 6 | **Formulaic challenges** | "Despite challenges... continues to thrive" | Specific facts about actual challenges |
| 7 | **Outline-like conclusions** | "Challenges" section ending with optimistic outlook | Remove or replace with actual analysis |

### Language Patterns

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 8 | **Copula avoidance** | "serves as... features... boasts..." | "is... has..." |
| 9 | **Negative parallelisms** | "It's not just X, it's Y" | State the point directly |
| 10 | **Rule of three** | "innovation, inspiration, and insights" | Use natural number of items |
| 11 | **Synonym cycling** | "protagonist... main character... central figure..." | "protagonist" (repeat when clearest) |
| 12 | **False ranges** | "from the Big Bang to dark matter" | List topics directly |
| 13 | **Clinical formality** | "individuals" / "utilize" / "implement" | "people" / "use" / "do" |

### Style Patterns

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 14 | **Em dash overuse** | "institutions--not the people--yet this continues--" | Use commas or periods |
| 15 | **Boldface overuse** | "**OKRs**, **KPIs**, **BMC**" | "OKRs, KPIs, BMC" |
| 16 | **Emoji headers** | "Target / Key Insight / Action Item" | Remove emojis |
| 17 | **Title Case Headings** | "Strategic Negotiations And Partnerships" | "Strategic negotiations and partnerships" |
| 18 | **List addiction** | Everything becomes bullets | Convert to prose where appropriate |
| 19 | **Curly quotes** | Fancy quotes instead of straight | Use straight quotes consistently |
| 20 | **Unnecessary tables** | 3-row table that should be a sentence | Convert to prose |

### Structural Patterns (Critical)

These bypass phrase-based detection but are major tells.

**Staccato Fragment Spam:**
Three or more consecutive short declarative sentences stating facts in parallel structure. AI's version of bullets pretending to be prose.

Before:
> The model is impressive. Complex code ships fast. Documentation writes itself. Problems get solved quickly.

After:
> The model is impressive -- complex code ships in a single session, documentation practically writes itself, and problems that would have taken a weekend now take an afternoon.

**Detection rule:** 3+ consecutive sentences that are all under 10 words, all declarative, following parallel structure, and could be bullet points.

**Sentence Uniformity:**
Every sentence 10-15 words. Short. Punchy. Exhausting. Real writing has rhythm -- mix 5-word sentences for impact with 25-word sentences that explore implications.

**Comparator Sentences:**

Before:
> This isn't theoretical. It's practical.
> This isn't a feature. It's a philosophy.

After:
> Here's how it works in practice:
> [Just state what it is]

AI loves this rhetorical pattern. It sounds punchy but wastes words telling you what something isn't.

**Over-Balanced Sections:**
Every section same length. All paragraphs 3-4 sentences. AI doesn't have opinions, so it gives balanced coverage to everything. Real writing reflects priorities.

### Communication Patterns

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 21 | **Chatbot artifacts** | "I hope this helps! Let me know if..." | Remove entirely |
| 22 | **Cutoff disclaimers** | "While details are limited in available sources..." | Find sources or remove |
| 23 | **Sycophantic tone** | "Great question! You're absolutely right!" | Respond directly |
| 24 | **Flattery sandwiches** | "While traditional methods have merit, modern approaches offer..." | State your actual position |

### Advanced Structural Tells

**Manufactured Personality:**
AI trying to sound human but coming across as performative:

Before:
> Five services. Five tabs. Five headaches. That got old fast.

After:
> I run my newsletter on Kit.com. It's a solid platform, but like most SaaS tools, it means another dashboard, another set of menus to navigate, another context switch.

No manufactured punch. No snark. Just describes the situation.

**Self-Promotional Framing:**
Content positioning author's accomplishments instead of reader's transformation. Appears in three forms:

**1. Opener framing:**
Before: "I shipped 11 MCP servers over the holidays. Here's what I learned."
After: "Most developers using Claude Code aren't aware that [observation about the reader's situation]."

The author's experience is *evidence*, not the story.

**2. Stats-as-credibility (mid-piece bragging):**
Resume metrics dropped into a piece that doesn't need them. The test: does this number help the reader solve their problem, or does it make the author look impressive?

Before: "This is part of a larger open source habit -- 47 repositories on GitHub at last count."
After: [Cut entirely. The piece is about frameworks, not the author's GitHub profile.]

**Detection rule:** Numbers that quantify the author's output without directly supporting the piece's argument. Apply the paragraph test: "Who does this serve -- the author or the reader?"

**3. Soft sales closes (disguised CTAs):**
Lines that read casual but function as "hire me" signals. Test: would you say this to a friend sharing a tool, or only to a prospect?

Before: "If you want someone to apply them with you, that's a different conversation."
After: [Cut. The first is a sales close in a hoodie.]

**Detection rule:** Paragraphs that contrast what's free vs. what costs money, or end with an implicit "my DMs are open."

**Explanatory Header Templates:**
Headers that promise insight but deliver template structure:
- "Why This Actually Works"
- "What This Means For You"
- "The Real Reason..."
- "Here's What's Really Going On"

**Fix:** Replace with descriptive headers that summarize the actual content.

### Filler and Hedging

| # | Pattern | Before | After |
|---|---------|--------|-------|
| 25 | **Filler phrases** | "In order to" / "Due to the fact that" | "To" / "Because" |
| 26 | **Excessive hedging** | "could potentially possibly" | "may" |
| 27 | **Generic conclusions** | "The future looks bright" | Specific plans or facts |

---

## Part 2: Writing Craft

Evidence-based rules from indexed books. Not about grammatical correctness -- about writing that hooks readers, maintains momentum, and lands its points.

### Opening Rules

**Specific Question** (Weiland, Structuring Your Novel):
The hook must create a SPECIFIC question. "What the heck is going on?" does NOT qualify.
- Test: Can you articulate the specific question the opening creates?
- Fix: Add concrete detail that creates curiosity without confusion.

**Change Hook** (Storr, The Science of Storytelling):
Openings must contain change or threat of change. Three techniques: moment of change, threat of change, information gap.
- Test: Does the first paragraph contain disruption of the status quo?
- Fix: Start with what changed, not with background.

**Short First Paragraph** (Kansas City Star Rules via Wilson):
"Use short sentences. Use short first paragraphs. Use vigorous English."
- Test: Is the opening paragraph under 50 words? Under 3 sentences?
- Fix: Cut throat-clearing. Start with the point or the hook.

**Five Elements** (Weiland):
Strong first lines contain: inherent question, character, setting, tone, movement.
- Test: How many elements does your first line hit?
- Fix: Revise to include at least 3 of 5.

**Leads and Kickers** (Handley, Everybody Writes):
Give special love to the first and last sentences. The lede sets tone and beckons onward. The kicker finishes strong.
- Lede test: Does the first line create forward momentum?
- Kicker test: Does the last line land with weight?
- Fix: If the lede clears its throat, cut to the first interesting sentence. If the kicker just stops, add a resonant closing thought.

**Headline Formula** (Handley):
90% clear and concise, 10% creative. Delight humans first, Google second.
- Test: Does the headline tell the reader what they will get?
- Fix: If clever but unclear, add clarity. If clear but dull, add a spark.

### Scene Structure

**Scene/Sequel** (Weiland):
Every scene follows Goal -> Conflict -> Outcome. Every sequel follows Reaction -> Dilemma -> Decision.
- Test: Can you identify all three beats?
- Fix: Missing goal = add what character wants. Missing conflict = add obstacle.

**Because Not And Then** (McKenna via Storr):
Connect scenes with "because" not "and then."
- Test: Read your scene transitions. Are they causal or sequential?
- Fix: Each scene should be a cause triggering curiosity about effects.

**Slow Scene Motion** (Weiland):
Never let characters just stand or sit thinking. Use foreboding context or mundane motion.

### Sentence Craft

**Active Verbs** (Wilson, Write Like Hemingway):
Emphasize nouns, choose active verbs, adjectives few but apt. Keep sentences short by default. Complex sentences ONLY for: speeding action, describing flow, making short sentences stand out.
- Test: Search for "was [verb]ed" patterns.
- Fix: "The ball was thrown by John" -> "John threw the ball"

**Filmic Word Order** (Storr, citing Bergen):
Order words as a camera would discover them. Actor -> Action -> Recipient.
- Test: Does word order follow the action sequence?
- Fix: "Jane gave a kitten to her Dad" beats "Jane gave her Dad a kitten"

**Three Specific Qualities** (Storr):
Describe objects with approximately three specific qualities. NOT "a nice carpet" -- "a dark blue carpet."
- Test: Are abstract adjectives doing the work, or specific details?
- Fix: Replace "terrible" with details that make reader feel terror.

**Rhythm Variation** (Wilson):
Vary sentence length deliberately. Short for emphasis. Long for flow.
- Test: Read aloud. Is the rhythm monotonous or varied?
- Fix: Follow a long sentence with a short punch. Follow staccato with flow.

**Fresh Metaphors** (Storr):
Avoid cliched metaphors -- they literally trigger less brain activity. Fresh metaphors engage readers neurologically.
- Test: Search for common metaphors: "tip of the iceberg," "food for thought"
- Fix: Create fresh comparisons or state things directly.

**Analogies as Clarity** (Handley):
Use analogies to make big concepts human-sized. The best come from everyday, relatable experiences.
- Test: Does the piece explain any abstract concept without an analogy?
- Fix: For each abstract concept, find a concrete everyday parallel.

### Reader Psychology

**Show Not Tell** (Storr):
Abstract adjectives are "thin gruel for the model-building brain." Specific sensory details build neural models.
- Test: Search for: terrible, wonderful, amazing, interesting, beautiful
- Fix: Replace with specific details that create that feeling.

**Curiosity Curve** (Storr, citing Loewenstein):
Maximum curiosity is when readers ALMOST know. Shaped like a lowercase n.
- Test: Too mysterious (no context) or too obvious (no question)?
- Fix: Give enough information that readers can form a guess but not confirm it.

**Theory of Mind** (Storr):
Characters should misread each other's intentions.
- Fix: Add mistaken assumptions. Drama emerges from misreadings.

**Pacing with Detail** (Storr):
Add sensory details in tense moments to stretch time.
- Fix: Pack tense moments with detail. Let calm moments breathe.

### Marketing Story Rules (when applicable)

**Six Elements** (Handley):
A compelling marketing story is: True, Human, Original, Customer-centric, Strategic, Built on solid foundation.
- Test: Does the piece satisfy all six? If it fails "True" or "Customer-centric," it's not ready.

**Publishing Privilege** (Handley):
Publishing is a privilege, not a right. Does every paragraph earn its place?
- Test: Would you feel good about someone spending 5 minutes on this?
- Fix: Cut until the answer is yes.

---

## Part 3: Reading Level

**Target: Grade 8-10.** This catches what grammar and slop checks miss -- correct language that's too formal for the audience.

Reference the canonical substitution table in VOICE.md (28 swaps). Common offenders:

| Consulting Word | Plain Replacement |
|----------------|-------------------|
| methodology | method, approach |
| implementation | setup, rollout |
| systematically | step by step |
| organisations | businesses, teams |
| facilitate | help |
| comprehensive | full, complete |
| utilise/utilize | use |
| individuals | people |

**Sentence rules:**
- Most sentences under 20 words
- None over 35 words
- Maximum one subordinate clause per sentence
- If a sentence needs a second reading, it's too complex
- If you'd simplify it in speech, simplify it in writing

---

## Part 4: Grammar Credibility

Grammar errors undermine credibility. But editing is structure first, grammar second. This check comes LAST. (Handley, Everybody Writes)

**Frankenwords (ban list):** Awkwardly fused words that sound corporate:
incentivize, operationalize, utilize (use "use"), impactful, synergize, onboard (as verb), learnings, deliverables, solutioning, architecting

**Fat Phrase Substitutions (always apply):**

| Fat Phrase | Lean Replacement |
|-----------|-----------------|
| despite the fact that | although |
| in order to | to |
| due to the fact that | because |
| at the present time | now |
| in the event that | if |
| it is important to note that | (delete -- just state the thing) |
| on a daily basis | daily |
| a large number of | many |
| in the near future | soon |
| has the ability to | can |
| prior to | before |
| subsequent to | after |
| in regard to | about |
| for the purpose of | to / for |
| at this point in time | now |
| in light of the fact that | because / since |
| in the opinion that | (cut entirely) |

**Misplaced Modifiers:** A phrase placed in the wrong spot so it modifies the wrong word. Read sentences aloud -- if the modifier is closer to the wrong noun, move it.

**Banned Sentence Openers** (Handley):
- "According to ..."
- "I'm excited to announce that ..."
- "There is a ..."
- "It is ..."
- "In my opinion ..."
- "The purpose of this is ..."

Place the most important words at the beginning of each sentence.

---

## Scoring System

### Slop Score

| Pattern Type | Points |
|-------------|--------|
| Each Tier 1 phrase | +3 |
| Each Tier 2 phrase (repeated) | +2 |
| Tier 3 cluster (3+ in section) | +2 |
| Failed horoscope test | +5 |
| Staccato fragment spam (per instance) | +4 |
| Sentence uniformity detected | +3 |
| Comparator sentences (per instance) | +2 |
| Manufactured personality | +4 |
| Self-promotional framing (opener) | +5 |
| Stats-as-credibility | +4 |
| Soft sales close | +5 |
| Template headers (per instance) | +2 |

**Interpretation:**
- **0-5:** Low risk (minor edits)
- **6-12:** Medium risk (significant editing needed)
- **13+:** High risk (likely unedited AI output)

### Craft Score (/25)

**Opening (Score /6)**
- [ ] Creates SPECIFIC question (not vague mystery)
- [ ] Contains change or threat of change
- [ ] First paragraph is short (<50 words)
- [ ] First line hits 3+ of: question, character, setting, tone, movement
- [ ] Lede creates forward momentum (Handley)
- [ ] Headline is 90% clear, 10% creative (Handley)

**Scene Structure (Score /3)**
- [ ] Every scene has Goal -> Conflict -> Outcome
- [ ] Transitions connected by "because" not "and then"
- [ ] Characters in motion during slow scenes

**Sentence Craft (Score /8)**
- [ ] Active verbs predominate
- [ ] Word order follows action sequence (filmic)
- [ ] Objects described with ~3 specific qualities
- [ ] Sentence length varies deliberately
- [ ] No cliched metaphors
- [ ] No Frankenwords or fat phrases
- [ ] Abstract concepts grounded with everyday analogies
- [ ] Reading level grade 8-10

**Reader Psychology (Score /4)**
- [ ] Abstract adjectives replaced with specific details
- [ ] Curiosity curve managed
- [ ] Characters misread each other's intentions
- [ ] Tense moments packed with sensory detail

**Marketing Content (Score /4, when applicable)**
- [ ] Story is true, human, original, customer-centric, strategic, evidence-based
- [ ] Publishing privilege respected -- every section earns its place
- [ ] Kicker lands with weight
- [ ] Pathological empathy applied

**Total: /25 (or /21 for non-marketing content)**
- 21-25: Strong craft
- 16-20: Solid, minor fixes needed
- 11-15: Significant revision recommended
- 0-10: Structural rewrite needed

---

## Editor Mode (Default)

This skill is an **editor**, not a critic. After detection:

1. **Apply all fixes directly** using the Edit tool
2. **Report changes made** with before/after examples
3. **Save the cleaned file** in place

**Fix priority:**
1. Remove all Tier 1 phrases
2. Fix staccato fragments (combine with commas, em-dashes, conjunctions)
3. Fix comparator sentences (just state what it is)
4. Apply fat phrase substitutions
5. Replace Frankenwords
6. Apply reading level substitutions from VOICE.md
7. Break sentences over 35 words
8. Fix passive voice clusters
9. Vary sentence lengths where uniformity detected
10. Strengthen opening if weak

To audit without editing, explicitly request "audit only."

---

## Output Format

```markdown
## Writing Quality Report

**Horoscope Test:** [PASS/FAIL] - [reason]
**Slop Score:** [X] -> [Y] - [Risk Level]
**Craft Score:** [X]/25 - [Level]
**Reading Level:** [PASS/FAIL]

### Fixes Applied

| Location | Category | Before | After |
|----------|----------|--------|-------|
| Line 3 | Tier 1 slop | "Let's delve into the details" | "Here are the details" |
| Line 15 | Fat phrase | "in order to achieve" | "to achieve" |
| Line 22 | Reading level | "implementation methodology" | "setup method" |

### Craft Assessment

**Opening:** [X]/6 - [notes]
**Structure:** [X]/3 - [notes]
**Sentence Craft:** [X]/8 - [notes]
**Reader Psychology:** [X]/4 - [notes]
**Marketing (if applicable):** [X]/4 - [notes]

### Remaining Considerations
- [Any issues requiring human judgment]
```

---

## Pattern Refresh Protocol

Slop patterns go stale as AI models evolve. Before scanning, check `last-refreshed` in frontmatter. If >30 days old, refresh first.

**Refresh workflow:**

1. **Preferred: Antigravity CLI** (saves Claude tokens; replaced the gemini CLI 2026-06-19):
```bash
agy -p "Fetch these two pages and extract ALL AI writing patterns, phrases, and detection heuristics listed on each. Return as a structured list with pattern name, example, and which page it came from. Pages: https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing and https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup" > /tmp/antislop-refresh.txt
```

2. **Fallback: Wikipedia API via curl:**
```bash
curl -s "https://en.wikipedia.org/w/api.php?action=parse&page=Wikipedia:Signs_of_AI_writing&prop=wikitext&format=json" | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(data['parse']['wikitext']['*'][:30000])
" > /tmp/antislop-signs.txt
```

3. Read the output and diff against patterns already in this skill
4. Classify new patterns into Tier 1/2/3, add with example and fix
5. Update `last-refreshed` date in frontmatter

---

## Sources

| Book | Author | Key Contributions |
|------|--------|-------------------|
| Structuring Your Novel | K.M. Weiland | Scene/Sequel, Hook mechanics, Opening elements |
| The Science of Storytelling | Will Storr | Neuroscience of curiosity, Change hooks, Theory of mind |
| Write Like Hemingway | R. Andrew Wilson | Sentence craft, Rhythm, Iceberg theory |
| Everybody Writes | Ann Handley | Leads/Kickers, Headlines, Six Elements, Publishing privilege, Pathological empathy, Grammar credibility, Frankenwords, Fat phrases, Analogies |
| Wikipedia: Signs of AI writing | Various | Tier 1/2/3 phrase patterns, content patterns |

## References

- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- [WikiProject AI Cleanup](https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup)
- Finnish study on "delve" usage (56,878 essays)
- Georgia Tech analysis (168.3M articles)

---

## Core Principle

**AI slop isn't about individual words -- it's about patterns.**

One "moreover" doesn't make content AI-generated. But "moreover" + "it's worth noting" + "delve into" + uniform sentences + emoji headers = obvious slop.

And clean slop-free content can still have weak structure, monotonous rhythm, or consulting-level vocabulary. Quality is the full stack: no AI tells AND strong craft AND accessible language.

The goal is writing that sounds like a specific human with specific opinions, not a very polite committee trying not to offend anyone.
