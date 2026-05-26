---
name: godot-shader
description: Author and optimize Godot shaders (.gdshader) for 3D materials — vertex/fragment/light shaders, performance optimization, and common visual effects.
license: MIT
compatibility: opencode
---

# Godot Shader Authoring

## Purpose
Write, review, and optimize Godot shader code. Covers spatial shaders (3D materials), canvas shaders (2D/UI), and particle shaders with performance considerations.

## When to Use
- Creating custom materials that go beyond StandardMaterial3D
- Implementing visual effects: dissolve, hologram, toon, water, outline, glow
- Optimizing a shader-heavy scene
- User says "write a shader", "custom material", "visual effect", "how do I make [X]"

## Shader Types

| Type | Extension | Use Case |
|------|-----------|----------|
| **Spatial** (3D) | `.gdshader` | 3D materials, post-processing, sky |
| **Canvas** (2D) | `.gdshader` | 2D sprites, UI effects |
| **Particles** | `.gdshader` | GPU particle customization |
| **Sky** | `.gdshader` | Custom sky rendering |

## Workflow

### Step 1: Determine What the Shader Should Do

Ask: *"What visual effect do you need? Can you show a reference or describe it?"*

Common categories:
- **Surface modification**: Toon/cel shading, metallic, hologram, dissolve
- **Animation**: Waving grass, flowing water, pulsing glow
- **Post-processing**: Outline, blur, color grading
- **Utility**: Debug visualization (normals, UVs, depth)

### Step 2: Check if StandardMaterial3D Can Do It First

Before writing a shader, check if StandardMaterial3D already supports the effect:
- Transparency, emission, normal maps, roughness, metallic → Built in
- Vertex displacement (waves, grass) → Requires shader
- Custom lighting model (toon, rim) → Requires shader
- Multi-pass effects (outline) → Requires shader + extra mesh passes

### Step 3: Shader Template

Standard spatial shader skeleton:
```glsl
shader_type spatial;
render_mode blend_mix, depth_draw_opaque, cull_back, diffuse_burley, specular_schlick_ggx;

// === Uniforms (set from material or script) ===
uniform vec4 albedo : source_color = vec4(1.0);
uniform sampler2D albedo_texture : source_color, filter_linear_mipmap;
uniform float time_scale : hint_range(0.0, 5.0) = 1.0;

// === Vertex Shader ===
void vertex() {
    // Modify vertex position
    // VERTEX += NORMAL * sin(TIME) * 0.1;
}

// === Fragment Shader ===
void fragment() {
    // Sample textures, calculate lighting, output color
    vec4 tex = texture(albedo_texture, UV);
    ALBEDO = tex.rgb * albedo.rgb;
    METALLIC = 0.0;
    ROUGHNESS = 0.8;
    SPECULAR = 0.5;
}

// === Light Shader (optional — custom lighting model) ===
void light() {
    // Custom lighting — overrides ALBEDO from fragment()
    DIFFUSE_LIGHT = clamp(dot(NORMAL, LIGHT), 0.0, 1.0);
    SPECULAR_LIGHT = ...;
}
```

### Step 4: Common Shader Recipes

#### Toon/Cel Shading
```glsl
shader_type spatial;
render_mode diffuse_toon, specular_toon;

void fragment() {
    ALBEDO = vec3(0.8);
}

void light() {
    float NdotL = dot(NORMAL, LIGHT);
    float light_intensity = smoothstep(0.0, 0.01, NdotL);  // Hard banding
    DIFFUSE_LIGHT = ALBEDO * light_intensity * ATTENUATION;
}
```

#### Dissolve Effect
```glsl
shader_type spatial;
render_mode blend_mix, cull_disabled;

uniform sampler2D noise_texture : filter_linear_mipmap;
uniform float dissolve_amount : hint_range(0.0, 1.0) = 0.0;
uniform float edge_width : hint_range(0.0, 0.3) = 0.1;
uniform vec4 edge_color : source_color = vec4(1.0, 0.5, 0.0, 1.0);

void fragment() {
    float noise = texture(noise_texture, UV).r;
    float d = noise - dissolve_amount;
    
    if (d < 0.0) discard;  // Dissolved pixels
    
    vec4 edge = smoothstep(0.0, edge_width, d) * edge_color;
    ALBEDO = mix(edge_color.rgb, vec3(0.8), edge.a);
    EMISSION = edge_color.rgb * (1.0 - edge.a) * 2.0;
}
```

#### Outline (Back-Face Method)
```glsl
shader_type spatial;
render_mode cull_front, unshaded;

uniform float outline_width : hint_range(0.0, 0.1) = 0.02;
uniform vec4 outline_color : source_color = vec4(0.0, 0.0, 0.0, 1.0);

void vertex() {
    VERTEX += NORMAL * outline_width;
}

void fragment() {
    ALBEDO = outline_color.rgb;
}
```
*Note: Requires a second MeshInstance3D as sibling with this material.*

### Step 5: Performance Checklist

Before finalizing a shader:

- [ ] Use `lowp`/`mediump`/`highp` precision hints appropriately (mobile targets)
- [ ] Avoid `discard` when possible — disables early-z optimization
- [ ] Minimize texture samples in loops
- [ ] Use `render_mode` flags correctly (more restrictive = faster)
- [ ] No `sin()/cos()` in fragment shader hot paths (pre-calculate in vertex or uniform)
- [ ] For simple color/transparency mods, use `diffuse_toon` or `alpha_to_coverage` render modes instead of full custom shader

### Step 6: Material Creation

After writing the `.gdshader` file:
1. Create a `ShaderMaterial` resource (`.tres`) referencing the shader
2. Set `shader_parameter/` values in the material
3. Apply to a `MeshInstance3D`'s `material_override` or surface material slot

Example material setup code:
```gdscript
var shader = load("res://assets/shaders/dissolve.gdshader")
var mat = ShaderMaterial.new()
mat.shader = shader
mat.set_shader_parameter("dissolve_amount", 0.0)
mat.set_shader_parameter("noise_texture", preload("res://assets/textures/noise.tres"))
$MeshInstance3D.material_override = mat
```

## Godot Shader Quirks to Know
- `TIME` is in seconds since engine start — use `uniform float time_scale` for control
- `UV` coordinates: (0,0) top-left, (1,1) bottom-right (same as image textures)
- `NORMAL` is in world space in `fragment()`, object space in `vertex()`
- `COLOR.a` transparency only works with `render_mode blend_mix` or similar
- Spatial shader `ALBEDO` is set in `fragment()`, consumed in `light()` — if you define `light()`, `ALBEDO` from `fragment()` is still available
