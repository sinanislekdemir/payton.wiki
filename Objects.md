# Objects

All 3D objects live in `scene.objects["my_name"]`.

## Primitive Shapes

```python
from payton.scene.geometry import Cube, Sphere, Cylinder, Capsule, Plane

cube = Cube(width=1.0, height=1.0, depth=1.0)
sphere = Sphere(radius=0.5, parallels=12, meridians=12)
cylinder = Cylinder(bottom_radius=0.5, top_radius=0.3, height=1.0)  # tapered!
capsule = Capsule(radius=0.3, height=1.0)  # tapered too
plane = Plane(width=5.0, height=5.0)
```

## Transformations

```python
obj.position = [x, y, z]
obj.rotate_around_x(radians)
obj.rotate_around_y(radians)
obj.rotate_around_z(radians)
obj.scale(factor_x, factor_y, factor_z)
obj.direct_to([target_x, target_y, target_z])
obj.forward(distance)
```

## Parent-Child Hierarchy

```python
body = Cube()
arm = Cube()
arm.position = [0, 0, 1.5]       # relative to body
body.add_child("left_arm", arm)
scene.add_object("robot", body)

# Child's world position:
world_pos = arm.to_absolute([0, 0, 0])
```

## Custom Mesh

Build any shape triangle-by-triangle:

```python
from payton.scene.geometry import Mesh

mesh = Mesh()
mesh.add_triangle(
    vertices=[[0,0,0], [1,0,0], [0,1,0]],
    normals=[[0,0,1], [0,0,1], [0,0,1]],
    texcoords=[[0,0], [1,0], [0,1]]
)
scene.add_object("custom", mesh)
```

## Lines

```python
from payton.scene.geometry import Line

line = Line(vertices=[[0,0,0], [1,0,0], [2,1,0]])
line.material.color = [1.0, 0.0, 0.0]  # red
scene.add_object("path", line)
```

## MatrixPlane (Deformable Grid)

```python
from payton.scene.geometry import MatrixPlane

grid = MatrixPlane(width=5, height=5, x=10, y=10)
grid.grid[2][3] = 1.5           # raise a vertex
grid.color_grid[2][3] = [1,0,0] # color that vertex red
grid.update_grid()
scene.add_object("terrain", grid)
```

## Particle System

```python
from payton.scene.geometry import ParticleSystem

ps = ParticleSystem()
ps.add([0, 0, 0], color=[1, 0, 0])
ps.add([1, 0, 0], color=[0, 1, 0])
scene.add_object("particles", ps)
```

## Loaded Models

```python
from payton.scene.geometry import Wavefront, MD2, AWP3D

obj = Wavefront(filename="model.obj")
md2 = MD2(filename="model.md2")      # Quake 2 animated
awp = AWP3D(filename="model.awp3d")  # custom animated format
```

## Properties

Every object has:

| Property | Type | Description |
|----------|------|-------------|
| `position` | `[x, y, z]` | World position |
| `direction` | `[x, y, z]` | Unit direction vector |
| `matrix` | `4x4 list` | Full transform matrix |
| `visible` | `bool` | Show/hide |
| `material` | `Material` | Default material |
| `mass` | `float` | Physics mass (0 = static) |
| `track_motion` | `bool` | Record motion history |
| `shader` | `str` | Custom shader name |

## Methods

```python
obj.show()
obj.hide()
obj.clone()                     # Deep copy
obj.toggle_wireframe()          # Solid > Wireframe > Points
obj.step_back(10)               # Rewind tracked motion
obj.destroy()                   # Free GPU resources
obj.change_dynamics(friction=0.5, restitution=0.3)  # Physics
```

## JSON Import/Export

```python
from payton.scene.geometry import export_json, import_json

export_json(mesh, "model.json")
loaded = import_json("model.json")
```
