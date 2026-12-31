# 포우 탐험 (Paw Adventure) v45 영상 목록 (adventure/VIDEO_LIST.md)

- 저장소: https://github.com/100alsrb-arch/paw-memory-media
- 기준 커밋(영상, pinned): `6f35c86a8e7ab8ca32297555066d957d65336ded` (6f35c86) — "Redo 4 clipped v45 paw adventure clips (dog 07/10, cat 08/10 — re-shot, 0 frames clipped)"
- 이전 기준 커밋: `9b75a0a79f88d86cf5d9bc227e536a5d9dc4eb44` (9b75a0a, 4편 재촬영 전) — `redo4_commit` = 6f35c86
- 영상: `adventure/AD_*.mp4` **40편**, **51.25 MB** (강아지 20 + 고양이 20)
- 2026-12-31 redo4: 잘림 있던 4편(`AD_DOG_07_SNIFF_FLOWER`·`AD_DOG_10_FIND_ITEM`·`AD_CAT_08_SPOT_BUTTERFLY`·`AD_CAT_10_FIND_ITEM`)을 재촬영본(잘림 0건 합격)으로 교체. 나머지 36편은 변경 없음.
- CDN 베이스(pinned): `https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/`
- CDN(@main): `https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@main/adventure/`
- GitHub raw 베이스(pinned): `https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/`
- GitHub 폴더: https://github.com/100alsrb-arch/paw-memory-media/tree/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure
- 전용 JSON 매니페스트: `adventure/manifest.json` · https://github.com/100alsrb-arch/paw-memory-media/blob/main/adventure/manifest.json · https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/main/adventure/manifest.json
- 생성 시각: 2026-12-31T09:17:28+09:00
- 기존 `videos/` 881편과 루트 `manifest.json`·`VIDEO_LIST.md` 는 이번 작업에서 변경하지 않았습니다(포우 탐험은 `adventure/` 로 분리).

## URL 사용 · 폴백 주의사항

1. **pinned SHA(`@6f35c86`) 고정 URL을 사용하세요.** `@main` 은 새 커밋마다 내용이 바뀌므로 캐시가 흔들립니다.
2. **jsDelivr**: 이 저장소는 50MB를 넘어 간헐적으로 HTTP 403 `Package size exceeded the configured limit of 50 MB` 가 날 수 있습니다. 이번 재촬영 교체 4편은 jsDelivr 4/4 200(Content-Type `video/mp4`, Content-Length·MD5 로컬과 일치)이었지만, 앱에서는 `onerror` 시 같은 URL 1~2회 재시도 → **raw 폴백**을 두는 것을 권장합니다.
3. **raw(githubusercontent.com)**: 교체 4편 4/4 200, Content-Length·MD5 일치. 다만 Content-Type 이 `application/octet-stream` 으로 내려오므로 `<video>` 재생이 안 되면 jsDelivr 재시도를 우선하세요. CORS 헤더는 `access-control-allow-origin: *`.
4. 규격: 전부 **720×1080(2:3 세로)** · H.264 Main L3.1 · yuv420p · **24fps** · **무음**(오디오 스트림 없음) · faststart. 01~04 = **6.0초 144프레임**, 05~20 = **5.0초 120프레임**.
5. 영상 내 자막·UI·로고·워터마크·BGM·음성 없음, 의상·목줄 없음(민낯). 08(나비 발견)·10(물건 발견)의 도감/상자/보상 UI 는 앱에서 구현하세요.

## 파일명 규칙

- `AD_{DOG|CAT}_{01..20}_{ACTION}.mp4` — `DOG` = 강아지(흰 말티즈), `CAT` = 고양이(치즈 태비). 번호별 액션은 두 동물이 동일합니다.
- 폴더: `adventure/` (기존 `videos/` 와 분리). 매니페스트 필드: `videos[].animal`(dog/cat) · `number` · `action` · `action_ko` · `frames` · `duration_s` · `size_bytes` · `md5` · `jsdelivr_url` · `raw_url`.

