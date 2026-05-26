---
name: dialogue-system
description: Design and implement branching dialogue systems in Godot — DialogueNode Resources, conversation trees, condition checking, and UI presentation.
license: MIT
compatibility: opencode
---

# Dialogue System — Godot Implementation

## Purpose
Design and implement a branching dialogue system for narrative-driven Godot games. Covers data structures (Resource-based dialogue trees), condition/flag checking, dialogue UI presentation, and integration with the game state.

## When to Use
- Building an NPC conversation system
- Implementing branching dialogue based on player choices
- Creating a Visual Novel-style dialogue presentation
- User says "dialogue system", "NPC conversations", "branching story"

## Architecture

### Core Data Structures

#### DialogueLine (single line of dialogue)
```gdscript
# resources/dialogue/dialogue_line.gd
class_name DialogueLine
extends Resource

@export var speaker: String = ""           # Character name or "Narrator"
@export_multiline var text: String = ""    # The actual spoken text
@export var voice_clip: AudioStream        # Optional voice acting
@export var facial_expression: String = "" # happy, sad, angry, neutral, surprised
```

#### DialogueChoice (player response option)
```gdscript
# resources/dialogue/dialogue_choice.gd
class_name DialogueChoice
extends Resource

@export var text: String = ""  # What the player says
@export var next_node: DialogueNode  # What happens when chosen
@export var condition: String = ""  # e.g., "has_item:ancient_sword", "skill_check:persuasion:15"
@export var condition_fail_message: String = ""  # Tooltip when choice is locked
@export var once: bool = false  # Choice disappears after use
```

#### DialogueNode (a point in the conversation)
```gdscript
# resources/dialogue/dialogue_node.gd
class_name DialogueNode
extends Resource

@export var id: String = ""
@export var lines: Array[DialogueLine] = []  # NPC speaks these in sequence
@export var choices: Array[DialogueChoice] = []  # Player options
@export var auto_advance: DialogueNode  # If no choices, auto-advance here
@export var on_enter: String = ""  # Script/flag to run (e.g., "give_item:sword", "set_flag:met_king")
@export var on_exit: String = ""   # Script/flag when leaving node
```

### DialogueManager Autoload
```gdscript
# scripts/autoload/dialogue_manager.gd
extends Node

signal dialogue_started(npc_id: String)
signal line_displayed(speaker: String, text: String)
signal choice_presented(choices: Array[DialogueChoice])
signal dialogue_ended

var current_node: DialogueNode
var dialogue_tree: DialogueNode  # Root node
var dialogue_history: Array = []  # For NPC memory of past conversations

func start_dialogue(dialogue_root: DialogueNode) -> void:
    dialogue_tree = dialogue_root
    current_node = dialogue_root
    dialogue_started.emit("")
    _advance()

func _advance() -> void:
    if current_node == null:
        dialogue_ended.emit()
        return
    
    # Run on_enter script
    _execute_script(current_node.on_enter)
    
    # Show lines
    for line in current_node.lines:
        line_displayed.emit(line.speaker, line.text)
    
    # Show choices or auto-advance
    var valid_choices = current_node.choices.filter(_check_choice_condition)
    if valid_choices.size() > 0:
        choice_presented.emit(valid_choices)
    elif current_node.auto_advance:
        current_node = current_node.auto_advance
        _advance()
    else:
        dialogue_ended.emit()

func select_choice(choice: DialogueChoice) -> void:
    dialogue_history.append(current_node.id)
    _execute_script(current_node.on_exit)
    current_node = choice.next_node
    _advance()

func _check_choice_condition(choice: DialogueChoice) -> bool:
    if choice.condition.is_empty():
        return true
    # Parse conditions: "has_flag:met_king", "has_item:sword", "not:has_flag:killed_guard"
    # Check against GameState
    return ConditionChecker.evaluate(choice.condition)

func _execute_script(script: String) -> void:
    # Parse and execute simple commands from the narrative designer
    # "give_item:sword", "set_flag:talked_to_merchant", "queue_free:npc_guard"
    pass
```

