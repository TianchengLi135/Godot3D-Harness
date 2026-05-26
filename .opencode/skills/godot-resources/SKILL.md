---
name: godot-resources
description: Design and manage Godot custom Resources (.tres) — data-driven design patterns, Resource types (Resource, Object), serialization, and best practices for item/stat/dialogue data.
license: MIT
compatibility: opencode
---

# Godot Resources — Data-Driven Design

## Purpose
Design custom Resource classes for data-driven game development in Godot 4. Resources are Godot's answer to scriptable objects — they separate data from behavior and enable designer-friendly workflows without touching code.

## When to Use
- Creating item/weapon/armor/potion definitions
- Defining character stats, enemy configurations, spawn tables
- Storing dialogue trees and quest data
- Any case where you're tempted to hardcode a dictionary or array
- User says "create a data class", "item system", "stats", "define [X] data"

## Core Concepts

| Type | File | Use |
|------|------|-----|
| **Resource** | `.tres` (text) or `.res` (binary) | Shared data asset, loaded by keyword |
| **Custom Resource Class** | `.gd` script with `extends Resource` | Typed data container with editor validation |

### Resource vs Dictionary
```gdscript
# Bad: Hardcoded data
const ITEMS = {
    "healing_potion": {"name": "Healing Potion", "heal": 25, "cost": 10},
    "mana_potion":    {"name": "Mana Potion",    "heal": 0,  "cost": 15},
}

# Good: Resource-based
# items/healing_potion.tres
# [gd_resource type="Resource" load_steps=2 format=3]
# [ext_resource type="Script" path="res://scripts/resources/item_data.gd" id="1"]
# [resource]
# script = ExtResource("1")
# item_name = "Healing Potion"
# heal_amount = 25
# cost = 10
```

## Workflow

### Step 1: Define the Resource Script

Create a GDScript class extending `Resource`:
```gdscript
# scripts/resources/item_data.gd
class_name ItemData
extends Resource

enum ItemType { CONSUMABLE, WEAPON, ARMOR, QUEST, MATERIAL }

@export var item_name: String = ""
@export var item_type: ItemType = ItemType.CONSUMABLE
@export var description: String = ""
@export var icon: Texture2D
@export var max_stack: int = 1
@export var sell_price: int = 0

# Type-specific properties (only relevant for certain types)
@export var heal_amount: int = 0         # Consumable
@export var damage: int = 0              # Weapon
@export var defense: int = 0             # Armor

func get_display_name() -> String:
    return item_name

func can_use(_user: Node3D) -> bool:
    return item_type == ItemType.CONSUMABLE

func use(user: Node3D) -> void:
    if heal_amount > 0:
        if user.has_method("heal"):
            user.heal(heal_amount)
```

### Step 2: Create Resource Instances

Resources are created via the Godot Editor or programmatically:
```gdscript
# Create a new resource in code
var potion = ItemData.new()
potion.item_name = "Healing Potion"
potion.item_type = ItemData.ItemType.CONSUMABLE
potion.description = "Restores 25 HP"
potion.heal_amount = 25
potion.sell_price = 10

# Save to file
ResourceSaver.save(potion, "res://resources/items/healing_potion.tres")

# Load from file
var loaded_potion = load("res://resources/items/healing_potion.tres") as ItemData
```

### Step 3: Nested Resources

Resources can reference other resources:
```gdscript
# scripts/resources/character_stats.gd
class_name CharacterStats
extends Resource

@export var character_name: String = ""
@export var max_health: int = 100
@export var base_damage: int = 10
@export var speed: float = 5.0
@export var starting_items: Array[ItemData] = []  # Array of ItemData resources
```

### Step 4: Validate Data

Use `@export` hints for editor validation:
```gdscript
@export_range(1, 999) var max_stack: int = 1       # Slider in inspector
@export_enum("Common", "Uncommon", "Rare", "Epic", "Legendary") var rarity: String = "Common"
@export_flags("Fire", "Ice", "Lightning", "Poison") var element_flags: int  # Bitflags
@export_multiline var description: String = ""
@export_file("*.png, *.svg") var icon_path: String  # File picker

# Custom validation in _validate_property or get/set
@export var heal_amount: int = 0:
    set(value):
        heal_amount = max(0, value)  # Never negative
```

### Step 5: Resource Database (Registry)

For managing large collections of resources:
```gdscript
# scripts/autoload/item_registry.gd
extends Node

const ITEMS_DIR := "res://resources/items/"
var items: Dictionary = {}  # item_id → ItemData

func _ready():
    _load_all_items()

func _load_all_items():
    var dir = DirAccess.open(ITEMS_DIR)
    if dir:
        dir.list_dir_begin()
        var file_name = dir.get_next()
        while file_name != "":
            if file_name.ends_with(".tres"):
                var item = load(ITEMS_DIR + file_name) as ItemData
                items[item.item_name.to_snake_case()] = item
            file_name = dir.get_next()

func get_item(id: String) -> ItemData:
    return items.get(id, null)
```

### Step 6: Common Resource Patterns

#### Stats with Modifiers
```gdscript
class_name CharacterStats
extends Resource

@export var base_health: int
var health_multiplier: float = 1.0  # Runtime modifiers (not @export)

func get_effective_health() -> int:
    return int(base_health * health_multiplier)
```

#### Loot Table
```gdscript
class_name LootEntry
extends Resource

@export var item: ItemData
@export var weight: float = 1.0  # Higher = more likely
@export var min_count: int = 1
@export var max_count: int = 1

# Used by LootTable resource:
# @export var entries: Array[LootEntry] = []
```

#### Dialogue Tree
```gdscript
class_name DialogueNode
extends Resource

@export var speaker: String
@export_multiline var text: String
@export var choices: Array[DialogueChoice] = []
@export var next_node: DialogueNode  # Auto-advance if no choices
```

## Resource Best Practices

- **`.tres` for text-based**: Human readable, git-friendly, diff-able (small files)
- **`.res` for binary**: Large data, faster loading (textures, meshes use .res)
- Resource files are **shared by reference** — if two nodes load the same .tres, they share the EXACT same object. Use `.duplicate()` if you need a copy:
  ```gdscript
  var my_stats = base_stats.duplicate()  # Now mine to modify
  ```
- Resources can cache runtime data but should NOT store transient state
- Use `Resource.take_over_path()` to update the file path after creating programmatically
- `load()` caches resources — second load returns same instance. Use `ResourceLoader.load()` with cache options to bypass

## Anti-Patterns
- Storing player state in Resources (use dictionaries or custom save data)
- Circular references between Resources (ItemData references QuestData references ItemData)
- Using Resource for per-instance mutable data (use plain Node properties)
- Over-relying on Resource for data that changes every frame (performance cost)
