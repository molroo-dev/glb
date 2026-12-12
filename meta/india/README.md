# meta/india

The Taj Mahal complex and its garden life for meta `/india`, built from scratch (no third-party models or textures) in handmade-assets,
packed with gltfpack 1.3.0 (`-cc -vp 16 -vn 10 -kn -km -ke -af 0 -ac`; needs the Meshopt decoder). Metres, Y up, fronts toward +Z.

| file | source | what | triangles |
|---|---|---|---|
| `taj-mahal.glb` | buildings/taj-mahal/v003 | mausoleum on its 95 m plinth with the front stair, dome, chhatris, 4 minarets; inside, the octagonal hall, passage, cenotaphs, lattice screen and lamp (`Taj_Interior`) | 112,607 |
| `mosque.glb` | buildings/taj-mahal/v003 | red sandstone mosque, three white domes (also the jawab, turned round) | 32,008 |
| `gate.glb` | buildings/taj-mahal/v003 | the great gate with its rows of small chhatris | 87,150 |
| `peacock.glb` | animals/agra-fauna/v001 | nodes `Peacock_Body`, `Peacock_TrainClosed`, `Peacock_TrainFan` (pivots at the rump) | 19,332 |
| `monkey.glb` | animals/agra-fauna/v001 | a sitting rhesus macaque; `Monkey_Head` pivots at the neck | 9,938 |
| `pigeon.glb` | animals/agra-fauna/v001 | `Pigeon_Body`, `Pigeon_WingL/R` (pivots at the shoulders) | 6,334 |
| `boat.glb` | vehicles/yamuna-boat/v001 | painted rowing boat, 6 seats; `Boat_Oars` pivots between the tholes | 2,620 |
| `garden-wall.glb` | buildings/taj-garden/v001 | one 8 m run of the enclosure wall along +x (faces ±z): blind pointed arcade in marble line, kanguras; laid end to end, stretched to fit | 1,136 |
| `corner-tower.glb` | buildings/taj-garden/v001 | octagonal corner tower with its marble chhatri, 16.1 m | 5,592 |
| `tank.glb` | buildings/taj-garden/v001 | the raised marble tank at the crossing (12 m), its lotus fountain; the water is the scene's | 2,064 |
| `bench.glb` | buildings/taj-garden/v001 | the Diana bench, seat at 0.45 m | 400 |
| `spout.glb` | buildings/taj-garden/v001 | brass lotus-bud fountain spout, origin at the water | 288 |
| `cypress.glb` | vegetation/agra-cypress/v001 | Italian cypress, 8.6 m, foliage sprays (vertex colour) | 11,118 |

The three v003 facades use raised arch surrounds, eight-point floral inlays and recessed screens.

Plinth top at y 6.0; the scene's collision mirrors these sizes (`src/app/india-ground.ts`).
