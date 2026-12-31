# assets/chars — 캐릭터 도감 웹용 고화질 이미지

`index.html` 캐릭터 도감 탭이 불러오는 웹용 이미지입니다. 2026-12-24 **원본 고화질 교체**: 보유 중인 공식 2.5D v5 마스터 PNG에서 **업스케일 없이 원본 해상도 그대로 WebP q95(method 6)** 으로 인코딩했습니다. (이전 JPEG q82 · 폭 700 다운사이즈본 제거)
2026-12-24 2차 **도감 동일원본 통째 교체**: `쓸모상점 관제실` 도감 탭(`mini-apps/isekai-studio-dashboard/app.py` → `CURATED_GALLERY`)이 보여 주는 `MASTER_C001_SHEET.png` · `MASTER_C002_SHEET.png` · `MASTER_C005_SHEET.png` **3장을 크롭 없이 통째로** 다시 인코딩해 교체했습니다. (`c001_hyunwoo_out001.webp` 1672×941 · `c002_seria_out001.webp` 1671×941 · `c005_mochi.webp` 1672×941)
원본 `projects/이세계-쓸모상점/02_CHARACTER_BIBLE/` 의 공식 2.5D v5 마스터 PNG는 **무변경**입니다.
2026-12-24 **세리아(C002) OUT-001 교체**: 사용자가 직접 지정한 EP001 엔딩 쿠키 v5 모델 원본 `projects/이세계-쓸모상점/05_EPISODE_ASSETS/EP001_SERIA_TEST/seria_ep001_cookie_v5_model.png`(941×1672 · 노을 발코니 단독 풀샷)을 크롭·리사이즈 없이 WebP q95(method 6)로 인코딩해 교체했습니다.
2026-12-24 **강현우(C001) OUT-001 정면 1장 교체**: `MASTER_C001_SHEET.png`(1672×941)에서 기존 검증 완료된 정면 크롭 `(170, 0)-(565, 941)`(395×941)을 WebP q95(method 6)로 인코딩해 교체하고, 핫스팟 핀 좌표를 정면 크롭 기준으로 복원했습니다.
2026-12-27 **확정 마스터 6장 추가 동기화**: `C006` 레온 OUT-001 · `C002` OUT-007+HOS-006 · `C001` OUT-003 · `C002` OUT-006+HOS-005 · `C002` OUT-009+HOS-008 · `C009` OUT-002+HOS-003. 모두 공식 마스터 PNG(941×1672)를 **업스케일·크롭 없이 원본 해상도 그대로 WebP q95(method 6)** 으로 인코딩했습니다. 기존 `c002_seria_out002.webp`(out002_ep006 살색 시어 버전)는 **덮어쓰지 않고 유지**합니다 — 2026-12-27 확정 `out002_ep017/seria_out002_hos002_v6_master.png`(HOS-002 차콜 블랙 시어)는 별도 파일로 미반영.
2026-12-27 **연회복 1차 확정 2종 추가 동기화**: `C002` OUT-005+HOS-004(왕국 연회복) · `C009` OUT-004+HOS-004(에메랄드 드레스). 모두 공식 마스터 PNG(941×1672)를 **업스케일·크롭 없이 원본 해상도 그대로 WebP q95(method 6)** 으로 인코딩했습니다(`CONFIRMED-20261227-10`).
2026-12-27 **연회복 2차 확정 1종 추가 동기화**: `C010` 유리아 OUT-004+HOS-004(은색 의전복). 공식 마스터 PNG(941×1672)를 **업스케일·크롭 없이 원본 해상도 그대로 WebP q95(method 6)** 으로 인코딩했습니다(`CONFIRMED-20261227-13`) — 연회복 3인(세리아·엘리나·유리아) 완결.
2026-12-27 **겨울복 확정 1종 추가 동기화**: `C009` 엘리나 OUT-003+HOS-009(겨울복 S라인 v7 · 크롭 캐멀 울 코트 · 10D 블랙 시어). 공식 마스터 PNG(941×1672)를 **업스케일·크롭 없이 원본 해상도 그대로 WebP q95(method 6)** 으로 인코딩했습니다(`CONFIRMED-20261227-20`). v6(HOS-005)는 미확정 참고본으로 보존(웹 미사용)합니다.
2026-12-30 **REQ-89 P0-01 20945 화풍 재생성 5장 교체**: 사용자 육안 승인 5/5 합격 → 원본 5장(`MASTER_C001_SHEET.png` · `out002_ep006/hyunwoo_out002_v5_master.png` · `out003_winter/hyunwoo_out003_winter_v6_master.png` · `EP001_SERIA_TEST/seria_ep001_cookie_v5_model.png` · `out002_ep006/seria_out002_sheer_skin_v5.png`)을 20945 세피아 잉크 화풍 재생성본으로 교체(구본 백업 `00_PROJECT_MASTER/_archive/req89_p0_01_before/`). `c001_hyunwoo_out001.webp`는 기존과 동일하게 새 시트의 정면 크롭 `(170,0)-(565,941)` 395×941, 나머지 4장은 원본 해상도 그대로 WebP q95(method 6). 새 md5: out001 `22fd42dc…` · out002 `066c3147…` · out003 `c3d6d7bb…` · seria001 `f1f7a075…` · seria002 `9436f13f…` (`ASSET_VER` 올려 캐시 무효화).
2026-12-30 **REQ-89 P0-02 20945 화풍 재생성 5장 교체**: 사용자 육안 승인 5/5 합격 → 세리아 OUT-003·OUT-005·OUT-006·OUT-007·OUT-009 원본 5장을 20945 세피아 잉크 화풍 재생성본으로 교체(구본 백업 `00_PROJECT_MASTER/_archive/req89_p0_02_before/`). 5장 모두 원본 해상도 그대로 941×1672 (OUT-005는 756×1344 → 941×1672) · WebP q95(method 6) · 핫스팟 핀 좌표 10개 전부 새 이미지 기준 정렬 확인(보정 0). 새 md5: out003 `8897e3aa…` · out005 `9fc955fc…` · out006 `1fea3561…` · out007 `0ff41c2a…` · out009 `eab71f24…` (`ASSET_VER` `202612302149`로 올려 캐시 무효화).
2026-12-30 **REQ-115 확정 정본 누락 코디 6종 기본자세 추가**: `CONFIRMED_MASTER_REGISTRY.md` 에 확정으로 등재된 `C002-OUT-004` 승마 기동복 · `C010-OUT-002` 야간 임무복 · 테마 코디 `OUT-010`(C002·C009 여름빛 해변) · `OUT-011`(C002·C010 마왕의 밤)이 홈피 CHARACTERS 에 누락돼 있어(자동 동기화 부재 · `HOME-AUTO-SYNC-01`) 공식 마스터 PNG 를 원본 해상도 그대로 WebP q95(method 6)로 인코딩해 `outfits[]` 에 `appear_ep: 99`(`?preview=all` 전용 · 일반 방문자 공개 5명/7착장 불변)로 추가했습니다. `ASSET_VER` `202612302205` 로 캐시 무효화.
2026-12-30 **REQ-89 P0-03 20945 화풍 재생성 5장 교체**: 사용자 육안 승인 5/5 합격 → 모찌 BASE 시트(`MASTER_C005_SHEET.png`) · 레온 OUT-001(`c006_leon/leon_out001_v6_master.png`) · 호박이 BASE(`pet_candidates/devil_cat_v5_anime_d1_cute.png`, 1024×1024 → 1254×1254) · 엘리나 OUT-001(`c009_elina/elina_out001_v5_master.png`) · 엘리나 OUT-002(`out002_ep015/elina_out002_v6_master.png`) 원본 5장을 20945 세피아 잉크 화풍 재생성본으로 교체(구본 백업 `00_PROJECT_MASTER/_archive/req89_p0_03_before/`). 5장 모두 원본 해상도 그대로(모찌 1672×941 · 호박이 1254×1254 · 나머지 941×1672) · WebP q95(method 6). `PET-MASTER-01` 준수 — 펫 2컷은 공용 마스터 `MASTER_MOZZI_HOBAGI_SHEET.png` 기준으로 재생성(구 개별 시트 미첨부 · 도감 deprecated 표기 유지). 핫스팟 핀: 엘리나 OUT-001 데이지 헤어핀을 새 이미지 꽃 중심으로 미세 보정(57.5, 10.5 → 57.1, 9.6), OUT-002 2핀 정렬 확인(보정 0). 새 md5: `c005_mochi` `b4bb64b8…` · `c006_leon_out001` `816d6368…` · `c008_hoback` `68b22306…` · `c009_elina_out001` `9ac1ef1e…` · `c009_elina_out002` `6af07ed6…` (`ASSET_VER` `202612302221`로 올려 캐시 무효화).
2026-12-31 **REQ-89 P0-04 20945 화풍 재생성 5장 교체(공개 홈페이지 20/20 완주)**: 사용자 육안 승인 5/5 합격 → 엘리나 OUT-003 겨울(`c009_out003_winter/elina_out003_hos009_winter_v7_master.png`) · 엘리나 OUT-004 연회(`out004_ep013/elina_out004_hos004_banquet_master.png`) · 유리아 OUT-001(`c010_yuria/yuria_out001_v5_master.png`) · 유리아 OUT-003 겨울(`c010_out003_winter/yuria_out003_hos005_winter_v6_master.png`) · 유리아 OUT-004 연회(`out004_ep013/yuria_out004_hos004_banquet_master.png`) 원본 5장을 20945 세피아 잉크 화풍 재생성본으로 교체(구본 백업 `00_PROJECT_MASTER/_archive/req89_p0_04_before/`). 5장 모두 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 핫스팟 핀 10개 전부 새 이미지 기준 정렬 확인(보정 0). 새 md5: `c009_elina_out003` `277219a0…` · `c009_elina_out004` `6e1643fb…` · `c010_yuria_out001` `7ab6290f…` · `c010_yuria_out003` `fa2beb25…` · `c010_yuria_out004` `b7b55251…` (`ASSET_VER` `202612310703`로 올려 캐시 무효화).

