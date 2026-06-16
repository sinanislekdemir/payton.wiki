# Clocks & Input

## Clocks (Timed Callbacks)

Run code on a timer. Clocks run in background threads.

```python
def tick(period, total):
    scene.objects["cube"].rotate_around_z(0.01)

scene.create_clock("rotator", 0.016, tick)
#                          ^ period in seconds
```

`period` = time since last tick. `total` = time since clock creation.

**Start the scene with clocks running:**

```python
scene.run(start_clocks=True)
```

**Or start them later:**

```python
scene.clocks["rotator"].run()
```

### Non-Stop Clocks (can't be paused)

```python
scene.create_clock("vital", 1.0, my_callback, non_stop=True)
```

Space bar pauses/unpauses all clocks. Non-stop clocks ignore this.

### Clock Controls

```python
scene.clocks["rotator"].pause()
scene.clocks["rotator"].kill()  # remove forever
```

## Keyboard Input

Add a custom controller to the chain:

```python
from payton.scene.controller import Controller
import sdl2

class MyController(Controller):
    def keyboard(self, event, scene):
        if event.type == sdl2.SDL_KEYDOWN:
            key = event.key.keysym.sym
            if key == sdl2.SDLK_UP:
                scene.objects["cube"].position[2] += 0.1
            elif key == sdl2.SDLK_DOWN:
                scene.objects["cube"].position[2] -= 0.1
        return False  # don't block other handlers

scene.controller.add_controller(MyController())
```

Return `True` to stop the event chain, `False` to let it propagate.

## Mouse Input

Same `Controller` subclass:

```python
class MouseCtrl(Controller):
    def mouse(self, event, scene):
        if event.type == sdl2.SDL_MOUSEBUTTONDOWN:
            print(f"Mouse clicked at ({event.button.x}, {event.button.y})")
        return False
```

## Built-in Controllers

The default controller chain is:

1. `GUIController` — handles EditBox input, window dragging
2. `SceneController` — handles camera orbit/pan/zoom + keyboard shortcuts (Space, W, G, C, Esc, H, F2, F3)

Your controllers get inserted into the chain:

```python
scene.controller.add_controller(MyController())
```
