# Loose hair: notes for AI agents

Loose hair for Blender, strand by strand, from a tight afro to long and straight. It rests on the head and shoulders, and fits any head shape. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Loose hair.blend` | The node group `Loose hair` |
| `asset.json` | The version, every setting with its limits, and what it needs |

## Use it from Python

Run this from the repository folder. `human-body` has to be beside it.

```python
import bpy

def load(path, *names):   # links node groups, objects or materials by name
    with bpy.data.libraries.load(path, link=True, relative=False) as (src, dst):
        for kind, name in names: setattr(dst, kind, [name])
    return [getattr(dst, kind)[0] for kind, name in names]

def put(obj, group, **settings):   # adds the group as a modifier and changes settings
    mod = obj.modifiers.new(group.name, "NODES"); mod.node_group = group
    ids = {s.name: s.identifier for s in group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
    for name, value in settings.items(): getattr(mod.properties.inputs, ids[name.replace("_", " ")]).value = value
    return mod

group, model = load("../human-body/Human body.blend", ("node_groups", "Human body"), ("objects", "Human body"))
body = bpy.data.objects.new("Body", model.data); bpy.context.scene.collection.objects.link(body)
put(body, group, Bust_only=True)

group, = load("Loose hair.blend", ("node_groups", "Loose hair"))
obj = bpy.data.objects.new("Loose hair", bpy.data.hair_curves.new("Loose hair")); bpy.context.scene.collection.objects.link(obj)
put(obj, group, Body=body, Length=0.34, Curl=1.0, Curl_size=0.016, Lock_size=0.014)
```

## What to rely on

- **It needs a hair curves object.** Blender doesn't draw strands that nodes make on a mesh.
- **The same hairs stay in place** whatever the face does. The number of hairs, the hairline, Parting, Swept back, Seed and Detail change which hairs there are.
- **Clothes** takes one object. The hair rests on it as well as on the body. Join several pieces first.
- **Tucked** hair passes above the ear, behind it, and then behind the shoulder. The places come from the body's `rest` positions, so any face, age or pose works.
- **Rests on** takes a collection, such as all the pieces of a desk. Each strand is followed from the head, so thin things work too. Don't put the body or its clothes in it.
- **Curl size and Lock size go together.** Keep Lock size a little under Curl size, or the locks look like wires.
- **Locs** is meant to be 0 or 1. Locks with too few hairs, which happens at the hairline, become short edge hair, so they don't hang over the face as wisps.
- **Frizz above about 0.3** loosens the curls, as an afro needs. Below that, the hairs in a lock share one path.
- **On a posed body,** choose the bent body as Body. The hair hangs down from a tilted head by the values that [Human rig](https://github.com/StoryUniverseStudio/human-rig) stores on the skin.
- **Material:** `Hair`. [Hair](https://github.com/StoryUniverseStudio/hair) is made for it.
- **On a Mac,** turn off MetalRT in the Cycles settings for close-ups. It can draw dots at the tips of hairs.

## Change it

After a change, look at the parting close up on long, straight hair. If the first steps along a strand are too long, they run under the scalp and leave a bald strip.

The script is `loose-hair/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring), and `human/README.md` there says what it needs. Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Keep setting, attribute and material names the same, because [Human head](https://github.com/StoryUniverseStudio/human-head) depends on them.
