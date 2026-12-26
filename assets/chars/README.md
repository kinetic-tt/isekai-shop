# assets/chars — 캐릭터 도감 웹용 고화질 이미지

`index.html` 캐릭터 도감 탭이 불러오는 웹용 이미지입니다. 2026-12-24 **원본 고화질 교체**: 보유 중인 공식 2.5D v5 마스터 PNG에서 **업스케일 없이 원본 해상도 그대로 WebP q95(method 6)** 으로 인코딩했습니다. (이전 JPEG q82 · 폭 700 다운사이즈본 제거)
2026-12-24 2차 **도감 동일원본 통째 교체**: `쓸모상점 관제실` 도감 탭(`mini-apps/isekai-studio-dashboard/app.py` → `CURATED_GALLERY`)이 보여 주는 `MASTER_C001_SHEET.png` · `MASTER_C002_SHEET.png` · `MASTER_C005_SHEET.png` **3장을 크롭 없이 통째로** 다시 인코딩해 교체했습니다. (`c001_hyunwoo_out001.webp` 1672×941 · `c002_seria_out001.webp` 1671×941 · `c005_mochi.webp` 1672×941)
원본 `projects/이세계-쓸모상점/02_CHARACTER_BIBLE/` 의 공식 2.5D v5 마스터 PNG는 **무변경**입니다.
2026-12-24 **세리아(C002) OUT-001 교체**: 사용자가 직접 지정한 EP001 엔딩 쿠키 v5 모델 원본 `projects/이세계-쓸모상점/05_EPISODE_ASSETS/EP001_SERIA_TEST/seria_ep001_cookie_v5_model.png`(941×1672 · 노을 발코니 단독 풀샷)을 크롭·리사이즈 없이 WebP q95(method 6)로 인코딩해 교체했습니다.
2026-12-24 **강현우(C001) OUT-001 정면 1장 교체**: `MASTER_C001_SHEET.png`(1672×941)에서 기존 검증 완료된 정면 크롭 `(170, 0)-(565, 941)`(395×941)을 WebP q95(method 6)로 인코딩해 교체하고, 핫스팟 핀 좌표를 정면 크롭 기준으로 복원했습니다.

| 파일 | 캐릭터 · 착장 | 원본 (02_CHARACTER_BIBLE 기준) | 해상도 · 가공 |
|---|---|---|---|
| `c001_hyunwoo_out001.webp` | C001 강현우 · OUT-001 | `MASTER_C001_SHEET.png` (1672×941 턴어라운드 시트) 정면 크롭 `(170,0)-(565,941)` | 크롭 395×941 · WebP q95(method 6) · 업스케일 없음 (2026-12-24 정면 1장 교체) |
| `c001_hyunwoo_out002.webp` | C001 강현우 · OUT-002 | `out002_ep006/hyunwoo_out002_v5_master.png` (941×1672) | 원본 해상도 그대로 941×1672 · 2026-12-26 **고무 닭·빨간 나비넥타이 제거(빈 오른손) 교체본**을 WebP q95(method 6)로 인코딩 (구 마스터는 `out002_ep006/_backup_with_chicken.png` 보존) |
| `c002_seria_out001.webp` | C002 세리아 · OUT-001 | `EP001_SERIA_TEST/seria_ep001_cookie_v5_model.png` (941×1672 노을 발코니 단독 풀샷 · 사용자 지정) | 원본 해상도 그대로 941×1672 (크롭·리사이즈 0 · 이전 `MASTER_C002_SHEET.png` 1671×941에서 교체) |
| `c002_seria_out002.webp` | C002 세리아 · OUT-002 | `out002_ep006/seria_out002_sheer_skin_v5.png` (941×1672) | 원본 해상도 그대로 941×1672 |
| `c002_seria_out003.webp` | C002 세리아 · OUT-003 | `out003_ep007/seria_out003_coffee_10d_v5.png` (941×1672) | 원본 해상도 그대로 941×1672 |
| `c005_mochi.webp` | C005 모찌 · BASE | `MASTER_C005_SHEET.png` (1672×941 표정 4종 시트) | **크롭 없이 통째** 원본 해상도 그대로 1672×941 (도감 탭과 동일 원본) |
| `c008_hoback.webp` | C008 호박이 | `pet_candidates/devil_cat_v5_anime_d1_cute_chatgpt_raw.png` (1254×1254 원본) | 원본 해상도 그대로 1254×1254 (같은 아트의 1024 다운사이즈본 대신 원본 사용) |
| `c009_elina_out001.webp` | C009 엘리나 · OUT-001 | `c009_elina/elina_out001_v5_master.png` (941×1672) | 원본 해상도 그대로 941×1672 |
| `c010_yuria_out001.webp` | C010 유리아 · OUT-001 | `c010_yuria/yuria_out001_v5_master.png` (941×1672) | 원본 해상도 그대로 941×1672 |

- C005는 관제실 도감 탭이 보여 주는 공식 마스터 시트(`MASTER_C005_SHEET.png`)를 2026-12-24 사용자 지시("도감에 있는 거랑 같게 바꿔달라")로 **크롭 없이 통째로** 사용합니다. 업스케일 없음. C001 OUT-001은 같은 날 사용자 지정으로 `MASTER_C001_SHEET.png` 정면 크롭(395×941), C002 OUT-001은 `seria_ep001_cookie_v5_model.png`(941×1672)로 교체했습니다.
- 해금 규칙: `index.html` 의 `PUBLISHED_EPISODE` · `CHARACTERS[].appear_ep` · `outfits[].appear_ep` 로 자동 결정됩니다.
- 착장 전환: 캐릭터 카드의 착장 칩(`OUT-001 기본` 등)을 누르면 `outfits[]` 의 이미지와 `hotspots[]` 핀이 함께 바뀝니다. 미공개 착장은 `🔒 EP00X 해금` 칩으로만 보입니다.
- 코디·소품 제휴 링크는 `hotspots[].link: \"\"`(미발급 · 「준비 중」/「링크 준비 중」 비활성)이며, 발급 시 `link` 값만 채우면 핀 팝업과 목록 버튼이 함께 켜집니다.
- `+` 핫스팟 핀 좌표(표시 이미지 기준 `x%`, `y%`) — C001 OUT-001은 2026-12-24 정면 크롭(395×941) 교체 후 **정면 크롭 기준으로 복원한 검증 완료 좌표**이고, C002 OUT-001은 `seria_ep001_cookie_v5_model.png`(941×1672)로 교체 후 **10% 그리드 오버레이 + 확대 크롭 눈 확인으로 재측정**한 값입니다. 모찌(C005)는 핀 좌표 없음.

| 캐릭터 · 착장 | 핫스팟 (x%, y%) |
|---|---|
| C001 강현우 OUT-001 | 가죽 크로스백 28, 44.5 · 야상 재킷 31, 24 · 카고 팬츠 32, 61 |
| C002 세리아 OUT-001 | 리본 헤어핀 65.9, 11.6 · 시어 스타킹 51.2, 52 · 레이스업 부츠 53.8, 80 |
| C009 엘리나 OUT-001 | 데이지 헤어핀 57.5, 10.5 · 포레스트그린 20D 시어 54, 56 |
| C010 유리아 OUT-001 | 포니테일 리본 36.5, 7.5 · 딥 네이비 타이츠 39, 64 |
