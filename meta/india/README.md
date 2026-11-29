# meta/india

The Taj Mahal complex for meta `/india`, built from scratch (no third-party models or textures): handmade-assets
`assets/models/buildings/taj-mahal/v001` (`build_taj_mahal.py`, Blender 5.3), packed with gltfpack 1.3.0 (`-cc -vp 16 -vn 10 -kn -km -ke -af 0 -ac`; needs the Meshopt decoder).

| file | what | triangles | origin, front |
|---|---|---|---|
| `taj-mahal.glb` | mausoleum on its 95 m plinth with the front stair, dome, 4 chhatris, 4 minarets | 77,399 | plinth centre at ground, stair toward +Z |
| `mosque.glb` | red sandstone mosque with three white domes (used turned round as the jawab too) | 27,320 | ground centre, facade toward +Z |
| `gate.glb` | the great gate (Darwaza-i-Rauza) with its rows of small chhatris | 77,038 | ground centre, one iwan toward +Z |

Metres, Y up. Plinth top at y 6.0; the scene's collision mirrors these sizes (`src/app/india-ground.ts`).
