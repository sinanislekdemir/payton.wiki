# Object-Oriented Programming

For anything beyond 20 lines, subclass `Scene`. Keeps state namespaced and avoids globals.

## Scene Subclassing

```python
from payton.scene import Scene
from payton.scene.geometry import Cube

class MyApp(Scene):
    def __init__(self):
        super().__init__()
        cube = Cube()
        self.add_object("cube", cube)
        self.create_clock("spin", 0.016, self._tick)

    def _tick(self, period, total):
        self.objects["cube"].rotate_around_z(0.01)

MyApp().run(start_clocks=True)
```

Everything lives in `self.*`. No globals.

## Composition with `_build_*` Methods

Keep `__init__` readable by splitting setup into typed builder methods:

```python
class Game(Scene):
    def __init__(self):
        super().__init__()
        self._build_terrain()
        self._build_players()
        self._build_hud()
        self._build_physics()
        self.create_clock("tick", 0.016, self._update)
        self.create_clock("slow", 0.5, self._refresh_hud)

    def _build_terrain(self):
        from payton.scene.geometry import Plane
        floor = Plane(width=20, height=20)
        self.add_object("floor", floor)

    def _build_players(self):
        from payton.scene.geometry import Cube
        from payton.scene.material import RED
        p = Cube()
        p.material.color = RED
        self.add_object("player", p)
```

## Data-Driven Object Creation

Use spec dicts to define objects, then build from the spec:

```python
PRIMITIVES = {
    "cube": {"class": "Cube", "params": {"width": 1, "height": 1, "depth": 1}},
    "sphere": {"class": "Sphere", "params": {"radius": 0.5}},
    "cylinder": {"class": "Cylinder", "params": {"height": 1, "bottom_radius": 0.5}},
}

def build_object(self, spec):
    from payton.scene.geometry import Cube, Sphere, Cylinder
    klass = {"Cube": Cube, "Sphere": Sphere, "Cylinder": Cylinder}[spec["class"]]
    obj = klass(**spec["params"])
    obj.position = spec.get("position", [0, 0, 0])
    obj.material.color = spec.get("color", [1, 1, 1])
    return obj
```

This pattern powers the Designer tool — enables JSON save/load trivially.

## Clone Templates

For many similar objects, clone a template instead of rebuilding geometry:

```python
template = Sphere(radius=0.2)
for i in range(100):
    s = template.clone()
    s.position = [i * 0.5, 0, 1]
    self.add_object(f"sphere_{i}", s)
```

## Parent-Child Groups

Use invisible parent cubes to rotate/move groups as one unit:

```python
from payton.scene.geometry import Cube

group = Cube(width=0.01, height=0.01, depth=0.01)
group.material.color = [0, 0, 0, 0]  # invisible

for i in range(8):
    angle = i * 3.14159 / 4
    child = Cube(width=0.3, height=0.3, depth=1.5)
    child.position = [2 * math.cos(angle), 2 * math.sin(angle), 0]
    group.add_child(f"arm_{i}", child)

self.add_object("group", group)

# Rotate everything at once:
# self.objects["group"].rotate_around_z(0.02)
```

Children positions are **relative to parent**. Use `to_absolute()` to get world coords.

## Custom Controllers

Extend `Controller` for app-specific input:

```python
from payton.scene.controller import BaseController
import sdl2

class PlayerController(BaseController):
    def keyboard(self, event, scene):
        if event.type == sdl2.SDL_KEYDOWN:
            key = event.key.keysym.sym
            if key == sdl2.SDLK_w:
                scene.objects["player"].forward(0.1)
            elif key == sdl2.SDLK_s:
                scene.objects["player"].forward(-0.1)
            elif key == sdl2.SDLK_a:
                scene.objects["player"].rotate_around_z(0.05)
            elif key == sdl2.SDLK_d:
                scene.objects["player"].rotate_around_z(-0.05)
        return False  # let other controllers handle too

    def mouse(self, event, scene):
        return False

class App(Scene):
    def __init__(self):
        super().__init__()
        self.controller.add_controller(PlayerController())
```

The chain is: `GUIController` → `SceneController` → **your controllers**. Return `True` to consume an event, `False` to pass it on.

## State Flags

Simple bools on `self` for state management:

```python
class App(Scene):
    def __init__(self):
        super().__init__()
        self._paused = False
        self._wireframe = False
        self._theme_idx = 0

    def toggle_pause(self):
        self._paused = not self._paused

    def _tick(self, period, total):
        if self._paused:
            return
        # ... animate
```

## Running Things

Standard entry point:

```python
# main.py
if __name__ == "__main__":
    app = MyApp(width=1200, height=800)
    app.run(start_clocks=True)
```

## See Also

- [Scene](Scene) — cameras, lights, themes
- [Clocks & Input](Clocks-and-Input) — timers, keyboard, mouse
- [Architecture](Architecture) — full app structures, multiplayer, tools