## 액션 20종 (강아지·고양이 공통)

| 번호 | 코드 | 액션명 | 길이 | 프레임 | 배경 | 연출 |
|---:|---|---|---|---:|---|---|
| 01 | `WALK_NORMAL` | 기본 걷기 | 6초 | 144 | 숲속 산책길 | 보호자 뒤에서 자연스럽게 걸어가기 |
| 02 | `WALK_SLOW` | 천천히 걷기 | 6초 | 144 | 숲속 산책길 | 주변을 살피며 여유롭게 걷기 |
| 03 | `WALK_FAST` | 빠르게 걷기 | 6초 | 144 | 숲속 산책길 | 신이 나서 걸음을 재촉하기 |
| 04 | `RUN` | 달리기 | 6초 | 144 | 숲속 산책길 | 앞쪽으로 신나게 뛰어가기 |
| 05 | `TURN_LEFT` | 좌회전 | 5초 | 120 | 갈림길 | 갈림길에서 왼쪽 길로 진입 |
| 06 | `TURN_RIGHT` | 우회전 | 5초 | 120 | 갈림길 | 갈림길에서 오른쪽 길로 진입 |
| 07 | `SNIFF_FLOWER` | 꽃 냄새 맡기 | 5초 | 120 | 꽃밭 | 길가 꽃에 코 대고 냄새 맡기 |
| 08 | `SPOT_BUTTERFLY` | 나비 발견 | 5초 | 120 | 꽃밭 | 나비 발견 → 고개 들어 시선으로 따라감 |
| 09 | `SNIFF_GROUND` | 바닥 탐색 | 5초 | 120 | 숲속 산책길 | 바닥 냄새 맡으며 탐색 |
| 10 | `FIND_ITEM` | 숨겨진 물건 발견 | 5초 | 120 | 비밀 숲길 | 길가 이끼 돌·고사리 지점 발견·집중 |
| 11 | `LOOK_BACK` | 보호자 돌아보기 | 5초 | 120 | 숲속 산책길 | 걷다 뒤돌아 카메라 봄 |
| 12 | `APPROACH` | 보호자에게 다가오기 | 5초 | 120 | 숲속 산책길 | 카메라 쪽으로 다가옴 |
| 13 | `PET_REACT` | 쓰다듬기 반응 | 5초 | 120 | 숲속 산책길 | 손이 머리를 쓰다듬자 눈 감고 고개 맡김 |
| 14 | `HAPPY` | 즐거운 반응 | 5초 | 120 | 숲속 산책길 | 꼬리 세우고 신나게 다가옴 |
| 15 | `STOP_SUDDEN` | 갑자기 멈추기 | 5초 | 120 | 비밀 숲길 | 멈춰 서서 귀 쫑긋·정지 |
| 16 | `STARTLED` | 깜짝 놀라기 | 5초 | 120 | 숲속 산책길 | 놀라 몸 움츠렸다 이내 안정 |
| 17 | `AVOID_PUDDLE` | 물웅덩이 피하기 | 5초 | 120 | 호숫가 | 물웅덩이 옆으로 피해 이동 |
| 18 | `SIT_REST` | 앉아서 휴식 | 5초 | 120 | 호숫가 | 앉아서 주변 바라보기 |
| 19 | `LIE_REST` | 엎드려 휴식 | 5초 | 120 | 호숫가 | 맨바닥에 엎드려 휴식 |
| 20 | `STRETCH` | 기지개 켜기 | 5초 | 120 | 호숫가 | 기지개 → 일어섬 |

루프: 01~03 걷기는 루프용(카메라 전진으로 배경은 완전히 같지 않음 → 0.2~0.3초 크로스페이드 권장). 04 RUN·05~20 이벤트 클립은 루프용이 아니며 이벤트 종료 후 01 `WALK_NORMAL` 로 복귀. 05/06 회전 뒤에도 01~03 걷기로 연결.

## 전체 40편 — 강아지 (흰 말티즈, `DOG`, 20편)

