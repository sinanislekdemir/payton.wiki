# Scene

The `Scene` is your canvas. It owns everything.

```python
from payton.scene import Scene

scene = Scene(width=800, height=600)
```

## Background

Gradient sky. Two ways to set it:

```python
# Flat color
scene.background.top_color = [0.2, 0.2, 0.8]
scene.background.bottom_color = [0.8, 0.6, 0.2]

# Time of day
scene.background.set_time(14, 30)  # 2:30 PM
```

## Cameras

Each scene has one active camera. F2/F3 cycles through them.

```python
from payton.scene.camera import Camera

cam = Camera(
    position=[5, 5, 5],
    target=[0, 0, 0],
    fov=45.0,
    perspective=True
)
scene.add_camera(cam)

# Or shorthand:
scene.create_camera()
```

**Camera tricks:**

```python
cam.rotate_around_target(phi=0.5, theta=0.3)  # Orbit
world = cam.screen_to_world(x, y, width, height)  # Unproject
```

## Lights

Point lights that illuminate all directions. Every light automatically casts
screen-space shadows when `shadow_quality > 0`.

```python
from payton.scene.light import Light

# Add lights to the scene's light list
light = Light(
    position=[2, 3, 5],
    color=[1.0, 1.0, 1.0],
)
scene.lights.append(light)
```

There is no limit on the number of shadow-casting lights — all lights
contribute shadows. The shadow cost scales linearly with
`light_count × shadow_samples`.

## Shadow Quality

Screen-space shadows use a depth pre-pass + ray-marching in the fragment
shader. Higher quality values give more accurate shadow boundaries at the
cost of performance.

```python
from payton.scene import SHADOW_NONE, SHADOW_LOW, SHADOW_MID, SHADOW_HIGH

scene.shadow_quality = SHADOW_HIGH   # enable shadows (0 = off)
scene.shadow_samples = 10            # ray-march steps per light (1–20)
```

| Setting | Effect |
|---|---|
| `shadow_quality = 0` | Shadows disabled (fastest) |
| `shadow_quality = SHADOW_LOW` | Shadows enabled |
| `shadow_quality = SHADOW_HIGH` | Shadows enabled (same as any > 0) |
| `shadow_samples = 1` | Fast, coarse — for many lights or simple scenes |
| `shadow_samples = 10` | Balanced (default) |
| `shadow_samples = 20` | Most accurate — for distant lights or detailed geometry |

### Configuring for longer distances

When lights are far from objects, the ray-march needs more steps to
accurately trace through the scene. Increase `shadow_samples` for:

- Large outdoor scenes where lights are 10+ units from surfaces
- Scenes with many thin or small objects that rays might step over
- Lights placed far from the camera's view

```python
# Scene with distant overhead sun-like light
scene.shadow_samples = 20   # dense ray-march for long-range accuracy
```

### Limitations

Screen-space shadows are computed from the camera's depth buffer. This means:

- **Off-screen occluders cannot cast shadows** — the occluder must be
  visible on screen.
- **Shadow shape follows the camera's perspective** — the shadow
  silhouette may shift slightly when rotating the view.
- **Self-shadowing is prevented** by a small depth bias, which may
  miss very fine surface detail.

For absolute geometric accuracy regardless of camera angle, consider
traditional shadow maps (not available in this version).

## Themes

Three built-in presets:

```python
from payton.scene import THEME_BLENDER, THEME_STUDIO, THEME_GAMEENGINE

scene = Scene(theme=THEME_GAMEENGINE)

# Switch later:
scene.apply_theme(THEME_BLENDER)
```

Themes control background, grid color, light position, and UI colors.

## Fog

```python
scene.enable_fog()
scene.fog_mode = 0       # 0=linear, 1=exponential, 2=exp-squared
scene.fog_color = [0.5, 0.5, 0.5]
scene.fog_near = 5.0
scene.fog_far = 20.0
scene.fog_density = 0.05
```

## Grid

```python
scene.grid.visible = True
scene.grid.resize(30, 30, spacing=1.0)
```

## Click Plane

Turn mouse clicks into 3D coordinates:

```python
def on_click(hit_point):
    print(f"Clicked at {hit_point}")

scene.add_click_plane(
    plane_point=[0, 0, 0],
    plane_normal=[0, 0, 1],
    callback=on_click
)
```

## Object Selection

```python
def on_select(objects):
    for obj in objects:
        obj.material.color = [1.0, 1.0, 0.0]

scene = Scene(on_select=on_select)
```

## Serialization

Save/load entire scene:

```python
data = scene.to_dict()
# ... or for individual objects:
json_str = cube.to_json()
restored_cube = Cube.from_json(json_str)
```

## Screenshot

Capture the current frame as PNG. Works from any thread (clock callbacks, keyboard handlers).

```python
# Programmatic — timestamp filename:
scene.screenshot()                # → "1719123456.png"

# With a custom filename:
scene.screenshot("my_scene.png")

# From a clock callback:
def auto_capture(period, total):
    if total > 5.0:
        scene.screenshot(f"frame_{int(total)}.png")
        scene.terminate()

scene.create_clock("capture", 1.0, auto_capture)
```

Press `F12` anytime to take a screenshot with a timestamp filename.
