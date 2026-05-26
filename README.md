# Godot3D-Harness

OpenCode agent skill harness template for **Godot 4 3D game development**.

**21 custom skills + 14 community skills** = 35 total, covering the full game dev workflow — from narrative adaptation to shader writing to platform export.

## Quick Start

```bash
# 1. Clone this template
git clone https://github.com/TianchengLi135/Godot3D-Harness.git my-game
cd my-game

# 2. Detach from template repo (optional — start fresh)
Remove-Item -Recurse -Force .git
git init

# 3. Initialize your Godot 4 project
#    Open Godot Editor, create a new 3D project in this directory

# 4. Launch OpenCode
opencode
```

## Included Skills

### Godot 3D Specialized (21 custom skills)

**Project & Workflow**
| Skill | Description |
|-------|-------------|
| `/start` | Session onboarding wizard — auto-detect stage, guide to right workflow |
| `/setup-engine-godot` | Initialize Godot 4 project — structure, autoloads, input map, settings |
| `/dev-story` | Implement a complete feature end-to-end with GDScript conventions |
| `/prototype` | Rapid throwaway prototyping — test hypothesis fast, verdict: PROCEED/PIVOT/KILL |
| `/design-system` | Structured GDD authoring with MDA framework and 8-section format |
| `/map-systems` | System dependency mapping with layer tiers and priority assignment |
| `/perf-profile` | Performance analysis — draw calls, physics load, script bottlenecks |
| `/bug-report` | Structured bug reports with reproduction steps and severity triage |
| `/playtest-report` | Playtest observation, debrief, and actionable feedback |

**Engine — 3D Scene & Rendering**
| Skill | Description |
|-------|-------------|
| `/godot-scene-setup` | 3D scene setup — Camera3D, Environment, Lighting, WorldEnvironment |
| `/godot-shader` | gdshader authoring — toon, dissolve, outline, performance tips |
| `/godot-animation` | AnimationPlayer, AnimationTree, BlendTree, state machines, root motion |
| `/godot-ui` | Control node system — themes, responsive anchors, HUD, menus, dialogue boxes |

**Engine — Systems**
| Skill | Description |
|-------|-------------|
| `/godot-signals` | Signal architecture design — EventBus pattern, anti-pattern detection |
| `/godot-physics` | Jolt physics — collision layers, CharacterBody3D, raycasting, RigidBody3D |
| `/godot-resources` | Custom `.tres` Resources — data-driven design, registry pattern |
| `/godot-autoload` | Autoload audit and design — singleton best practices, smell detection |

**Release & Narrative**
| Skill | Description |
|-------|-------------|
| `/godot-export` | Platform export — Windows, Web, macOS, Android presets and fixes |
| `/changelog` | Version changelog — structured, player-friendly format |
| `/narrative-to-godot` | Novel chapters → game design — characters, plot, settings, dialogue |
| `/dialogue-system` | Branching dialogue — DialogueNode Resources, conditions, UI presentation |

### Community Skills (14 from [obra/superpowers](https://skills.sh/obra/superpowers))

| Skill | Description |
|-------|-------------|
| `brainstorming` | Creative ideation workflow |
| `writing-plans` | Sprint and project planning |
| `executing-plans` | Plan implementation tracking |
| `requesting-code-review` | Structured code review requests |
| `receiving-code-review` | Review response workflow |
| `test-driven-development` | TDD workflow |
| `systematic-debugging` | Debugging methodology |
| `subagent-driven-development` | Multi-agent task delegation |
| `dispatching-parallel-agents` | Parallel task execution |
| `verification-before-completion` | Quality gating |
| `finishing-a-development-branch` | Branch cleanup workflow |
| `using-git-worktrees` | Git worktree management |
| `using-superpowers` | Superpowers meta-skill |
| `writing-skills` | Skill authoring helper |

## Directory Structure

```
your-game/
├── .opencode/
│   └── skills/          # 21 custom Godot 3D skills
├── .agents/
│   └── skills/          # 14 community skills from skills.sh
├── AGENTS.md            # Godot 3D coding rules for AI
├── opencode.json        # MCP server config + skill permissions
├── .gitignore           # Godot 4 preset
└── README.md            # This file
```

## MCP Server Integration

Configured in `opencode.json`:
- **godot** (Coding-Solo/godot-mcp): Editor control — launch, run, debug
- **godot-docs** (Nihilantropy/godot-mcp-docs): Live Godot API documentation

Edit Godot executable path in `opencode.json` → `mcpServers.godot.env.GODOT_PATH`.

## Customization

- Delete any skill folders you don't need
- Edit `AGENTS.md` to add project-specific rules
- Add your own skills in `.opencode/skills/<name>/SKILL.md`
- Install more community skills via `npx skills add <package>`

## Requirements

- [OpenCode](https://opencode.ai) CLI
- [Godot 4.x](https://godotengine.org) (engine work is done in the Godot Editor)
- Node.js (for MCP servers and `npx skills`)

## License

MIT