| 번호 | 파일 | 액션 | 배경 | 초 | 프레임 | 해상도 | 용량(KB) | MD5 | jsDelivr URL | raw URL | QC 메모 |
|---:|---|---|---|---:|---:|---|---:|---|---|---|---|
| 01 | `AD_DOG_01_WALK_NORMAL.mp4` | 기본 걷기 | 숲속 산책길 | 6 | 144 | 720x1080 | 1449.3 | `db5e2b473743adbcf786f31d4961d9af` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_01_WALK_NORMAL.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_01_WALK_NORMAL.mp4 | - |
| 02 | `AD_DOG_02_WALK_SLOW.mp4` | 천천히 걷기 | 숲속 산책길 | 6 | 144 | 720x1080 | 1733.8 | `0aa4964666bc27a9fb2f8fd33586f5e5` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_02_WALK_SLOW.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_02_WALK_SLOW.mp4 | - |
| 03 | `AD_DOG_03_WALK_FAST.mp4` | 빠르게 걷기 | 숲속 산책길 | 6 | 144 | 720x1080 | 1617.8 | `5cbf3b22ccd5108884abc99c02529adc` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_03_WALK_FAST.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_03_WALK_FAST.mp4 | - |
| 04 | `AD_DOG_04_RUN.mp4` | 달리기 | 숲속 산책길 | 6 | 144 | 720x1080 | 1769.6 | `93e8555366232a9720b60e967860fe34` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_04_RUN.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_04_RUN.mp4 | 루프용 아님(끝 프레임 걸음 위상이 시작과 다름) |
| 05 | `AD_DOG_05_TURN_LEFT.mp4` | 좌회전 | 갈림길 | 5 | 120 | 720x1080 | 1761.4 | `3930f712e7342a29dbf05b531005081d` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_05_TURN_LEFT.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_05_TURN_LEFT.mp4 | - |
| 06 | `AD_DOG_06_TURN_RIGHT.mp4` | 우회전 | 갈림길 | 5 | 120 | 720x1080 | 1763.0 | `6926137c4f8deaebb8bf551a0aa861fd` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_06_TURN_RIGHT.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_06_TURN_RIGHT.mp4 | - |
| 07 | `AD_DOG_07_SNIFF_FLOWER.mp4` | 꽃 냄새 맡기 | 꽃밭 | 5 | 120 | 720x1080 | 910.0 | `6ff143685b72c41d0e5ca0c0ba0d973e` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_07_SNIFF_FLOWER.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_07_SNIFF_FLOWER.mp4 | redo4 잘림 0건 합격 |
| 08 | `AD_DOG_08_SPOT_BUTTERFLY.mp4` | 나비 발견 | 꽃밭 | 5 | 120 | 720x1080 | 1234.4 | `083a158e6ec337869c6fe6aa8e502d8f` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_08_SPOT_BUTTERFLY.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_08_SPOT_BUTTERFLY.mp4 | - |
| 09 | `AD_DOG_09_SNIFF_GROUND.mp4` | 바닥 탐색 | 숲속 산책길 | 5 | 120 | 720x1080 | 1099.4 | `80b8a8e8213044e3b6f4c2238f0355d3` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_09_SNIFF_GROUND.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_09_SNIFF_GROUND.mp4 | - |
| 10 | `AD_DOG_10_FIND_ITEM.mp4` | 숨겨진 물건 발견 | 비밀 숲길 | 5 | 120 | 720x1080 | 1099.5 | `9d2ffd5f66964b1bc45c3320dcc6d50c` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_10_FIND_ITEM.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_10_FIND_ITEM.mp4 | redo4 잘림 0건 합격 |
| 11 | `AD_DOG_11_LOOK_BACK.mp4` | 보호자 돌아보기 | 숲속 산책길 | 5 | 120 | 720x1080 | 1378.6 | `5087a53cbf510948cfc9f289f5870be5` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_11_LOOK_BACK.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_11_LOOK_BACK.mp4 | - |
| 12 | `AD_DOG_12_APPROACH.mp4` | 보호자에게 다가오기 | 숲속 산책길 | 5 | 120 | 720x1080 | 1268.5 | `999764dd9a0b4e31b647822df20bb899` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_12_APPROACH.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_12_APPROACH.mp4 | - |
| 13 | `AD_DOG_13_PET_REACT.mp4` | 쓰다듬기 반응 | 숲속 산책길 | 5 | 120 | 720x1080 | 718.6 | `c9adf75fb10ab8c202aad93ac1e24c37` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_13_PET_REACT.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_13_PET_REACT.mp4 | 클로즈업(화면 높이 53~55%), 잘림 없음 |
| 14 | `AD_DOG_14_HAPPY.mp4` | 즐거운 반응 | 숲속 산책길 | 5 | 120 | 720x1080 | 1430.9 | `0d79e78782454c7ddb2769dcf675bec3` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_14_HAPPY.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_14_HAPPY.mp4 | - |
| 15 | `AD_DOG_15_STOP_SUDDEN.mp4` | 갑자기 멈추기 | 비밀 숲길 | 5 | 120 | 720x1080 | 898.1 | `ac70a3b55db49ee56432616e60e5d6e2` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_15_STOP_SUDDEN.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_15_STOP_SUDDEN.mp4 | - |
| 16 | `AD_DOG_16_STARTLED.mp4` | 깜짝 놀라기 | 숲속 산책길 | 5 | 120 | 720x1080 | 1134.4 | `faa3ef097790fd561dc79bbd28967a77` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_16_STARTLED.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_16_STARTLED.mp4 | - |
| 17 | `AD_DOG_17_AVOID_PUDDLE.mp4` | 물웅덩이 피하기 | 호숫가 | 5 | 120 | 720x1080 | 1686.0 | `658a0f6e6e13c4903d1989431e68cbdc` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_17_AVOID_PUDDLE.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_17_AVOID_PUDDLE.mp4 | 끝 119f 먼 거리(cx 0.75), 잘림 없음 |
| 18 | `AD_DOG_18_SIT_REST.mp4` | 앉아서 휴식 | 호숫가 | 5 | 120 | 720x1080 | 1234.1 | `966b59f2e786a87099047d3496f24d8f` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_18_SIT_REST.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_18_SIT_REST.mp4 | 55~70f 꼬리·엉덩이가 오른쪽 가장자리에 살짝 닿음(경미) |
| 19 | `AD_DOG_19_LIE_REST.mp4` | 엎드려 휴식 | 호숫가 | 5 | 120 | 720x1080 | 1014.1 | `0244558311b8fcd0c27b53cdd7475c2b` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_19_LIE_REST.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_19_LIE_REST.mp4 | 60~80f 꼬리 끝 오른쪽 가장자리 살짝 잘림(경미) |
| 20 | `AD_DOG_20_STRETCH.mp4` | 기지개 켜기 | 호숫가 | 5 | 120 | 720x1080 | 1214.0 | `d7385992224cfd16ccd3544613adf5f1` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_20_STRETCH.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_DOG_20_STRETCH.mp4 | 후반 46~61%로 커짐, 잘림 없음 |

