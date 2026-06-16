# File Formats

## Wavefront OBJ

Load standard `.obj` files with basic material support.

```python
from payton.scene.geometry import Wavefront

model = Wavefront(filename="monkey.obj")
scene.add_object("monkey", model)
```

## Quake 2 MD2

Animated models with keyframe interpolation.

```python
from payton.scene.geometry import MD2

model = MD2(filename="model.md2")
scene.add_object("character", model)
```

Supports all MD2 animations (run, walk, shoot, etc.).

## AWP3D (Animated Wavefront Pack)

Custom format: a ZIP archive of per-frame OBJ files. Comes with a Blender export add-on in `plugins/`.

```python
from payton.scene.geometry import AWP3D

anim = AWP3D(filename="animation.awp3d", fps=30)
scene.add_object("animated", anim)
```

**Blender Export:** In Blender, load the add-on from `plugins/export_awp3d.py` to export animations as AWP3D.

## BVH Motion Capture

Load Biovision Hierarchy files for character animation:

```python
from payton.scene.geometry import RagDoll

ragdoll = RagDoll()
ragdoll.load_bvh("motion.bvh")
scene.add_object("character", ragdoll)
```

## JSON

Export/import meshes as portable JSON:

```python
from payton.scene.geometry import export_json, import_json

# Save
export_json(mesh, "model.json")

# Load
loaded = import_json("model.json")
scene.add_object("restored", loaded)
```

## Scene Serialization

Export entire scene state:

```python
data = scene.to_dict()

# Save to file
import json
with open("scene.json", "w") as f:
    json.dump(data, f)
```
