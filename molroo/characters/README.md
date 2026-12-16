# Molroo characters

Character meshes, embedded textures and rigs. Shared animations are loaded separately from [molroo/animations](../animations/README.md). Paths/checksums are in [manifest.json](manifest.json).

**2026-12-05 reduction:** each character available at the time's head and body were decimated to about 20,000 triangles each (about 40,000 a character, from 180,000–210,000), keeping the rig, weights, UVs, maps and shared-clip binding. Current byte counts, triangles and hashes are in the manifest; per-character notes below describe the sources before this pass. Checks and renders: handmade-assets `validation/molroo-characters-distribution/v022`.

| Character | Model | Preview | Shared motions |
| --- | --- | --- | --- |
| Bob coat | [bob-coat.glb](bob-coat.glb) | [bob-coat.png](bob-coat.png) | [kaykit-medium.glb](../animations/kaykit-medium.glb), 17 clips |
| Boy | [boy.glb](boy.glb) | [boy.png](boy.png) | [kaykit-medium.glb](../animations/kaykit-medium.glb), 17 clips |
| Flower hat girl | [flower-hat-girl.glb](flower-hat-girl.glb) | [flower-hat-girl.png](flower-hat-girl.png) | [kaykit-medium.glb](../animations/kaykit-medium.glb), 9 fitted clips embedded plus shared motions |
| Astronaut | [astronaut.glb](astronaut.glb) | [astronaut.png](astronaut.png) | [kaykit-medium.glb](../animations/kaykit-medium.glb), 17 clips |
| Santa man | [santa-man.glb](santa-man.glb) | [santa-man.png](santa-man.png) | [kaykit-medium.glb](../animations/kaykit-medium.glb), 17 clips |
| Santa woman | [santa-woman.glb](santa-woman.glb) | [santa-woman.png](santa-woman.png) | [kaykit-medium.glb](../animations/kaykit-medium.glb), 17 clips |

![Bob coat with shared Idle_A](bob-coat.png)

## Bob coat

The v043 release repairs the bob-coat front seam and lower lining during floor and chair sitting. The coat front is now part of the outer shell, the purple lining sits inward and the lower cloth follows the hips and thighs without being pulled apart. The previous hair, trousers, boots, and buttons remain. The v042 version stays available by its previous immutable commit.

This version keeps the separate Head group and skinned Body, 21 Rig_Medium joints, equipment anchors, and embedded Waving and Melee_Unarmed_Attack_Punch_A overrides. The thumbnail shows Idle_A at 0.3 seconds. The source and pose review are in the handmade-assets bob-coat v043 folder on the authoring computer. See manifest.json for model identity and QA limits.

## Sources and notices

References were user-supplied/generated; shape/paint used Hunyuan3D Mini/Paint with local finishing. Provenance remains with the source versions.

- KayKit rig/animations: Kay Lousberg, [CC0 notice](licenses/License-KayKit.txt).
- Installed generation/paint terms: [License-Hunyuan3D-2.0.txt](licenses/License-Hunyuan3D-2.0.txt), [NOTICE-Hunyuan3D-2.0.txt](licenses/NOTICE-Hunyuan3D-2.0.txt).

The component CC0 notice is not a blanket license for the entire character. Staging/separation does not establish additional reference-image rights.



## Boy

![Boy Idle_A](boy.png)

- v012 uses the shared mannequin, custom chestnut waves, sweatshirt, trousers and sneakers. Source in handmade-assets/assets/models/characters/parts/boy/v012 and game export in full/boy/v012.
- 3,215,296 bytes, 59,954 triangles, 30,287 vertices. Separate Head and skinned Body with 21 Rig_Medium joints and both hand sockets. The 512px preview shows Idle_A at 0.3s.
- Prefer the nine embedded clips listed in manifest.json for this model. Meta maps Idle_A, Walking_A and Running_A to idle, walk and run. Other motions use shared clips. The old painted Boy and its runtime weight correction belong to the previous release.

## Flower hat girl

![Mom Idle_A](flower-hat-girl.png)

- Mom v013 uses the common face and body with a short perm, a knitted flower hat, round glasses and a checked blouse. Source in handmade-assets/assets/models/characters/parts/flower-hat-girl/v013 and game export in full/flower-hat-girl/v013.
- 3,616,076 bytes, 63,990 triangles, 33,107 vertices. Two embedded pattern maps. Head and skinned Body use 21 Rig_Medium joints and both hand sockets.
- Use the nine embedded clips for fitted movement and gestures. Map Idle_A, Walking_A and Running_A to idle, walk and run. Use shared clips for other motions.

## Father

Father v011 rebuilds the charcoal waves, color-block windbreaker and lace-up boots on the shared face and body. The side hairline reaches just above the ears and the rear sweeps lower around the nape. The v011 release is a byte-for-byte copy from the separately retained Molroo handmade authoring bundle (`Molroo-Father-v011-Final/out/father.glb`).

- [Model](father.glb): 10,549,984 bytes, 207,653 triangles, 112,231 vertex records. Geometry uses vertex colors; no external textures. The KayKit Rig_Medium skin keeps 21 joints and both hand sockets. `Head` and `Body` remain available for the equipment system.
- [Selection thumbnail](father.png): 512×512, rendered from v011 in shared `Idle_A` at 0.192s.
- The 12 embedded clips are facial expressions only. No locomotion or seating clip is bundled with the model; existing shared playback remains in place.
- Khronos validation: zero errors and warnings. Both ears are clear. Hair and collar remained separated at 1,016 sampled poses across idle, gestures, crouch, walk and both seating cycles. This does not certify all animation times or equipment clearance.

## Long hair cardigan

- Source: `handmade-assets/assets/models/characters/full/long-hair-cardigan/v003/model.glb`. The [distribution GLB](long-hair-cardigan.glb) removes the eight embedded clips and preserves the source meshes, skin, hand sockets and five embedded base-color textures. The [512px preview](long-hair-cardigan.png) is the source v005 three-quarter bind-pose render.
- Three.js loaded the model and bound all tracks of the 29 clips used by Meta's shared character and battle playback. The sampled skinned vertices moved and stayed finite in each clip. The source's eight embedded clips also passed those checks before stripping.
- Across 21 samples per shared clip, edges at least 1 mm long stretched up to 2.97× in Walking_A, 3.26× in sit_floor and 3.31× in Lie_StandUp. This sampled check leaves continuous clipping and in-scene contact unverified.

## Santa man and Santa woman

- TRELLIS.2 models with hand-painted catchlights baked into the embedded 1024px base color. The verified mesh and skin weights are carried over at approximately 100,000 triangles per character.
- The 21-joint Rig_Medium models use the shared 17 clips. External library binding matched the embedded review models across 544 sampled poses per character.

- Santa brightness revision: use nonmetallic shading with roughness 0.8, matching Boy, Father and Bob coat. Lift skin midtones in the base color, keeping the catchlights and normal map.
- Santa shadow revision: reuse the base color as a 0.24 emissive contribution for visibility in scene shadows. The shadow-casting mesh and rig are unchanged.
- Santa cloth revision: unify the red palette across each hat and coat and between avatars. Preserve the skin tone and catchlights.
