---
name: narrative-to-godot
description: Convert novel chapters into Godot game design — extract characters, plot beats, settings, and dialogue into structured game assets (Resources, scenes, GDD sections).
license: MIT
compatibility: opencode
---

# Narrative to Godot — Novel Adaptation Pipeline

## Purpose
Transform novel content into structured game development assets. Extract characters as data models, plot arcs as quest chains, settings as 3D scenes, and dialogue as branched conversation trees.

## When to Use
- Adapting an existing novel or story into a game
- User provides chapter text and wants game-ready design
- User says "turn this chapter into a game level", "gameify this story"

## Workflow

### Step 1: Chapter Analysis

Read the provided chapter text and extract:

#### Characters
```
Name: [Character name]
Role: [Protagonist / Antagonist / Sidekick / NPC / Mentioned]
Traits: [Key personality traits, appearance notes]
Skills/Abilities: [Relevant to gameplay — combat, social, magic, crafting]
Motivation: [What do they want? How does this drive the plot?]
Status: [Alive / Dead / Unknown — at this chapter's end]
```

#### Plot Beats
```
Beat 1: [What happens — one sentence]
  Type: [Action / Dialogue / Discovery / Choice / Revelation]
  Characters involved: [Who drives this beat]
  Setting: [Where does it happen]
  Emotional tone: [Tense / Sad / Triumphant / Mysterious / Light-hearted]

Beat 2: ...
```

#### Settings
```
Location: [Name]
Type: [Indoor / Outdoor / Dungeon / Town / Abstract]
Description: [Visual details for scene building]
Mood: [Lighting, weather, atmosphere]
Gameplay relevance: [Exploration, combat arena, dialogue hub, transition]
```

### Step 2: Game System Mapping

For each extracted element, map to a Godot system:

| Narrative Element | Godot Mapping |
|------------------|---------------|
| **Character** | `CharacterData` Resource (.tres) — stats, abilities, relationship graph |
| **Plot Beat** | Quest objective — `QuestData` Resource or `QuestManager` task |
| **Dialogue** | `DialogueNode` Resource — branching conversation tree |
| **Setting** | 3D scene (.tscn) — Camera3D, Environment, Lighting per mood |
| **Choice Point** | Branching path in dialogue or level design |
| **Item/Artifact** | `ItemData` Resource — inventory object with narrative context |
| **Conflict** | Combat encounter or puzzle — enemy placement, win condition |

### Step 3: Character → Game Data

Generate a structured character Resource:
```gdscript
# resources/characters/<name>.tres
class_name CharacterData
extends Resource

@export var display_name: String = ""
@export var role: String = ""  # protagonist, antagonist, ally, npc
@export_multiline var description: String = ""
@export var base_stats: CharacterStats  # reference to stats resource
@export var faction: String = ""
@export var starting_abilities: Array[String] = []

# Narrative flags
@export var is_recruitable: bool = false
@export var can_die: bool = false
@export var relationship_default: int = 0  # -100 to 100
```

### Step 4: Plot → Quest Chain

For each major plot arc, create a quest structure:
```
Quest Chain: [Arc Name]
├── Quest 1: [Beat] → Objective: [Gameplay task] → Reward: [Item/ability/unlock]
├── Quest 2: [Beat] → Objective: [Gameplay task]
├── ...
└── Quest N: [Beat] → Objective: [Boss fight / Choice / Revelation]
```

### Step 5: Setting → Scene Design

For each key location, produce a scene spec:
```markdown
## Scene: [Location Name]

### Layout
- Size: [Small room / Medium area / Open world zone]
- Flow: [Linear / Hub-based / Open exploration]
- Landmarks: [Key visual features for player orientation]

### Lighting & Environment
- Time of day: [Morning / Noon / Evening / Night / Indoor artificial]
- Sky: [Clear / Overcast / Stormy / Underground]
- Ambient light color: [hex color]
- Fog: [None / Light / Heavy — distance]

### Gameplay Elements
- Enemy types: [List or "None — safe zone"]
- Interactable objects: [Chests, levers, NPCs, lore items]
- Navigation: [Walkable, climbable, swim-able areas]

### Audio
- Ambiance: [Wind, water, crowd murmur, silence, music track]
- Music: [Track name or mood description]
```

### Step 6: Dialogue Extraction

Convert narrative dialogue into game-ready conversations:
```
[NPC Name]: "[Dialogue line]"
  Context: [What just happened / player action that triggered this]
  Tone: [Friendly / Hostile / Fearful / Sarcastic / Formal]
  Branches:
    - If player is allied → "[Friendly variant]"
    - If player betrayed → "[Hostile variant]"
    - If player has [item] → "[Special line acknowledging item]"
```

### Step 7: Output

Save outputs to `design/narrative/`:
```
design/narrative/
├── chapter-N-analysis.md     # Chapter analysis (characters, beats, settings)
├── characters/
│   ├── <char-name>.md        # Character profile → used for CharacterData Resource
├── quests/
│   └── <arc-name>.md         # Quest chain design
├── settings/
│   └── <location-name>.md    # Scene design spec
└── dialogue/
    └── <scene-name>.md       # Extracted dialogue with branching
```

### Adaptation Principles
- **Respect the source**: Keep what fans love, adapt what doesn't fit interactive media
- **Show, don't tell**: Internal monologue → environmental storytelling, character animation
- **Give agency**: Passive protagonist? Give the player meaningful choices
- **Pacing**: Novels control pacing; games need space for player exploration between beats
- **Cut wisely**: Not every scene works in a game — focus on the interactive moments
