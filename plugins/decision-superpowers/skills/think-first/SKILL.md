---
name: think-first
description: Enforce mental model application before major decisions. Use when facing architecture choices (monorepo vs multi-repo, database selection, hosting provider), business decisions (pricing, hiring, tool investment), feature prioritization, trade-off analysis, technology comparisons, or any task where the user presents multiple options, competing constraints, or asks "should I...?" / "which is better?". Also trigger when the user describes specific requirements, thresholds, or prohibitions that must survive into implementation. If the user is weighing pros and cons or choosing between approaches, this skill applies.
use_when: User faces a decision with trade-offs, compares options, asks "should I", weighs pros/cons, describes competing constraints, needs to preserve specific requirements through implementation, OR is about to act on an AI/model/analytics recommendation as a decision input (calibrate trust in the AI output and set the human's role by stakes x reversibility).
user-invocable: true
---

<objective>
Stop and think before implementing. This skill detects decision moments and requires applying at least one mental model from the taches-cc-resources consider toolkit before proceeding.

The goal: Never implement a significant decision without structured analysis first. Never lose specific constraints by abstracting them into vague qualifiers.
</objective>

<essential_principles>

**1. Detect Decision Moments**

Decision moments include:
- Architectural choices ("should we use X or Y?")
- Business model decisions ("pricing, positioning, target market")
- Feature prioritization ("what to build first?")
- Trade-off analysis ("speed vs quality, scope vs time")
- Strategy questions ("how should we approach this?")
- Pivots or direction changes ("should we change course?")

**1b. Randomness Audit (Taleb) -- BEFORE trusting ANY outcome evidence**

Before evaluating options or trusting evidence, ask whether the evidence itself is contaminated by randomness. This is the skeptic's corrective to both Klein's intuition-trusting (RPD) and Kahneman's structured judgment -- even structured judgment fails if the input data is noise masquerading as signal.

| Check | Question | If YES |
|-------|----------|--------|
| **Survivorship bias** | Am I only seeing the winners? What do the failures I cannot see look like? | Discount the evidence. Seek disconfirming cases. Ask "what happened to the ones who tried this and failed?" |
| **Narrative fallacy** | Am I constructing a tidy story to explain an outcome that randomness explains equally well? | Strip the narrative. Look at base rates. Would this outcome be surprising if I had no story? |
| **Attribution bias** | Am I attributing this outcome to skill when it could be luck? | Apply the "alternative histories" test: in how many of the possible paths would this outcome NOT have occurred despite the same skill? |
| **Sample path overfitting** | Is this strategy successful only because the specific sequence of events happened to be benign? How long since a rare event tested it? | The longer the calm, the more suspicious. Strategies untested by adversity are fragile, not proven. |
| **Observation frequency trap** | Am I checking data too often? (The more frequently you check, the more noise vs signal you see.) | Reduce observation frequency. Taleb: over 1 year, ~0.7 noise per 1 signal. Over 1 hour, almost entirely noise. |
| **Domain type** | Is this a "dentist" domain (steady, low-variance, skill dominates) or a "trader" domain (high-variance, luck dominates)? | In trader domains, be deeply skeptical of all skill claims. In dentist domains, trust track records. |

**The key discipline:** "It is more random than we think" -- not "it is all random." The question is always whether you have enough evidence to distinguish skill from luck in THIS specific case.

**Ergodicity check (for strategy decisions):** Does this strategy that looks good across many people at one point in time also survive for one person across time? Ensemble averages (many traders, one moment) differ from time averages (one trader, many moments). A strategy with positive expected value can still ruin the individual if it has ruin risk on any single path.

Reference: `05 Library/Reference/Fooled by Randomness - Application Guide.md`

**1c. Noise Check (Kahneman/Sibony/Sunstein) -- BEFORE routing to RPD**

Before trusting intuition, assess whether this domain is HIGH-NOISE. Klein shows where intuition works; Kahneman shows where it systematically fails; Taleb (1b above) shows where even the data itself is unreliable. High-noise domains require structured judgment, not recognition-primed decisions.

| Signal | Noise Level | Implication |
|--------|------------|-------------|
| Multiple qualified people would give substantially different answers | **HIGH NOISE** | Do NOT use RPD. Use decision hygiene: decompose, get independent assessments, aggregate. |
| Judgment depends on mood, time of day, recent cases, or order of information | **OCCASION NOISE** | Add structure to counter. Sequence information carefully. Delay holistic judgment. |
| The same person would give a different answer on a different day | **OCCASION NOISE** | Seek a second opinion (even from yourself at a different time -- "the crowd within"). |
| Domain has clear feedback loops, repeated experience, regular patterns | **LOW NOISE** | RPD applies. Proceed to 1c below. |
| Domain has long feedback delays, rare events, complex causation | **HIGH NOISE** | Use algorithms or structured protocols instead of intuition. Simple rules beat experts in predictive tasks. |

**The critical question:** "If I gave this same decision to five equally qualified people, would they agree?" If no -- this is a noise problem, and intuition will make it worse.

**High-noise domains (use structured judgment):** Hiring, forecasting, medical diagnosis, performance evaluation, pricing, sentencing, underwriting, risk assessment.

**Low-noise domains (RPD appropriate):** Firefighting, chess, surgery under time pressure, familiar technical debugging, pattern-matched architecture decisions.

Reference: `05 Library/Reference/Noise - Decision Hygiene Application Guide.md`

**1d. Classify the Decision Type (RPD Model -- Klein)**

For LOW-NOISE domains only. If the noise check (1c) flagged HIGH NOISE, skip RPD and go directly to the Decision Hygiene Protocol (Step 2b). If the randomness audit (1b) flagged survivorship bias or attribution bias in the evidence, discount the evidence before applying RPD.

| Signal | Decision Type | Approach |
|--------|--------------|----------|
| Situation feels familiar, first response comes quickly | **RPD Variation 1** (simple match) | Trust recognition. The first adequate option is likely correct. Still apply constraint extraction but skip comparative analysis. |
| Situation is unclear or ambiguous, hard to diagnose | **RPD Variation 2** (diagnose first) | Spend time understanding WHAT the situation is, not comparing options. Diagnosis before prescription. |
| Situation is recognized but the action is risky or novel | **RPD Variation 3** (simulate) | Mental simulate the proposed action: max 3 variables, max 6 steps. Watch for rationalization of contradictory evidence. |
| Genuinely novel, no pattern recognition fires | **Analytical** | Use mental models below. This is the minority case (Klein found experts use analytical comparison in only 4-54% of decisions). |

**Key insight:** Most decisions do not benefit from option comparison. Experts generate a single option, simulate it, and act. The analytical mental models below are for the cases where recognition fails -- not the default.

Reference: `05 Library/Reference/Sources of Power - Decision Making Application Guide.md`

**1e. Question Triage (Tetlock -- Superforecasting)**

Before investing analytical effort, assess whether this question rewards analysis at all:

| Zone | Description | Action |
|------|-------------|--------|
| **Clocklike** | Predictable, well-understood, simple rules apply | Use base rates or heuristics. Don't overthink. |
| **Cloudlike** | Genuinely unpredictable (chaotic, too many unknowns, black-swan territory) | Accept uncertainty. Plan for multiple outcomes. Don't pretend precision. |
| **Cleavage** | Hard but not impossible. Analytical effort pays off. | Invest effort. This is where mental models, decomposition, and careful analysis earn their keep. |

Most decisions triggering this skill are in the cleavage zone. But if the question is clocklike (use a rule) or cloudlike (acknowledge uncertainty), save the analytical effort for where it matters.

**1f. Outside View First (Tetlock -- Superforecasting)**

For ANY estimation or prediction (cost, timeline, likelihood, effort):

1. **Find the reference class:** What happened when similar projects/decisions/situations played out?
2. **Anchor on the base rate:** The statistical average of the reference class is your starting point.
3. **THEN adjust with the inside view:** What makes THIS specific case different? Adjust the base rate up or down based on concrete evidence.

**The order is non-negotiable.** Starting with the inside view (the natural tendency) produces overconfidence and narrative bias. Starting with the outside view produces calibrated estimates.

Example: "How long will this migration take?" -> Outside view: similar migrations typically take 3-6 weeks. Inside view: this codebase is unusually well-tested (adjust down) but the team has no experience with the target framework (adjust up). Estimate: 4-7 weeks.

**Express estimates probabilistically** when possible. "70% probability of completing in 4-7 weeks" is more useful than "4-7 weeks" alone. Granularity matters -- even single percentage points affect prediction quality.

Reference: `05 Library/Reference/Superforecasting - Prediction and Judgment Application Guide.md`

**1g. AI-Recommendation Calibration (Decision Intelligence with AI) -- when an AI output is a decision INPUT**

Steps 1b-1f calibrate trust in evidence and human intuition. This step calibrates trust in an *AI recommendation* (an LLM answer, a model prediction, an analytics dashboard, an automated score) that you are about to treat as a decision input. The existing stack assumes the input is human evidence or your own intuition; this one assumes the input is a machine's recommendation, which fails differently.

**Apply this step whenever the decision leans on an AI/model/analytics output** -- "the model says ship", "the LLM recommends X", "the dashboard flags this lead as high-value."

First, route the decision by **stakes x reversibility** to set the human's role (the book's Human-in/on-the-loop models):

