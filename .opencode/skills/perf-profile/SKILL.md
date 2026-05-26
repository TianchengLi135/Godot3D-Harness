---
name: perf-profile
description: Profile Godot 3D performance — analyze draw calls, physics load, script bottlenecks, and provide actionable optimization recommendations.
license: MIT
compatibility: opencode
---

# Performance Profile — Godot 3D

## Purpose
Analyze Godot project performance, identify bottlenecks, and provide actionable optimization steps. Focuses on the three main performance dimensions: rendering, physics, and scripting.

## When to Use
- Game frame rate is below target (60 FPS for desktop, 30 FPS minimum)
- Before shipping — identify optimization opportunities
- After adding many new assets or systems
- User says "performance is bad", "lag", "low FPS", "optimize"

## Performance Targets

| Platform | Target FPS | Budget/Frame |
|----------|-----------|--------------|
| Desktop (high-end) | 120 FPS | 8.3 ms |
| Desktop (standard) | 60 FPS | 16.6 ms |
| Mobile | 30-60 FPS | 16-33 ms |
| Web Export | 60 FPS | 16.6 ms |

## Workflow

### Step 1: Gather Metrics

Instruct the user to enable Godot's debug tools:
- **Editor > Debugger > Monitors**: Check Frame Time, Physics Time, Draw Calls
- **Editor > Debugger > Profiler**: Record a frame for detailed function timing
- **Project Settings > Debug > Settings > Print FPS**: Enable `debug/settings/fps/force_fps` to see FPS in game

Key metrics to check:
```
Frame Time: _____ ms   (target: < 16.6ms for 60fps)
Physics Time: _____ ms  (target: < 5ms, or < 30% of frame)
Draw Calls: _____       (target: < 500 for desktop, < 100 for mobile)
Objects: _____          (total nodes in scene)
Physics Objects: _____  (RigidBody + CharacterBody count)
```

### Step 2: Categorize the Bottleneck

| Symptom | Probable Cause | Investigation |
|---------|---------------|---------------|
| High frame time, low physics | Rendering bottleneck | Check draw calls, shader complexity, shadow splits |
| High physics time | Physics bottleneck | Check rigid body count, collision shape complexity |
| Frame spikes (inconsistent) | Script bottleneck or GC | Check `_process()`/`_physics_process()` logic, object instantiation |
| FPS drops near complex scenes | Scene complexity | Count nodes, draw calls, lights in heavy areas |

### Step 3: Rendering Optimization

| Issue | Detection | Fix |
|-------|-----------|-----|
| **High draw calls** (>500) | Debugger > Monitors > Draw Calls | Combine meshes, use MultiMeshInstance3D, reduce unique materials |
| **Many unique materials** | Each material = separate draw call | Share materials across objects, use atlas textures |
| **Complex shaders** | Custom shader with many instructions | Use StandardMaterial3D when possible, simplify `light()` |
| **Too many lights** | Directional + many Omni/Spot lights | Bake static lights (LightmapGI), limit dynamic lights per scene |
| **Shadow cost** | 4 split CSM on all objects | Reduce `directional_shadow_split` count, disable shadows on small/static objects |
| **Transparency overdraw** | Many overlapping transparent objects | Reduce transparent object count, use `alpha_scissor` when possible |

#### MultiMeshInstance3D for Repeated Objects
```gdscript
# Instead of 1000 individual MeshInstance3D nodes:
var multimesh = MultiMeshInstance3D.new()
multimesh.multimesh = MultiMesh.new()
multimesh.multimesh.mesh = preload("res://assets/models/tree.glb")  # shared mesh
multimesh.multimesh.instance_count = 1000
multimesh.multimesh.visible_instance_count = -1
# Set transforms:
for i in 1000:
    multimesh.multimesh.set_instance_transform(i, random_tree_transform())
# Result: 1 draw call instead of 1000
```

### Step 4: Physics Optimization

| Issue | Detection | Fix |
|-------|-----------|-----|
| **Too many RigidBody3D** | Monitor > Physics Objects | Use StaticBody3D for non-moving objects, CharacterBody3D for NPCs |
| **Complex collision shapes** | Concave/trimesh shapes on moving objects | Use primitive shapes (box, sphere, capsule), only use trimesh on StaticBody3D |
| **Physics tick rate** | `physics_ticks_per_second` too high | Default 60 is fine; reduce to 30 for mobile |
| **Continuous CD everywhere** | `continuous_cd` on every body | Enable only on fast-moving critical objects (player, bullets) |
| **Large physics space** | Many objects far apart | Use `physics/3d/solver/contact_recycle_radius` to optimize distant contacts |

### Step 5: Script Optimization

| Issue | Detection | Fix |
|-------|-----------|-----|
| **Heavy `_process()`** | Profiler shows high function time | Move logic to `_physics_process()`, use timers/signals instead of per-frame checks |
| **`$NodePath` in hot loops** | String-based node lookup every frame | Cache with `@onready var` |
| **Object instantiation per frame** | `new()` or `instantiate()` every frame | Use ObjectPool or pre-instantiate in `_ready()` |
| **String operations in loops** | Concatenation, formatting, regex | Pre-compute, use StringName for identifiers |
| **`get_node()` in `sort_custom()`** | Node lookups during sort | Pre-compute sort keys in array of dictionaries |

#### Before/After: Polling → Signal-Driven
```gdscript
# Before: Polling (runs every frame)
func _process(_delta):
    if player.health <= 0:
        game_over()

# After: Signal-driven (runs only when health changes)
func _ready():
    player.health_depleted.connect(game_over)
```

### Step 6: Output Report

Produce a performance report in `docs/performance-<date>.md`:

```markdown
# Performance Report — YYYY-MM-DD

## Current State
- Frame Time: X ms (Y FPS)
- Physics Time: X ms
- Draw Calls: X
- Objects: X

## Bottleneck Analysis
- Primary: [Rendering/Physics/Scripting]
- Secondary: [Other]

## Quick Wins (low effort, high impact)
1. [Fix] — estimated gain: X ms
2. [Fix] — estimated gain: X ms

## Long-term Improvements
1. [Architecture change] — estimated effort: X days
2. [Asset optimization] — estimated effort: X hours

## Risk Items
- [Any optimization that might break gameplay]
```

### Performance Golden Rules
1. **Profile before you optimize** — never guess
2. **One change at a time** — measure impact of each change
3. **Don't optimize early** — working code > fast code (until it's not)
4. **Target the bottleneck** — optimizing rendering when physics is the problem wastes time
