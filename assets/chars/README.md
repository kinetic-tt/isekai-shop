# assets/chars — 캐릭터 도감 웹용 경량 이미지

`index.html` 캐릭터 도감 탭이 불러오는 웹용 경량 JPEG(q82 · progressive · optimize)입니다.
원본 `projects/이세계-쓸모상점/02_CHARACTER_BIBLE/` 의 공식 2.5D v5 마스터 PNG는 **무변경**입니다.

| 파일 | 캐릭터 · 착장 | 원본 (02_CHARACTER_BIBLE 기준) | 가공 |
|---|---|---|---|
| `c001_hyunwoo_out001.jpg` | C001 강현우 · OUT-001 | `MASTER_C001_SHEET.png` (1672×941 턴어라운드 시트) | 정면 전신 크롭 (170,0)–(565,941) → 395×941 |
| `c001_hyunwoo_out002.jpg` | C001 강현우 · OUT-002 | `out002_ep006/hyunwoo_out002_v5_master.png` (941×1672) | 폭 700 리사이즈 → 700×1244 |
| `c002_seria_out001.jpg` | C002 세리아 · OUT-001 | `MASTER_C002_SHEET.png` (1671×941 턴어라운드 시트) | 정면 전신 크롭 (76,0)–(592,941) → 516×941 |
| `c002_seria_out002.jpg` | C002 세리아 · OUT-002 | `out002_ep006/seria_out002_sheer_skin_v5.png` (941×1672) | 폭 700 리사이즈 → 700×1244 |
| `c002_seria_out003.jpg` | C002 세리아 · OUT-003 | `out003_ep007/seria_out003_coffee_10d_v5.png` (941×1672) | 폭 700 리사이즈 → 700×1244 |
| `c005_mochi.jpg` | C005 모찌 | `MASTER_C005_SHEET.png` (1672×941 표정 4종 시트) | 첫 번째 포즈 크롭 (8,230)–(422,745) → 414×515 |
| `c008_hoback.jpg` | C008 호박이 | `pet_candidates/devil_cat_v5_anime_d1_cute.png` (1024×1024) | 폭 800 리사이즈 → 800×800 |
| `c009_elina_out001.jpg` | C009 엘리나 · OUT-001 | `c009_elina/elina_out001_v5_master.png` (941×1672) | 폭 700 리사이즈 → 700×1244 |
| `c010_yuria_out001.jpg` | C010 유리아 · OUT-001 | `c010_yuria/yuria_out001_v5_master.png` (941×1672) | 폭 700 리사이즈 → 700×1244 |

- C001·C002·C005는 공식 마스터가 턴어라운드/표정 시트뿐이어서, 원본 훼손 없이 정면 포즈만 크롭해 카드용으로 썼습니다(크롭 폭이 600px 미만이면 업스케일하지 않고 원폭 유지).
- 해금 규칙: `index.html` 의 `PUBLISHED_EPISODE` · `CHARACTERS[].appear_ep` · `looks[].appear_ep` 로 자동 결정됩니다.
- 코디·소품 제휴 링크는 `link: ""`(미발급 · 「준비 중」 비활성)이며, 발급 시 `link` 값만 채우면 버튼이 켜집니다.
