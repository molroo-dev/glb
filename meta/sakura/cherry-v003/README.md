# 점토 벚나무 v003

meta `/sakura`와 봄철 `/town` 광장의 벚나무 세 그루(canal-arching, spreading, upright). 굵게 갈라진 줄기, 드러난 가지, 통통한 다섯 잎 꽃을 모두 실제 모양으로 빚었다. 그림(텍스처)은 쓰지 않는다. 원점은 줄기 밑동, 미터·Y-up, canal-arching은 +x로 기운다.

- `node cherry.mjs [이름]` → `out/cherry-<이름>.glb`. 잎·가지 부품은 `environment/earth-clay/v001/parts.mjs`, 압축은 같은 폴더의 `squeeze.mjs`.
- 재질 이름과 `extras.clay`는 앱과의 약속이다. `Blossom-*`은 밤에 은은하게 빛나고, `clay` 표시가 있어야 먼 나무 그림이 꼭짓점 색을 쓴다.
- 꽃심의 한 점은 꽃잎과 붙어 있다. 저사양 화면은 떨어진 조각을 하나 걸러 버리므로, 떼면 심만 남는다.

## 검토

2026-12-25, 게임 화면에서 원본(v002)과 비교했다. 낮·밤·아침, 저사양, 산책로와 다리, 봄 광장을 확인했다. 초당 프레임은 원본과 같은 수준이다. 미확인: 실제 휴대폰.