## 전체 40편 — 고양이 (치즈 태비, `CAT`, 20편)

| 번호 | 파일 | 액션 | 배경 | 초 | 프레임 | 해상도 | 용량(KB) | MD5 | jsDelivr URL | raw URL | QC 메모 |
|---:|---|---|---|---:|---:|---|---:|---|---|---|---|
| 01 | `AD_CAT_01_WALK_NORMAL.mp4` | 기본 걷기 | 숲속 산책길 | 6 | 144 | 720x1080 | 1633.4 | `931ea8252657e8e841abe8667fd809c5` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_01_WALK_NORMAL.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_01_WALK_NORMAL.mp4 | - |
| 02 | `AD_CAT_02_WALK_SLOW.mp4` | 천천히 걷기 | 숲속 산책길 | 6 | 144 | 720x1080 | 1659.3 | `0752093bf8811567d516ce430da77598` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_02_WALK_SLOW.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_02_WALK_SLOW.mp4 | 화면 높이 43~46%로 기준(30~40%) 약간 초과(재생성 3회에도 동일) |
| 03 | `AD_CAT_03_WALK_FAST.mp4` | 빠르게 걷기 | 숲속 산책길 | 6 | 144 | 720x1080 | 1690.4 | `91ab1156e957e925f734c61cde50fde9` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_03_WALK_FAST.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_03_WALK_FAST.mp4 | - |
| 04 | `AD_CAT_04_RUN.mp4` | 달리기 | 숲속 산책길 | 6 | 144 | 720x1080 | 1804.7 | `23294fb1bbb357bf216d5c02df64377a` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_04_RUN.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_04_RUN.mp4 | 루프용 아님(끝 프레임 걸음 위상이 시작과 다름) |
| 05 | `AD_CAT_05_TURN_LEFT.mp4` | 좌회전 | 갈림길 | 5 | 120 | 720x1080 | 1642.3 | `540382c6596524156199dc4aad1dc223` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_05_TURN_LEFT.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_05_TURN_LEFT.mp4 | 60f 회전 중 순간 45%까지 커졌다 119f 40% 복귀 |
| 06 | `AD_CAT_06_TURN_RIGHT.mp4` | 우회전 | 갈림길 | 5 | 120 | 720x1080 | 1597.8 | `8fada478f746c0afa58bdc7468ec274a` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_06_TURN_RIGHT.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_06_TURN_RIGHT.mp4 | - |
| 07 | `AD_CAT_07_SNIFF_FLOWER.mp4` | 꽃 냄새 맡기 | 꽃밭 | 5 | 120 | 720x1080 | 1358.0 | `6c7a8e8f17154352940f9f3d880f649e` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_07_SNIFF_FLOWER.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_07_SNIFF_FLOWER.mp4 | 80~119f 꼬리·뒷모습이 오른쪽 가장자리에서 일부 잘림(경미~보통) |
| 08 | `AD_CAT_08_SPOT_BUTTERFLY.mp4` | 나비 발견 | 꽃밭 | 5 | 120 | 720x1080 | 670.8 | `cbfc97a336fffeaf9be396198816fa8a` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_08_SPOT_BUTTERFLY.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_08_SPOT_BUTTERFLY.mp4 | redo4 잘림 0건 합격 |
| 09 | `AD_CAT_09_SNIFF_GROUND.mp4` | 바닥 탐색 | 숲속 산책길 | 5 | 120 | 720x1080 | 1390.2 | `b1ce1b70427bcb31f8d8b2834a8a4f34` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_09_SNIFF_GROUND.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_09_SNIFF_GROUND.mp4 | - |
| 10 | `AD_CAT_10_FIND_ITEM.mp4` | 숨겨진 물건 발견 | 비밀 숲길 | 5 | 120 | 720x1080 | 900.5 | `164cd4a45f8f1ac8303a206d352e3f32` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_10_FIND_ITEM.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_10_FIND_ITEM.mp4 | redo4 잘림 0건 합격 |
| 11 | `AD_CAT_11_LOOK_BACK.mp4` | 보호자 돌아보기 | 숲속 산책길 | 5 | 120 | 720x1080 | 1402.2 | `ec6f7ec9dec08a57e8e1a3c143c46b9b` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_11_LOOK_BACK.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_11_LOOK_BACK.mp4 | - |
| 12 | `AD_CAT_12_APPROACH.mp4` | 보호자에게 다가오기 | 숲속 산책길 | 5 | 120 | 720x1080 | 1139.1 | `dddcc4bc00d1aa1fdfe14ea18e4cea91` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_12_APPROACH.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_12_APPROACH.mp4 | - |
| 13 | `AD_CAT_13_PET_REACT.mp4` | 쓰다듬기 반응 | 숲속 산책길 | 5 | 120 | 720x1080 | 797.9 | `5a3991eed219aa93d58911c8c9daf793` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_13_PET_REACT.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_13_PET_REACT.mp4 | 중앙(cx 0.41~0.45), 잘림 없음 |
| 14 | `AD_CAT_14_HAPPY.mp4` | 즐거운 반응 | 숲속 산책길 | 5 | 120 | 720x1080 | 1324.2 | `b01459653d1374739c84aa41fce85e7d` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_14_HAPPY.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_14_HAPPY.mp4 | 후반 클로즈업(화면 높이 67%), 잘림 없음 |
| 15 | `AD_CAT_15_STOP_SUDDEN.mp4` | 갑자기 멈추기 | 비밀 숲길 | 5 | 120 | 720x1080 | 997.1 | `84805f1e2ed19ef69a606b899b52d0d1` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_15_STOP_SUDDEN.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_15_STOP_SUDDEN.mp4 | - |
| 16 | `AD_CAT_16_STARTLED.mp4` | 깜짝 놀라기 | 숲속 산책길 | 5 | 120 | 720x1080 | 1237.6 | `aeb7ee7938a2ce7b239c75a60fde7bbc` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_16_STARTLED.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_16_STARTLED.mp4 | - |
| 17 | `AD_CAT_17_AVOID_PUDDLE.mp4` | 물웅덩이 피하기 | 호숫가 | 5 | 120 | 720x1080 | 1449.9 | `d0b2e579ce698627002fbb616435eed9` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_17_AVOID_PUDDLE.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_17_AVOID_PUDDLE.mp4 | - |
| 18 | `AD_CAT_18_SIT_REST.mp4` | 앉아서 휴식 | 호숫가 | 5 | 120 | 720x1080 | 1220.4 | `e52938cec2e585c6377ce75b1d0959e7` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_18_SIT_REST.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_18_SIT_REST.mp4 | - |
| 19 | `AD_CAT_19_LIE_REST.mp4` | 엎드려 휴식 | 호숫가 | 5 | 120 | 720x1080 | 938.4 | `9fd62183c7172ac729b2fa95996aee94` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_19_LIE_REST.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_19_LIE_REST.mp4 | - |
| 20 | `AD_CAT_20_STRETCH.mp4` | 기지개 켜기 | 호숫가 | 5 | 120 | 720x1080 | 1209.6 | `893ef6d78f868a5214f9eab51283a1af` | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_20_STRETCH.mp4 | https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/6f35c86a8e7ab8ca32297555066d957d65336ded/adventure/AD_CAT_20_STRETCH.mp4 | 119f 꼬리 끝이 오른쪽 가장자리에 살짝 닿음(경미) |

