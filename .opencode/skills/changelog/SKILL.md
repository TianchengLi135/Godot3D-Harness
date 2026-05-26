---
name: changelog
description: Create and maintain a structured changelog for game versions — track additions, changes, fixes, and removals in a player-friendly format.
license: MIT
compatibility: opencode
---

# Changelog — Version Tracking

## Purpose
Create and maintain a structured changelog that clearly communicates what changed in each version. Follows the Keep a Changelog format adapted for game development.

## When to Use
- Before releasing a new version (alongside `/godot-export`)
- User says "update changelog", "what changed", "version notes"
- Keeping track of what was done in a sprint

## Changelog Format

Save to `docs/CHANGELOG.md`. Follow this structure:

```markdown
# Changelog

## [0.2.0] — YYYY-MM-DD

### Added
- Player combat system (light/heavy attacks, blocking)
- Three enemy types: Grunt, Archer, Brute
- Health bar HUD with damage flash effect

### Changed
- Increased player movement speed from 5.0 to 6.5
- Jump now has a slight float at apex for better feel
- Main menu background changed to animated scene

### Fixed
- Enemies no longer attack through walls
- Inventory items now save correctly between sessions
- Crash when pressing Escape during loading screen

### Removed
- Debug fly mode (Shift+F) — use editor noclip instead
- Placeholder cube enemies replaced with proper models

### Known Issues
- Occasional audio crackle when 5+ enemies on screen
- Web export has no sound (awaiting Compatibility renderer fix)
```

## Version Numbering

Use **Semantic Versioning**: `MAJOR.MINOR.PATCH`

| Change Type | Version Bump | Example |
|-------------|-------------|---------|
| Bug fixes only | Patch | 0.1.0 → 0.1.1 |
| New features (backwards compatible) | Minor | 0.1.0 → 0.2.0 |
| Breaking changes, major overhaul | Major | 0.x.x → 1.0.0 |
| Pre-release | Append label | 0.2.0-alpha.1, 0.2.0-beta.2 |

### Pre-1.0 Convention
Before the first formal release (0.x.x), treat MINOR as MAJOR and PATCH as MINOR:
- `0.1.0` — First playable
- `0.2.0` — Core loop complete
- `0.3.0` — Vertical slice
- `1.0.0` — First public release

## Categories

| Category | What Goes Here |
|----------|---------------|
| **Added** | New features, systems, content, assets |
| **Changed** | Modified behavior, rebalanced stats, UI tweaks |
| **Fixed** | Bug fixes |
| **Removed** | Deprecated features, removed content |
| **Known Issues** | Bugs the team knows about but hasn't fixed yet |

### Writing Good Changelog Entries

**Player-facing**, not developer-facing:
```
Good: "Added double jump — press Jump while airborne"      (player understands)
Bad:  "Implemented CanDoubleJump check in PlayerState.gd:42" (too technical)

Good: "Fixed: Enemies no longer freeze when player is far away"
Bad:  "Fixed enemy AI distance culling returning NaN in edge case"
```

## Workflow

### Step 1: Gather Changes

From the git log since last release:
```bash
git log --oneline v0.1.0..HEAD
```

### Step 2: Categorize

Sort each change into Added/Changed/Fixed/Removed. Ask the user for context on unclear commits.

### Step 3: Polish Language

- Start each entry with a verb: Added, Fixed, Improved, Reduced, Removed
- Be specific: "Reduced load time from 12s to 3s" > "Improved loading"
- One line per change (detail belongs in commit messages or docs)

### Step 4: Update & Commit

1. Add the new version section to the TOP of `docs/CHANGELOG.md`
2. Update the "Unreleased" section if one exists
3. Commit: `git commit -m "docs: update changelog for v0.2.0"`

## Companion: Patch Notes

For player-facing distribution (itch.io, Steam, website), create a simplified version in `docs/patch-notes/v0.2.0.md`:

```markdown
# Update v0.2.0 — "Combat Update"

New combat system is here! Fight enemies, manage health, and
test your skills in the arena.

### New Features
- Melee combat with light/heavy attacks
- 3 unique enemy types
- Health bar HUD

### Improvements
- Player moves 30% faster
- Jumping feels floatier and more responsive
- New animated main menu

### Bug Fixes
- Enemies respect walls now
- Inventory saves properly
- No more loading screen crash

[Play now on itch.io →](link)
```
