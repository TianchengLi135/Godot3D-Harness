---
name: prototype
description: Rapidly create a throwaway prototype to test a gameplay hypothesis — isolated from the main codebase, focused on feel over polish.
license: MIT
compatibility: opencode
---

# Prototype — Rapid Playable Test

## Purpose
Create a minimal, playable prototype to test a specific gameplay hypothesis. The goal is to answer a question (e.g., "Is this mechanic fun?") as fast as possible, without production code quality. Prototypes live in `prototypes/` and are NEVER merged into `scenes/`.

## When to Use
- Testing a new gameplay mechanic before building it properly
- Exploring a risky design idea that might not work
- User says "let's try something", "can we test this", "prototype [mechanic]"
- Before committing significant time to a feature

## The Prototype Rule
**Every prototype must have a falsifiable hypothesis.** Before writing a single line of code, define:

```
Hypothesis: [One sentence — what are we testing?]
Success looks like: [Specific, observable outcome]
Question answered when: [When can we stop and evaluate?]
```

Example:
```
Hypothesis: Wall-jumping creates satisfying traversal flow
Success looks like: Tester voluntarily chain-jumps 3+ walls
Question answered when: 5 minutes of play yields clear verdict
```

## Workflow

### Step 1: Define the Test
Ask the user:
- *"What specific gameplay question are you trying to answer?"*
- *"What would convince you this idea is worth building?"*
- *"What's the smallest version that would give you a clear answer?"*

Write down the hypothesis, success criteria, and stop condition.

### Step 2: Choose the Implementation Path

| Path | When to Use | Output |
|------|-------------|--------|
| **Godot Scene** | The mechanic requires 3D physics, input handling, or engine systems | `prototypes/<name>/` with .tscn + .gd |
| **Minimal Script** | Pure logic/algorithm test | `prototypes/<name>/test.gd` standalone |
| **Paper Analysis** | Design balance, economy, probability — no code needed | `prototypes/<name>/analysis.md` |

### Step 3: Build in the Prototype Sandbox

**CRITICAL**: ALL prototype files go in `prototypes/<prototype-name>/`. NEVER write to `scenes/`, `scripts/`, or `resources/`.

Prototype coding rules (relaxed):
- No `class_name` needed
- Hardcode values freely (no `@export var` required)
- Skip type hints if they slow you down
- Use `print()` for debugging liberally
- Comments explaining intent are better than clean code

Prototype directory structure:
```
prototypes/<prototype-name>/
├── README.md           # Hypothesis + results + verdict
├── test_scene.tscn     # The playable test
├── test_script.gd      # Minimal implementation
└── assets/             # Quick throwaway assets (no .import files)
```

### Step 4: Include a Reset Button
Every playable prototype should have:
- `R` key to reset the test to initial state
- On-screen text showing the hypothesis being tested
- A counter or metric tracking the success criteria

Minimal debug overlay:
```gdscript
# In _process():
#   var label = $DebugLabel
#   label.text = "Hypothesis: Wall-jump feels good\nWalls jumped: %d\nPress R to reset" % jump_count
```

### Step 5: Test and Evaluate

After the user playtests:
1. Ask: *"Did the prototype answer the question?"*
2. Ask: *"What surprised you?"*
3. Record the verdict in `prototypes/<name>/README.md`

### Step 6: Verdict

| Verdict | Meaning | Next Step |
|---------|---------|-----------|
| **PROCEED** | Hypothesis confirmed — build the real version | `/dev-story` with full quality |
| **PIVOT** | Some parts worked, others didn't — try a variation | New prototype with revised hypothesis |
| **KILL** | Didn't work — archive the idea | Move prototype to `prototypes/graveyard/` and note the lesson learned |

## Prototype Graveyard
Failed prototypes are valuable. Move them to `prototypes/graveyard/<name>/` with a brief note in the README about WHY it failed. This prevents re-exploring dead ends.

## Important
- The user's time is the limiting resource — optimize for fast answers, not good code
- A one-line prototype that clearly answers the question is infinitely better than a polished prototype that doesn't
- Never let prototype code leak into the main project
