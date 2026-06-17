# Getting Started

## Install

```bash
pip install payton
```

Requires Python >= 3.11. Optional physics:

```bash
pip install pybullet
```

## Your First 3D Window

```python
from payton.scene import Scene

scene = Scene()
scene.run()
```

You'll see a 3D viewport with:
- A ground grid
- A point light with screen-space shadows
- Orbit camera controls
- 60 FPS render loop
- Dark studio theme

## Add an Object

```python
from payton.scene import Scene
from payton.scene.geometry import Cube

scene = Scene()

cube = Cube()
scene.add_object("cube", cube)

scene.run()
```

Every object needs a **unique string name** in the scene.

## Move Stuff

```python
cube.position = [2, 0, 1.5]        # x, y, z
cube.rotate_around_z(0.5)          # radians
cube.scale(1.5, 1.5, 1.5)
```

Z is **up**. Think Blender coordinates.

## Make It Move

```python
def update(period, total):
    scene.objects["cube"].rotate_around_z(0.01)

scene.create_clock("spin", 0.016, update)
scene.run(start_clocks=True)
```

`period` = seconds since last tick. `total` = elapsed seconds since clock started.

## Object-Oriented Style

For anything nontrivial, subclass `Scene`:

```python
from payton.scene import Scene
from payton.scene.geometry import Cube

class MyApp(Scene):
    def __init__(self):
        super().__init__()
        cube = Cube()
        self.add_object("cube", cube)
        self.create_clock("spin", 0.016, self.update)

    def update(self, period, total):
        self.objects["cube"].rotate_around_z(0.01)

MyApp().run(start_clocks=True)
```

## What's Next?

- [Scene](Scene) — cameras, lights, themes, background
- [Objects](Objects) — all geometry types
- [Materials & Shaders](Materials-and-Shaders) — color, texture, transparency
