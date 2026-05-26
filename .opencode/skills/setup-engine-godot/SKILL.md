---
name: setup-engine-godot
description: Initialize or configure a Godot 4 3D project — create directory structure, configure autoloads, input map, project settings, and verify engine version compatibility.
license: MIT
compatibility: opencode
---

# Setup Engine — Godot 4

## Purpose
Initialize a new Godot 4 3D project or audit/configure an existing one. Ensures the project structure follows conventions, autoloads are properly set up, input maps are defined, and project settings are optimized for 3D development.

## When to Use
- Creating a brand new Godot 4 project
- Inheriting an existing project that needs standardization
- After major Godot version upgrade (3.x → 4.x)
- When project settings seem broken or non-standard

## Workflow

### Phase 1: Detect Current State

1. Check for `project.godot` in project root
2. If it exists, read it to determine:
   - Godot version (`config/features=PackedStringArray("4.x")`)
   - Renderer (`rendering/renderer/rendering_method`)
   - Physics engine (`physics/3d/physics_engine`)
3. If it does NOT exist, this is a fresh project — proceed to Phase 2

### Phase 2: Create Directory Structure

If directories are missing, create them (NEVER delete existing content):

```
scenes/
scripts/
  autoload/
  components/
  systems/
resources/
assets/
  models/
  textures/
  materials/
  shaders/
  audio/
  fonts/
design/
tests/
prototypes/
```

### Phase 3: Configure project.godot

Guide the user through these settings. Present each as a recommendation, wait for approval:

#### Renderer
```
[rendering]
renderer/rendering_method="forward_plus"  # For 3D projects
environment/defaults/default_clear_color=Color(0.1, 0.1, 0.15, 1)
```

#### Physics
```
[physics]
3d/physics_engine="JoltPhysics3D"  # Godot 4.4+ default, better performance
```

#### Input Map
Suggest these common Godot 3D input actions (user confirms which they need):

```
move_forward:  W, Up
move_back:     S, Down
move_left:     A, Left
move_right:    D, Right
jump:          Space
interact:      E
sprint:        Shift
pause:         Escape
ui_accept:     Enter
ui_cancel:     Escape
```

#### Window Settings
```
[display]
window/size/viewport_width=1920
window/size/viewport_height=1080
window/stretch/mode="canvas_items"  # or "viewport" for true 3D
```

### Phase 4: Autoload Setup

Suggest these standard autoloads (user picks which they need):

| Autoload | Script Path | Purpose |
|----------|------------|---------|
| `EventBus` | `scripts/autoload/event_bus.gd` | Global signal mediator for cross-scene communication |
| `SaveManager` | `scripts/autoload/save_manager.gd` | Save/load game state to disk |
| `AudioManager` | `scripts/autoload/audio_manager.gd` | Centralized audio playback with bus routing |
| `GameState` | `scripts/autoload/game_state.gd` | Current game state (inventory, progress, settings) |
| `SceneManager` | `scripts/autoload/scene_manager.gd` | Scene transitions with loading screen support |

For each Autoload the user selects:
1. Create the script file at the specified path
2. Create the minimal GDScript skeleton with `extends Node` and typed signals
3. Instruct the user to register it in: Project > Project Settings > Autoload

Example skeleton for EventBus:
```gdscript
extends Node

# === Gameplay Signals ===
signal player_spawned(player_node: Node3D)
signal player_died
signal enemy_killed(enemy_type: String, position: Vector3)
signal item_collected(item_id: String)
signal dialogue_started(npc_id: String)
signal dialogue_ended

# === UI Signals ===
signal ui_opened(ui_name: String)
signal ui_closed(ui_name: String)
signal game_paused
signal game_resumed
```

### Phase 5: Version Compatibility Check

1. Run `git log --oneline -1` to find the latest commit
2. Check if `project.godot` references a different Godot version than installed
3. If upgrading across major versions:
   - Warn about GDScript 2.0 changes (Godot 3.x → 4.x):
     - `export var` → `@export var`
     - `onready var` → `@onready var`
     - `get_node()` → `$NodePath` or `%UniqueName`
     - `connect()` API signature changed
   - Suggest using Godot's built-in project converter first

### Phase 6: Verify

1. List the created/modified files
2. Summarize what was configured
3. Remind the user to open the project in Godot Editor to verify everything compiles
4. If godot MCP is available, offer to run the project

## Godot-Specific Knowledge Base

### Recommended Godot 4 Versions
- **Stable projects**: Latest Godot 4.x stable
- **Cutting edge**: Latest Godot 4.x dev snapshot (has latest features but less stable)
- **Web export**: Use Compatibility renderer, not Forward+

### renderer/rendering_method Options
- `forward_plus` — Best for 3D, supports SDFGI, volumetric fog, clustered lighting (default for 3D)
- `mobile` — Optimized for mobile/Web, reduced feature set
- `gl_compatibility` — Legacy OpenGL, max compatibility, minimal features

### Common Gotchas
- `.godot/` folder contains editor state — NEVER commit it
- `.uid` files are auto-generated — add to `.gitignore`
- `project.godot` file uses INI-like format — be careful with nested section syntax
- JoltPhysics3D requires Godot 4.4+ (earlier versions use GodotPhysics3D or need manual Jolt addon)
