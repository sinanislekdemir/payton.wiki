# Architecture

How to build real applications with Payton — multiplayer, games, design tools.

## Project Structure

Split your project like the real examples do:

```
mygame/
├── main.py          # entry point, create scene, run()
├── scene.py         # Scene subclass (game logic, state)
├── controllers.py   # Custom controllers
├── objects.py       # Object builders, spec dicts
├── ui.py            # HUD/Window layout builders
├── io.py            # Save/load/export
└── network.py       # Sockets, protocols (if multiplayer)
```

## Full Game Structure (CyberArena)

Based on `examples/high-level/cyberarena/`:

```python
from payton.scene import Scene
from payton.scene.geometry import Cube, Sphere
from payton.scene.collision import CollisionTest
from payton.scene.gui import Hud, Window, Button

class MyGame(Scene):
    def __init__(self):
        super().__init__()
        self._wireframe = False
        self._score = 0
        self._life = 3

        self._build_world()
        self._build_player()
        self._build_enemies()
        self._build_hud()
        self._build_collisions()
        self._build_gui()

        self.create_clock("update", 0.016, self._tick)
        self.create_clock("hud", 0.25, self._refresh_hud)

    def _build_world(self):
        from payton.scene.geometry import Plane
        floor = Plane(width=20, height=20)
        self.add_object("floor", floor)

    def _build_collisions(self):
        ct = CollisionTest(callback=self._on_collision)
        ct.add_object(self.objects["player"])
        for e in self.enemies:
            ct.add_object(e)
        self.add_collision_test("main", ct)

    def _on_collision(self, collision, pairs):
        for a, b in pairs:
            self._score += 10
            collision.resolve(a, b)

    def _tick(self, period, total):
        if self._life <= 0:
            self.clocks["update"].pause()
            return
        self._animate_enemies(period)

    def _build_gui(self):
        hud = Hud()
        win = Window("Pause", width=200, height=100)
        btn = Button("Resume", width=180, height=30,
                     left=10, top=30, on_click=self._resume)
        win.add_child("btn", btn)
        hud.add_child("win", win)
        self.add_object("hud", hud)

    def _resume(self):
        self.clocks["update"].run()
```

## Multiplayer Architecture

Based on `examples/high-level/multiplayer/`.

### Server (no Payton needed)

```python
import socket, threading
from queue import Queue

class GameServer:
    def __init__(self, host="127.0.0.1", port=6000):
        self.clients = []
        self.history = []
        self.queue = Queue()
        self.sock = socket.socket()
        self.sock.bind((host, port))
        self.sock.listen(5)
        threading.Thread(target=self._consumer, daemon=True).start()

    def accept(self):
        while True:
            cs, addr = self.sock.accept()
            t = threading.Thread(target=self._reader, args=(cs,), daemon=True)
            t.start()
            self.clients.append(cs)
            for msg in self.history:
                cs.send(msg.encode())

    def _reader(self, cs):
        while True:
            data = cs.recv(1024).decode()
            if data:
                self.queue.put((cs, data))

    def _consumer(self):
        while True:
            cs, data = self.queue.get()
            self.history.append(data)
            for c in self.clients:
                try: c.send(data.encode())
                except: self.clients.remove(c)
```

### Client (Scene subclass)

```python
import socket, uuid
from payton.scene import Scene

class GameClient(Scene):
    def __init__(self):
        super().__init__()
        self._id = str(uuid.uuid4())
        self._sock = socket.socket()
        self._sock.connect(("127.0.0.1", 6000))
        self._sock.setblocking(False)
        self.add_click_plane([0, 0, 0], [0, 0, 1], self._on_click)
        self.create_clock("network", 0.001, self._listen, non_stop=True)

    def _listen(self, period, total):
        try:
            data = self._sock.recv(1024).decode()
            parts = data.split("|")
            if parts[0] != self._id:
                # spawn other player's cube at parts[1], parts[2], parts[3]
                pass
        except BlockingIOError:
            pass

    def _on_click(self, hit):
        msg = f"{self._id}|{hit[0]}|{hit[1]}|{hit[2]}"
        self._sock.send(msg.encode())
```

## UI Builder Pattern

Separate UI construction into a function:

```python
# ui.py
from payton.scene.gui import Hud, Window, Button, EditBox, Slider

def build_ui(scene):
    hud = Hud()
    win = Window("Inspector", width=250, height=400, left=10, top=10)
    widgets = {}

    widgets["status"] = Button("Ready", width=230, height=25,
                               left=10, top=30, on_click=None)

    widgets["speed"] = Slider("Speed", width=230, height=20,
                              left=10, top=65, min_value=0, max_value=10,
                              on_change=scene.set_speed)

    win.add_child("status", widgets["status"])
    win.add_child("speed", widgets["speed"])
    hud.add_child("win", win)
    return hud, widgets
```

Then in your Scene:

```python
def __init__(self):
    super().__init__()
    self._hud, self._widgets = build_ui(self)
    self.add_object("hud", self._hud)

def set_speed(self, value):
    self._speed = value
    self._widgets["status"].label = f"Speed: {value:.1f}"
```

## Event Flow

```
SDL2 Event
  │
  ├─► Controller.keyboard/mouse(event, scene)
  │     ├─► GUIController (EditBox, Window drag)
  │     ├─► SceneController (camera orbit, zoom, quit, grid, space)
  │     └─► YourController (game-specific input)
  │
  ├─► add_click_plane callback (3D click → world coords)
  │
  ├─► on_select callback (object selection → hit list)
  │
  └─► CollisionTest callback (collision pairs → resolve)
```

## Clock as Your Game Loop

| Use Case | Period | Example |
|----------|--------|---------|
| Animation / physics | 0.016s (60fps) | Rotate, move, AI |
| HUD refresh | 0.25s | FPS counter, score |
| Network polling | 0.001s | Read socket |
| Slow timers | 1-5s | Spawn enemies, power-ups |

**Don't** create one clock per object — GIL makes many threads lag. One `"update"` clock that loops over all objects.

## Selection with Nearest-Pick

When multiple objects overlap:

```python
from payton.math import distance

def select_from_hits(self, hits):
    candidates = [o for o in hits if o.name in self.design_specs]
    if not candidates:
        return
    nearest = min(candidates,
        key=lambda o: distance(o.position, self.active_camera.position))
    self.select_object(nearest.name)
```

## Collision Cooldown

Collision pairs fire every frame while objects overlap. Call `resolve()` to clear:

```python
def _on_collision(self, collision, pairs):
    for a, b in pairs:
        a.material.color = [1, 0, 0]  # flash red
        collision.resolve(a, b)       # clear for re-trigger
```

## Theme Switching at Runtime

```python
class App(Scene):
    def __init__(self):
        super().__init__(theme=THEME_STUDIO)

    def cycle_theme(self):
        from payton.scene import THEME_BLENDER, THEME_STUDIO, THEME_GAMEENGINE
        themes = [THEME_BLENDER, THEME_STUDIO, THEME_GAMEENGINE]
        self._theme_idx = (self._theme_idx + 1) % 3
        self.apply_theme(themes[self._theme_idx])
```

## See Also

- [Object-Oriented Programming](Object-Oriented-Programming) — Scene subclassing, composition
- [Clocks & Input](Clocks-and-Input) — timers, keyboard, mouse
- [Physics](Physics) — bullet integration
- [GUI](GUI) — UI toolkit reference
