---
name: godot-scene-setup
description: Set up a properly configured 3D scene in Godot 4 — Camera3D, Environment, Lighting, WorldEnvironment, and physics colliders. Use when creating any new 3D scene.
license: MIT
compatibility: opencode
---

# Godot 3D Scene Setup

## Purpose
Guide the creation of a properly configured 3D scene from scratch. Ensures correct lighting, camera setup, environment settings, and physics groundwork — avoiding the "why is everything black/gray" Godot beginner trap.

## When to Use
- Creating a new 3D scene (gameplay level, menu, test room)
- User says "create a scene", "setup a level", "make a 3D room"
- Debugging visual issues: scene too dark, missing sky, no shadows

## Scene Types

| Type | Key Nodes | Use Case |
|------|-----------|----------|
| **Gameplay Level** | Node3D root, WorldEnvironment, DirectionalLight3D + Camera3D | Playable levels |
| **Test/Debug Room** | Node3D root, WorldEnvironment, simple MeshInstance3D floor | Quick functionality tests |
| **UI Scene** | Control root, CanvasLayer | 2D UI overlays |
| **Main Menu** | Control root, VBoxContainer | Title/menu screens |

## Workflow

### Step 1: Determine Scene Type
Ask: *"What kind of 3D scene are you creating?"*

### Step 2: Node Hierarchy Template

For a standard gameplay level:
```
Node3D (root, rename to "Level")
├── WorldEnvironment
│   └── Environment (resource)
│       ├── background: Sky
│       ├── ambient_light: Color + energy
│       ├── glow: enabled
│       └── tonemap: ACES
├── DirectionalLight3D (main sun)
│   ├── shadow_enabled: true
│   ├── rotation: (-45, 30, 0) for angled sunlight
│   ├── light_energy: 1.0
│   └── light_color: warm white (1.0, 0.95, 0.85)
├── Camera3D
│   ├── current: true (or handled by controller)
│   ├── near: 0.05 (prevents clipping near walls)
│   └── far: 500 (adjust based on level scale)
├── StaticBody3D "Ground"
│   ├── MeshInstance3D (PlaneMesh or BoxMesh)
│   └── CollisionShape3D (WorldBoundaryShape3D or BoxShape3D)
└── Node3D "PlayerSpawn" (marker position)
```

### Step 3: Environment Configuration

Guide through these settings. Present best-practice defaults, user overrides:

#### Sky
```
# Godot 4.4+: ProceduralSkyMaterial on Sky node
# Earlier: PanoramaSkyMaterial with an HDR panorama texture
Resource: ProceduralSkyMaterial
  sky_top_color: Color(0.4, 0.6, 1.0)
  sky_horizon_color: Color(0.6, 0.7, 1.0)
  ground_bottom_color: Color(0.2, 0.15, 0.1)
  sun_angle_max: 90
```

#### Lighting
```
ambient_light_source: background (inherit from sky)
# For indoor/dark scenes:
ambient_light_source: color
ambient_light_color: Color(0.05, 0.05, 0.08) # very dark
ambient_light_energy: 0.3
```

#### Post-Processing
```
glow_enabled: true (for emissive materials, magic effects)
adjustment_enabled: true
  brightness: 1.0
  contrast: 1.05
  saturation: 1.1
tonemap_mode: aces_fitted (cinematic color grading)
```

### Step 4: Lighting Setup

For outdoor daytime:
```gdscript
DirectionalLight3D settings:
  light_energy: 1.0–2.0
  light_color: warm (#FFE8C0 → Color(1.0, 0.91, 0.75))
  shadow_enabled: true
  shadow_mode: SHADOW_PARALLEL_4_SPLITS (CSM for large outdoor areas)
  directional_shadow_split_1: 0.1
  directional_shadow_split_2: 0.3
  directional_shadow_split_3: 0.6
```

For indoor/dark:
- Add multiple OmniLight3D or SpotLight3D nodes with limited range
- Set `light_energy: 0.5–1.5` and `light_range: 5–15`
- Bake static lighting if performance is a concern (LightmapGI)

### Step 5: Physics Ground
```gdscript
StaticBody3D "Ground":
  CollisionShape3D:
    shape: WorldBoundaryShape3D  # Infinite flat plane at y=0
    # OR BoxShape3D for finite ground
    shape: BoxShape3D
    size: Vector3(100, 0.1, 100)
```

### Step 6: Camera Best Practices
- Default camera position: `Vector3(0, 5, 10)` looking at origin
- For third-person: place Camera3D behind player with spring arm
- For first-person: Camera3D as child of CharacterBody3D, at eye height (~1.7 Y)
- Always set `near` < 0.1 to avoid clipping when near walls
- Use `fov: 75` for standard gameplay, `fov: 90–110` for fast-paced

### Step 7: Verify
1. List the scene file path and node count
2. Remind user: the scene only becomes playable after adding a Player node/controller
3. If godot MCP is available, offer to create the scene via MCP

## Common Issues & Fixes

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Scene pitch black | No light or environment | Add DirectionalLight3D + WorldEnvironment |
| Sky missing | Environment background not set | Set `environment/background/mode = Sky` |
| Objects glowing white | No tonemap | Set `tonemap_mode = aces_fitted` |
| No shadows | Shadow not enabled on light | Set `shadow_enabled = true` on DirectionalLight3D |
| Physics objects fall forever | No ground collider | Add StaticBody3D with CollisionShape3D |
