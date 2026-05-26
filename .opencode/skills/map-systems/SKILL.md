---
name: map-systems
description: Map game system dependencies and interactions — identify all systems, their relationships, data flow, and potential conflicts before implementation.
license: MIT
compatibility: opencode
---

# Map Systems — Dependency & Interaction Mapping

## Purpose
Create a visual and logical map of all gameplay systems, their dependencies, data flow, and interactions. This prevents the "oh wait, that also needs to..." cascade during implementation.

## When to Use
- After completing initial design but before writing code
- When adding a new system to an existing game
- During architecture review to catch circular dependencies
- User says "how do these systems connect", "architecture planning", "system dependencies"

## Workflow

### Step 1: Inventory All Systems

List every gameplay system the game needs (current or planned):

```
Systems:
  - Player Controller (movement, input, camera)
  - Combat System (damage, hit detection, status effects)
  - Inventory System (items, equipment, weight)
  - Dialogue System (NPC conversations, branching)
  - Quest System (objectives, tracking, rewards)
  - Save/Load System (persistence, slots)
  - Audio System (SFX, music, ambiance)
  - UI System (HUD, menus, tooltips)
```

### Step 2: Classify by Layer

Sort systems into dependency layers (lower layers are foundations):

```
Layer 1 — Foundation (everything depends on these)
  EventBus (signals)
  SaveManager (persistence)
  GameState (global state)

Layer 2 — Core Systems (gameplay critical)
  Player Controller
  Physics / Collision
  Scene Manager

Layer 3 — Feature Systems (specific mechanics)
  Combat System
  Inventory System
  Dialogue System
  Quest System

Layer 4 — Presentation (user experience)
  Audio System
  UI System
  Camera Effects
  VFX / Particles

Layer 5 — Polish (nice to have — build last)
  Achievements
  Analytics
  Accessibility Options
```

### Step 3: Draw Dependency Graph

For each system, list:
- **Depends on**: What must exist before this works
- **Depended by**: What needs this system
- **Data flow**: What data goes in/out (signals, direct calls, shared state)

Example:
```
Combat System
├── Depends on: Player Controller (target), Physics (raycast), EventBus (signals)
├── Depended by: UI (health display), Audio (hit sounds), VFX (particles)
├── Data in:  Player stats, enemy configs, weapon data → events out: damage_dealt, entity_died
└── Data out: Signals → damage_dealt(amount, target), entity_died(id, position)
```

### Step 4: Detect Issues

Flag these problems:

| Issue | Symptom | Fix |
|-------|---------|-----|
| **Circular dependency** | A needs B, B needs A | Extract shared concern to Foundation layer |
| **Skip-level dependency** | Feature depends directly on Foundation, bypassing Core | Often fine, but check if Core should absorb it |
| **God system** | One system is depended on by everything | Split into sub-systems by responsibility |
| **Orphan system** | No other system depends on this | Maybe unnecessary? Or truly standalone (fine) |
| **Hidden dependency** | System uses another via string path, not explicit API | Use signals or typed references |

### Step 5: Priority Assignment

Assign each system a priority tier:

| Tier | Criteria | Examples |
|------|----------|----------|
| **MVP** | Game is unplayable without it | Player Controller, Physics, Basic UI |
| **Vertical Slice** | One complete playable segment | Combat, Basic AI, One level |
| **Alpha** | All core features playable, rough edges ok | All Core + Feature systems |
| **Full Vision** | Complete experience | Polish systems, accessibility, analytics |

### Step 6: Output

Produce a system map document in `design/systems-map.md`:

```markdown
# System Dependency Map

## Layer Overview
[Layer hierarchy]

## System Details
### Combat System
- **Layer**: Feature (3)
- **Priority**: Alpha
- **Depends on**: PlayerController, Physics, EventBus
- **Depended by**: UI, Audio, VFX
- **Key Signals**: damage_dealt(target, amount), entity_died(id)
- **Key Resources**: WeaponData (.tres), EnemyConfig (.tres)

## Dependency Graph
[ASCII art or mermaid diagram]

## Risk Areas
[Circular dependencies, god systems, etc.]
```
