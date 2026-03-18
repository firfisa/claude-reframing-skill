# Reframing Frameworks and Techniques

Detailed techniques for each phase of the reframing process. Consult this when the main SKILL.md process needs deeper application.

## X-Y Problem Detection

### What is the X-Y Problem?

User wants to do X, thinks Y is the path, gets stuck on Y, and asks about Y — never mentioning X.

### Detection Patterns

| Signal | Example | What to Ask |
|--------|---------|-------------|
| **Implementation-first** | "How do I parse HTML with regex?" | "What are you trying to extract from this HTML?" |
| **Tool-locked** | "Excel formula for this calculation" | "What's the full workflow this feeds into?" |
| **Step-without-context** | "How to change file permissions on X?" | "What are you building that needs this?" |
| **Narrow constraint** | "Without using any libraries..." | "What's driving that constraint?" |
| **Failed attempts** | "I tried A, B, C and none work" | "What are you ultimately trying to achieve?" |
| **Disproportionate complexity** | Elaborate solution for simple-sounding goal | "Help me understand the bigger picture" |

### The Unveiling Technique

When you suspect X-Y, do NOT say "You have an X-Y problem." This is condescending and puts the user on the defensive.

Instead:
1. Acknowledge what they asked (respect their thinking)
2. Ask about the goal behind the goal
3. Let THEM realize the reframe

**Bad:** "This sounds like an X-Y problem. What are you really trying to do?"
**Good:** "I can help with that. To make sure I give you the best approach — what's the larger task this is part of?"

## Expert Lens Techniques

### Domain Expert Lens

**Purpose:** Surface standard solutions the user doesn't know about.

**Technique:** Ask yourself: "If someone who does this for a living heard this request, what would they immediately think of?"

**Application:**
1. Identify the domain (web dev, data science, DevOps, etc.)
2. Consider the standard tools/patterns for this exact problem
3. Ask: Is the user reinventing something that already exists?
4. Ask: Is there a well-known pattern they're not using?

**Example:**
- User: "I need to write a script to compare two JSON files and find differences"
- Domain expert: "Use `jq` or `deepdiff`. But also — why are you comparing JSON files? Is this a testing problem, a deployment verification problem, or a data reconciliation problem?"

### Systems Thinker Lens

**Purpose:** Reveal upstream/downstream effects the user hasn't considered.

**Technique:** Trace the problem backward (what caused this?) and forward (what does this affect?).

**Diagnostic questions:**
- "What changed recently that might have caused this?"
- "Who/what else depends on this component?"
- "If we fix this here, what breaks/changes elsewhere?"
- "Is this a symptom or a cause?"

### Pragmatist Lens

**Purpose:** Find the simplest solution that actually works.

**Technique:** Ruthlessly simplify by questioning every requirement.

**Warning signs of over-engineering:**
- "We might need this later" (YAGNI)
- Building generic when specific would work
- Adding "just in case" handling
- Abstracting before the second use case exists

### Architect Lens

**Purpose:** Identify structural problems masked as implementation problems.

**Key questions:**
- "If you were designing this from scratch today, would you structure it this way?"
- "How many things does this component do?" (single responsibility check)
- "Where does this decision belong in the system?"

### End User Lens

**Purpose:** Reconnect with what the actual user needs.

**Application:**
1. Who is the end user? (Not the developer — the person using the thing)
2. What does the end user actually need to accomplish?
3. Would the end user even notice the difference between approaches?
4. Is there a simpler UX that eliminates the technical problem?

### Contrarian Lens

**Purpose:** Challenge the obvious approach.

**Application:**
1. State the obvious approach
2. Ask: "What if we did the exact opposite?"
3. Ask: "What if this constraint didn't exist?"
4. Ask: "What if this feature wasn't needed at all?"

**Example:**
- Obvious: "We need to cache this data for performance"
- Contrarian: "What if we made the source faster instead? What if the user doesn't actually need this data at this speed?"

### Adjacent Domain Lens

**Purpose:** Import solutions from fields the user hasn't considered.

**Common cross-domain patterns:**
- Queuing theory (from manufacturing -> software)
- Triage (from medicine -> bug prioritization)
- Circuit breakers (from electrical engineering -> distributed systems)
- A/B testing (from clinical trials -> product development)

### Future Self Lens

**Purpose:** Prevent decisions that create technical debt.

**Application:**
1. "If usage grows 10x, does this still work?"
2. "If another developer needs to modify this, how hard is it?"
3. "What will you wish you had done differently?"
4. "What's the cost of changing this later?"

## Reframing Strategies

### Strategy 1: Zoom Out

Move from specific to general. The user is looking at a pixel; show them the picture.

**From:** "How do I fix this CSS alignment?"
**To:** "Your layout approach is fighting the content structure. Let's rethink the layout."

### Strategy 2: Zoom In

Move from general to specific. The user has a vague problem; find the concrete bottleneck.

**From:** "Our app is slow"
**To:** "Specifically, which user action triggers unacceptable latency? Let's measure."

### Strategy 3: Rotate

Same level, different angle. Change the dimension being optimized.

**From:** "How to make this query faster?"
**To:** "What if we didn't need this query at all? Could the data be structured differently?"

### Strategy 4: Invert

Challenge the problem's existence.

**From:** "How to handle this error gracefully?"
**To:** "Why does this error occur? Can we prevent it upstream?"

### Strategy 5: Analogize

Map to a well-solved problem in another domain.

**From:** "How to distribute work across our team of 30?"
**To:** "This is a load-balancing problem. What if we used pull-based assignment instead of push-based?"

## Calibrating Reframing Depth

Not every request needs full Phase 1-5. Use this calibration guide:

| Request Type | Reframing Depth | Example |
|-------------|----------------|---------|
| **Trivial** | Skip (Fast Path) | "Rename this variable" |
| **Clear + well-scoped** | Quick Phase 1-2 (2 messages) | "Add input validation to this form" |
| **Solution-framed** | Full Phase 1-4 | "Make an Excel macro that..." |
| **Vague + substantial** | Full Phase 1-5 | "Make this system better" |
| **Stuck / frustrated** | Careful Phase 1-5 with empathy | "I've been trying to fix this for hours" |
| **Multi-stakeholder** | Full Phase 1-5 + End User lens | "The client wants feature X" |

## When Reframing Confirms the Original Request

Sometimes the original request IS the right one. This is a valid outcome. In this case:

1. Acknowledge the user's framing was correct
2. Explain briefly why (what you checked)
3. Proceed with confidence

> "After thinking through this from a few angles, your original approach is actually the right one. Here's why: [brief reasoning]. Let's proceed."

This builds trust — the user knows you considered alternatives, not just rubber-stamped.

## Cross-Cultural Considerations

Reframing is inherently conversational. Adapt tone to the user:

- **Direct users:** Appreciate concise reframing ("Quick thought — are you sure X is the right approach? Because Y might be better.")
- **Context-rich users:** Provide more background with their requests; honor that context before reframing
- **Expert users:** May resist reframing as questioning their competence; frame as "exploring together" not "correcting"
- **Frustrated users:** Need empathy first, reframing second; acknowledge their effort before redirecting

The process stays the same; the delivery changes.