### Condition Checker
```gdscript
# Simple condition system for dialogue flags
class_name ConditionChecker
extends RefCounted

static func evaluate(condition: String) -> bool:
    if condition.is_empty():
        return true
    if condition.begins_with("not:"):
        return not evaluate(condition.substr(4))
    var parts = condition.split(":")
    match parts[0]:
        "has_flag":
            return GameState.has_flag(parts[1])
        "has_item":
            return Inventory.has_item(parts[1])
        "skill_check":
            return PlayerStats.get_skill(parts[1]) >= int(parts[2])
        "is_class":
            return PlayerStats.character_class == parts[1]
    return true
```

### Dialogue UI

#### Node Structure
```
CanvasLayer "DialogueLayer"
├── PanelContainer "DialogueBox" (bottom 30% of screen)
│   └── VBoxContainer
│       ├── Label "SpeakerName"
│       ├── RichTextLabel "DialogueText" (autowrap, bbcode enabled)
│       └── Control "Indicator" (▼ prompt to continue)
└── VBoxContainer "ChoicesContainer" (above dialogue box)
    └── [Dynamically added buttons for each choice]
```

#### UI Script
```gdscript
extends CanvasLayer

@onready var dialogue_box = $DialogueBox
@onready var speaker_label = $DialogueBox/SpeakerName
@onready var text_label = $DialogueBox/DialogueText
@onready var choices_container = $ChoicesContainer

func _ready():
    DialogueManager.line_displayed.connect(_show_line)
    DialogueManager.choice_presented.connect(_show_choices)
    DialogueManager.dialogue_ended.connect(_hide_dialogue)

func _show_line(speaker: String, text: String) -> void:
    dialogue_box.show()
    speaker_label.text = speaker if speaker else ""
    text_label.visible_characters = 0
    text_label.text = text
    
    # Typewriter effect
    var tween = create_tween()
    tween.tween_property(text_label, "visible_characters", text.length(), text.length() * 0.03)
    tween.finished.connect(func(): $Indicator.show())

func _show_choices(choices: Array[DialogueChoice]) -> void:
    for child in choices_container.get_children():
        child.queue_free()
    
    for choice in choices:
        var button = Button.new()
        button.text = choice.text
        button.pressed.connect(func(): DialogueManager.select_choice(choice))
        
        if not ConditionChecker.evaluate(choice.condition):
            button.disabled = true
            # Show condition fail message as tooltip
        
        choices_container.add_child(button)

func _hide_dialogue() -> void:
    dialogue_box.hide()
    for child in choices_container.get_children():
        child.queue_free()

func _input(event: InputEvent):
    if dialogue_box.visible:
        if event.is_action_pressed("ui_accept") and text_label.visible_characters >= text_label.text.length():
            # Advance to next line
            pass
        elif event.is_action_pressed("ui_accept"):
            # Skip typewriter to end
            text_label.visible_characters = text_label.text.length()
```

### Creating Dialogue Trees (Editor Workflow)

```
1. Create DialogueNode Resources (.tres) for each conversation point
2. Set up DialogueLine children for NPC speech
3. Create DialogueChoice children for player options
4. Chain nodes via auto_advance and next_node references
5. Export the root node and reference it from NPC scripts
```

### Integration with NPCs
```gdscript
# Player presses interact near NPC
func _on_interact():
    if is_npc_nearby():
        DialogueManager.start_dialogue(npc.dialogue_tree)
        # Disable player movement during dialogue
        PlayerController.set_process_input(false)
```

### Best Practices
- **Unique node IDs**: Use descriptive IDs like `"king_first_meeting"`, `"blacksmith_quest_given"`
- **Encapsulate flags**: Avoid stringly-typed flags; use enums or constants
- **Test all branches**: Use a debug panel to toggle flags and test obscured dialogue paths
- **Keep trees shallow**: Deeply nested dialogues are hard to maintain; use hub-and-spoke (many choices return to central node)
- **Localize-ready**: Put ALL visible text in DialogueLine/DialogueChoice Resources, not in code
