---
name: dev-story
description: Implement a complete feature or user story end-to-end — from reading design docs through writing GDScript code to verifying the implementation works.
license: MIT
compatibility: opencode
---

# Dev Story — Feature Implementation

## Purpose
Implement a complete, shippable feature from a user story or design document. This is the core "write code" skill that bridges design and implementation with Godot-specific practices.

## When to Use
- User has a clear feature specification (from GDD, user story, or `/design-system`)
- User says "implement [feature]", "build [system]", "code [mechanic]"
- After completing a design review and ready to build

## Prerequisites
Before coding, verify these exist. If missing, suggest creating them first.

1. **Design document** — At minimum, a description of what to build. Ideally a GDD section from `/design-system`
2. **Architecture context** — If the feature touches multiple systems, a system map from `/map-systems`
3. **Clear acceptance criteria** — What "done" looks like

If prerequisites are missing, pause and ask: *"I need a bit more clarity before I start coding. Would you like to do a quick design pass first with `/design-system`?"*

## Workflow

### Step 1: Understand the Work

Read the relevant design documents. Summarize your understanding:
- What gameplay mechanic is being added/changed?
- Which scripts, scenes, and resources will be touched?
- What are the edge cases?

Confirm with the user before writing any code.

### Step 2: Plan the Implementation

List the files you'll create or modify, organized by type:

```
New files:
  scenes/player/player_controller.tscn
  scripts/systems/combat_system.gd
  resources/items/healing_potion.tres

Modified files:
  scripts/autoload/event_bus.gd          — Add combat signals
  resources/player/player_stats.tres     — Add combat stats
```

For each file, note:
- **Scene files**: Node hierarchy and attached scripts
- **Script files**: Class structure, signals, exports, core methods
- **Resource files**: Type, properties, default values

### Step 3: Implement (In Order of Dependencies)

Build from bottom up — resources first, then scripts, then scenes:

1. **Resources** (.tres): Create data assets (stats, items, dialogue)
2. **Autoload changes**: Add signals/state to global singletons
3. **Component scripts**: Reusable node scripts
4. **System scripts**: Gameplay systems
5. **Scene files**: Wire everything together with nodes and signals

For each script file:

- Follow AGENTS.md GDScript coding standards strictly
- Use static typing on ALL variables and function signatures
- Prefer `@export var` for designer-tweakable values
- Use `@onready var` for child node references
- Add `signal` declarations at the top of the class
- Include brief `class_name` if the script is referenced elsewhere

Example skeleton:
```gdscript
class_name CombatSystem
extends Node3D

signal combat_started
signal combat_ended(victor: String)
signal damage_dealt(target: Node3D, amount: int, type: String)

@export var base_damage: int = 10
@export var critical_chance: float = 0.15

@onready var hit_area: Area3D = $HitArea

func apply_damage(target: Node3D, amount: int) -> void:
    pass
```

### Step 4: Signal Wiring

For each scene file created:
1. Draw the node tree (parent → child relationships)
2. List which signals connect to which methods
3. Prefer editor-connected signals for static scenes (via `.connect()` in `_ready()`)
4. Use EventBus autoload for cross-scene communication

### Step 5: Verify

After implementation:

1. **Static check**: Read through all files, verify:
   - No hardcoded magic numbers (use `@export var`)
   - All variables typed
   - No `free()` calls (use `queue_free()`)
   - No circular signal connections that could stack overflow
2. **MCP test**: If godot MCP is available, run the project and capture output
3. **Summary**: List all files created/modified with brief description of each

### Step 6: Suggest Next Steps

After a successful implementation, suggest:
- `/code-review` — Review the implementation quality
- `/playtest-report` — If the feature is playable, record playtest notes
- Next story in the sprint — If working from a plan

## Important
- Never implement without confirming the plan with the user first
- Never write to files outside the project structure conventions
- If unsure about Godot API, use the godot-docs MCP to look it up before guessing
- When modifying existing files, read them FIRST to understand current state
