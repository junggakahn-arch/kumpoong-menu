# 금풍대구탕 QR 메뉴판 (kumpoong-menu)

부산 해운대구 반여동 **금풍대구탕**의 모바일 메뉴판입니다.
서버 없이 GitHub Pages로만 돌아가므로 **운영 비용 0원**이고, 같은 구조를 다른 가게에 그대로 복제해 쓸 수 있습니다.

- 메뉴판: https://junggakahn-arch.github.io/kumpoong-menu/
- 인쇄용 QR 안내문: https://junggakahn-arch.github.io/kumpoong-menu/qr-print.html
- QR 이미지: `assets/qr.png` (카드형 `assets/qr-card.png`)

## 무엇이 들어 있나

| 기능 | 설명 |
|---|---|
| 대표 메뉴 카드 | 뚝배기 대구탕·아구찜 사진과 가격 |
| 카테고리 탭 | 전체 / 탕 / 찜·전골 / 사이드 / 음료·주류 |
| 다국어 | 한국어 · English · 日本語 (선택값은 기기에 저장) |
| 실시간 영업 상태 | 한국 시간 기준 영업 중 / 영업 전 / 라스트오더 지남 / 일요일 휴무 |
| 원터치 전화 | `tel:` 링크 (051-523-3777) |
| 지도·길찾기 | 네이버 지도(플레이스 7477007) · 카카오맵 |
| 예약 | 네이버 예약 |
| 배달·포장 | 배달의민족 · 쿠팡이츠 · 당근 · 전화 주문 |
| 홈 화면 추가 | `manifest.webmanifest` + 아이콘 (앱처럼 실행) |
| 검색 노출 | `schema.org/Restaurant` 구조화 데이터(메뉴·가격·영업시간 포함) |

## 가격·메뉴 고치기

`index.html` 안의 `const MENU = [ ... ]` 배열만 고치면 됩니다.
```js
{ cat:'tang', id:'dalgutang',
  name:{ko:'뚝배기 대구탕', en:'Cod Soup in Clay Pot', ja:'土鍋タラ鍋（テグタン）'},
  desc:{ko:'...', en:'...', ja:'...'},
  meta:{ko:'청양고추 추가 가능', en:'Extra cheongyang chili on request', ja:'青唐辛子の追加可'},
  prices:[{label:{ko:'',en:'',ja:''}, price:12000}] },
```

- `cat` : `tang` | `jjim` | `side` | `drink`
- `prices` 를 여러 개 넣으면 소·중·대처럼 사이즈별 가격으로 표시됩니다.
- 금액은 숫자만 넣으세요. 화면에서 `12,000원` / `₩12,000` / `12,000ウォン` 으로 자동 변환됩니다.
- 메뉴를 빼려면 해당 블록을 지우면 됩니다.

## 영업시간 바꾸기

`<script>` 안의 `openState()` 와 `renderHours()` 에 있습니다.

- 영업 `11:00` / 라스트오더 `20:10` / 마감 `21:00` / 일요일 휴무
- 영업시간이 바뀌면 `openState()` 의 `open`, `last`, `close` 값과 `renderHours()` 의 표시 문자열을 함께 고쳐 주세요.

## 사진 바꾸기

`assets/` 의 파일을 같은 이름으로 덮어쓰면 됩니다. (WebP, 긴 변 1200px 이하 권장)

| 파일 | 쓰이는 곳 |
|---|---|
| `hero-dalgutang.webp` / `hero-dalgutang-sm.webp` | 상단 대표 사진 (넓은 화면 / 좁은 화면) |
| `menu-dalgutang.webp` | 대표 메뉴 카드 1 |
| `menu-agujjim.webp` | 대표 메뉴 카드 2 |
| `icon-192.png` / `icon-512.png` / `apple-touch-icon.png` | 홈 화면 아이콘 |