| 파일 | 캐릭터 · 착장 | 원본 (02_CHARACTER_BIBLE 기준) | 해상도 · 가공 |
|---|---|---|---|
| `c001_hyunwoo_out001.webp` | C001 강현우 · OUT-001 | `MASTER_C001_SHEET.png` (1672×941 턴어라운드 시트) 정면 크롭 `(170,0)-(565,941)` | 크롭 395×941 · WebP q95(method 6) · 업스케일 없음 (2026-12-24 정면 1장 교체 → 2026-12-30 REQ-89 P0-01 20945 재생성본으로 교체) |
| `c001_hyunwoo_out002.webp` | C001 강현우 · OUT-002 | `out002_ep006/hyunwoo_out002_v5_master.png` (941×1672) | 원본 해상도 그대로 941×1672 · 2026-12-26 **고무 닭·빨간 나비넥타이 제거(빈 오른손) 교체본**을 WebP q95(method 6)로 인코딩 (구 마스터는 `out002_ep006/_backup_with_chicken.png` 보존) · 2026-12-30 REQ-89 P0-01 20945 재생성본으로 교체 |
| `c001_hyunwoo_out003.webp` | C001 강현우 · OUT-003 겨울 | `out003_winter/hyunwoo_out003_winter_v6_master.png` (941×1672 · md5 `82cef2b5…` REQ-89 P0-01 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-27 확정 → 2026-12-30 REQ-89 P0-01 20945 재생성본으로 교체 |
| `c002_seria_out001.webp` | C002 세리아 · OUT-001 | `EP001_SERIA_TEST/seria_ep001_cookie_v5_model.png` (941×1672 노을 발코니 단독 풀샷 · 사용자 지정) | 원본 해상도 그대로 941×1672 (크롭·리사이즈 0 · 이전 `MASTER_C002_SHEET.png` 1671×941에서 교체) · 2026-12-30 REQ-89 P0-01 20945 재생성본으로 교체 |
| `c002_seria_out002.webp` | C002 세리아 · OUT-002 | `out002_ep006/seria_out002_sheer_skin_v5.png` (941×1672) | 원본 해상도 그대로 941×1672 (2026-12-27 유지 · `out002_ep017` HOS-002 v6로 덮어쓰지 않음) · 2026-12-30 REQ-89 P0-01 20945 재생성본으로 교체 |
| `c002_seria_out003.webp` | C002 세리아 · OUT-003 | `out003_ep007/seria_out003_coffee_10d_v5.png` (941×1672 · md5 `4e23e3ea…` REQ-89 P0-02 교체 후) | 원본 해상도 그대로 941×1672 · 2026-12-30 REQ-89 P0-02 20945 재생성본으로 교체 |
| `c002_seria_out004.webp` | C002 세리아 · OUT-004 승마 기동복 | `c002_out004_riding/seria_out004_riding_v3_master.png` (941×1672 · md5 `de03cf3e…`) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · `CONFIRMED-20261228-06` · 2026-12-30 REQ-115 기본자세 추가(appear_ep 99 · ?preview=all 전용) |
| `c002_seria_out005.webp` | C002 세리아 · OUT-005+HOS-004 왕국 연회복 | `out005_ep013/seria_out005_hos004_banquet_master.png` (941×1672 · md5 `9ab1fc5a…` REQ-89 P0-02 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-27 확정 → 2026-12-30 REQ-89 P0-02 20945 재생성본으로 교체 |
| `c002_seria_out006.webp` | C002 세리아 · OUT-006+HOS-005 겨울 | `out006_winter/seria_out006_hos005_winter_v6_master.png` (941×1672 · md5 `fe79462d…` REQ-89 P0-02 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-27 확정 → 2026-12-30 REQ-89 P0-02 20945 재생성본으로 교체 |
| `c002_seria_out007.webp` | C002 세리아 · OUT-007+HOS-006 유적 탐사 | `out007_ep018/seria_out007_hos006_v6_master.png` (941×1672 · md5 `6d0c043e…` REQ-89 P0-02 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-27 확정 → 2026-12-30 REQ-89 P0-02 20945 재생성본으로 교체 |
| `c002_seria_out009.webp` | C002 세리아 · OUT-009+HOS-008 하늘색 데이트 | `out009_ep014/seria_out009_hos008_v6_master_v2.png` (941×1672 · md5 `56a0b96e…` REQ-89 P0-02 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-26 확정(v2 양손 교정본) → 2026-12-30 REQ-89 P0-02 20945 재생성본으로 교체 |
| `c002_seria_out010.webp` | C002 세리아 · OUT-010 테마 여름빛 해변 | `theme_outfits_v2/pose_v4/seria_summer_beach_master_v4_pose.png` (756×1344 · md5 `b14ad35c…`) | 원본 해상도 그대로 756×1344 · WebP q95(method 6) · `CONFIRMED-20261229-02` · 2026-12-30 REQ-115 기본자세 추가(appear_ep 99 · ?preview=all 전용) |
| `c002_seria_out011.webp` | C002 세리아 · OUT-011 테마 마왕의 밤 | `theme_outfits_v2/pose_v4/seria_demon_night_master_v4_pose.png` (756×1344 · md5 `d52cbfaa…`) | 원본 해상도 그대로 756×1344 · WebP q95(method 6) · `CONFIRMED-20261229-02` · 2026-12-30 REQ-115 기본자세 추가(appear_ep 99 · ?preview=all 전용) |
| `c006_leon_out001.webp` | C006 레온 · OUT-001 백금 갑옷 | `c006_leon/leon_out001_v6_master.png` (941×1672 · md5 `2cbd3a1c…` REQ-89 P0-03 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-27 확정 · 코디 핫스팟 없음(사용자 지시) → 2026-12-30 REQ-89 P0-03 20945 재생성본으로 교체 |
| `c005_mochi.webp` | C005 모찌 · BASE | `MASTER_C005_SHEET.png` (1672×941 표정 4종 시트 · md5 `04655d1f…` REQ-89 P0-03 교체 후) | **크롭 없이 통째** 원본 해상도 그대로 1672×941 · 2026-12-30 REQ-89 P0-03 20945 재생성본으로 교체(공용 마스터 `MASTER_MOZZI_HOBAGI_SHEET.png` 기준 재생성 · 도감 deprecated 표기 유지) |
| `c008_hoback.webp` | C008 호박이 | `pet_candidates/devil_cat_v5_anime_d1_cute.png` (1254×1254 · md5 `827b7553…` REQ-89 P0-03 교체 후) | 원본 해상도 그대로 1254×1254 · WebP q95(method 6) · 2026-12-30 REQ-89 P0-03 20945 재생성본으로 교체(구 1024 마스터 → 1254×1254, 구 1254 RAW `devil_cat_v5_anime_d1_cute_chatgpt_raw.png` 대체) |
| `c009_elina_out001.webp` | C009 엘리나 · OUT-001 | `c009_elina/elina_out001_v5_master.png` (941×1672 · md5 `9c12011b…` REQ-89 P0-03 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-30 REQ-89 P0-03 20945 재생성본으로 교체 |
| `c009_elina_out002.webp` | C009 엘리나 · OUT-002+HOS-003 와인색 시장 외출복 | `out002_ep015/elina_out002_v6_master.png` (941×1672 · md5 `9667e8be…` REQ-89 P0-03 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-26 확정 → 2026-12-30 REQ-89 P0-03 20945 재생성본으로 교체 |
| `c009_elina_out003.webp` | C009 엘리나 · OUT-003+HOS-009 겨울 | `c009_out003_winter/elina_out003_hos009_winter_v7_master.png` (941×1672 · md5 `e16bd08b…` REQ-89 P0-04 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-27 확정(겨울복 S라인 v7) → 2026-12-31 REQ-89 P0-04 20945 재생성본으로 교체 |
| `c009_elina_out004.webp` | C009 엘리나 · OUT-004+HOS-004 에메랄드 드레스 | `out004_ep013/elina_out004_hos004_banquet_master.png` (941×1672 · md5 `1b17f058…` REQ-89 P0-04 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-27 확정 → 2026-12-31 REQ-89 P0-04 20945 재생성본으로 교체 |
| `c009_elina_out010.webp` | C009 엘리나 · OUT-010 테마 여름빛 해변 | `theme_outfits_v2/pose_v4/elina_summer_beach_master_v4_pose.png` (756×1344 · md5 `3203d27a…`) | 원본 해상도 그대로 756×1344 · WebP q95(method 6) · `CONFIRMED-20261229-02` · 2026-12-30 REQ-115 기본자세 추가(appear_ep 99 · ?preview=all 전용) |
| `c010_yuria_out001.webp` | C010 유리아 · OUT-001 | `c010_yuria/yuria_out001_v5_master.png` (941×1672 · md5 `76c60627…` REQ-89 P0-04 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-24 확정 → 2026-12-31 REQ-89 P0-04 20945 재생성본으로 교체 |
| `c010_yuria_out002.webp` | C010 유리아 · OUT-002+HOS-009 야간 임무복 | `c010_out002_night/yuria_out002_hos009_night_master.png` (941×1672 · md5 `b35605a8…`) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · `CONFIRMED-20261228-03` · 2026-12-30 REQ-115 기본자세 추가(appear_ep 99 · ?preview=all 전용) |
| `c010_yuria_out003.webp` | C010 유리아 · OUT-003+HOS-005 겨울 | `c010_out003_winter/yuria_out003_hos005_winter_v6_master.png` (941×1672 · md5 `23f58c34…` REQ-89 P0-04 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-27 확정 → 2026-12-31 REQ-89 P0-04 20945 재생성본으로 교체 |
| `c010_yuria_out004.webp` | C010 유리아 · OUT-004+HOS-004 은색 의전복 | `out004_ep013/yuria_out004_hos004_banquet_master.png` (941×1672 · md5 `48d35eb9…` REQ-89 P0-04 교체 후) | 원본 해상도 그대로 941×1672 · WebP q95(method 6) · 2026-12-27 확정 → 2026-12-31 REQ-89 P0-04 20945 재생성본으로 교체 |
| `c010_yuria_out011.webp` | C010 유리아 · OUT-011 테마 마왕의 밤 | `theme_outfits_v2/pose_v4/yuria_demon_night_master_v4_pose.png` (756×1344 · md5 `bcc6831a…`) | 원본 해상도 그대로 756×1344 · WebP q95(method 6) · `CONFIRMED-20261229-02` · 2026-12-30 REQ-115 기본자세 추가(appear_ep 99 · ?preview=all 전용) |

- C005는 관제실 도감 탭이 보여 주는 공식 마스터 시트(`MASTER_C005_SHEET.png`)를 2026-12-24 사용자 지시("도감에 있는 거랑 같게 바꿔달라")로 **크롭 없이 통째로** 사용합니다. 업스케일 없음. C001 OUT-001은 같은 날 사용자 지정으로 `MASTER_C001_SHEET.png` 정면 크롭(395×941), C002 OUT-001은 `seria_ep001_cookie_v5_model.png`(941×1672)로 교체했습니다.
- 해금 규칙: `index.html` 의 `PUBLISHED_EPISODE` · `CHARACTERS[].appear_ep` · `outfits[].appear_ep` 로 자동 결정됩니다.
- 착장 전환: 캐릭터 카드의 착장 칩(`OUT-001 기본` 등)을 누르면 `outfits[]` 의 이미지와 `hotspots[]` 핀이 함께 바뀝니다. 미공개 착장은 `🔒 EP00X 해금` 칩으로만 보입니다.
- 코디·소품 제휴 링크는 2026-12-31 `REQ-20261231-40` 으로 전면 제거되었습니다(`hotspots[].link` 필드·`links.js` `coords` 없음 · 핀 팝업/목록의 「바로 보기」·「보러 가기」 버튼 없음 — 핫스팟은 이름·설화만 표시).
- `+` 핫스팟 핀 좌표(표시 이미지 기준 `x%`, `y%`) — C001 OUT-001은 2026-12-24 정면 크롭(395×941) 교체 후 **정면 크롭 기준으로 복원한 검증 완료 좌표**이고, C002 OUT-001은 `seria_ep001_cookie_v5_model.png`(941×1672)로 교체 후 **10% 그리드 오버레이 + 확대 크롭 눈 확인으로 재측정**한 값입니다. 모찌(C005)는 핀 좌표 없음.

| 캐릭터 · 착장 | 핫스팟 (x%, y%) |
|---|---|
| C001 강현우 OUT-001 | 가죽 크로스백 28, 44.5 · 야상 재킷 31, 24 · 카고 팬츠 32, 61 |
| C001 강현우 OUT-002 | 딥네이비 밴드칼라 셔츠 38, 27 · 브라운 레이스업 앵클부츠 51.5, 89.5 |
| C001 강현우 OUT-003 | 크림 양털 카라 37, 16 · 차콜 울 롱코트 30, 58 |
| C002 세리아 OUT-001 | 리본 헤어핀 65.9, 11.6 · 레이스업 부츠 53.8, 80 |
| C002 세리아 OUT-002 | 살색 시어 스타킹(10~15D) 43.5, 63 · 아이보리 블라우스 54, 19.5 |
| C002 세리아 OUT-003 | 크림 후드 케이프 38.5, 24.5 · 아이보리 캐주얼 원피스 51, 45.5 |
| C002 세리아 OUT-005 | 화이트·골드 연회 드레스 50.5, 26 · 아이보리 자수 스타킹 43, 77 |
| C002 세리아 OUT-006 | 로열블루 어깨 망토 40.5, 21 · 에스프레소 브라운 리브드 니트 타이츠(HOS-005) 35.7, 81 |
| C002 세리아 OUT-007 | 남보라 마법 경갑 54, 21 · 미드나잇 퍼플 시어 스타킹(HOS-006) 43.1, 60 |
| C002 세리아 OUT-009 | 하늘색 데이트 원피스 49, 38 · 블랙 오버니 니삭스 45.3, 60.5 |
| C009 엘리나 OUT-001 | 데이지 헤어핀 57.1, 9.6 |
| C009 엘리나 OUT-002 | 와인색 하이웨스트 울 원피스 50, 40 · 10D 커피 브라운 시어 스타킹(HOS-003) 45.8, 68 |
| C009 엘리나 OUT-003 | 크롭 캐멀 울 코트 42, 22.5 · HOS-009 10D 블랙 시어 50.8, 61 |
| C009 엘리나 OUT-004 | 에메랄드 드레스 50, 30 · 아이보리 자수 스타킹 44.5, 77 |
| C010 유리아 OUT-001 | 포니테일 리본 36.5, 7.5 · 딥 네이비 타이츠 39, 64 |
| C010 유리아 OUT-003 | 흑청색 방한 망토 20.5, 55 · 에스프레소 브라운 리브드 니트 타이츠(HOS-005) 42.5, 63 |
| C010 유리아 OUT-004 | 은색 의전복 42, 32 · 아이보리 자수 스타킹 37.5, 74 |

- C006 레온 OUT-001은 2026-12-27 사용자 지시("레온은 코디 넣기 어려우니깐 빼버려")로 **핫스팟 핀 없음(`hotspots: []`)** · 초상화와 기본 소개만 표시합니다. C005 모찌 · C008 호박이도 핀 없음.
- 2026-12-27 신규 핀 좌표는 10% 그리드 오버레이 + 확대 크롭 + 행 픽셀 스캔으로 실측한 값입니다(핀은 표시 이미지 941×1672 기준).
