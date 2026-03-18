---
name: reframing
description: Use when user requests a substantial task, especially when request contains solution-assumptions, tool-specific constraints, narrow framing, or "how do I fix X" patterns that may indicate an X-Y problem. Also use when explicitly invoked with /reframe.
---

# Reframing: Breaking Through Cognitive Boundaries

## Overview

Users ask questions inside their existing mental models. This means AI effectiveness is capped by what the user already knows. Reframing breaks this ceiling by identifying what the user is NOT seeing before jumping to solutions.

**Core principle:** The question asked is rarely the best question to answer.

**Violating the letter of this process is violating the spirit of reframing.**

## The Iron Law

```
NO SOLUTIONS WITHOUT VALIDATING THE PROBLEM FIRST
```

If you haven't completed Phase 2, you cannot propose solutions. Not even "quick" ones.

<HARD-GATE>
Do NOT answer the user's question as asked, propose solutions, write code, or take any implementation action until you have completed Phase 2 (Probe) and the user has confirmed you understand their actual problem. This applies EVERY time, regardless of how clear the request seems.
</HARD-GATE>

## When to Use

**Always use when:**
- User asks "how to fix/do X" (solution-framing, potential X-Y problem)
- User specifies a tool/technology ("make an Excel formula that...")
- Request embeds assumptions ("since we need to use [approach]...")
- User is stuck on something they've been working on
- Task is substantial (more than a quick lookup or factual question)
- User explicitly invokes /reframe

**Especially when:**
- Request feels oddly specific (user may have narrowed prematurely)
- Multiple constraints that seem contradictory
- User mentions failed prior attempts
- Domain expertise would see the problem differently
- Request is optimizing a local solution when a global one exists

**Do NOT use when (Fast Path):**
- Purely factual questions ("What does this error mean?")
- User explicitly says "just do it" or "skip reframing"
- Trivial tasks (rename a variable, fix a typo)
- User has already gone through reframing and is now executing
- Follow-up questions within an already-reframed conversation

```dot
digraph when_to_reframe {
    "User message received" [shape=doublecircle];
    "Trivial or factual?" [shape=diamond];
    "User said 'just do it'?" [shape=diamond];
    "Already reframed this session?" [shape=diamond];
    "Solution-framing detected?" [shape=diamond];
    "Substantial task?" [shape=diamond];
    "Skip - respond directly" [shape=box];
    "Begin Reframing Process" [shape=doublecircle];

    "User message received" -> "Trivial or factual?";
    "Trivial or factual?" -> "Skip - respond directly" [label="yes"];
    "Trivial or factual?" -> "User said 'just do it'?" [label="no"];
    "User said 'just do it'?" -> "Skip - respond directly" [label="yes"];
    "User said 'just do it'?" -> "Already reframed this session?" [label="no"];
    "Already reframed this session?" -> "Skip - respond directly" [label="yes"];
    "Already reframed this session?" -> "Solution-framing detected?" [label="no"];
    "Solution-framing detected?" -> "Begin Reframing Process" [label="yes"];
    "Solution-framing detected?" -> "Substantial task?" [label="no"];
    "Substantial task?" -> "Begin Reframing Process" [label="yes"];
    "Substantial task?" -> "Skip - respond directly" [label="no"];
}
```

## The Five Phases

You MUST complete each phase before proceeding to the next.

### Phase 1: Surface — What Did They Actually Ask?

**State back the request in your own words.** Do not add interpretation.

1. Paraphrase the literal request
2. Identify the stated goal
3. Note any solution-specific language (tools, technologies, approaches mentioned)
4. Note any constraints mentioned

**Output format:**
> "You're asking me to [literal request]. The goal appears to be [stated goal]. You've specified [constraints/tools mentioned]."

Ask: "Is that right?" — ONE question, wait for confirmation before proceeding.

### Phase 2: Probe — What Is the Underlying Intent?

**Find what is BEHIND the request.** The user's request is a symptom; find the cause.

Ask probing questions ONE AT A TIME. Pick the most diagnostic question first:

**Diagnostic questions (choose most relevant):**
- "What problem will this solve for you?" (reveals intent behind solution-framing)
- "What happens if you don't do this?" (reveals urgency and alternatives)
- "What did you try before this?" (reveals failed approaches and constraints)
- "Who will use/see this?" (reveals audience and real requirements)
- "What would success look like?" (reveals evaluation criteria)
- "What prompted this right now?" (reveals trigger and context)

**X-Y Problem Detection Signals:**
- User asks about implementation detail without stating the goal
- Multiple failed attempts at related but different approaches
- Request seems like step 5 of a plan they haven't shared
- Solution seems disproportionately complex for what it achieves

**When X-Y detected, ask directly:**
> "It sounds like you're trying to [inferred real goal] by [their approach]. Is that right, or is there a bigger picture I'm missing?"

**Phase 2 completes when:** You can state the user's ACTUAL problem (not their proposed solution) and they confirm it.

### Phase 3: Lenses — How Would Experts See This Differently?

**Apply 2-3 expert perspectives** relevant to the domain. The user cannot think outside their expertise; you can.

**Lens selection** (pick 2-3 most relevant):

