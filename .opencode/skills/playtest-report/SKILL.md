---
name: playtest-report
description: Conduct a structured playtest session and produce an actionable report — document observations, identify issues, and turn feedback into prioritized tasks.
license: MIT
compatibility: opencode
---

# Playtest Report — Structured Feedback

## Purpose
Record and analyze playtest sessions to produce actionable feedback. Turns subjective impressions ("combat feels sluggish") into objective observations and concrete improvement tasks.

## When to Use
- After a playtest session (self-test or someone else played)
- When a prototype or feature is ready for evaluation
- User says "I played it and...", "here's what I think", "feedback on [feature]"
- Before planning the next sprint (playtest results inform priorities)

## Playtest Types

| Type | Tester | Goal |
|------|--------|------|
| **Self-test** | You (the developer) | Catch obvious bugs, verify implementation |
| **Friend/family test** | Non-developer, friendly | First impressions, usability issues |
| **Target audience** | Someone in your game's demographic | Validate design assumptions, difficulty |
| **Blind test** | Tester with no prior knowledge | Test onboarding, discoverability, tutorial |

## Workflow

### Step 1: Define Test Goals

Before the playtest session, decide:

- *What are we testing?* (one specific feature, or the whole game?)
- *What question are we trying to answer?* (Is the tutorial clear? Is combat satisfying?)
- *What's the target playtime?* (5 min, 30 min, "until they quit or finish"?)

### Step 2: Set Up the Test Environment

Prepare:
- Build configuration: Player not too over/under-powered
- Starting point: Beginning of game, specific level, or specific save state
- Instructions: What to tell the tester (or nothing, for blind tests)

### Step 3: Observe (Don't Intervene)

Critical rules for watching someone play:
- **Don't explain** — watch where they get stuck, it's data
- **Don't apologize** — "Sorry that's a bug we know about" invalidates their feedback
- **Note silences** — where do they pause? frustration? confusion?
- **Note smiles** — what delighted them? what did they do twice?

### Step 4: Structured Debrief

After the session, ask these questions (one at a time):

1. **First impression**: *"What's the first word that comes to mind?"*
2. **Best moment**: *"What was the most fun thing?"*
3. **Worst moment**: *"What was frustrating or confusing?"*
4. **Missing feature**: *"What did you wish you could do but couldn't?"*
5. **Confusion points**: *"Was there anything you didn't understand?"*
6. **Would continue**: *"If this was a full game, would you keep playing?"*

### Step 5: Producing the Report

Save to `docs/playtests/YYYY-MM-DD-<description>.md`:

```markdown
# Playtest Report — YYYY-MM-DD

## Session Info
- Tester: [Name or "Self-test"]
- Build: [commit hash or build version]
- Duration: [X minutes]
- Test Type: [Self / Friend / Blind]

## Goals
[What were we testing?]

## Observations
### What Worked
1. [Observation] → [Why it mattered]
2. [Observation]

### What Didn't Work
1. [Observation] → [Why it's a problem] → [Severity: Critical/Major/Minor]
2. [Observation]

### Surprises
[Anything unexpected — good or bad]

## Tester Quotes
- "[Direct quote]"
- "[Another quote]"

## Action Items
| Priority | Task | Category | Notes |
|----------|------|----------|-------|
| P0 (must fix) | [Task] | Bug | Blocks progression |
| P1 (this sprint) | [Task] | UX | Confusing for 3/3 testers |
| P2 (backlog) | [Task] | Polish | Nice to have |

## Verdict
[PROCEED / PIVOT / KILL — is this design direction working?]
```

### Step 6: Key Metrics to Track

For objective measurement across sessions:
- **Time to first death** (too easy/hard?)
- **Completion rate** (% who finished the test)
- **Feature discovery rate** (% who found/used a specific mechanic)
- **Frustration events** (count of "I don't know what to do" moments)

## Self-Testing Protocol

When you are testing your own work:
1. **Wait 24 hours** after implementing before testing (fresh eyes)
2. **Play like a player**, not a developer (don't avoid known edge cases)
3. **Record the session** (even just a screen capture — you'll miss things live)
4. **Test with different inputs**: Keyboard/mouse AND controller
5. **Test edge cases intentionally**: What if player runs backwards? What if they spam the button?
