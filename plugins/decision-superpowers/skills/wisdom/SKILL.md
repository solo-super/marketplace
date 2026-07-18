---
name: wisdom
description: Apply philosophical frameworks to decisions, emotions, and strategic situations. Consolidates Stoic, mindfulness, cognitive science, and strategic traditions.
user-invocable: true
---

# Wisdom Toolkit

Apply the right philosophical framework to any decision, emotion, or strategic situation.

## Quick Reference

| Situation | Framework | Command |
|-----------|-----------|---------|
| Worry/anxiety about outcomes | Stoic Dichotomy of Control | `/wisdom control` |
| Reactive emotions, need to pause | Mindful Pause | `/wisdom pause` |
| Big decision, fear of failure | Premeditatio Malorum | `/wisdom premeditate` |
| Caught in trivial concerns | Memento Mori | `/wisdom mortality` |
| Unclear thinking, assumptions | Socratic Clarification | `/wisdom clarify` |
| Suspect biased reasoning | Cognitive Bias Scan | `/wisdom bias` |
| Strategic timing question | Musashi Timing | `/wisdom timing` |
| Need holistic strategic view | Five Rings | `/wisdom five-rings` |
| Not sure which to use | Auto-Select | `/wisdom [situation]` |

## Usage

```
/wisdom [situation or keyword]
```

When no keyword matches, auto-select the best framework based on situation analysis.

---

## Frameworks

### 1. Dichotomy of Control (Stoic)

**Source:** Epictetus — "Some things are within our power, while others are not."

**Process:**
1. List all elements of the situation
2. Categorize: Within Control / Outside Control / Influence Only
3. Release attachment to uncontrollables
4. Focus energy on controllables

| Category | Examples |
|----------|----------|
| **Within Control** | Judgments, actions, effort, character |
| **Outside Control** | Others' opinions, the past, outcomes, natural events |
| **Influence Only** | Reputation, health, relationships — control your contribution, accept the outcome |

---

### 2. Mindful Pause

**Source:** Viktor Frankl — "Between stimulus and response there is a space."

**When:** Feeling reactive, before sending angry messages, when decisions feel urgent but aren't.

**Process:** Notice (what triggered me?) → Pause (3 breaths minimum) → Observe (emotion? story I'm telling?) → Choose (respond intentionally)

---

### 3. Premeditatio Malorum (Stoic)

**Source:** Seneca — "We suffer more in imagination than in reality."

**When:** Before big decisions, when anxiety about outcomes is high, during strategic planning.

**Process:**
1. Identify the situation causing anxiety
2. Imagine the absolute worst (specific, realistic)
3. Assess recoverability: How likely (1-10)? Reversible? What does recovery look like?
4. Prepare responses for each scenario
5. Accept possibility and proceed with clarity

---

### 4. Memento Mori (Stoic)

**Source:** Marcus Aurelius — "You could leave life right now. Let that determine what you do and say and think."

**When:** Caught in trivial concerns, priority-setting, perfectionism blocking action, analysis paralysis.

**Process:**
1. "If I had only [1 year / 1 month / 1 week] left, would this matter?"
2. Priority filter: Worthy of limited time? Avoiding something more important?
3. Regret minimization: What would I regret NOT doing?
4. Action clarity: What must I do? What can I drop? Delegate?

---

### 5. Socratic Clarification

**Source:** Socrates — "I know that I know nothing."

**Question categories:**
- **Clarifying:** What do you mean by X? Can you give an example?
- **Probing assumptions:** What are you assuming? What if the opposite were true?
- **Probing reasons:** What evidence supports this? What would change your mind?
- **Exploring implications:** What follows from this? What are the consequences?
- **Questioning the question:** Why is this important? What are we really trying to understand?

**Process:** State belief → Define terms → Identify assumptions → Examine evidence → Consider alternatives → Reach clarified understanding

---

### 6. Cognitive Bias Scan

**Source:** Kahneman's System 1/System 2 framework.

**Common biases to check:**

| Bias | Self-Test Question |
|------|--------------------|
| **Availability** | Is this actually common or just memorable? |
| **Confirmation** | What evidence would change my mind? |
| **Anchoring** | What if I started from a different number? |
| **Sunk Cost** | If starting fresh, would I choose this? |
| **Optimism** | What's the base rate for this outcome? |
| **Loss Aversion** | Am I avoiding loss more than seeking gain? |
| **Hindsight** | Did I actually predict this, or does it just feel that way? |

**Process:** Identify the decision → Check each bias → Flag matches → Adjust reasoning

---

### 7. Strategic Timing (Musashi)

**Source:** Miyamoto Musashi — "There is timing in everything."

**Timing dimensions:**
- **Background:** What's the general tempo? Fast-moving or slow?
- **Foreground:** Is energy building or depleting? Attention focused or scattered?
- **Counter-timing:** When everyone rushes, pause. When everyone hesitates, act.

**Assessment:** Conditions favorable? Energy sufficient? Competition distracted? Resources ready?

**Verdict:** Act now / Wait for [condition] / Wrong time entirely

---

### 8. Five Rings (Musashi)

**Source:** Miyamoto Musashi's Book of Five Rings.

| Ring | Element | Question |
|------|---------|----------|
| **Earth** | Foundation | Is my foundation solid? Am I building on unstable ground? |
| **Water** | Adaptability | Am I rigid or flowing? What shape does this situation require? |
| **Fire** | Energy/Tempo | When should I apply force? Is this a time for intensity or patience? |
| **Wind** | Others/Tradition | What are others doing? Where am I following convention blindly? |
| **Void** | Intuition | What do I sense but can't articulate? Am I overthinking? |

---

## Auto-Selection Logic

When the user provides a situation without specifying a framework:

| Signal | Route To |
|--------|----------|
| Worry, anxiety, can't control | Dichotomy of Control |
| Anger, reactivity, impulse | Mindful Pause |
| Fear of failure, what if | Premeditatio Malorum |
| Trivial concerns, priorities | Memento Mori |
| Confused, unclear, assumptions | Socratic Clarification |
| Decision-making, reasoning | Cognitive Bias Scan |
| Timing, when to act, rhythm | Strategic Timing |
| Strategy, competition, holistic | Five Rings |

Apply the selected framework, then present the analysis.
