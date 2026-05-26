---
name: design-system
description: Design a single gameplay system in detail — produce a structured Game Design Document (GDD) section with mechanics, dynamics, aesthetics, edge cases, and data needs.
license: MIT
compatibility: opencode
---

# Design System — GDD Authoring

## Purpose
Design a single gameplay system in depth. Produces a structured design document that programmers can implement and designers can validate. Uses the MDA (Mechanics-Dynamics-Aesthetics) framework for structured thinking.

## When to Use
- Designing a new gameplay mechanic or system
- Formalizing an idea that was brainstormed ("let's flesh this out")
- User says "design [system]", "write a GDD for [feature]", "how should [mechanic] work"

## MDA Framework Quick Reference

| Layer | Question | Example (Jump Mechanic) |
|-------|----------|------------------------|
| **Mechanics** | What are the rules? | Press button → apply force, max jumps = 2, cooldown = 0.5s |
| **Dynamics** | How does it play? | Player chains jumps between platforms, varies timing for gaps |
| **Aesthetics** | What does the player feel? | Freedom, mastery, flow — satisfying aerial control |

## Workflow

### Step 1: System Scoping

Ask: *"What system are we designing? What player experience should it create?"*

Define the system name, category, and aesthetic goals:
- **System**: Combat System
- **Category**: Core Gameplay
- **Aesthetic Goals**: Tension, mastery, power fantasy (player feels powerful)

### Step 2: GDD Structure

Produce a design document with these 8 sections:

#### 1. Overview
One paragraph describing what the system is and why it exists.

#### 2. Core Loop
The repeated player action cycle:
```
[See enemy] → [Approach/Position] → [Attack] → [Dodge/Block] → [Counterattack] → [Victory/Loot]
```

#### 3. Mechanics (Detailed Rules)
Exhaustive list of rules with formulas:
```
- Damage = base_damage * (1 + str_bonus) * critical_multiplier
- Critical hit: if random(0,1) < crit_chance → multiplier = 2.0
- Hit detection: Raycast from camera → forward direction, range = weapon.range
- Cooldown: Each attack has a cooldown (light=0.3s, heavy=1.5s)
- Death: When HP <= 0 → ragdoll physics, disable input, emit entity_died signal
```

#### 4. Data Requirements
What Resources need to be created:
```
- WeaponData Resource: damage, range, cooldown, attack_animation, hit_sound
- DamageType enum: Physical, Fire, Ice, Lightning, Poison
- StatusEffect Resource: type, duration, tick_rate, stat_modifiers
```

#### 5. Edge Cases
```
- What if player attacks during dialogue? → Disable attack input during dialogue
- What if two attacks land on the same frame? → Process sequentially, both apply
- What if enemy dies mid-attack animation? → Cancel attack, death takes priority
- What if player has 0 HP but is still invincible? → Invincibility overrides death
```

#### 6. Balance Targets
Numeric goals for tuning:
```
- Light attack DPS: 50
- Heavy attack DPS: 70 (higher burst, lower sustained)
- Player time-to-kill basic enemy: 3-4 seconds
- Player survivability: Can survive 5 hits from basic enemy
```

#### 7. Visual/Audio Requirements
```
Visual:
- Hit spark VFX at impact point
- Damage numbers (floating text)
- Screen shake on heavy hits (amplitude 5, frequency 10)
- Blood splatter on death (optional)

Audio:
- Light attack whoosh (3 variations)
- Heavy attack slam (2 variations)
- Hit confirm (armor clank)
- Death cry per enemy type
```

#### 8. Integration Points
How this system connects to others:
```
- Input: PlayerController provides attack input
- Animation: AnimationTree triggers hit frames (set animation_position to check)
- UI: HealthBar listens to damage_taken signal
- Audio: AudioManager plays sounds on hit/death signals
- Quest: QuestSystem tracks enemy kill counts
```

### Step 3: Output Format

Save the design to `design/<system-name>.md`. Use markdown with:
- Clear heading hierarchy
- Bullet points for rules
- Tables for data/balance
- Code blocks for formulas

### Step 4: Review Checklist

After writing the GDD section:
- [ ] Can a new team member understand the system from this doc?
- [ ] Are ALL edge cases documented? (even the unlikely ones)
- [ ] Are formulas explicit (not "scales with level")?
- [ ] Are data needs listed (Resources to create)?
- [ ] Are integration points clear (which signals go where)?

### Design Pitfalls to Avoid
- **Feature creep**: "And also it could..." → Add to "Future Ideas" section, not current design
- **Vague rules**: "Enemy AI should be challenging" → Specify behavior: "Flocking, cover-seeking, flanking"
- **Missing edge cases**: The programmer WILL encounter these — document them upfront
- **No balance targets**: Without numeric goals, tuning is random