## 배경 빠른 찾기 (같은 숲속 공원 · 늦은 오전 맑은 자연광)

| 배경 | 코드 | 번호 | 편수 |
|---|---|---|---:|
| 숲속 산책길 | `forest_path` | 01~04, 09, 11~14, 16 | 0 |
| 갈림길 | `fork` | 05, 06 | 0 |
| 꽃밭 | `flower_garden` | 07, 08 | 0 |
| 비밀 숲길 | `secret_trail` | 10, 15 | 0 |
| 호숫가 | `lakeside` | 17~20 | 0 |

## 커밋 이력 (영상 40편 · 4배치 + redo4 교체)

| 배치 | 커밋 | 내용 |
|---|---|---|
| 1/4 · dog 01-10 | `af6348db58e22713dcc3f35475c4ca0c76a571df` | Add v45 paw adventure part 1/4 (10 clips: dog 01-10 walk/move/find) |
| 2/4 · dog 11-20 | `a82d35daffcbaea068223088df55e7b8d5eec064` | Add v45 paw adventure part 2/4 (10 clips: dog 11-20 look-back/react/rest) |
| 3/4 · cat 01-10 | `b281a69d14214095694002178e922a93923047b6` | Add v45 paw adventure part 3/4 (10 clips: cat 01-10 walk/move/find) |
| 4/4 · cat 11-20 | `9b75a0a79f88d86cf5d9bc227e536a5d9dc4eb44` | Add v45 paw adventure part 4/4 (10 clips: cat 11-20 look-back/react/rest) |
| redo4 · 잘림 4편 재촬영 교체 | `6f35c86a8e7ab8ca32297555066d957d65336ded` | Redo 4 clipped v45 paw adventure clips (dog 07/10, cat 08/10 — re-shot, 0 frames clipped) |

