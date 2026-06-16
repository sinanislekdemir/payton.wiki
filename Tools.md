# Mesh Tools

Mesh generation and editing tools in `payton.tools.mesh`.

## Extrude Line

Turn a 2D profile into 3D:

```python
from payton.scene.geometry import Line
from payton.tools.mesh import extrude_line

line = Line(vertices=[[0,0,0], [1,0,0], [1,2,0], [0,2,0]])
wall = extrude_line(line, direction=[0, 0, 1], distance=3.0)
scene.add_object("wall", wall)
```

## Rotate Line

Create a lathe/swept surface:

```python
from payton.tools.mesh import rotate_line

profile = [[0,0,0], [0.5,1,0], [0.3,2,0]]
vase = rotate_line(profile, axis=[0,0,1], angle=6.28, steps=32)
scene.add_object("vase", vase)
```

## Lines to Mesh

Fill between lines to make a surface:

```python
from payton.tools.mesh import lines_to_mesh

lines = [line_a, line_b, line_c]
mesh = lines_to_mesh(lines)
```

## Merge

```python
from payton.tools.mesh import merge_mesh

combined = merge_mesh(cube_mesh, sphere_mesh)
```

## Subdivide

Smooth by subdividing:

```python
from payton.tools.mesh import subdivide

smooth = subdivide(mesh)           # one iteration
smooth = subdivide(mesh, 2)       # two iterations
```

## Mirror

```python
from payton.tools.mesh import mirror

mirrored = mirror(mesh, axis="x")  # x, y, or z
```

## Extrude Face

```python
from payton.tools.mesh import extrude_face

extruded = extrude_face(mesh, face_index=0, distance=1.0)
```

## Smooth

```python
from payton.tools.mesh import laplacian_smooth

smooth = laplacian_smooth(mesh, iterations=5)
```

## Decimate

Reduce polygon count:

```python
from payton.tools.mesh import decimate

low_poly = decimate(mesh, target_ratio=0.3)  # keep 30%
```

## Sweep

Sweep a profile along a path:

```python
from payton.tools.mesh import sweep

profile = [[-0.1, 0, 0], [0.1, 0, 0]]
path = [[0, 0, 0], [1, 0, 0], [2, 1, 0], [3, 0, 0]]
result = sweep(profile, path, closed=False)
```

## Tube

Like sweep but with circle profile:

```python
from payton.tools.mesh import tube

path = [[0, 0, 0], [1, 0, 0], [2, 1, 0]]
t = tube(path, radius=0.1, segments=8)
```

## Loft

Create surface between multiple cross-section lines:

```python
from payton.tools.mesh import loft

lines = [profile_a, profile_b, profile_c]
surface = loft(lines)
```

## CSG Operations

Boolean geometry:

```python
from payton.tools.mesh import csg_union, csg_difference, csg_intersect

union = csg_union(cube, sphere)
diff = csg_difference(cube, sphere)     # cube - sphere
inter = csg_intersect(cube, sphere)     # overlap
```

All tools return `Mesh` objects ready to add to a scene.
