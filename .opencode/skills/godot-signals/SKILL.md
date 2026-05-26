---
name: godot-signals
description: Design and review Godot signal/event architectures — proper signal flow (upward/downward/cross-scene), EventBus patterns, and anti-pattern detection.
license: MIT
compatibility: opencode
---

# Godot Signals — Event Architecture

## Purpose
Help design, implement, and review signal-based communication in Godot projects. This skill ensures that your project's signal architecture is clean, debuggable, and avoids the most common Godot spaghetti-code traps.

## When to Use
- Designing a new system that needs cross-node communication
- Reviewing existing signal wiring
- Debugging signal-related bugs (duplicate connections, wrong call order)
- User says "wire these together", "connect [A] to [B]", "how should these nodes communicate"

## Core Principles

### The Three Communication Directions

```
┌─────────────────────────────┐
│  Parent Node                │
│  ┌───────────────────────┐  │
│  │  Child Node 1         │  │
│  │  emits: signal foo    │  │  ← UPWARD: child emits signal, parent connects
│  └───────────────────────┘  │
│  calls: child.method()      │  → DOWNWARD: parent calls child methods directly
│  ┌───────────────────────┐  │
│  │  Child Node 2         │  │
│  └───────────────────────┘  │
└─────────────────────────────┘

CROSS-SCENE: EventBus autoload ↔ any node in any scene
```

### Rule of Thumb
| Direction | Mechanism | When |
|-----------|-----------|------|
| **Upward** (child → parent) | Signal + `connect()` | Child notifies parent of state changes |
| **Downward** (parent → child) | Direct method call | Parent controls child behavior |
| **Sibling** (child ↔ child) | Route through parent OR EventBus | Siblings rarely talk directly |
| **Cross-scene** (SceneA → SceneB) | EventBus Autoload | Global events |

## Workflow

### Step 1: Understand the Signal Need
Ask: *"Which two nodes need to communicate, and what relationship do they have?"*

Identify the relationship:
- **Parent-child**: One directly contains the other in the scene tree
- **Sibling**: Same parent, different children
- **Cross-scene**: Different scenes entirely
- **Temporal**: One node may not exist when the other emits (use EventBus)

### Step 2: Signal Definition

For each signal, define:
```gdscript
signal <name>(<typed_parameters>)
```

Naming conventions:
- Past tense for completed events: `item_collected`, `enemy_died`, `level_loaded`
- Present continuous for ongoing: `health_changing`, `loading_progress`
- Imperative for requests: `request_pause`, `request_save`

Always type parameters:
```gdscript
# Good
signal damage_taken(amount: int, source: Node3D, type: StringName)

# Bad
signal damage_taken(amount, source, type)
```

### Step 3: Connection Method

| Method | When to Use | Code |
|--------|-------------|------|
| **Editor connection** | Static scenes, known node paths | Right-click node → Connect in editor |
| **`_ready()` connect** | Dynamic connections, code clarity | `$ChildNode.signal_name.connect(_on_child_signal)` |
| **Signal bus** | Cross-scene, many listeners | `EventBus.player_died.connect(_on_player_died)` |
| **`call_deferred()`** | When emitting during physics/process | `target.call_deferred("method_name", args)` |

### Step 4: Anti-Pattern Detection

Review the signal design for these common Godot traps:

| Anti-Pattern | Problem | Fix |
|-------------|---------|-----|
| **Signal chains** (A→B→C→D) | Brittle, hard to debug, call order fragile | Use EventBus, have D listen directly |
| **Deep upward bubbling** (child→parent→grandparent) | Every parent must forward signal | Use EventBus or `%UniqueName` |
| **Emit during queue_free** | Node freed before signal handlers run | Use `call_deferred("queue_free")` or emit before freeing |
| **Connect in _process** | Creates new connections every frame | Always connect in `_ready()` or `_enter_tree()` |
| **Disconnected listener** (Object freed but signal still connected) | Errors in debug, silent failure in release | Connect with `CONNECT_ONE_SHOT` or disconnect in `_exit_tree()` |
| **Signal with too much data** | Coupled, fragile API | Pass IDs, not full objects |
| **"God signal"** (one signal for everything with string enum) | Kills static typing benefits | Create separate typed signals |

### Step 5: EventBus Pattern

If the user needs an EventBus, guide them through creating it.
If EventBus already exists, suggest new signals to add.

#### EventBus Best Practices
- Keep signals organized in #region blocks by domain:
```gdscript
#region Player
signal player_spawned(player: Node3D)
signal player_died(killer_id: String)
#endregion

#region Combat
signal damage_dealt(target: Node3D, amount: int, type: String)
signal enemy_killed(enemy_type: String, position: Vector3)
#endregion
```
- EventBus should extend `Node`, nothing more (no `_process`, no state)
- Listeners connect in `_ready()`, disconnect in `_exit_tree()` (or use `CONNECT_ONE_SHOT`)
- Each signal should have exactly one emitter, many listeners — if you need many emitters, the design may be wrong

### Step 6: Verification

Output a signal wiring table:

```
Signal                  Emitter             Listener            Method
──────                  ───────             ────────            ──────
damage_taken            $HitArea             PlayerController    _on_damage_taken
player_died             EventBus             UIManager           _show_game_over
player_died             EventBus             AudioManager        _play_death_sound
item_collected          $ItemPickup          Inventory           _add_item
```

## Signal Refactoring Checklist
When reviewing existing signal code:
- [ ] All signals have typed parameters
- [ ] No signal chains (max 1 hop)
- [ ] No `connect()` in `_process()`
- [ ] EventBus has no game state, only signals
- [ ] Listeners disconnect when appropriate or use `CONNECT_ONE_SHOT`
- [ ] Signal names follow conventions (past tense for events)
- [ ] No more than 5-7 autoloads registered
