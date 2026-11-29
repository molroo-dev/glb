# 아마존 씬 추가 식물 GLB (meta/amazon)

대상 씬: https://meta.molroo.com/amazon ("아마존 열대우림 | 브라질")
작업일: 2026-11-29

씬에 원래 있던 6종(kapok · acai-palm · understory-palm · aroid · heliconia · water-lily)은 **건드리지 않았고**, 비어 있던 레이어만 채우는 11종입니다.

## 공통 처리 (원본과 다른 부분)
- 스케일 정규화: 원본은 951 unit짜리(alocasia)부터 4.5 unit짜리(bromeliad)까지 제각각 → 전부 **미터 단위**로 다시 맞춤. 최상위에 `__normalize` 래퍼 노드를 추가해 scale/translation만 얹었고 지오메트리는 손대지 않음.
- 원점 정리: 모든 모델의 바닥이 y=0, XZ 중심이 원점에 오도록 이동.
- 텍스처: 2k로 받은 파일은 Sketchfab의 1k 옵션으로 다시 받아 용량 절감(예: mossy-rocks 15.7MB → 4.4MB).
- fern: `KHR_materials_pbrSpecularGlossiness`(three.js r160 미지원) → `pbrMetallicRoughness`로 변환. 안 하면 하얗게 나옵니다.

## 파일

| 파일 | 역할 | 트라이 | 크기 | 기준 치수 | 텍스처 |
|---|---|---|---|---|---|
| `alocasia.glb` | understory aroid | 1,707 | 1.6MB | h 1.5 m | 3장 |
| `bamboo-bush.glb` | riparian bamboo clump | 1,098 | 1.2MB | h 4 m | 1장 |
| `broadleaf-understory.glb` | big-leaf understory | 4,752 | 1.9MB | h 1.6 m | 3장 |
| `bromeliad.glb` | epiphyte | 1,380 | 0.1MB | h 0.7 m | 없음(단색) |
| `bush-clump.glb` | ground bush filler | 756 | 1.5MB | max 2 m | 2장 |
| `elephant-ear.glb` | elephant-ear clump | 2,268 | 1.4MB | h 1.4 m | 2장 |
| `fern.glb` | forest-floor fern | 110 | 1.6MB | h 0.8 m | 2장 |
| `heliconia-flower.glb` | heliconia flower spike | 1,672 | 0.1MB | h 1.6 m | 없음(단색) |
| `mossy-rocks.glb` | river-bank rock | 2,506 | 4.3MB | max 1.6 m | 3장 |
| `snail-vine.glb` | liana / vine mass | 1,930 | 1.4MB | h 1.5 m | 1장 |
| `young-palm.glb` | understory palm | 1,512 | 1.7MB | h 2.5 m | 2장 |

합계 11종 / 16.9MB

## 씬에 넣을 때
- 씬 자체 프롭은 `bark` / `leaf` / `flower` 슬롯에 이미지 텍스처가 없는 단색 머티리얼입니다. 텍스처 있는 6종(alocasia · broadleaf-understory · elephant-ear · snail-vine · young-palm · bush-clump)은 로드 후 `leaf` 슬롯 컬러로 덮으면 톤이 바로 맞습니다.
- 채도가 센 편: elephant-ear(연두), bamboo-bush(형광 초록). 야간 씬에서 혼자 밝아 보이므로 위 리컬러가 사실상 필수.
- alpha 사용: bamboo-bush · bush-clump · elephant-ear · fern · young-palm 은 `alphaMode: BLEND/MASK` 잎 카드를 씁니다.
- 원본 유닛을 되돌리려면 모델 최상위 `__normalize` 노드의 `scale`/`translation`만 지우면 됩니다.

## 빠진 것 / 뺀 것
- 뺌: `Fallen Log low poly`(툰 스타일 사탕색 버섯), `Lily pads`(파란 연못 원판이 함께 들어있음), `Undergrowth pack`(체커 바닥 + 마네킹 참조 메시 포함), `Vine With Branch`(Tripo AI 생성 + FB_ngon_encoding, 14MB zip).
- 못 찾음: cecropia(embaúba), 빅토리아 수련 접시, 나무고사리(Cyathea) — 이 스타일대의 무료 배포본이 없습니다.
