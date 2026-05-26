---
name: bug-report
description: Create a structured bug report with reproduction steps, expected vs actual behavior, system info, and Godot-specific debugging context.
license: MIT
compatibility: opencode
---

# Bug Report — Structured Issue Tracking

## Purpose
Create a complete, actionable bug report that gives a developer everything they need to reproduce and fix the issue. A bad bug report says "it's broken"; a good one says "here's exactly how to make it break."

## When to Use
- User encounters an unexpected behavior and wants to track it
- Before starting a debugging session (document what's known)
- User says "this is broken", "there's a bug", "X doesn't work"

## Bug Report Template

### Required Fields

```
### Title
[Brief description — what and where]

### Severity
[ ] Critical — Game crash, data loss, progression blocked
[ ] Major — Feature unusable, but workaround exists
[ ] Minor — Visual glitch, wrong text, non-blocking
[ ] Cosmetic — Typo, alignment issue, polish

### Reproduction Steps
1. [First action — be specific: "From Main Menu, click 'Start Game'"]
2. [Second action]
3. [Third action — the exact step that triggers the bug]
...
N. [Expected behavior]
   → [Actual behavior — what went wrong]

### Environment
- Godot Version: [4.x.x]
- Platform: [Windows / macOS / Linux / Android / iOS / Web]
- Renderer: [Forward+ / Mobile / Compatibility]
- Branch/Commit: [git hash or branch name]

### Screenshot / Video
[Optional but highly recommended]

### Logs / Error Messages
```
[Paste Godot debug output, error messages, stack traces]
```

### Related Files
- [scenes/affected_scene.tscn]
- [scripts/related_script.gd:line_number]

### Notes
[Any additional context — intermittent?, happens 100%?, first noticed when?]
```

## Godot-Specific Debugging Context

When creating a bug report, also capture:

### 1. Scene State at Bug Time
```gdscript
# Add to a debug autoload:
func dump_scene_state():
    print("=== SCENE DUMP ===")
    print("Current scene: ", get_tree().current_scene.name)
    print("Node count: ", get_tree().get_node_count())
    for node in get_tree().get_nodes_in_group("active"):
        print("  ", node.name, " → position: ", node.global_position if node is Node3D else "N/A")
```

### 2. Godot Error Codes
Common error patterns to look for:
```
E 0:00:01:234   emit_signal: Signal 'died' is already connected
    → Duplicate signal connection — check _ready() for multiple connects

E 0:00:02:567   get_node: Node not found: "Player" (relative to "/root/Level")
    → Node path broken — scene changed invalidating the path

E 0:00:03:890   _physics_process: Area3D collision check on freed object
    → Calling methods on queue_freed node — check call order
```

### 3. Memory / State Issues
- **Null reference**: Node freed but reference held → Check `is_instance_valid()`
- **Wrong state**: Autoload not reset between game sessions → Check `reset()` calls
- **Scene change bug**: Nodes accessed after `change_scene_to_file()` → Use signals or `call_deferred()`

## Bug Triage

When the user reports multiple bugs, help prioritize:

1. **Fix now**: Critical bugs blocking progress
2. **This sprint**: Major bugs in active features
3. **Backlog**: Minor/cosmetic, low impact
4. **Won't fix**: By design, cannot reproduce, too expensive to fix

## Report Storage

Save bug reports to `docs/bugs/`:
```
docs/bugs/
├── BUG-001-crash-on-load.md
├── BUG-002-inventory-overflow.md
└── BUG-003-missing-collision.md
```
