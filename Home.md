# Payton 3D SDK

**Payton** is a 3D toolkit for Python that makes 3D programming *actually fun*. No boilerplate, no ceremony.

```python
from payton.scene import Scene

scene = Scene()
scene.run()
```

**6 lines. You just made a 3D window with lighting, shadows, and orbit controls.**

## Why Payton?

- **Zero boilerplate** — sensible defaults for everything
- **Z-up** coordinate system (like Blender)
- **60 FPS** out of the box with PBR-ish lighting + screen-space shadows
- **Built-in GUI**, physics, mesh tools, animation support
- **73 examples** — every feature has a working script

## Quick Install

```bash
pip install payton
```

## Your First Scene

```python
from payton.scene import Scene
from payton.scene.geometry import Cube

scene = Scene()
cube = Cube()
cube.position = [0, 0, 0.5]
scene.add_object("cube", cube)

def rotate(period, total):
    cube.rotate_around_z(0.01)

scene.create_clock("spin", 0.016, rotate)
scene.run(start_clocks=True)
```

A spinning cube with shadows in 12 lines. That's it.

## Default Controls

| Key/Mouse | Action |
|-----------|--------|
| Right-click + drag | Orbit |
| Middle-click + drag | Pan |
| Scroll | Zoom |
| `Space` | Pause/resume clocks |
| `W` | Cycle display mode (solid/wireframe/points) |
| `G` | Toggle grid |
| `C` | Toggle perspective/orthographic |
| `F2`/`F3` | Previous/next camera |
| `F12` | Take screenshot (PNG in current directory) |
| `H` | Toggle help overlay |
| `Esc` | Quit |

## What's Inside

| Topic | Page |
|-------|------|
| Installation & first steps | [Getting Started](Getting-Started) |
| Scene configuration | [Scene](Scene) |
| 3D objects | [Objects](Objects) |
| Colors & materials | [Materials & Shaders](Materials-and-Shaders) |
| UI toolkit | [GUI](GUI) |
| Timers & input | [Clocks & Input](Clocks-and-Input) |
| Physics engine | [Physics](Physics) |
| Mesh manipulation | [Tools](Tools) |
| File format support | [File Formats](File-Formats) |
| OOP patterns | [Object-Oriented Programming](Object-Oriented-Programming) |
| Building complex apps | [Architecture](Architecture) |
| All examples | [Examples](Examples) |
