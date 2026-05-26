---
name: start
description: Session onboarding wizard — detect project stage, restore context, and guide the user to the right workflow. Use at the start of every session.
license: MIT
compatibility: opencode
---

# Start — Session Onboarding

## Purpose
Guide the user through project orientation at the start of a new session. Detect the current development stage, restore context from previous work, and suggest the next appropriate workflow skill.

## When to Use
- User starts a new OpenCode session in the project
- User says "let's get started", "where do I begin", "what should I do next"
- After a long break from the project
- After running `/project-stage-detect`

## Workflow

### Step 1: Greet and Assess
Ask the user one question at a time. Do NOT ask all at once.

Ask: *"What brings you here today?"* with these options:
1. **Starting fresh** — new game idea, blank project
2. **Continuing work** — resuming an existing feature
3. **Reviewing** — want feedback on existing work
4. **Stuck / debugging** — something broke, need help
5. **Planning** — want to map out next steps

### Step 2: Route to Correct Workflow

| User Answer | Route To |
|------------|----------|
| Starting fresh | `/brainstorm` (if no clear idea) or `/setup-engine-godot` (if ready to start) |
| Continuing work | `/dev-story` (if implementing) or `/perf-profile` (if optimizing) |
| Reviewing | `/code-review` (code) or `/design-review` (design docs) or `/playtest-report` (playtest feedback) |
| Stuck / debugging | `/systematic-debugging` (from obra/superpowers) — diagnose first, fix second |
| Planning | `/sprint-plan` (if scheduling work) or `/map-systems` (if designing architecture) |

### Step 3: Context Restore
Before routing to the specific workflow:

1. **Read `AGENTS.md`** — already loaded, but confirm rules are understood
2. **Check git log** — `git log --oneline -5` to see recent work
3. **Scan `design/`** — list any existing GDD files
4. **Scan `prototypes/`** — list any existing prototypes
5. **Report findings** — brief summary: "I see you have 3 recent commits, 2 design docs, and 1 prototype. It looks like you're working on [system X]."

### Step 4: Transition
Once context is restored and direction is clear, load the appropriate skill and begin.

## Important
- Never ask "what should you do" — always present concrete options based on project state
- One question at a time — don't overwhelm with too many choices
- Suggest, don't command — user has final say on direction
