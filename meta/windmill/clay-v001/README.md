# 점토 네덜란드 v001

meta `/windmill`의 풍차(`mill`)와 날개(`sails`), 농가 두 채(`house-a` 6×9, `house-b` 5×7), 흰 다리(`bridge`), 자전거(`bicycle`), 계단 박공 문(`gate`), 길가 튤립(`tulips`).

- `node dutch.mjs [이름...]` → `out/<이름>.glb`. 부품은 `buildings/clay-kit/v001/kit.mjs`. 텍스처는 쓰지 않는다. 미터·Y-up, 문은 +z.
- 날개는 (0, 16.75, 3.75)에 뒤로 0.174rad 눕혀 달고 앱이 z축으로 돌린다. 반지름 12.
- 다리는 x축 길이 15, 바닥 윗면 0.035. 기둥은 강바닥 -2.4까지.
- `tulips`는 `tulip-<opening|open|full>-<red|pink|yellow|flame>` 노드 12개. 밭의 25만 송이는 앱 `src/app/windmill-tulips.ts`의 가벼운 꽃을 쓴다.
- `buildings/dutch-windmill/v001`과 `meta-regional-path-details`의 `polder-bridge`를 대신한다.

## 검토

- 면 겹침: 풍차·날개·다리 없음, 문 0.01㎡. 농가 지붕의 기와 골 끝 2.0㎡와 1.6㎡는 기왓장 사이 틈 속이라 보이지 않음. 낮·밤·노을·낮은 품질·카메라 이동에서 지글거림 없음.
- 삼각형: 풍차 7.1만(3채), 날개 1.2만, 농가 5.0만·4.2만, 다리 2.3만, 자전거 4.8천(전 25만), 문 2.8만.
- 미확인: 실제 휴대폰.
