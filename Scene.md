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

Single point light with shadow mapping by default.

```python
from payton.scene.light import Light

light = Light(
    position=[2, 3, 5],
    color=[1.0, 1.0, 1.0]
)
scene.lights.append(light)
```

## Shadow Quality

Trade quality for performance:

```python
from payton.scene import SHADOW_NONE, SHADOW_LOW, SHADOW_MID, SHADOW_HIGH

scene.shadow_quality = SHADOW_HIGH   # 2048x2048 cubemap
scene.shadow_samples = 5             # PCF samples (1-20)
```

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
