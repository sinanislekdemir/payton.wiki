# Physics

Physics integration uses **Bullet** via `pybullet`. Install it:

```bash
pip install pybullet
```

Payton auto-detects pybullet. Physics **just works** when you set `mass > 0`.

## Falling Cubes

```python
from payton.scene import Scene
from payton.scene.geometry import Cube
from payton.scene.material import RED

scene = Scene()

for i in range(5):
    cube = Cube()
    cube.position = [i * 1.5, 0, 5 + i]
    cube.mass = 1.0                      # <-- enables physics
    cube.material.color = RED
    scene.add_object(f"cube_{i}", cube)

scene.run()
```

## Static Objects

`mass = 0` means static (default). Great for floors, walls:

```python
from payton.scene.geometry import Plane

floor = Plane(width=20, height=20)
floor.mass = 0  # static (default)
scene.add_object("floor", floor)
```

## Constraints

Point-to-point joint:

```python
cube_a = Cube()
cube_a.position = [0, 0, 2]
cube_a.mass = 1.0

cube_b = Cube()
cube_b.position = [0, 0, 0.5]
cube_b.mass = 1.0

scene.add_object("a", cube_a)
scene.add_object("b", cube_b)

cube_a.constraint_point(
    cube_b,
    local_point=[0, 0, 0],
    target_point=[0, 0, 0]
)
```

## Dynamics

```python
cube.change_dynamics(
    friction=0.5,
    restitution=0.3,   # bounciness
    linear_damping=0.1,
    angular_damping=0.1
)
```

## Collision Shape

```python
cube.force_concave = False  # use convex hull (default)
cube.force_concave = True   # use mesh shape (slower, precise)
```

## Continuous Collision Detection

Prevents fast objects from passing through walls:

```python
scene = Scene(physics_force_continuous=True)
```

## What's Happening?

Add a debug render to see physics wireframes:

```python
# pybullet's built-in debug renderer is active
# when physics_client is available
```

## Complete Ball Bounce

```python
from payton.scene import Scene
from payton.scene.geometry import Sphere, Plane
from payton.scene.material import RED, GREEN

scene = Scene()

floor = Plane(width=10, height=10)
floor.material.color = GREEN
scene.add_object("floor", floor)

ball = Sphere(radius=0.3)
ball.position = [0, 0, 5]
ball.mass = 1.0
ball.material.color = RED
ball.change_dynamics(restitution=0.8)
scene.add_object("ball", ball)

scene.run()
```
