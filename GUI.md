# GUI

Payton has a built-in 2D UI system that renders on top of the 3D scene. All UI lives in a `Hud`.

## Hello Hud

```python
from payton.scene.gui import Hud, Text

hud = Hud()
text = Text(
    position=[10, 10],
    size=[200, 30],
    label="Hello Payton!"
)
hud.add_child("title", text)
scene.add_object("hud", hud)
```

## Window

Draggable windows with alignment:

```python
from payton.scene.gui import Window, Button, EditBox, Slider
from payton.scene.gui import WindowAlignment

def on_click():
    print("Clicked!")

def on_change(value):
    print(f"New value: {value}")

win = Window(
    title="Controls",
    width=300,
    height=400,
    align=WindowAlignment.RIGHT
)

btn = Button(
    label="Fire!",
    width=280, height=30,
    left=10, top=30,
    on_click=on_click
)
win.add_child("fire_btn", btn)

slider = Slider(
    label="Speed",
    width=280, height=20,
    left=10, top=70,
    min_value=0.0, max_value=10.0,
    on_change=on_change
)
win.add_child("speed", slider)

edit = EditBox(
    value="type here",
    width=280, height=30,
    left=10, top=100,
    on_change=lambda v: print(v)
)
win.add_child("input", edit)

hud.add_child("window", win)
scene.add_object("hud", hud)
```

## Progress Bar

```python
from payton.scene.gui import ProgressBar

bar = ProgressBar(
    min_value=0, max_value=100,
    width=280, height=20,
    left=10, top=50
)
bar.value = 65
```

## Panel

Container for grouping widgets.

```python
from payton.scene.gui import Panel

panel = Panel(width=300, height=200, left=0, top=0)
panel.add_child("btn", Button(...))
```

## Help Window

Built-in keyboard controls reference:

```python
from payton.scene.gui import help_win

hud.add_child("help", help_win())
```

Press `H` to toggle it.

## Info Box

Quick text overlay:

```python
from payton.scene.gui import info_box

hud.add_child("info", info_box(left=10, top=10, label="FPS: 60"))
```

## UI Themes

```python
from payton.scene.gui import UI_THEME_BLENDER, UI_THEME_STUDIO, UI_THEME_GAMEENGINE

# Auto-synced to scene theme by default
# Override:
scene.ui_theme = UI_THEME_BLENDER
```
