# space — 몰루 우주(space.molroo.com) 배포본

| 파일 | 용도 | 삼각형 | 크기 |
|---|---|---:|---:|
| `ship.glb` | 플레이어 우주 전투기(v002). 기수 +Z, 원점은 선체 중심. 빈 노드 `engine_l`/`engine_r`가 분사구 출구(불꽃 위치), 재질별 메시 10개(`ship_engine_glow`는 분사구 발광). 텍스처 없음, 금속성 0.35 이하 | 29,080 | 633 KB |
| `fighter.glb` | 플레이어 우주 전투기(v004, `ship.glb`의 후속). 기수 +Z, 원점 높이는 나셀 축. 빈 노드 `engine_l`/`engine_r`가 분사구 출구(불꽃 위치). 재질 1개, 1024px PBR 텍스처(WebP, `EXT_texture_webp`), 게임이 금속도를 0.5로 고정. `ship.glb`(v002)는 이전 게임 코드가 재질 이름별로 도색하므로 그 코드가 운영에서 빠질 때까지 둔다 | 30,000 | 1.9 MB |
| `station.glb` | 출발 지점의 궤도 정거장. 도킹 포트 +Z, 원점은 고리 중심. `ring` 노드를 Z축으로 돌리면 거주 고리 회전, `*_beacon_red` 메시는 깜빡이는 등 | 14,184 | 344 KB |
| `orbital.glb` | 궤도 정거장 v002(`station.glb`의 후속). 도킹 포트 +Z, 원점은 고리 중심. `ring` 노드(고리·바큇살)를 Z축으로 돌리면 회전, `hub`는 몸체·돛대·태양전지판. 빈 노드 `beacon_top`/`beacon_bottom`이 돛대 끝 등 위치. 재질 1개, 1024px PBR 텍스처(WebP, `EXT_texture_webp`), 게임이 금속도를 0.5로 고정. `station.glb`(v001)는 운영 게임 코드가 바뀔 때까지 둔다 | 40,000 | 1.8 MB |
| `drone.glb` | 적 드론(handmade-assets space-drone v001). 기수 +Z, 원점은 바운드 중심, 빈 노드 `engine`이 분사구(불꽃 위치). 재질 1개, 1024px PBR 텍스처(WebP, `EXT_texture_webp`) | 24,000 | 2.0 MB |
| `spitfire.glb` | 이전 Vite 버전의 우주선(Quaternius, [라이선스](QUATERNIUS_LICENSE.txt)). 새 버전은 쓰지 않는다 | | |

`ship.glb`·`station.glb`는 handmade-assets의 결정적 Blender 5.3 스크립트 출력과 바이트가 같다(수동 수정 없음).

- `ship.glb` ← `handmade-assets/assets/models/vehicles/space-fighter/v002/model.glb` (`build_ship.py`), SHA-256 `9608c098562429284dd262a95ae28d855dcb135d3465d8ca1a6a80127dcf8f7b`
- `station.glb` ← `handmade-assets/assets/models/buildings/orbital-station/v001/model.glb` (`build_station.py`), SHA-256 `26274df22525b5f7e60a314ec13879f3e2da133fd4d48e3ccfc3591c04a11042`

3d-maker `inspect`는 둘 다 `issues: []`, `warnings: []`. 렌더는 handmade-assets `assets/png/...`에 있다.

`drone.glb` ← `handmade-assets/assets/models/vehicles/space-drone/v001/model.glb` (SDXL 입력 → TRELLIS.2, `finish.py`, 텍스처 WebP 90), SHA-256 `ba73d6d697d11965bfc87e101e2a02b7f7096e52d0434a63d991221f90f7fa54`. `texture-inspect` `issues: []`(maker `inspect`는 WebP 디코드 불가로 PNG판에서 `issues: []`, 경고 2건: UV0 범위, 탄젠트 없음).

`fighter.glb` ← `handmade-assets/assets/models/vehicles/space-fighter/v004/model.glb` (v002 렌더 → 세부 프롬프트 SDXL img2img 2회 → TRELLIS.2, `finish.py`, 텍스처 WebP 90), SHA-256 `433daefee8e9c4d41cbff14beae0388380aeadff59160af04d0bc796db4b94e6`. `texture-inspect` `issues: []`, PNG판 `inspect` `issues: []`(경고 2건: UV0 범위, 탄젠트 없음). 이전 v003은 Git 이력 `7c9f6cc9`.

`orbital.glb` ← `handmade-assets/assets/models/buildings/orbital-station/v002/model.glb` (v001 사선 렌더 → 세부 프롬프트 SDXL img2img 2회 → TRELLIS.2, `finish.py`로 고리 분리, 텍스처 WebP 90), SHA-256 `f871eb1e08a7b81d33ddfb33fbd8f9e6ab73ff599201951eb8ca9b3fda4e1e08`. `texture-inspect` `issues: []`, PNG판 `inspect` `issues: []`(경고: UV0 범위, 탄젠트 없음).
