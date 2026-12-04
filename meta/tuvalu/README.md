# meta/tuvalu — 투발루 푸나푸티 배포본

`/tuvalu` 장면(활주로가 마을 운동장이 되는 푸나푸티 환초)용 정적 GLB. 미터·Y-up, 원점은 바닥면 중앙, 앞은 +Z. 텍스처 없이 재질 값만 쓴다.

| 파일 | 용도 |
|---|---|
| `turboprop.glb` | 고익 쌍발 터보프롭(6엽 프로펠러, T자 꼬리, 동체 스폰슨의 주바퀴). 날개폭 20 m, 길이 20 m, 높이 5.54 m, 18,628 삼각형. 바퀴 접지면 y=0. `prop_left`·`prop_right` 노드는 프로펠러 축(로컬 Z 회전). 운항사 표기 없는 일반 도색 |
| `house-a.glb` … `house-d.glb` | 함석 골지붕 단층집 4종(회색 박공, 파란 지붕 베란다, 빨간 측면 박공, 청록 지붕과 빗물 탱크). 모두 벽 6 × 7.5 m, 벽 높이 2.8 m 기준이라 장면이 집마다 크기에 맞춰 늘린다. 1,278–1,902 삼각형 |
| `terminal.glb` | 공항 터미널. 12 × 28 m, 서쪽(−X)에 기둥 베란다, 파란 골지붕, 빈 이름판. 벽은 x −3.6–6. 4,090 삼각형 |

야자수·도니·고사목은 `../coral/palm.glb`, `../mojito/dhoni.glb`, `../namibia/dead-camelthorn.glb`를 그대로 쓴다.

## 원본·재현

handmade-assets `assets/models/vehicles/funafuti-turboprop/v001`(`build_turboprop.py`)과 `assets/models/buildings/funafuti-village/v001`(`build_village.py`). Blender 5.3 절차형 빌드이며 배포 파일은 각 원본 GLB와 바이트가 같다. 모든 파일 `npm run maker -- inspect`: `issues: []`, `warnings: []`.
