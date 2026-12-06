# Meta Battle 배포본

Battle 장면에 사용하는 정적 장비다. 단위는 m, 축은 glTF Y-up이다.

| 장비 | 기본 | 레어 | 에픽 | 레전드 | 모델 기준 |
|---|---|---|---|---|---|
| 칼 | [GLB](sword.glb) | [GLB](sword-rare.glb) | [GLB](sword-epic.glb) | [GLB](sword-legendary.glb) | 손잡이 원점, 날 +Y |
| 창 | [GLB](spear.glb) | [GLB](spear-rare.glb) | [GLB](spear-epic.glb) | [GLB](spear-legendary.glb) | 하단 원점, +Y 0.7 m |
| 활 | [GLB](bow.glb) | [GLB](bow-rare.glb) | [GLB](bow-epic.glb) | [GLB](bow-legendary.glb) | 하단 원점, +Y 0.4787043 m |
| 화살 | [GLB](arrow.glb) | [GLB](arrow-rare.glb) | [GLB](arrow-epic.glb) | [GLB](arrow-legendary.glb) | 중앙 원점, 촉 +Z |

칼·창·활에는 픽셀을 보존한 1024×1024 무손실 WebP 베이스 컬러가 들어 있다. 로더는 EXT_texture_webp를 지원해야 한다. 활의 정적 시위는 BowString 노드다. 장착 상태에서 Battle은 이를 숨기고 부모 노드의 stringLower·stringUpper를 움직이는 시위의 양 끝점으로 사용한다.

제작 원본과 검사 기록은 H:/handmade-assets/assets/models/props/meta-battle-gear/v002에 있다. 화살 4종은 같은 등급의 v002 활 색에 맞춘 v003이다.

[kaykit-combat.glb](kaykit-combat.glb)는 KayKit Rig_Medium 전투 애니메이션 라이브러리(CC0)다. meta 저장소의 `node scripts/combat-clips.mjs <Rig_Medium 경로>`로 생성한다.
