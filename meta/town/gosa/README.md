# meta 고사상(제삿상) 세트 v001

`meta` 프로젝트 `/town` 절 가는 길 오른쪽 공터에 차려지는 전통 고사상 세트. 기본 상태에서는 비어 있다가 행사 시 상과 현수막 거치대, 제물 7종이 순차적으로 놓이고 끝날 때 차례로 사라진다.

## 규격 및 구성

- 단위: m, glTF Y-up, 정면 +Z, 각 부품 원점은 바닥 중앙(`y = 0`).
- `table.glb`: 상판 윗면 높이 `y = 0.78 m` (폭 2.10 m × 깊이 0.92 m), 돗자리 포함.
- `banner-frame.glb`: 상단 가로대 중심 `y = 2.42 m`, 내측 폭 `x = -1.28..1.28 m`.
- 금속성(`Metallic`)은 환경맵이 없는 `/town` 조명을 고려해 전 재질 `0.35` 이하로 제한했다.
- 검토 렌더: [hero.png](../../../../png/props/meta-gosa-table/v001/hero.png) · [front.png](../../../../png/props/meta-gosa-table/v001/front.png) · [closeup_pig_siru.png](../../../../png/props/meta-gosa-table/v001/closeup_pig_siru.png)

| 파일 | 역할 | SHA-256 |
|---|---|---|
| `table.glb` | 옻칠 제사상 + 돗자리 | `d20daad5a0ef6ff22b90cfe62219f840b671f2838291b554d409a9eed648aad` |
| `banner-frame.glb` | 목제 현수막 거치대 | `eee73ba2fc46218f8fa286be652df6280098bf8aa00c8bc305cb5628af2eefad` |
| `pig-head.glb` | 웃는 돼지머리(지폐·봉투·장미 받침) | `fdf395b7fee069b9699c87f222b8df8dda8b28125a0362718b3281ef674a783a` |
| `sirutteok.glb` | 스텐 시루 + 팥고물 시루떡 | `efbed25745d062e103fcdc1e23d55e1bfc9e4a29fbc753b0921d8a128e5df769` |
| `bugeo.glb` | 명주실 감은 북어 + 접시 | `0c1dbab5f4c14cb460f525e7db1dbc177b60d7304a1ebfd7dc1222b7acb818ba` |
| `pears.glb` | 제기 + 배 5개 | `90da6a39c11b336ebe62ff1d4490067f91a16e0e87a194580a1fc9404a6fafa2` |
| `tangerines.glb` | 접시 + 귤 9개 | `a93a07067c07cf7b76eb39d84051f4eb40b7d2437cb922da609870aba2863238` |
| `makgeolli.glb` | 막걸리 병 + 잔 | `05bc01686db69c1c54e23c0b0481f90284a3dc9fb743fd4c53bbe7db332633d2` |
| `candles-incense.glb` | 좌우 놋쇠 촛대 + 중앙 향로 | `4a6aaa9de23eec852374991d976030cadf24c16cb3dc7aad439c62a7909a5389` |

## 재생성

```powershell
& "H:/tools/blender-5.3.0-windows-x64/blender.exe" -b --factory-startup -P build_gosa.py -- .
& "H:/tools/blender-5.3.0-windows-x64/blender.exe" -b --factory-startup -P render_gosa.py -- ../../../../png/props/meta-gosa-table/v001 gosa-set.blend
```

- 도구: Blender 5.3.0 (`build_gosa.py`, `render_gosa.py`). 외부 원본 없음.

## 검증

- `npm run maker -- inspect`: 9개 GLB 모두 `issues: []`, `warnings: []`, 종료 코드 `0`.
- Blender EEVEE 5시점 렌더(`hero`, `front`, `side`, `closeup_pig_siru`, `closeup_sides`) 육안 검토 완료.