| Stakes | Reversibility | Collaboration mode | Human's role |
|--------|---------------|--------------------|--------------|
| Low | Easily reversible | **Automate** | Spot-audit a sample after the fact. Don't gate every instance. |
| Medium | Reversible with cost | **Human-on-the-loop** | AI acts within set parameters; human monitors and can intervene. Review exceptions, not the routine. |
| High | Hard/expensive to reverse | **Human-in-the-loop** | AI analyses and recommends; human validates BEFORE implementation. AI is a support tool, never the decider. |
| Any | Irreversible / safety / legal / one-shot | **Human-decides** | AI is one input among several. The human owns the call and the accountability. Never delegate the final decision. |

**Then, before trusting the recommendation itself, run the trust checks:**

| Check | Question | If it fails |
|-------|----------|-------------|
| **Confidence vs accuracy** | Did the AI express calibrated uncertainty, or a bare answer? A fluent, confident answer is NOT evidence of correctness. | Treat an unqualified recommendation as low-confidence. Demand the basis. |
| **Explanation trap** | Am I trusting this MORE because it came with an explanation? (Research: people over-trust AI when an explanation is present, regardless of whether the explanation is accurate.) | Discount the explanation's persuasive pull. Judge the reasoning on merits, not on its existence. |
| **Reasoning transparency** | Can I see WHY it recommended this -- the factors, the data, the assumptions? Or is it a black box? | Black box + high stakes = do not automate. Drop to human-in-the-loop. |
| **Out-of-distribution / novel situation** | Is this a routine case the model has seen, or a novel one? AI excels at pattern recognition over seen data; humans own novel situations, ethics, and context. | Novel/ethical/relational case -> weight human judgment heavily; AI becomes advisory only. |
| **Skill atrophy / automation complacency** | Am I deferring because the AI is right, or because I've stopped critically assessing it? | If you can't articulate the rationale yourself, you're over-relying. Re-engage judgment. |
| **Noise-launderer** | Does the AI's consistency hide that it learned from noisy/biased human decisions? (Consistent != correct.) | Cross-check against the Noise audit (1c) and base rates (1f). Stable wrong is still wrong. |

