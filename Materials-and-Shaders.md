# Materials & Shaders

## Material Basics

```python
from payton.scene.material import Material

obj.material = Material(
    color=[1.0, 0.0, 0.0],     # RGB
    display=0,                  # 0=SOLID, 1=WIREFRAME, 2=POINTS
    lights=True,                # affected by lighting?
    texture="file.png",
    opacity=1.0
)
```

Or tweak the default:

```python
obj.material.color = [1.0, 0.5, 0.0]   # orange
obj.material.opacity = 0.5              # half transparent
obj.material.display = 1                # wireframe mode
```

## Named Colors

```python
from payton.scene.material import RED, GREEN, BLUE, WHITE, BLACK
from payton.scene.material import YELLOW, GOLD, ORANGE, PINK, PURPLE
from payton.scene.material import NAVY, STEEL_BLUE, TURQUOISE
from payton.scene.material import CRIMSON, DEEP_PINK, VIOLET_RED, ORCHID

obj.material.color = RED
```

## Textures

```python
obj.material.texture = "path/to/image.png"
obj.material.load_texture("image.png")
obj.scale_texture(2, 2)  # repeat
```

## Multi-Material Objects

```python
mesh.add_material("metal", Material(color=[0.8, 0.8, 0.8]))
mesh.add_triangle(vertices=[...], material="metal")
```

## Display Modes

```python
from payton.scene.material import SOLID, WIREFRAME, POINTS

obj.material = Material(display=WIREFRAME)
obj.toggle_wireframe()  # cycles SOLID > WIREFRAME > POINTS
```

## Custom Shaders

Drop-in your own GLSL:

```python
from payton.scene.shader import Shader

my_frag = """
#version 330
out vec4 fragColor;
void main() {
    fragColor = vec4(1.0, 0.0, 0.0, 1.0);
}
"""

scene.shaders["red_shader"] = Shader(fragment=my_frag)
scene.objects["cube"].shader = "red_shader"
```

The built-in shader supports PBR-ish lighting, screen-space shadows, fog, and gamma correction. Set material properties:

```python
scene.shaders["default"].set_material_properties(
    metallic=0.1,
    roughness=0.8,
    ao=1.0
)
```

## Shader Modes

Predefined render modes:

| Constant | Value | Use |
|----------|-------|-----|
| `NO_LIGHT_COLOR` | 0 | Flat unlit color |
| `NO_LIGHT_TEXTURE` | 1 | Flat textured |
| `LIGHT_COLOR` | 2 | Lit color (default) |
| `LIGHT_TEXTURE` | 3 | Lit textured |
| `PER_VERTEX_COLOR` | 4 | Per-vertex colors |
| `HUD` | 5 | 2D overlay |
| `DEPTH_CALC` | 6 | Shadow map |
