---
name: godot-ui
description: Design and implement Godot 4 UI systems — Control nodes, themes, responsive layouts, signals, and common game UI patterns (HUD, menus, inventory).
license: MIT
compatibility: opencode
---

# Godot UI — Control Node System

## Purpose
Design and implement user interfaces in Godot 4 using the Control node system. Covers layout, theming, responsive design, and common game UI patterns.

## When to Use
- Building HUD, menus, inventory screens, dialogue boxes
- Creating a UI theme with consistent styling
- Making UI responsive to different screen sizes
- User says "UI", "HUD", "menu", "inventory screen", "dialogue box"

## Core Concepts

| Node | Purpose |
|------|---------|
| **Control** | Base class for all UI — rectangle with anchors, margins, and input |
| **Container** (VBox, HBox, Grid) | Auto-arranges children |
| **Label** | Displays text |
| **Button** | Clickable button |
| **TextureRect** | Displays textures/icons |
| **Panel** | Colored/styled rectangle background |
| **ProgressBar** | Fill bars (health, loading) |
| **MarginContainer** | Adds padding around child |
| **ScrollContainer** | Scrollable area |
| **Popup / PopupMenu** | Modal dialogs |
| **Theme** | Stylesheets for consistent look |

## Workflow

### Step 1: UI Structure — Choose Layout Strategy

| Pattern | When to Use | Structure |
|---------|-------------|-----------|
| **HUD Overlay** | In-game stats, crosshair | CanvasLayer → Control root |
| **Full Menu Screen** | Inventory, quest log, map | CanvasLayer → PanelContainer → VBoxContainer |
| **Modal Dialog** | Confirmations, detail views | Popup → VBoxContainer |
| **Floating Panel** | Tooltips, floating health bars | Panel (anchored to 3D position) |

### Step 2: Responsive Layout with Anchors

Use anchors, NOT fixed pixel positions:
```gdscript
# Anchors reference:
# Left anchor   = 0.0 (left edge)
# Right anchor  = 1.0 (right edge)
# Top anchor    = 0.0 (top edge)
# Bottom anchor = 1.0 (bottom edge)

# Example: Full-screen panel
$Panel.anchor_left = 0.0
$Panel.anchor_right = 1.0
$Panel.anchor_top = 0.0
$Panel.anchor_bottom = 1.0

# Example: Bottom-center (HUD element)
$Crosshair.anchor_left = 0.5
$Crosshair.anchor_right = 0.5
$Crosshair.anchor_top = 0.5
$Crosshair.anchor_bottom = 0.5
$Crosshair.offset_left = -32  # Half-width adjusted
$Crosshair.offset_top = -32
```

### Step 3: Containers for Automatic Layout

Always use containers — avoid manually positioning children:
```gdscript
# Vertical menu layout
VBoxContainer:
  Label "Main Menu" (size_flags_horizontal: SIZE_FILL)
  Button "Start Game" (size_flags_horizontal: SIZE_FILL)
  Button "Options" (size_flags_horizontal: SIZE_FILL)
  Button "Quit" (size_flags_horizontal: SIZE_FILL)

# Grid inventory (6 columns)
GridContainer:
  columns = 6
  # Add children dynamically:
  for item in inventory.items:
      var slot = preload("res://scenes/ui/inventory_slot.tscn").instantiate()
      grid.add_child(slot)
      slot.set_item(item)
```

Container size flags:
- `SIZE_FILL` — Expand to fill available space
- `SIZE_EXPAND` — Take extra space when container has it
- `SIZE_SHRINK_CENTER` — Center if smaller than container
- `SIZE_SHRINK_BEGIN` — Align to start

### Step 4: Theme System

Create a consistent Theme resource:
```gdscript
# themes/default_theme.tres defines:
#  - Default font (ttf size, color)
#  - Button styles (normal, hover, pressed, disabled)
#  - Panel styles (background color, border radius)
#  - Label colors and sizes
#  - Scrollbar and slider styles
```

Apply theme to UI root:
```gdscript
$UIRoot.theme = preload("res://assets/themes/default_theme.tres")
```

Theme inheritance — `BaseType` defines defaults for all Controls, `Label` overrides for labels only.

### Step 5: Common UI Patterns

#### HUD with Health Bar
```gdscript
# HUD scene structure:
CanvasLayer
├── Control "HUD" (full-screen anchors)
│   ├── TextureRect "Crosshair" (center, anchored)
│   ├── HBoxContainer "TopBar"
│   │   ├── ProgressBar "HealthBar" (max=100, value=player.hp)
│   │   ├── Label "HealthText" (text="100/100")
│   │   └── Control (spacer, SIZE_EXPAND)
│   └── VBoxContainer "BottomBar" (bottom-anchored)
│       └── Label "AmmoText" (text="30/30")

# Script:
func update_health(current: int, max_hp: int):
    $HealthBar.max_value = max_hp
    $HealthBar.value = current
    $HealthText.text = "%d/%d" % [current, max_hp]
```

#### Dialogue Box
```gdscript
# Dialogue scene structure:
CanvasLayer
├── PanelContainer "DialogueBox" (bottom 25% of screen)
│   └── VBoxContainer
│       ├── Label "SpeakerName" ("Bold" font, larger)
│       └── Label "DialogueText" (autowrap enabled)

func show_dialogue(speaker: String, text: String):
    $DialogueBox.visible = true
    $SpeakerName.text = speaker
    $DialogueText.text = text
    # Typewriter effect:
    var tween = create_tween()
    $DialogueText.visible_characters = 0
    tween.tween_property($DialogueText, "visible_characters", text.length(), text.length() * 0.05)
```

#### Pause Menu
```gdscript
func _input(event: InputEvent):
    if event.is_action_pressed("pause"):
        get_tree().paused = not get_tree().paused
        $PauseMenu.visible = get_tree().paused
        if get_tree().paused:
            Input.set_mouse_mode(Input.MOUSE_MODE_VISIBLE)
        else:
            Input.set_mouse_mode(Input.MOUSE_MODE_CAPTURED)
```

### Step 6: Keyboard & Controller Navigation

Set up focus neighbors for controller/gamepad support:
```gdscript
# In editor: Node dock > Focus > Neighbor (Top/Bottom/Left/Right)
# Or via code:
$ButtonStart.focus_neighbor_bottom = $ButtonOptions.get_path()
$ButtonOptions.focus_neighbor_top = $ButtonStart.get_path()
$ButtonOptions.focus_neighbor_bottom = $ButtonQuit.get_path()

# Grab initial focus:
$ButtonStart.grab_focus()
```

### Step 7: Performance Tips

- **Visibility over remove**: Set `visible = false` instead of `queue_free()` for frequently toggled UI
- **Theme overrides** are cheaper than individual style changes
- **`visible_characters`** for typewriter effect (avoids string manipulation)
- **`disabled = true`** for inactive buttons (includes visual feedback via theme)
- Avoid `_process()` polling of UI — use signals from game state instead:
  ```gdscript
  # Good: signal-driven
  player.health_changed.connect(_update_health)
  
  # Bad: polling
  func _process(_delta):
      $HealthBar.value = player.health  # Runs every frame!
  ```