**Division of labour (design the collaboration around complementary strengths):**
- **AI is strong at:** consistent analysis, pattern recognition across large data, rapid processing of routine/high-volume decisions, surfacing options, real-time monitoring.
- **Humans are strong at:** contextual judgment, ethics and stakeholder impact, creative problem-solving for novel situations, strategic/long-horizon framing, relationship and accountability.

**Log every override.** When you (or a process) override an AI recommendation -- or accept it against your instinct -- record the decision and the reason. Decision-override logs are the feedback loop that tells you whether to trust the AI more or less next time. A silent override teaches nothing.

**The key discipline:** match the human's role to stakes-and-reversibility FIRST, then calibrate trust in the recommendation. High stakes + irreversible + black-box = the human decides, full stop. Low stakes + reversible + transparent + on-distribution = safe to automate with sampling.

Reference: `05 Library/Reference/Decision Intelligence with AI - Human-AI Trust Calibration Guide.md`

**2. Mental Models Are Non-Negotiable**

Before implementing any significant decision, apply at least ONE mental model. This is not optional — it's the point of the skill.

**3. Match Model to Problem**

Different problems need different models:

| Problem Type | Best Models |
|--------------|-------------|
| "What should we build?" | first-principles, inversion, one-thing |
| "How should we prioritize?" | eisenhower-matrix, pareto, opportunity-cost |
| "Is this the right direction?" | inversion, second-order, 10-10-10 |
| "What are we missing?" | 5-whys, via-negativa, swot |
| "Which option is best?" | opportunity-cost, first-principles, occams-razor |
| "How much / how long / what's the probability?" | fermi-decomposition (break into sub-questions), outside-view-first (base rates) |

