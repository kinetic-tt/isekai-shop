# assets/items — 홈페이지 아이템 도감 웹용 썸네일 (EP015~ 신규 3종)

`index.html` 아이템 카드(`ITEMS[]`)가 불러오는 웹용 썸네일입니다. 기존 10종(`ep*_thumb.jpg`, 940×752 · 5:4 · JPEG q88 · `10_IMAGE_ASSETS/` 클린 컷 크롭)과 **같은 카드 규격 940×752(5:4)** 를 지키되, 원본이 소품 3면도 정본 마스터(`04_PROP_ASSETS/`)라서 WebP q92(method 6)로 `assets/items/` 에 저장했습니다. 원본 마스터 PNG 는 **무수정**입니다.

생성 스크립트: `projects/이세계-쓸모상점/scratch/thumb_work/build_prop_thumbs.py` (2026-12-27)

| 파일 | ITEM · 회차 · 등급 | 원본 (04_PROP_ASSETS 정본 마스터) | 가공 |
|---|---|---|---|
| `item0012_chicken_mask.webp` (940×752 · 65,118 B) | ITEM-0012 닭 머리 파티 가면 · EP015 · NORMAL | `prop_chicken_mask_ep015_master.png` (1024×1536 · md5 `598e1dcd…`) | 앞면 뷰만 상단 `(0,0)-(1024,987)` 크롭 → 높이 752 로 축소(폭 780) → 좌우 80px 씩 원본 배경 가장자리 열 복제로 채워 중앙 배치(아래 2면도 잘림 없음) |
| `item0013_star_moodlight.webp` (940×752 · 13,946 B) | ITEM-0013 LED 별자리 무드등 · EP018 · EPIC | `prop_item0013_ep018_master.png` (941×1672 · md5 `055f1ae6…`) | 앞면 뷰 밴드(y 219~881)를 담는 5:4 크롭 `(0,150)-(941,903)` → 940×752 |
| `item0014_pocket_projector.webp` (940×752 · 39,692 B) | ITEM-0014 포켓 빔프로젝터 · EP020 · EPIC | `prop_item0014_projector_ep020_master.png` (941×1672 · md5 `fe33734e…`) | 앞면 뷰 밴드(y 345~883)를 담는 5:4 크롭 `(0,175)-(941,928)` → 940×752 |

- 해금 규칙: `index.html` 의 `PUBLISHED_EPISODE = 3` 기준으로 일반 방문자에게는 EP001~003 아이템 3종만 렌더되고, ITEM-0012~0014 는 `?preview=all` 미리보기에서만 보입니다.
- 제휴 링크: 세 종 모두 `links.js` 에 항목이 없어 카드에 「링크 준비 중」 비활성 버튼이 표시됩니다(링크 발급 시 관제실 `link_registry.json` → `links.js` 동기화만 하면 연결).
