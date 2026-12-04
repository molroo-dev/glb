# meta/namibia — 나미비아 데드블레이 배포본

`/namibia` 장면(소서스플라이 붉은 모래언덕, 데드블레이 흰 점토 바닥과 고사목)용 정적 GLB. 미터·Y-up, 원점은 밑동 중앙, 최저점 y=0.

| 파일 | 용도 |
|---|---|
| `dead-camelthorn.glb` | 데드블레이의 죽은 낙타가시나무. 높이 약 6.0 m, 폭 약 5.9 × 4.7 m, 15,747 삼각형, 정점색 재질 `weathered-wood` 하나(텍스처 없음). 장면이 행렬로 배치하고 양면으로 그린다 |

살아 있는 아카시아와 마른 풀은 `../safari`의 `acacia.glb`, `grass.glb`를 그대로 쓴다.

## 원본·재현

handmade-assets `assets/models/vegetation/namib-dead-camelthorn/v001`(사용자 제공 사진에서 자른 입력 → ComfyUI TRELLIS.2 형상 → Blender `finish_tree.py`로 감량·정규화·정점색). 배포 파일은 그 `model.glb`와 바이트가 같다. `npm run maker -- inspect`: `issues: []`, `warnings: []`.