</essential_principles>

<available_models>
## Mental Models (via /taches-cc-resources:consider:*)

| Model | Command | Best For |
|-------|---------|----------|
| **First Principles** | `:first-principles` | Breaking down to fundamentals, challenging assumptions |
| **Inversion** | `:inversion` | "What would guarantee failure?" Avoiding pitfalls |
| **Second-Order** | `:second-order` | Consequences of consequences |
| **Opportunity Cost** | `:opportunity-cost` | What are we giving up by choosing this? |
| **Pareto (80/20)** | `:pareto` | Finding highest-leverage actions |
| **Via Negativa** | `:via-negativa` | Improve by removing, not adding |
| **5 Whys** | `:5-whys` | Drilling to root cause |
| **10-10-10** | `:10-10-10` | Time horizon analysis (10 min/10 mo/10 yr) |
| **Eisenhower Matrix** | `:eisenhower-matrix` | Urgent vs Important prioritization |
| **One Thing** | `:one-thing` | Identifying single highest-leverage action |
| **SWOT** | `:swot` | Strengths, Weaknesses, Opportunities, Threats |
| **Occam's Razor** | `:occams-razor` | Simplest explanation that fits the facts |

</available_models>

<quick_start>
When you detect a decision moment:

1. **Stop** — Don't proceed to implementation
2. **Identify** — What type of decision is this?
3. **Select** — Which mental model fits best?
4. **Apply** — Run `/taches-cc-resources:consider:[model] [context]`
5. **Proceed** — Only after analysis, continue with implementation

**Example:**
```
User: "Should we use Redis or PostgreSQL for caching?"

Before answering:
→ This is an architectural decision
→ Best models: first-principles (what do we actually need?), opportunity-cost (what do we give up with each?), second-order (what are downstream effects?)
→ Run at least one before recommending
```
</quick_start>

<process>
## Step 1: Detect Decision Type

Ask yourself:
- Is this a significant choice with trade-offs?
- Will this decision be hard to reverse?
- Are there multiple valid approaches?
- Does this affect architecture, business model, or strategy?

If YES to any → This is a decision moment. Proceed to Step 2.
If NO to all → This is routine implementation. Proceed without model.

## Step 2: Select Mental Model(s) -- OR Decision Hygiene Protocol

**If Noise Check (1b) flagged HIGH NOISE, use Step 2b instead of mental models.**

### Step 2b: Decision Hygiene Protocol (Kahneman -- for high-noise domains)

When noise is the primary risk, apply the Mediating Assessments Protocol (MAP):

1. **Decompose** the judgment into independent mediating assessments. What are the 3-5 separate dimensions this decision depends on? Score each independently.
2. **Use the outside view** for each assessment. What's the base rate? What happened in similar situations?
3. **Keep assessments independent.** Do not let your score on dimension A contaminate your score on dimension B. Sequence information to prevent premature coherence.
4. **Aggregate** the assessments into a composite before forming a holistic judgment.
5. **Allow (but document) override.** If holistic intuition disagrees with the composite, the override must be explicit and justified -- never silent.

**Anti-pattern (premature coherence):** Reading all information at once, forming an early impression, then scoring dimensions to match that impression. This defeats the entire protocol.

**The discipline:** Score each dimension BEFORE looking at the next. Do not revise earlier scores based on later information unless the later information is directly relevant to that specific dimension.

