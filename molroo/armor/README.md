# Molroo armor

Four armor tiers, each with a rigged replacement body and a static ground pickup. See [manifest.json](manifest.json) for provenance, hashes and inspection results.

| Tier | Body | Ground pickup |
| --- | --- | --- |
| Basic (common) | [basic-body.glb](basic-body.glb) | [basic-drop.glb](basic-drop.glb) |
| Rare | [rare-body.glb](rare-body.glb) | [rare-drop.glb](rare-drop.glb) |
| Epic | [epic-body.glb](epic-body.glb) | [epic-drop.glb](epic-drop.glb) |
| Legendary | [legendary-body.glb](legendary-body.glb) | [legendary-drop.glb](legendary-drop.glb) |

Bodies use KayKit Rig_Medium with 21 joints, embedded 1024px color and no embedded animation. A player instance maps the body skin's joint indices to its live bones by name. The original head, separate neck when present, and hand sockets stay attached. The body includes arms and legs. Pickups use embedded 1024px color with no rig. All models use metres, +Y up and +Z forward.

All eight staged GLBs passed structure and texture checks. Three.js loaded, attached, animated and detached the four bodies for each of the five Molroo avatars. That check sampled geometry and did not evaluate fit at the neck seam or render textures in a browser. Source production and motion limits are described in the handmade-assets source folders listed in the manifest.

Licenses and notices are shared with [Molroo characters](../characters/README.md#sources-and-notices).
