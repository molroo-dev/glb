# meta/earth — 지구 배포본

`/earth` 장면(걸어 다니는 작은 지구)용 정적 GLB. 미터·Y-up.

| 파일 | 용도 | 크기 |
|---|---|---:|
| `signpost.glb` | (이전 나라 푯말. 새 배포 뒤 지워도 됨) 기둥 두 개 x ±0.93 사이에 널판 세 장(가운데 y 2.15, 앞뒷면 z ±0.0225), 위아래 테두리, 작은 맞배 지붕(용마루 3.0 m). 글씨는 meta 쪽에서 판 앞뒷면에 얹는다 | 66 KB |
| `signboard.glb` | 나라 푯말: 돌 몇 개로 다진 외기둥(윗면 2.5 m) 앞뒤에 닳고 갈라진 널판 세 장씩 못으로 박음(2.15×1.04 m, 가운데 y 1.78, 앞뒷면 z ±0.103). 글씨는 meta 쪽에서 얹는다 | 634 KB |
| `flagpole.glb` | 국기 깃대: 4.1 m 쇠기둥, 위아래 둥근 마개와 깃발 고리 둘. 기울이고 천을 다는 건 meta 쪽 | 257 KB |
| `flags/<나라>.webp` | 국기 17장, 높이 최대 512·너비 최대 768 px, 나라별 실제 비율(네팔은 투명 배경). [hampusborgos/country-flags](https://github.com/hampusborgos/country-flags) SVG(퍼블릭 도메인)에서 변환 | 1–16 KB |
| `boat.glb` | 바다 위 1인용 작은 보트: 길이 2.4 m·폭 1.1 m, 뱃머리 +z, 원점은 수면. 옆면이 벌어진 빨간 선체, 바닥판(윗면 y 0.165)에 앉고 뒤 가로대·앞 가로대·앞갑판, 양옆에 걸친 노 한 쌍, 황동 노걸이 | 192 KB |

## 원본·재현

meta 저장소 `node scripts/earth.mjs <signboard|flagpole|boat>` → 3d-maker `maker prop`. 레시피는 meta `assets/earth-<이름>.prop.json`. 압축하지 않았다. 모두 `issues: []`. 경고는 `not on the ground` 하나씩(푯말의 `stone6: floating`은 땅에 놓인 돌): 푯말과 깃대는 비탈에서 뜨지 않게 0.15–0.2 m 묻은 것이고, 보트는 용골이 수면 아래 0.15 m까지 잠긴 것이라 모두 의도된 것.

`flags/uk.webp` (added 2026-11-26): 768×384, converted from the same set's gb.svg.

`flags/space.webp` (added 2026-11-28): 768×512, 우주 (나로 우주센터) 푯말의 깃발. 국기가 아니라 meta에서 PIL로 그린 것(남색 밤하늘·고리 두른 지구·별).

`flags/brazil.webp` (added 2026-11-29): 731×512, converted from the same set's br.svg (아마존 푯말).

`flags/morocco.webp`, `flags/india.webp` (added 2026-11-29): 768×512, the 모로코·인도 signposts' flags. Drawn in PIL from the flags' official geometry by meta `scripts/earth-flags.py` (not from the SVG set).

`flags/namibia.webp`, `flags/turkmenistan.webp` (768×512) and `flags/tuvalu.webp` (768×384) (added 2026-12-04): converted from the same set's na.svg, tm.svg and tv.svg in headless Chromium. Their signposts were added without them, which broke /earth.

`flags/peru.webp`, `flags/czechia.webp` (768×512), `flags/iceland.webp` (700×504, 18:25) and `flags/jordan.webp` (768×384) (added 2026-12-05): the 페루·체코·아이슬란드·요르단 signposts' flags, drawn in PIL from the flags' official geometry by meta `scripts/earth-flags.py peru czechia iceland jordan`. Peru's is the plain national flag (bandera nacional), without the state ensign's arms.

`pirate-caravel.glb` (1.2 MB), `pirate-galley.glb` (1.2 MB), `pirate-galleon.glb` (1.5 MB) (added 2026-12-06): 해상 전투 해적선. 뱃머리 +z, 수면 y 0, 전장 9 / 12 / 15 m, 돛대 끝 7.3 / 8.0 / 11.7 m. 갤리선 양옆 노는 Blender 보강. 원본·검증은 handmade-assets `assets/models/vehicles/meta-ships/v002/`. WebP 텍스처 + gltfpack `-cc -kn`(Meshopt).

`rail-train-v002.glb`, `rail-coach-v002.glb`, `earth-halt-v002.glb` (added 2026-12-22): 동화풍으로 다시 만든 세계 철도 기관차·객차와 간이역. 피벗 이름과 위치, 궤간, 연결 길이는 이전 파일과 같다. KHR_mesh_quantization(법선·UV)과 WebP 텍스처를 쓴다. 원본은 handmade-assets `vehicles/earth-train/v002`, `vehicles/earth-coach/v002`, `buildings/earth-halt/v002`. 이전 `rail-train.glb`, `rail-coach.glb`, `earth-halt-v001.glb`는 고정 URL 호환용으로 남긴다.

`palm-v003.glb`, `arcade-v003.glb`, `arcade-hall-v003.glb`, `gable-v003.glb`, `gable-hall-v003.glb` (added 2026-12-22): 동화풍으로 다시 만든 지역 진입점 마을 건물. 기준점·벽·층 높이는 v002와 같고 기초 밑면은 y=-.3이다. 재질 `Tint`는 앱이 마을별 지붕·회벽 색을 곱하는 부분이다. EXT_meshopt_compression(정점 코덱 v0), KHR_mesh_quantization, EXT_texture_webp가 필요하다. 커밋 `b6a88f4b`의 같은 이름 파일은 앱 디코더가 읽지 못하는 코덱 v1이므로 쓰지 않는다.