## 재촬영 교체 (redo4 · 2026-12-31)

- 커밋 `6f35c86a8e7ab8ca32297555066d957d65336ded` (6f35c86) — "Redo 4 clipped v45 paw adventure clips (dog 07/10, cat 08/10 — re-shot, 0 frames clipped)". 3차 검수의 잘림 4편만 다시 만들어 덮어쓰기. 나머지 36편은 바이트 동일.
- 재촬영 방식: 첫 프레임을 `images --edit`(기존 3차 프레임 → 더 넓게/중앙)으로 다시 만들고, `videos` 프롬프트에 "카메라 완전 고정(줌인·줌아웃·돌리 금지), 중앙·같은 크기 유지, 꼬리·귀·발 전 구간 프레임 안" 명시. 인코딩은 3차와 동일 규격(720×1080 · 24fps · 120f · 5.0초 · 무음 · faststart).
- 크기·여유는 마스크(흰 털 / 주황 태비)로 **120프레임 전수** 측정, 시트 육안 확인 완료(동물 온전). 검수 시트: `downloads/paw-adventure-redo4-sheet.jpg`.

| 파일 | 이전 문제 | 재촬영 후 | cx | 최소 여유 | 잘림 | 용량(KB) | MD5 | QC 메모 |
|---|---|---|---|---:|---:|---:|---|---|
| `AD_CAT_08_SPOT_BUTTERFLY.mp4` | 0~90f 왼쪽 꼬리·엉덩이 잘림 | 중앙 고정 | 0.41~0.47 | 148px | 0 | 670.8 | `cbfc97a336fffeaf9be396198816fa8a` | redo4 잘림 0건 합격 |
| `AD_CAT_10_FIND_ITEM.mp4` | 60~119f 오른쪽 엉덩이·꼬리 잘림 | 중앙 고정 | 0.40~0.51 | 126px | 0 | 900.5 | `164cd4a45f8f1ac8303a206d352e3f32` | redo4 잘림 0건 합격 |
| `AD_DOG_07_SNIFF_FLOWER.mp4` | 후반 줌인 → 오른쪽 꼬리 잘림 | 줌인 없음(고정), 동물 축소·중앙 | 0.45~0.50 | 132px | 0 | 910.0 | `6ff143685b72c41d0e5ca0c0ba0d973e` | redo4 잘림 0건 합격 |
| `AD_DOG_10_FIND_ITEM.mp4` | 60f~ 오른쪽 엉덩이·뒷다리 잘림 | 중앙 고정 | 0.53~0.63 | 54px | 0 | 1099.5 | `9d2ffd5f66964b1bc45c3320dcc6d50c` | redo4 잘림 0건 합격 |

## 검증 (2026-12-31)

- MD5: 원본(`work/paw-v45-adventure/videos/`) ↔ 저장소 `adventure/` **40/40 일치** (redo4 교체 4편 포함).
- ffprobe 40/40: 720×1080 · 24fps · H.264 Main L3.1 · yuv420p · 무음 · faststart · 6초 144f 8편 / 5초 120f 32편 (redo4 4편은 5.0초 120f).
- HTTP 표본 4편(교체분, pinned `@6f35c86`): jsDelivr **4/4 200**(`video/mp4`) · raw **4/4 200**(`application/octet-stream`), Content-Length 로컬과 일치 4/4, 다운로드 MD5 로컬과 일치 4/4. 403은 0편.
- 표본: `AD_DOG_07_SNIFF_FLOWER.mp4`, `AD_DOG_10_FIND_ITEM.mp4`, `AD_CAT_08_SPOT_BUTTERFLY.mp4`, `AD_CAT_10_FIND_ITEM.mp4`
