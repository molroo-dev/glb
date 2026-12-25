# 점토 단풍길 v001

meta `/autumn`(캐나다)의 단풍나무 세 그루, 은행나무, 언덕의 둥근 나무와 전나무, 떨어진 단풍잎과 은행잎. `/sakura` 뒤 숲(`broadleaf`)과 가을철 `/town` 광장(`maple-spreading`)도 쓴다.

- `node autumn.mjs [이름]` → `out/<이름>.glb`. 부품은 `environment/earth-clay/v001/parts.mjs`, 압축은 같은 폴더의 `squeeze.mjs`. 텍스처는 쓰지 않는다. 미터·Y-up, 원점은 줄기 밑동(낙엽은 잎자루 끝, 잎은 -Z).
- `broadleaf`·`fir`의 `leaf`와 낙엽은 회색으로 빚어 장면이 한 그루, 한 장씩 색을 입힌다. `extras.clay`가 있어야 먼 나무 그림이 꼭짓점 색을 쓰고, 플레이어를 가리는 잎이 비쳐 보인다.
- 삼각형: 단풍 약 20만, 은행 약 15만, 둥근 나무 6천, 전나무 4천. 원본은 각각 21만~27만, 118만, 1.3만, 6.4만.
