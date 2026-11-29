# meta/amazon — 아마존 열대우림 배포본

`/amazon` 장면(브라질 아마존: 숲을 비추는 검은 강, 강둑 초지 공터, 거인 케이폭)용 정적 식생 GLB. 미터·Y-up, 원점은 밑동(수련은 수면), Meshopt 압축(`EXT_meshopt_compression`). 색은 정점 색 `COLOR_0`, 재질은 `bark`·`leaf`·`flower`(흰색 base).

| 파일 | 용도 |
|---|---|
| `kapok.glb` | 거인 케이폭. 높이 23.5 m, 판근·우산형 수관·늘어진 덩굴·브로멜리아드. 186k 삼각형이라 장면은 34 m 안쪽만 모델로, 바깥은 임포스터 그림으로 그린다 |
| `acai-palm.glb` | 아사이 야자 군락(줄기 5개, 14.5 m), 강둑에 몰아 심는다 |
| `understory-palm.glb` | 하층 야자 한 포기(1.4 m) |
| `aroid.glb` | 심장형 큰 잎 무리(1.2 m) |
| `heliconia.glb` | 헬리코니아(가재발 포엽, 1.8 m) |
| `water-lily.glb` | 빅토리아 수련 잎 7장과 꽃, 원점이 수면 |

캐노피 채움 나무는 `../autumn`의 `broadleaf-lod2`·`narrowleaf`를 초록으로 틴트해 쓴다.

## 원본·재현

handmade-assets `assets/models/vegetation/amazon-rainforest/v001`의 `build_rainforest.py`(Blender 5.3) 출력을 gltfpack 1.3.0 `-cc -vp 16 -vn 10 -kn -km -ke -af 0 -ac`로 압축. 모두 `maker inspect` `issues: []`. 검증은 handmade-assets `validation/amazon-rainforest/v001`.