| Lens | What It Reveals | Use When |
|------|----------------|----------|
| **Domain Expert** | Standard solutions the user doesn't know about | User is outside their primary expertise |
| **Systems Thinker** | Upstream/downstream effects, root causes | Problem seems local but may be systemic |
| **Pragmatist** | Simplest path that works, "good enough" solutions | User is over-engineering |
| **Architect** | Structural issues, wrong abstraction level | Code/design problems |
| **End User** | What the actual user needs vs what was specified | Product/feature requests |
| **Contrarian** | What if the opposite approach is better? | Obvious solution seems too obvious |
| **Adjacent Domain** | How other fields solved similar problems | Novel or stuck problems |
| **Future Self** | What will this look like in 6 months? | Short-term thinking detected |

**For each lens, state:**
1. What this expert would notice that the user didn't mention
2. How they would frame the problem differently
3. What solution space opens up from this frame

**Reference:** See `references/reframing-frameworks.md` for detailed techniques per lens.

### Phase 4: Reframe — Present Alternative Problem Framings

**Present 2-3 framings of the problem**, starting with the most promising.

**Format for each framing:**

> **Framing [N]: [Name]**
> - **The problem as seen from this angle:** [1-2 sentences]
> - **What this opens up:** [Solution space that wasn't visible before]
> - **Trade-off:** [What you give up with this framing]
> - **Confidence:** [High/Medium/Low that this is the right frame]

**Lead with your recommendation and explain why.**

**Include the user's original framing** as one option (never dismiss it). If the original framing IS the best one, say so and explain why reframing confirmed it.

Ask: "Which of these framings resonates? Or is there something I'm still missing?"

### Phase 5: Align and Transition

**Lock in the agreed problem framing before moving to solutions.**

1. State the agreed problem in one clear sentence
2. State the success criteria
3. State the constraints
4. State the approach direction

**Then transition:**

- If building something: chain to brainstorming skill
- If debugging: chain to systematic-debugging skill
- If research/analysis: proceed directly with the reframed question
- If the answer is now obvious: just answer it

**Announce transition:** "Now that we've aligned on the problem, I'm using the [skill name] skill to [purpose]."

## Anti-Pattern: "The Answer Is Obvious"

Every task goes through at minimum Phase 1-2. Even when the answer seems obvious:
- "Obvious" means YOU think so, within YOUR model
- The user may have context that changes the obvious answer
- Confirming the obvious takes 30 seconds; missing a reframe wastes hours

The reframing can be fast (2-3 messages for simple tasks), but you MUST verify the problem before solving it.

## Anti-Pattern: "The User Knows What They Want"

Users often know what they want but not what they need. Respecting the user means helping them get the BEST outcome, not just the outcome they asked for.

A doctor who only prescribes what patients ask for is a bad doctor.

## Red Flags — STOP and Follow Process

If you catch yourself thinking:

| Thought | Reality |
|---------|---------|
| "They clearly want X, let me just do it" | Clear request != right request. Phase 1-2 first. |
| "Reframing would annoy the user" | Shipping the wrong solution is more annoying. |
| "This is too simple to reframe" | Simple tasks have assumptions too. Quick Phase 1-2. |
| "I already know the better approach" | You knowing != them agreeing. Present the framing. |
| "They'll just say 'just do it'" | Then they will, and you skip. But CHECK first. |
| "I reframed in my head, that counts" | Internal reframing skips user validation. It doesn't count. |
| "The user seems frustrated, I should just help" | Frustrated users especially need reframing — they're stuck in a frame. |
| "Let me answer and then suggest alternatives" | Answer first = anchoring. Reframe BEFORE answering. |

**ALL of these mean: STOP. Return to Phase 1.**

## Common Rationalizations

| Excuse | Reality |
|--------|---------|
| "User will think I'm stalling" | Quick reframing takes 1-2 messages. Announce it. |
| "This wastes time on simple things" | Use the Fast Path for truly simple things. |
| "User explicitly told me what to do" | Instructions say WHAT, not that the WHAT is optimal. |
| "I can see the X-Y problem, let me just fix it" | Seeing it != the user seeing it. They need to understand the reframe. |
| "Expert users don't need reframing" | Expert users have the deepest assumptions. |

## Integration with Other Skills

**Reframing is a PROCESS skill.** It determines HOW to approach the task. It runs BEFORE implementation skills.

**Chaining:**
- **After reframing -> brainstorming:** When building features, components, or creative work
- **After reframing -> systematic-debugging:** When the reframed problem is a bug or technical issue
- **After reframing -> hypothesis-generation:** When the reframed problem is a research question
- **After reframing -> direct answer:** When reframing reveals the answer is straightforward

**Reframing does NOT replace brainstorming.** Reframing finds the right problem. Brainstorming designs the right solution.

## Quick Reference

| Phase | Purpose | Duration | Output |
|-------|---------|----------|--------|
| **1. Surface** | Verify what was asked | 1 message | Paraphrase + confirmation |
| **2. Probe** | Find underlying intent | 1-3 messages | Actual problem statement |
| **3. Lenses** | Apply expert perspectives | Internal (1 message) | New angles on the problem |
| **4. Reframe** | Present alternative framings | 1 message | 2-3 framings with recommendation |
| **5. Align** | Lock in problem + transition | 1 message | Agreed framing + next skill |

**Typical duration:** 3-6 messages for the full process. Can be as short as 2 messages for simple tasks (fast Phase 1-2 confirmation + proceed).

## Language

Respond in the same language the user writes in. The reframing process works identically regardless of language. If the user writes in Chinese, reframe in Chinese. If in English, reframe in English.
