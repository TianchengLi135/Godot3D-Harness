---
name: godot-autoload
description: Audit and design Godot Autoload singletons — review existing autoloads for anti-patterns, suggest architecture improvements, and create new autoload scripts following best practices.
license: MIT
compatibility: opencode
---

# Godot Autoload — Singleton Architecture

## Purpose
Audit, design, and refactor Godot Autoload singletons. Autoloads are powerful but easy to abuse — this skill ensures your global services are clean, minimal, and maintainable.

## When to Use
- Creating a new global service (EventBus, SaveManager, GameState)
- Reviewing existing autoloads for bloat or anti-patterns
- Debugging issues caused by autoload coupling
- User says "add an autoload", "global manager", "should this be an autoload?"

## The Autoload Litmus Test

Before adding a new autoload, ask these 3 questions:

1. **Does EVERY scene need this?** If only 3 out of 10 scenes use it, it shouldn't be an autoload — use composition instead.
2. **Could this be a Resource loaded on demand?** Lots of "manager" autoloads are just data containers. A `.tres` resource file is often better.
3. **Does this hold transient state that should survive scene changes?** If yes → candidate for autoload. If no → keep it local.

## Autoload Audit Workflow

### Step 1: List Existing Autoloads

Read `project.godot` to find all registered autoloads:
```
[autoload]
EventBus="*res://scripts/autoload/event_bus.gd"
SaveManager="*res://scripts/autoload/save_manager.gd"
GameState="*res://scripts/autoload/game_state.gd"
```

### Step 2: Classify Each Autoload

| Category | Example | Verdict |
|----------|---------|---------|
| **Pure Signal Bus** | EventBus (only signals, no state) | Always valid |
| **System Service** | AudioManager, SceneManager, SaveManager | Usually valid |
| **Global State** | GameState, PlayerData | Valid but keep small |
| **Utility Functions** | MathHelper, Utils | **Anti-pattern** — use static functions or Resources |
| **Scoped Manages Only** | EnemyManager (only combat scenes need it) | **Anti-pattern** — should be in-scene or composition |
| **Data Cache** | ItemDatabase (just loads Resources) | **Anti-pattern** — use Resource registry pattern |

### Step 3: Smell Detection

Flag these autoload anti-patterns:

| Smell | Problem | Fix |
|-------|---------|-----|
| **God Object** (>500 lines, 10+ methods) | Single point of failure, hard to test | Split into focused autoloads by responsibility |
| **Circular dependency** (A depends on B depends on A) | Crashes on startup | Extract shared dependency to third autoload or Resource |
| **Scene references** (autoload holds refs to scene nodes) | Dangling references after scene change | Use signals, IDs, or per-scene managers |
| **`_process` in autoload** | Runs every frame, always — even in menus | Minimize or remove, use signals/polling sparingly |
| **Autoload storing player state** | State survives scene changes but not save/load gracefully | Move to GameState with explicit save/load hooks |
| **Too many autoloads** (>7-8) | Context overhead, hard to reason about | Audit and merge or demote |

### Step 4: Autoload Template

When creating a new valid autoload:
```gdscript
# scripts/autoload/[name].gd
extends Node

# === Signals (public events) ===
signal something_happened(data: Dictionary)

# === Private State ===
var _internal_state: Dictionary = {}

# === Public API ===
func do_something() -> void:
    pass

func get_data(key: String) -> Variant:
    return _internal_state.get(key, null)

# === Lifecycle ===
func _ready():
    # Initialize — autoloads are added to tree before first scene's _ready()
    pass

# === Reset (for "New Game" or test cleanup) ===
func reset():
    _internal_state.clear()
```

### Step 5: Best Practices Summary

- **Maximum 7 autoloads** — if you need more, your architecture needs refactoring
- **Autoload script path**: Always in `scripts/autoload/` directory
- **Register with `*` prefix**: `"*res://scripts/autoload/event_bus.gd"` ensures it loads even without being in a scene
- **Never reference scene tree**: Autoload code should work in ANY scene
- **No `@export var` on autoloads**: They have no inspector, use constants or configuration Resources
- **Provide a `reset()` method**: Essential for "New Game" and test fixtures
- **Document signals in #region blocks**: Makes the autoload self-documenting

## Valid Autoload Examples

### EventBus (ALWAYS valid)
```gdscript
extends Node
# Pure signal relay — zero state, zero logic, pure communication
signal player_died
signal level_completed(level_id: String, time_seconds: float)
```

### SaveManager
```gdscript
extends Node
# Encapsulates file I/O, valid because every scene may need to save
func save_game(slot: int) -> void: ...
func load_game(slot: int) -> void: ...
func delete_save(slot: int) -> void: ...
```

### AudioManager
```gdscript
extends Node
# Centralized audio — valid because audio should not cut during scene transitions
func play_sfx(sfx_id: String) -> void: ...
func play_music(track_id: String, crossfade: float = 1.0) -> void: ...
```

## When NOT to Autoload

```gdscript
# BAD: Utility functions as autoload
# Instead, make these static functions in a class_name script:
class_name MathHelper
static func lerp_vector3(a: Vector3, b: Vector3, t: float) -> Vector3:
    return Vector3(lerpf(a.x, b.x, t), lerpf(a.y, b.y, t), lerpf(a.z, b.z, t))

# BAD: Data-only autoload
# Instead, make a Resource registry loaded on demand:
var item_registry = load("res://resources/item_registry.tres")

# BAD: Scene-specific manager as autoload
# Instead, use composition — add as child of the relevant scene:
# MyCombatScene → CombatManager (Node, not autoload)
```
