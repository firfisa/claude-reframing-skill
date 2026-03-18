# Claude Reframing Skill

A Claude Code skill that breaks through cognitive boundaries by **validating and reframing problems before solving them**.

## The Problem

AI effectiveness is capped by the user's cognitive boundaries. Users ask questions inside their existing mental models — they miss better approaches they don't know about, and can only evaluate answers within their own expertise.

This creates a closed loop:
```
User's limited framing → AI answers what was asked → User thinks it's good → Wrong problem solved
```

## What This Skill Does

The `/reframe` skill forces problem validation before solution generation. It:

- **Detects X-Y problems** — when you're asking about your proposed solution instead of your actual goal
- **Applies 8 expert lenses** — Domain Expert, Systems Thinker, Pragmatist, Architect, End User, Contrarian, Adjacent Domain, Future Self
- **Surfaces what you don't know you don't know** — the approaches and framings you wouldn't think to ask about
- **Validates the problem, then solves it** — never jumps to implementation until the right problem is confirmed

## Installation

```
/plugin install claude-reframing-skill@firfisa
```

Or browse for it in `/plugin > Discover`.

## Usage

The skill auto-triggers when Claude detects:
- Solution-framing in your request ("how do I fix X with Y...")
- Tool-specific constraints ("make an Excel formula that...")
- Signs of an X-Y problem

You can also invoke it explicitly:

```
/reframe [your problem description]
```

## The Process

1. **Surface** — paraphrase what you asked, confirm understanding
2. **Probe** — find the underlying intent behind the request
3. **Lenses** — apply 2-3 expert perspectives relevant to your domain
4. **Reframe** — present 2-3 alternative problem framings with a recommendation
5. **Align** — lock in the agreed framing, then transition to solving

Fast path for trivial tasks — no overhead when it's not needed.

## License

MIT
