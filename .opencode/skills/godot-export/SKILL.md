---
name: godot-export
description: Export Godot 4 projects to target platforms — configure export presets, optimize for each platform, and handle platform-specific quirks.
license: MIT
compatibility: opencode
---

# Godot Export — Platform Builds

## Purpose
Guide the export process for Godot 4 projects — from configuring export presets through building for Windows, macOS, Linux, Web (HTML5), and Android. Ensures correct settings and catches common export pitfalls.

## When to Use
- Preparing a build for release, playtesting, or demo
- First time exporting a project
- Export fails with obscure errors
- User says "export my game", "build for [platform]", "create an executable"

## Prerequisites

Before exporting, verify:
- [ ] No errors in Godot debug output (red errors in Output panel)
- [ ] Project runs correctly in editor (test the full game loop)
- [ ] Export templates installed (Editor > Manage Export Templates)
- [ ] All assets are imported (no red X on files in FileSystem dock)
- [ ] `.gitignore` excludes export folders (`exports/`)

## Workflow

### Step 1: Determine Target Platforms

Ask: *"Which platforms are you exporting to?"*

| Platform | Export Format | Use Case |
|----------|--------------|----------|
| Windows | `.exe` (executable) | Distribution to Windows users |
| macOS | `.app` bundle | Distribution to Mac users |
| Linux | `.x86_64` binary | Distribution to Linux users |
| Web (HTML5) | `.html` + `.wasm` + `.pck` | Browser play, itch.io, web demo |
| Android | `.apk` / `.aab` | Mobile distribution |

### Step 2: Windows Export

Export preset settings:
```
[Runnable]
Name: "Windows Desktop"
Binary Format: 64-bit
Accessory Files: Icon (.ico), README
Codesign: Disabled (unless you have a certificate)

[Application]
Name: "<game_name>"
Version: "<version>"
Company: "<your_name>"
Icon: <path to .ico file>

[Features]
Renderers: Forward Plus (required for 3D)
Texture Format: s3tc (default)

[Custom Template]
Debug: "" (empty for release)
Release: "" (empty for release)
```

Output: `exports/windows/<game_name>.exe` + `.pck` companion file

### Step 3: Web (HTML5) Export

**Critical**: Web exports MUST use the Compatibility renderer, not Forward+.

Export preset settings:
```
[Runnable]
Name: "HTML5"

[Html]
Head Include: "" (or custom meta/script tags)
Custom HTML Shell: "" (or path to custom .html template)

[Features]
Renderers: Compatibility (REQUIRED for Web)
Extensions: Threads (enable for multi-threaded WASM)
```

Web-specific considerations:
- **No C#**: C# Godot projects cannot export to Web (GDScript only)
- **No file access**: `FileAccess` works but with sandbox limitations
- **No complex physics**: JoltPhysics3D may not work in Web — test thoroughly
- **Audio**: Use .ogg format (web-friendly)
- **Memory limit**: Browsers cap WASM memory at ~2GB (keep assets small)
- **Testing**: Use `godot --headless --export-release "HTML5"` or the editor's remote debug

### Step 4: Common Export Errors & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| "No export template found" | Templates not installed | Editor > Manage Export Templates > Download |
| "Cyclic reference detected" | Resource A references B references A | Break cycle, or export as .zip/.pck |
| "File not found: .godot/imported/..." | Corrupted import cache | Delete `.godot/imported/` and re-import |
| "Web export requires Compatibility renderer" | Using Forward+ renderer | Switch renderer to Compatibility |
| "Build failed: Unsupported texture format" | Wrong texture compression for platform | Set texture import to VRAM Compressed, auto-detect |
| "App not signed" (macOS) | No developer certificate | Use `codesign` manually, or distribute unsigned (Gatekeeper warning) |

### Step 5: Export Optimization Checklist

Before final export:
- [ ] Remove debug/test scenes from build (`@tool` scripts, test levels)
- [ ] Set `OS.window_title` to game name (appears in taskbar/titlebar)
- [ ] Set application icon for ALL platforms (.ico, .icns, .png)
- [ ] Enable `display/window/stretch/mode` for proper resolution scaling
- [ ] Test exported build on a clean machine (no Godot installed)
- [ ] Remove `print()` debug statements (or wrap in `if OS.is_debug_build()`)
- [ ] Set `application/config/use_custom_user_dir` to true for proper save location

### Step 6: Post-Export

After a successful export:
1. **Test the exported build** — it can behave differently from editor
2. **Check file size** — an empty 3D Godot project exports at ~40MB; if yours is 2GB, check asset sizes
3. **Update changelog**: `/changelog` with version notes
4. **Tag the release**: `git tag v1.0.0 && git push --tags`

## Platform-Specific Notes

### Windows
- `.pck` file must be in the same folder as `.exe`
- Antivirus may flag unknown .exe — this is normal for new projects
- Consider using `rcedit` to set proper file metadata (version, copyright)

### macOS
- Export from macOS (cross-compilation not supported)
- Bundle structure: `.app/Contents/MacOS/<binary>` + `.app/Contents/Resources/<pck>`
- Notarization required for distribution outside App Store

### Web
- Test on multiple browsers (Chrome, Firefox, Safari)
- Web Audio API must be triggered by user click (auto-play blocked)
- Always use `display/window/stretch/mode=2d` for proper pixel scaling
