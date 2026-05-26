# Godot 3D Game Project — Agent Rules

## Project Stack
- **Engine**: Godot 4.x (GDScript primary, C# optional)
- **Rendering**: Forward+ (default), Compatibility mode for Web exports
- **Physics**: Jolt Physics (Godot 4.4+ default)
- **Version Control**: Git (`.godot/` and `*.uid` ignored)

## Directory Conventions
```
project/
├── scenes/            # .tscn scene files per feature
├── scripts/           # .gd GDScript files
│   ├── autoload/      # Global singletons (registered via Project Settings > Autoload)
│   ├── components/    # Reusable node scripts (health, inventory, interactable)
│   └── systems/       # Gameplay systems (combat, dialogue, quest)
├── resources/         # .tres custom resources (stats, items, dialogue trees)
├── assets/
│   ├── models/        # 3D models (.glb/.gltf preferred)
│   ├── textures/      # Albedo, normal, roughness maps
│   ├── materials/     # .tres material files
│   ├── shaders/       # .gdshader files
│   ├── audio/         # .ogg/.wav files
│   └── fonts/         # .ttf/.otf font files
├── design/            # GDDs, narrative docs, system designs
├── tests/             # GUT (GdUnit4) test suites
└── prototypes/        # Throwaway prototypes (isolated from scenes/)
```

## GDScript Coding Standards

### Naming
- **Files/Folders**: `snake_case` (e.g., `player_controller.gd`, `enemy_spawner/`)
- **Classes**: `PascalCase` (e.g., `class_name PlayerController`)
- **Functions**: `snake_case` (e.g., `func calculate_damage()`)
- **Variables**: `snake_case` (e.g., `var max_health: int`)
- **Constants**: `UPPER_SNAKE_CASE` (e.g., `const MAX_PLAYERS := 4`)
- **Signals**: `snake_case`, past tense for occurred events (e.g., `signal health_depleted`)
- **On-ready variables**: `@onready var sprite: Sprite3D = $Sprite3D`

### Style
- Always use **static typing** (`var speed: float = 10.0`, `func apply_damage(amount: int) -> void`)
- Prefer `:=` for constants and inferred-assigned values
- Signal connections: prefer editor-connecting for static scenes, `.connect()` for dynamic nodes
- No magic numbers — use `@export var` for tweakable values
- Group layer logic with `#region` / `#endregion` comments

### Performance
- Use `@export var resource: Resource` for data-driven design (no hardcoded arrays)
- Avoid `_process()` when `_physics_process()` or signals suffice
- Cache `@onready` node references, never use `$Node/Path` in hot loops
- Use `ObjectPool` or `preload()` for frequently instantiated scenes
- Limit draw calls: use `MeshInstance3D` merging, avoid per-object unique materials

### Common Pitfalls to Avoid
- Never call `get_tree().change_scene_to_file()` from signals that mutate the tree during processing
- Always `queue_free()` nodes, never `free()` (crashes on deferred operations)
- `_ready()` runs once per node — use `_enter_tree()`/`_exit_tree()` for add/remove logic
- Autoloads are loaded before `_ready()` — safe to access, but never depend on scene tree order
- `delta` in `_process()` is frame time in seconds, `_physics_process()` delta is fixed timestep
- Resource files (.tres) are shared by reference — modify a resource and ALL users see changes

## Signal Architecture
- **Upward** (child → parent): child emits signal, parent connects in `_ready()`
- **Downward** (parent → child): parent calls child methods directly
- **Cross-scene**: Use Autoload `EventBus` singleton as global signal mediator
- Signals should carry minimal data — prefer IDs over full objects

## Autoload Policy
- Only register truly global services as Autoloads
- Examples of valid Autoloads: `EventBus`, `SaveManager`, `AudioManager`, `GameState`
- Never use Autoloads for: temporary state, scene-specific logic, data that belongs in a Resource
- Maximum recommended Autoloads: 5-7

## MCP Server Integration
This project includes MCP servers for Godot editor control:
- **`godot`** (Coding-Solo/godot-mcp): Launch editor, run projects, capture debug output
- **`godot-docs`** (Nihilantropy/godot-mcp-docs): Search Godot API docs

Use the MCP tools when you need to:
- Create or modify Godot scenes programmatically
- Run the project and capture output for debugging
- Look up Godot API signatures and usage examples

## Included Skills
Run `/help` or check `.opencode/skills/` for the full skill catalog. Key workflows:
- `/start` — Begin a new session, auto-detect project stage
- `/setup-engine-godot` — Initialize or configure a Godot 4 project
- `/dev-story` — Implement a complete feature end-to-end
- `/brainstorm` — Creative ideation with MDA framework
- `/code-review` — GDScript code review with Godot-specific checks
- `/godot-scene-setup` — Configure 3D scenes (Camera3D, Environment, Lighting)
