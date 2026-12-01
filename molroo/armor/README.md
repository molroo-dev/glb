# Molroo armor

Four armor tiers, each with a rigged replacement body and a static ground pickup. See [manifest.json](manifest.json) for provenance, hashes and inspection results.

| Tier | Body | Ground pickup |
| --- | --- | --- |
| Basic (common) | [basic-body.glb](basic-body.glb) | [basic-drop.glb](basic-drop.glb) |
| Rare | [rare-body.glb](rare-body.glb) | [rare-drop.glb](rare-drop.glb) |
| Epic | [epic-body.glb](epic-body.glb) | [epic-drop.glb](epic-drop.glb) |
| Legendary | [legendary-body.glb](legendary-body.glb) | [legendary-drop.glb](legendary-drop.glb) |

Bodies use KayKit Rig_Medium with 21 joints, embedded 1024px color and no embedded animation. A player instance maps the body skin's joint indices to its live bones by name. The original head and hand sockets stay attached. The body includes arms, legs, and an ArmorNeck mesh. The app hides the original separate neck when equipping ArmorNeck and restores it on removal. Pickups use embedded 1024px color with no rig. All models use metres, +Y up and +Z forward.

All eight staged GLBs passed structure and texture checks. Three.js loaded, attached, animated and detached the four bodies for each of the five Molroo avatars. The neck update was also checked in the browser on Mom with rare armor from four angles. Continuous clearance across all animations was not tested. Source production and motion limits are described in the handmade-assets source folders listed in the manifest.

Licenses and notices are shared with [Molroo characters](../characters/README.md#sources-and-notices).

The body revisions from Blender include recessed collar interiors and localized hand shape and color cleanup. The exported bodies use the existing inverse bind matrices, hand sockets, and ArmorNeck meshes. Three.js attachment, walking, and detachment were rechecked on all 20 avatar and tier combinations.
