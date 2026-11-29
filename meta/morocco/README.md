# meta/morocco

Chefchaouen for meta `/morocco`, built from scratch (no third-party models or textures) in handmade-assets, packed with gltfpack 1.3.0
(`-cc -vp 16 -vn 10 -kn -km -ke -af 0 -ac`; needs the Meshopt decoder). Metres, Y up. Colours are vertex colours over white materials;
`paint`, `trim` (door, window) and `paint`, `flower` (pots) are left near white for the scene to tint per copy.

| file | source | what | triangles |
|---|---|---|---|
| `kasbah.glb` | buildings/chefchaouen/v001 | rammed-earth kasbah, towers, gate (+x) with studded doors, rugs; origin mid-footprint | 10,438 |
| `mosque.glb` | buildings/chefchaouen/v001 | great mosque, green-tile roofs, doors (−x) under tile hoods, octagonal minaret 18 m with lantern and jamour | 16,456 |
| `fountain.glb` | buildings/chefchaouen/v001 | octagonal zellige fountain, rim at y 0.62 | 848 |
| `spanish-mosque.glb` | buildings/chefchaouen/v001 | the white mosque across the valley (far view) | 796 |
| `door.glb` | buildings/chefchaouen/v001 | horseshoe-arched house door on the wall plane z=0, front +z | 755 |
| `window.glb` | buildings/chefchaouen/v001 | grilled window, shutters, tiled hood; origin at the sill on z=0 | 790 |
| `aleppo-pine.glb` | vegetation/chefchaouen-plants/v001 | mature Aleppo pine, 12 m | 28,167 |
| `aleppo-pine-young.glb` | vegetation/chefchaouen-plants/v001 | young Aleppo pine, 6.5 m | 16,049 |
| `shade-tree.glb` | vegetation/chefchaouen-plants/v001 | the square's broad shade tree | 36,713 |
| `pot-geranium.glb` | vegetation/chefchaouen-plants/v001 | pot on a nail (origin; wall z=0) with geraniums | 1,225 |
| `pot-trailing.glb` | vegetation/chefchaouen-plants/v001 | the same pot with a trailing spider plant | 890 |

The bougainvillea on the walls is `meta/santorini/bougainvillea.glb`. Placement and collision live in meta `src/app/morocco-ground.ts`.
