---
name: godot-physics
description: Configure and debug Godot 3D physics — Jolt physics setup, collision layers/masks, raycasting, CharacterBody3D movement, and physics optimization.
license: MIT
compatibility: opencode
---

# Godot Physics — 3D

## Purpose
Configure, debug, and optimize 3D physics in Godot 4. Covers the Jolt physics engine, collision setup, character controllers, raycasting, and common physics pitfalls.

## When to Use
- Setting up physics for a new project
- Debugging collision issues (objects passing through, not colliding)
- Configuring character movement (CharacterBody3D)
- Setting up raycasting, area detection, or physics queries
- Optimizing physics performance
- User says "add physics", "collision not working", "character controller"

## Physics Engine

Godot 4.4+ defaults to **JoltPhysics3D**. Verify in `project.godot`:
```
[physics]
3d/physics_engine="JoltPhysics3D"
```

Jolt advantages over GodotPhysics3D:
- Better stack stability (piles of crates don't explode)
- Improved trimesh collision (complex terrain)
- Soft body support (cloth, ropes)
- Faster broad-phase for large worlds

## Workflow

### Step 1: Collision Layers & Masks

This is the #1 source of "why don't these collide?" bugs. Draw the layer table:

| Layer # | Name | Belongs To | Collides With |
|---------|------|-----------|---------------|
| 1 | Player | Player, player bullets | World, enemies, pickups, triggers |
| 2 | Enemy | Enemies, enemy bullets | World, player, player bullets |
| 3 | World | Static geometry | All physics |
| 4 | Pickup | Collectible items | Player |
| 5 | Trigger | Detection zones | Player, enemies |

Implementation:
```gdscript
# Define layers as constants
const LAYER_PLAYER: int = 1
const LAYER_ENEMY: int = 2
const LAYER_WORLD: int = 3
const LAYER_PICKUP: int = 4
const LAYER_TRIGGER: int = 5

# On a player body:
$CollisionShape3D.collision_layer = 1 << (LAYER_PLAYER - 1)
$CollisionShape3D.collision_mask = (1 << (LAYER_WORLD - 1)) | (1 << (LAYER_ENEMY - 1)) | (1 << (LAYER_PICKUP - 1))
```

Bit math quick reference:
- `collision_layer` = what this object IS (bits set = layers it belongs to)
- `collision_mask` = what this object CAN HIT (bits set = layers it can collide with)
- Layer N → bit position = `1 << (N - 1)`
- Multiple layers → OR the bits: `(1 << 0) | (1 << 2)` for layers 1 and 3

### Step 2: CharacterBody3D Setup

Standard player/character controller template:
```gdscript
extends CharacterBody3D

@export var walk_speed: float = 5.0
@export var sprint_speed: float = 8.0
@export var jump_velocity: float = 4.5
@export var gravity: float = ProjectSettings.get_setting("physics/3d/default_gravity")
@export var mouse_sensitivity: float = 0.002

func _physics_process(delta: float) -> void:
    # Gravity
    if not is_on_floor():
        velocity.y -= gravity * delta
    
    # Jump
    if Input.is_action_just_pressed("jump") and is_on_floor():
        velocity.y = jump_velocity
    
    # Horizontal movement
    var input_dir = Input.get_vector("move_left", "move_right", "move_forward", "move_back")
    var direction = (transform.basis * Vector3(input_dir.x, 0, input_dir.y)).normalized()
    
    if direction:
        var speed = sprint_speed if Input.is_action_pressed("sprint") else walk_speed
        velocity.x = direction.x * speed
        velocity.z = direction.z * speed
    else:
        velocity.x = move_toward(velocity.x, 0, walk_speed)
        velocity.z = move_toward(velocity.z, 0, walk_speed)
    
    move_and_slide()
```

CharacterBody3D best practices:
- Always check `is_on_floor()` before allowing jump
- Use `move_toward()` for smooth deceleration, not `lerp()`
- `move_and_slide()` applies `floor_stop_on_slope`, `floor_max_angle`, and `floor_snap_length` — tune in inspector
- Call `move_and_slide()` ONLY in `_physics_process()`, never `_process()`
- Use `up_direction = Vector3.UP` for standard gravity

### Step 3: Raycasting

#### Single Raycast (instant)
```gdscript
func raycast_to(target: Vector3) -> Dictionary:
    var space_state = get_world_3d().direct_space_state
    var query = PhysicsRayQueryParameters3D.create(global_position, target)
    query.collision_mask = 1 << (LAYER_WORLD - 1)  # Only collide with world
    query.exclude = [self]  # Don't hit self
    return space_state.intersect_ray(query)
```

#### RayCast3D Node (continuous)
```gdscript
@onready var ray: RayCast3D = $RayCast3D

func _physics_process(_delta):
    ray.target_position = Vector3(0, -2, 0)  # 2m downward
    if ray.is_colliding():
        var ground_normal = ray.get_collision_normal()
        var hit_point = ray.get_collision_point()
        var hit_body = ray.get_collider()
```

### Step 4: Area3D for Detection

```gdscript
# DoorTrigger — detects player entering zone
extends Area3D

func _ready():
    body_entered.connect(_on_body_entered)
    body_exited.connect(_on_body_exited)

func _on_body_entered(body: Node3D):
    if body.is_in_group("player"):
        # Open door, show prompt, etc.
        pass

func _on_body_exited(body: Node3D):
    if body.is_in_group("player"):
        pass
```

Area3D use cases:
- **body_entered/exited**: Detecting characters entering a zone
- **area_entered/exited**: Detecting overlapping areas (two triggers)
- **overlapping_bodies**: Get all bodies currently inside (check at any time)
- **gravity_point**: Make Area3D a gravity zone (with `gravity_space_override`)

### Step 5: RigidBody3D

Use RigidBody3D for physics-driven objects (crates, ragdolls, projectiles):
```gdscript
# Apply force to a rigid body
func push_crate(rigid_body: RigidBody3D, direction: Vector3, strength: float):
    rigid_body.apply_central_impulse(direction * strength)

# Lock axes (prevent tipping)
$RigidBody3D.axis_lock_angular_x = true
$RigidBody3D.axis_lock_angular_z = true
```

### Step 6: Physics Performance

| Issue | Symptom | Fix |
|-------|---------|-----|
| Too many RigidBody3D | Low FPS when many objects | Use CharacterBody3D for NPCs, StaticBody3D for non-moving |
| Large collision shapes | Objects collide from far away | Use compound shapes, keep simple |
| Complex trimesh collisions | Lag on terrain/concave surfaces | Use convex decomposition or multiple primitive shapes |
| Physics tick too fast | Stutter, missed collisions | Increase `physics/common/physics_ticks_per_second` default is 60 |
| Jitter on moving platforms | Visual stutter | Move platform in `_physics_process`, player uses `move_and_slide()` |

### Step 7: Debugging Physics

Visual debugging:
```
Debug > Visible Collision Shapes  (in editor 3D viewport)
Debug > Visible Navigation
```

Script debugging:
```gdscript
# Print collision info on each slide
func _physics_process(_delta):
    move_and_slide()
    for i in get_slide_collision_count():
        var collision = get_slide_collision(i)
        print("Collided with: ", collision.get_collider().name)
        print("Normal: ", collision.get_normal())
```

## Common Physics Bugs

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Objects pass through each other | High speed + thin collider | Enable `continuous_cd` on RigidBody3D, use `move_and_slide()` on CharacterBody3D |
| Can't climb slopes | `floor_max_angle` too low | Set `floor_max_angle` to 45-60 degrees |
| Stuck on edges | Collision shape catches corners | Use capsule shape for characters, not box |
| Jittery movement | Movement code in `_process()` | Move physics code to `_physics_process()` |
| Collision not detected | Wrong layer/mask | Check both `collision_layer` AND `collision_mask` on both objects |
| Raycast always hits nothing | Collision mask = 0 | Set `collision_mask` on ray query |