Reference: `05 Library/Reference/Noise - Decision Hygiene Application Guide.md`

### Step 2a: Select Mental Model(s) -- for low-noise domains

Based on the decision type, select 1-2 models:

**Building/Creating decisions:**
- first-principles (challenge assumptions)
- inversion (what would make this fail?)
- one-thing (what's the single most important factor?)

**Prioritization decisions:**
- pareto (80/20 — what gives most value?)
- eisenhower-matrix (urgent vs important)
- opportunity-cost (what are we NOT doing?)

**Direction/Strategy decisions:**
- second-order (consequences of consequences)
- 10-10-10 (time horizon impact)
- via-negativa (what should we remove/avoid?)

**Problem-Solving decisions:**
- 5-whys (root cause)
- occams-razor (simplest explanation)
- swot (comprehensive analysis)

## Step 3: Apply the Model

Run the slash command:
```
/taches-cc-resources:consider:[model] [decision context]
```

Example:
```
/taches-cc-resources:consider:first-principles Should we ship a 7-step content pipeline or focus on 2 core stages?
```

## Step 4: Premortem Check (for HIGH-stakes decisions)

For decisions that are hard to reverse, expensive to get wrong, or affect multiple people:

1. **Assume the decision failed.** "We chose [option]. Six months later, it was a disaster."
2. **Generate failure reasons independently** (don't let earlier analysis bias this -- think fresh)
3. **Check the top 3 failure modes** against the decision. Can the plan be modified to address them?
4. **If the premortem reveals a showstopper**, return to Step 2 with new information.

Klein's research: people generate 30% more failure modes with prospective hindsight ("it failed, why?") than with prospective foresight ("what might go wrong?"). The premortem is not pessimism -- it's a perceptual tool.

## Step 4b: Fermi Decomposition (for estimation decisions -- Tetlock)

When the decision involves estimating a quantity, timeline, cost, or probability:

1. **Take the big question** you cannot answer directly
2. **Break it into 3-5 sub-questions** you CAN approximate
3. **For each sub-question**, estimate using available evidence
4. **Distinguish sharply** between what is KNOWN (data, evidence) and what is GUESSED (assumptions, intuitions)
5. **Combine estimates** to build an answer to the original question
6. **Apply the outside view** (Step 1f) to anchor each sub-estimate where possible

**Example:** "Will this AI implementation succeed?" ->
- What % of similar projects at similar orgs succeed? (base rate: ~40%)
- Is executive sponsorship strong? (yes, adjust +10%)
- Is the team technically ready? (partially, adjust -5%)
- Is the timeline realistic? (tight, adjust -10%)
- Combined estimate: ~35% probability of on-time, on-scope success

**Key insight from Tetlock:** Guessing is not a last resort -- it is the first step. But each guess is more informed than guessing the original question directly. Fermi-ization turns one impossible question into several merely difficult questions.

Reference: `05 Library/Reference/Superforecasting - Prediction and Judgment Application Guide.md`

## Step 5: Synthesize and Proceed

After the model output (and premortem, if applicable):
1. Summarize key insights
2. State the recommended path forward
3. Note any remaining uncertainties -- express as probabilities where possible (Tetlock: "70% likely" not "probably")
4. Flag mental simulation constraints: if the plan involves more than 3 interacting variables or more than 6 steps, decompose it before proceeding
5. **If an AI recommendation drove the call (Step 1g):** state the collaboration mode you used (automate / on-the-loop / in-the-loop / human-decides) and log any override of (or instinct-defying acceptance of) the AI output, with the reason.
6. THEN proceed with implementation

</process>

<constraint_extraction>
## Constraint Extraction (Pre-Implementation)

Before implementing any task with specific requirements, mechanically extract every constraint from the source material. This prevents the **abstraction gap** -- where specific, testable constraints become vague qualifiers during implementation.

**The failure mode this prevents:**
```
Source says:     "Maximum 3 retries with 30s timeout"
You internalize: "reasonable retry behavior"
You build:       5 retries with 60s timeout
Verification:    "PASS -- retry behavior looks reasonable"
User gets:       a spec violation
```

### When to Extract

- Any task with numbers, thresholds, limits, or ranges
- Any task with explicit prohibitions ("don't", "never", "avoid")
- Any task with mandatory requirements ("must", "always", "required")
- Any spec, brief, or requirements document being implemented
- When converting user requirements into code or content

### The 4-Scan Protocol

Scan the source material systematically for four constraint types:

**SCAN 1 -- Quantitative** (numbers, thresholds, limits, ranges):
Look for: numbers, percentages, maximums, minimums, ranges, "at most", "at least", "no more than", "between X and Y"

**SCAN 2 -- Prohibitions** (things that must NOT happen):
Look for: "don't", "never", "avoid", "must not", "do not", "no", "forbidden", "not allowed"

**SCAN 3 -- Requirements** (things that MUST happen):
Look for: "must", "always", "required", "shall", "ensure", "mandatory", "critical"

**SCAN 4 -- Implicit** (conventions, patterns, domain norms not stated but assumed):
Infer from context, existing codebase patterns, or domain knowledge.

### Specificity Preservation Rule

When extracting, NEVER paraphrase numbers, thresholds, or specific values. Copy them verbatim. "Don't exceed 15 damage on turn 1" stays exactly that -- not "don't do too much damage" or "keep damage reasonable."

### Self-Interrogation (after extraction)

Ask yourself these 5 questions before proceeding:

1. "Is there anything in this request that I have NOT captured -- constraints, rules, thresholds, prohibitions?"
2. "Are there specific numbers, limits, or quantitative bounds that I must preserve verbatim?"
3. "Are there explicit prohibitions ('don't', 'never', 'avoid', 'must not') that I have not listed?"
4. "If I showed my understanding to the requester, would they say 'you missed X'?"
5. "Am I abstracting any specific constraint into a vague qualifier? (e.g., '15+ damage' -> 'overwhelming')"

If gaps found, add them to your constraint list before proceeding.

### Output Format

For simple tasks, inline constraints in your thinking:
```
Constraints: max 3 retries, timeout 30s, no silent failures
```

For complex tasks, number them:
```
EX-1: Max 3 retries per request
EX-2: Timeout after 30 seconds
EX-3: No silent failures -- all errors must be logged
EX-4: Must return HTTP 503 on circuit break (implicit from API patterns)
```

</constraint_extraction>

<verification_rehearsal>
## Verification Rehearsal (Pre-Build)

For any constraint marked as critical (explicit prohibitions, hard thresholds, security requirements), rehearse verification BEFORE building:

1. **Simulate violation:** What would a concrete violation look like in the output?
2. **Test detection:** Would your verification method actually catch this violation, or would it pass unnoticed?
3. **Fix gap:** If the violation could pass unnoticed, strengthen the verification method NOW.

**Example:**
```
Constraint: "No API keys in committed code"
1. Simulate: A key gets hardcoded in config.ts
2. Test: Would `grep -r "sk-" .` catch it? Yes for OpenAI keys. What about other formats?
3. Fix: Also check for generic patterns: strings starting with key prefixes, .env values inline
```

This prevents building verification that cannot actually detect the failures it claims to check for.
</verification_rehearsal>

<integration_note>
## How to Use This Skill

**Option A: Invoke explicitly**
When you recognize a decision moment, invoke this skill to enforce the process.

**Option B: Add to project CLAUDE.md**
Add this to any project's CLAUDE.md:

```markdown
## Decision Protocol

Before implementing significant decisions, invoke the think-first skill:
- Architectural choices
- Business model decisions
- Feature prioritization
- Trade-off analysis

This ensures mental model application before implementation.
```

**Option C: Self-invoke on detection**
When Claude detects decision language ("should we", "which option", "how should we approach"), invoke this skill before responding.
</integration_note>

<success_criteria>
This skill is working when:
- [ ] Decision moments are detected before implementation starts
- [ ] At least one mental model is applied per significant decision
- [ ] The model output informs the final recommendation
- [ ] Implementation only proceeds after structured analysis
- [ ] Specific numbers, thresholds, and prohibitions survive from source to implementation unchanged
- [ ] Self-interrogation catches gaps before they become bugs
- [ ] You never hear "we should have thought about that first"
- [ ] You never hear "the spec said X but you built Y"
</success_criteria>
