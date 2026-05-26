---
name: godot-animation
description: Design and implement animations in Godot 4 — AnimationPlayer, AnimationTree, BlendTree, AnimationNodeStateMachine, and skeletal animation setup.
license: MIT
compatibility: opencode
---

# Godot Animation System

## Purpose
Guide the setup and implementation of the Godot 4 animation pipeline: AnimationPlayer for keyframe animation, AnimationTree for blending and state machines, and proper Skeleton3D + AnimationPlayer integration for character rigs.

## When to Use
- Setting up character animations (idle, walk, run, jump, attack...)
- Creating cutscenes or scripted sequences
- Building complex animation blending (aim offsets, speed-based blends)
- UI animations and tween effects
- User says "animate [thing]", "blend animations", "animation state machine"

## Core Concepts

| Component | Purpose | When to Use |
|-----------|---------|-------------|
| **AnimationPlayer** | Stores and plays named animations | Simple one-shot or looping animations |
| **AnimationTree** | Blends between animations, state machines | Character locomotion, complex blending |
| **AnimationNodeBlendTree** | Root node for blending parameters | Inside AnimationTree |
| **AnimationNodeStateMachine** | State-based animation transitions | Character movement states |
| **AnimationNodeBlend2/3** | Linear/interpolate between animations | Idle↔Walk based on speed |
| **AnimationNodeOneShot** | Play once then return | Attack, hit react, jump |
| **Tween** | Code-driven property animation | UI animations, simple scripted motions |

## Workflow

### Step 1: Determine Animation Needs

Ask: *"What do you need to animate?"*

| Need | Recommended Approach |
|------|---------------------|
| Simple one-shot (jump, attack) | AnimationPlayer + AnimationNodeOneShot in AnimationTree |
| Locomotion blending (idle↔walk↔run) | AnimationTree + BlendTree + Blend2 nodes |
| Complex state machine (combat, stealth, vehicle) | AnimationTree + StateMachine + transitions |
| UI fade/move/scale | Tween in script |
| Cutscene / scripted camera | AnimationPlayer on timeline |
| Procedural (IK, physics-based) | SkeletonModification3D + code |

### Step 2: AnimationPlayer Setup (Simple Case)

For simple animations (items, UI, environment):
```gdscript
# Create animations in editor OR via script:
var anim_player = AnimationPlayer.new()
add_child(anim_player)

var anim = Animation.new()
anim.length = 1.0
anim.loop_mode = Animation.LOOP_LINEAR

# Add keyframes
var track_idx = anim.add_track(Animation.TYPE_VALUE)
anim.track_set_path(track_idx, ".:position")
anim.track_insert_key(track_idx, 0.0, Vector3(0, 0, 0))
anim.track_insert_key(track_idx, 0.5, Vector3(0, 2, 0))
anim.track_insert_key(track_idx, 1.0, Vector3(0, 0, 0))

anim_player.add_animation("bob", anim)
anim_player.play("bob")
```

### Step 3: AnimationTree Setup (Character Locomotion)

#### Prerequisites
1. `Skeleton3D` with properly skinned mesh
2. AnimationPlayer with imported animations (idle, walk, run, jump)
3. AnimationTree node as child of the same parent as AnimationPlayer

#### Basic Locomotion BlendTree Structure
```
AnimationTree
├── Tree Root: AnimationNodeBlendTree
│   ├── AnimationNodeBlendSpace2D "Locomotion"
│   │   ├── Animation "Idle"   at (0, 0)
│   │   ├── Animation "Walk"   at (1, 0)
│   │   └── Animation "Run"    at (1.5, 0)
│   └── Output→Locomotion
```

Code to drive the blend:
```gdscript
@onready var anim_tree: AnimationTree = $AnimationTree
@onready var state_machine: AnimationNodeStateMachinePlayback

func _ready():
    anim_tree.active = true

func _physics_process(_delta):
    var velocity = get_velocity()
    var speed = velocity.length()
    anim_tree.set("parameters/Locomotion/blend_position", Vector2(speed, 0))
```

### Step 4: State Machine Setup (Complex Character)

For characters with multiple states (ground, air, combat):
```
AnimationNodeStateMachine "States"
├── Ground (AnimationNodeBlendTree)
│   ├── BlendSpace2D for Idle/Walk/Run
│   └── Transitions: → Air (when not on floor), → Attack (on input)
├── Air (AnimationNodeBlendTree)
│   ├── Blend2: Jump / Fall (based on velocity.y)
│   └── Transitions: → Ground (on landing)
├── Attack (AnimationNodeOneShot)
│   └── Transitions: → Ground (on finish)
```

State machine code:
```gdscript
func _physics_process(_delta):
    var playback = anim_tree.get("parameters/States/playback") as AnimationNodeStateMachinePlayback
    var current = playback.get_current_node()
    
    if is_on_floor() and current != "Ground":
        playback.travel("Ground")
    elif not is_on_floor() and current == "Ground":
        playback.travel("Air")

func attack():
    var playback = anim_tree.get("parameters/States/playback") as AnimationNodeStateMachinePlayback
    playback.travel("Attack")
```

### Step 5: Common Animation Parameters

For BlendTree-driven animations, standardize these parameter names:
```
parameters/Locomotion/blend_position     → Vector2 (speed_x, speed_z) for BlendSpace2D
parameters/Movement/speed                → float for Blend2 (idle↔move)
parameters/States/playback               → AnimationNodeStateMachinePlayback reference
parameters/OneShot/request               → AnimationNodeOneShot trigger
parameters/OneShot/active                → bool (is one-shot playing?)
parameters/add_upper_body/blend_amount   → float (layer blending 0–1)
```

### Step 6: Animation Import Settings

When importing character animations (FBX/GLTF), check:
- `Animation > Storage`: Set to `Files` for .anim files (enables reuse across scenes)
- `Animation > Save To File`: Enable and set path `assets/animations/`
- `Animation > Optimizer`: Enable for mobile/web targets
- `Skin > Use External Skeleton`: Enable and reference skeleton file for shared skeleton

### Step 7: Root Motion

If animations include root displacement (walk/run forward):
```gdscript
func _physics_process(_delta):
    # Apply root motion delta to the character
    var root_motion = anim_tree.get_root_motion_position()
    velocity = root_motion / get_physics_process_delta_time()
    move_and_slide()
```

## Tween Usage (UI + Simple Effects)

For non-character animations, prefer Tweens:
```gdscript
# Simple fade
var tween = create_tween()
tween.tween_property($Sprite, "modulate:a", 0.0, 1.0)

# Sequenced animation
var tween = create_tween()
tween.set_parallel(false)
tween.tween_property($Panel, "position", Vector2(100, 100), 0.5)
tween.tween_property($Panel, "modulate", Color.RED, 0.3)
tween.tween_callback(_on_animation_finished)

# Easing
tween.set_ease(Tween.EASE_OUT)
tween.set_trans(Tween.TRANS_BACK)
```

## Common Gotchas
- AnimationTree must have `active = true` to drive animations (AnimationPlayer is overridden)
- `.anim` files from `Save To File` are shared — modifying them affects ALL scenes using that animation
- AnimationPlayer's `playback_process_mode` affects when animation tracks update (Idle/Physics/Manual)
- `advance(0)` is needed after changing animate properties to see changes immediately
- Root motion extraction requires `Animation > Root Motion Track` to be set on import
