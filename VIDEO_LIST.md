# 포우메모리 영상 전체 목록 (VIDEO_LIST.md)

- 저장소: https://github.com/100alsrb-arch/paw-memory-media
- 기준 커밋(영상, pinned): `7034859b6d18fb5e7108390f52ff83f540075c01` (7034859) — "Overwrite outdoor poop clips with v41 final version (24: dog cherry/rooftop/ocean/kingdom x 6 outfits, scoop->open bag swap)"
- 영상: `videos/*.mp4` **598편**, **248.26 MB** (호환용 `.m4a` 27편 별도, 내용은 같은 mp4)
- CDN 베이스: `https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/`
- CDN(@main): `https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@main/videos/`
- GitHub raw 베이스: `https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/7034859b6d18fb5e7108390f52ff83f540075c01/videos/`
- GitHub 영상 폴더: https://github.com/100alsrb-arch/paw-memory-media/tree/7034859b6d18fb5e7108390f52ff83f540075c01/videos
- 전체 JSON 매니페스트: `manifest.json` (같은 폴더) · https://raw.githubusercontent.com/100alsrb-arch/paw-memory-media/main/manifest.json · https://github.com/100alsrb-arch/paw-memory-media/blob/main/manifest.json
- 생성 시각: 2026-12-23T18:48:32+09:00

## 변경 이력 (v35–v41)

| 커밋 | 배치 | 최종 편수 | 내용 |
|---|---|---:|---|
| `ca57301` | v35 루프탑 배경 | 85 | Add v35 rooftop background set (90 clips): 2 animals x 5 outfits x 9 scenes |
| `d92847b` | v36 바다 배경 | 85 | Add v36 ocean background set (90 clips): 2 animals x 5 outfits x 9 scenes |
| `d6d7706` | v38 왕국 배경(멤버십) | 85 | Add v38 kingdom background set (90 clips): 2 animals x 5 outfits x 9 scenes |
| `690ecd7` | v39 로열 의상(흰 털 망토 기본 10편 포함) | 90 | Add v39 royal outfit set (94 clips): 2 animals x (cherry/kingdom/living/ocean/rooftop x 9 + walk day/night 2) |
| `17f2952` | v37 욕실 목욕 2편 + 똥 치우기 | 7 | Add v37 bath (2) + poop (20: living 5, outdoor 15) clips |
| `6b01b31` | v40 실외 똥 치우기 덮어쓰기(→v41로 대체) | 0 | Overwrite outdoor poop clips with v40 final version (15: dog cherry/rooftop/ocean x 5 outfits, bag swap) |
| `7034859` | v41 실외 똥 치우기 최종(배변 집게→열린 봉투) | 24 | Overwrite outdoor poop clips with v41 final version (24: dog cherry/rooftop/ocean/kingdom x 6 outfits, scoop->open bag swap) |

> v35 rooftop 90편과 v36 ocean 90편 중 강아지 실외 poop 5편씩, v38 kingdom의 강아지 실외 poop 5편, v39 royal의 강아지 실외 poop 4편, v37/v40의 실외 poop 15편은 모두 v41 최종본으로 덮어쓰기 되어 `v41-poop-scoop` 귀속으로 셉니다. 그래서 v35·v36·v38 최종 귀속은 각 85편, v39는 90편, v37은 욕실 2편 + 거실 poop 5편 = 7편, v40은 0편, v41은 24편입니다.

## GPT 참고 메모

1. 기준 커밋은 7034859b6d18fb5e7108390f52ff83f540075c01 (짧게 7034859). URL은 @main 대신 이 커밋 SHA 고정(@7034859)을 사용하면 캐시가 안정적입니다.
2. 전체 파일 수: videos/*.mp4 598편, 총 248.26 MB. (호환용 .m4a 27편 별도, 내용은 같은 mp4 영상)
3. 파일명 규칙(v35 이후 표준): {animal}-{background}-{outfit}-{behavior}[-premium].mp4. 행동이 기본(대기)이면 behavior를 생략합니다(예: dog-rooftop-none.mp4 = 말티즈·루프탑·민낯·기본).
4. 동물(animal): dog(말티즈), tabby(치즈 태비). 배경(background): living(거실), cherry(벚꽃공원), rooftop(루프탑), ocean(바다), kingdom(왕국). 의상(outfit): none(민낯), scarf(체크 목도리), sweatshirt(포근 맨투맨), raincoat(노란 우비), rudolph(루돌프 머리띠), royal(로열). 행동(behavior): 생략=기본, eat(사료 먹기), pet(쓰다듬기), play(놀아주기), rest(쉬기·방석), poop(똥 치우기) + 접미사 -premium(특식 먹기 / 프리미엄 놀아주기 / 프리미엄 쉬기(방석)).
5. 산책은 {animal}-walk-{day|night}[-{outfit}].mp4 (day=낮 공원 산책, night=밤 골목길 산책; 의상 생략 = 민낯). 욕실 목욕은 {animal}-bath-bathroom.mp4 (2편, 노란 오리 인형 추가본).
6. 로열(royal) 의상 94편(v39): 기본(동작 없음) 10편 = {dog|tabby}-{cherry|kingdom|living|ocean|rooftop}-royal.mp4. 이 기본 10편은 흰 털(ermine) 테두리 망토 + 작은 금관 차림으로 생성되어 있고, 나머지 84편(행동 80 + 산책 day/night 4)은 금색 자수 망토 + 보석 왕관 차림이라 의상 디테일이 조금 다릅니다(의상 기준을 잡을 때 참고). 기존 로열 2편(dog-garden-royal.mp4, dog-living-outfit-royal.mp4)도 의상=royal로 태그했습니다. 이 중 강아지 실외 poop 4편(dog-{cherry|kingdom|ocean|rooftop}-royal-poop.mp4)은 v41에서 스쿱+열린 봉투 최종본으로 덮어쓰기 되어 최종 귀속은 v41입니다.
7. 실외 강아지 poop 24편은 v41 배변 집게(스쿱)+열린 봉투 교체 최종본(장갑→봉투 변신 해결): dog-{cherry|rooftop|ocean|kingdom}-{none|scarf|sweatshirt|raincoat|rudolph|royal}-poop.mp4. v37(실외 15편)·v40(실외 15편, 대변봉투 교체)·v38(왕국 5편)·v39(로열 4편)의 같은 이름 클립은 v41으로 대체되었고, 저장소에 남아 있는 실외 강아지 poop 24편은 모두 v41 최종본입니다.
8. 실내 똥 치우기(거실) 5편 = dog-living-{none|scarf|sweatshirt|raincoat|rudolph}-poop.mp4 (v37 버전: 흰 배변패드 위의 똥을 장갑 낀 손이 흰 휴지로 집어 들어 패드를 깨끗하게 치움). 실내는 패드, 실외는 대변봉투 교체로 구분합니다. (거실에는 구 이름 dog-living-poop.mp4, 태비 거실 poop 5편·로열 poop 등도 있음)
9. 더러움/응가 대기(변 참는 중 같은 상태)를 위한 영상은 없습니다. 이런 상태는 영상 클립 대신 말풍선 💩(또는 🫧) 오버레이로 표시하고, poop 영상은 "치우기" 동작에만 연결하세요.
10. 레거시 이름 매핑: 거실 민낯 기본 = dog-living-idle.mp4 / tabby-living-idle.mp4 (새 규칙의 {animal}-living-none 기본 클립은 없음). 벚꽃공원 강아지 민낯 기본 = dog-blossom-idle.mp4 (파일명은 blossom이지만 실제 벚꽃공원 cherry 계열 기본 클립; 태비는 tabby-cherry-none.mp4). 거실 민낯 행동 = dog-living-eat / -eat-premium / -play / -play-premium / -rest / -rest-premium / -pet / -poop / -shower.mp4, tabby-living-eat / -play / -rest / -idle / -hoodie.mp4 등 구 이름이 남아 있습니다. 카테고리·태그는 manifest.json의 videos[].tags 와 categories 를 쓰면 편합니다.
11. 빠진 조합 2개(앱에서 폴백 필요): ① dog-cherry-none.mp4(강아지 벚꽃공원 민낯 기본) 없음 → dog-blossom-idle.mp4 사용. ② dog-living-sweatshirt.mp4(강아지 거실 포근 맨투맨 기본) 없음 → 해당 조합 호출 시 직전 의상/기본 클립으로 폴백하거나 404를 처리하세요. 그 외 2동물 × 5배경(rooftop·ocean·kingdom·cherry·living) × 6의상(none·scarf·sweatshirt·raincoat·rudolph·royal) × 9행동 조합은 모두 있습니다.
12. 레거시 배경/의상 클립도 그대로 남아 있습니다: 계절(season-spring-lake / -summer-sea / -autumn-mountain / -winter-field, tabby-season-*), 해변(beach-*), 정원(garden-*), 카페(cafe-*), 캠핑(camping-*), 테라스(terrace-*), 후디·조끼·세일러·골드·머리띠·멤탑·세트 등.
13. jsDelivr 주의: 이 저장소는 50MB를 넘으므로 jsDelivr가 간헐적으로 HTTP 403 "Package size exceeded the configured limit of 50 MB"를 돌려줄 수 있습니다(개별 파일을 GitHub raw에서 가져오다 일시 실패하면 저장소 전체 tarball로 폴백하는데 그 크기 제한에 걸림). 이번 v41 확인(표본 32개, @7034859)에서는 31개가 200(대부분 첫 요청에 200, Content-Length가 로컬 파일 크기와 일치 확인)이었고 dog-living-rudolph-poop.mp4 1편만 jsDelivr 3회 403 → raw 200 폴백이었습니다. 앱에서는 영상 onerror 시 같은 URL 재시도 1~2회 또는 raw_base(raw.githubusercontent.com, access-control-allow-origin: *) 폴백을 두는 것을 권장합니다. 참고로 raw는 Content-Type이 application/octet-stream으로 내려오니 재생이 안 되면 jsDelivr 재시도를 우선하세요.
14. app 코드(apps/paw-memory/index.html, work/paw-memory-app/)는 이번 작업에서 수정하지 않았습니다. 이 매니페스트와 VIDEO_LIST.md, videos/*.mp4만 반영했습니다.

## 요약 통계

### 배경별

| 배경 | 코드 | 편수 |
|---|---|---:|
| 루프탑 | `rooftop` | 108 |
| 바다 | `ocean` | 108 |
| 왕국 | `kingdom` | 108 |
| 벚꽃공원 | `cherry` | 107 |
| 거실 | `living` | 121 |
| 산책 | `walk` | 24 |
| 욕실 | `bath` | 2 |
| 계절 배경(레거시) | `season` | 8 |
| 해변(레거시) | `beach` | 2 |
| 벚꽃(레거시 이름) | `blossom` | 2 |
| 카페(레거시) | `cafe` | 2 |
| 캠핑(레거시) | `camping` | 2 |
| 정원(레거시) | `garden` | 2 |
| 테라스(레거시) | `terrace` | 2 |

### 동물별

| 동물 | 코드 | 편수 |
|---|---|---:|
| 말티즈 | `dog` | 304 |
| 치즈 태비 | `tabby` | 288 |
| 허스키(레거시) | `husky` | 1 |
| 러시안 블루(레거시) | `rusblue` | 1 |
| 공용(계절 배경) | `common` | 4 |

### 의상별

| 의상 | 코드 | 편수 |
|---|---|---:|
| 민낯(기본) | `none` | 113 |
| 체크 목도리 | `scarf` | 95 |
| 포근 맨투맨 | `sweatshirt` | 93 |
| 노란 우비 | `raincoat` | 96 |
| 루돌프 머리띠 | `rudolph` | 94 |
| 로열(왕관·망토) | `royal` | 96 |
| 후디(레거시) | `hoodie` | 3 |
| 조끼(레거시) | `vest` | 1 |
| 세일러(레거시) | `sailor` | 1 |
| 골드(레거시) | `gold` | 1 |
| 머리띠(레거시) | `headband` | 1 |
| 멤탑(레거시) | `memtop` | 2 |
| 세트(레거시) | `set` | 2 |

### 행동별

| 행동 | 코드 | 편수 |
|---|---|---:|
| 기본(대기) | `idle` | 82 |
| 사료 먹기 | `eat` | 60 |
| 쓰다듬기 | `pet` | 60 |
| 놀아주기 | `play` | 60 |
| 쉬기(방석) | `rest` | 60 |
| 똥 치우기 | `poop` | 61 |
| 산책 | `walk` | 24 |
| 욕실 목욕 | `bath` | 2 |
| 샤워 | `shower` | 1 |
| 계절 장면 | `season` | 8 |
| 프리미엄(특식·프리미엄 놀아주기·프리미엄 쉬기) | `-premium` | 180 |

### 배치별(최종 귀속)

| 배치 | 커밋 | 편수 | 내용 |
|---|---|---:|---|
| v35 루프탑 배경 | `ca57301` | 85 | 루프탑(rooftop) 90편: 2동물 × 5의상(민낯·목도리·맨투맨·우비·루돌프) × 9장면. 이 중 강아지 실외 poop 5편은 v37/v40/v41에서 최신본으로 대체됨(최종 귀속 v41). |
| v36 바다 배경 | `d92847b` | 85 | 바다(ocean) 90편: 2동물 × 5의상 × 9장면. 이 중 강아지 실외 poop 5편은 v37/v40/v41에서 최신본으로 대체됨(최종 귀속 v41). |
| v38 왕국 배경(멤버십) | `d6d7706` | 85 | 왕국(kingdom) 90편: 2동물 × 5의상 × 9장면. 이 중 강아지 실외 poop 5편은 v41 최신본으로 대체됨(최종 귀속 v41). |
| v39 로열 의상(흰 털 망토 기본 10편 포함) | `690ecd7` | 90 | 로열(royal) 94편: 2동물 × 5배경(cherry·kingdom·living·ocean·rooftop) × 9장면(90) + 산책 낮/밤 4편. 동작 없는 기본 10편은 흰 털(ermine) 망토+작은 금관, 행동 80편·산책 4편은 금색 자수 망토+보석 왕관. 이 중 강아지 실외 poop 4편(dog-{cherry|kingdom|ocean|rooftop}-royal-poop)은 v41 최신본으로 대체됨(최종 귀속 v41). |
| v37 욕실 목욕 2편 + 똥 치우기 | `17f2952` | 7 | 욕조 목욕 2편(노란 오리 인형, dog/tabby-bath-bathroom) + 강아지 똥 치우기 20편(거실 5는 최종, 실외 15는 v40을 거쳐 v41이 최종). 남은 최종본 7편(욕실 2 + 거실 5). |
| v41 실외 똥 치우기 최종(배변 집게→열린 봉투) | `7034859` | 24 | 실외 강아지 poop 24편은 v41 배변 집게(스쿱)+열린 봉투 교체 최종본(장갑→봉투 변신 해결): dog-{cherry|rooftop|ocean|kingdom} × {none|scarf|sweatshirt|raincoat|rudolph|royal} 6의상. |
| 기존 v24~v34 (이전 등록분) | - | 222 | 이전 차수에 이미 저장소에 있던 클립(거실·벚꽃공원·산책·계절·레거시 의상/배경 포함). |

## 카테고리 빠른 찾기

| 카테고리 | 편수 | 설명 |
|---|---:|---|
| `rooftop` | 108 | 루프탑 배경(rooftop) |
| `ocean` | 108 | 바다 배경(ocean) |
| `kingdom` | 108 | 왕국 배경(kingdom, 멤버십) |
| `royal` | 96 | 로열 의상(royal): v39 94편 + 레거시 2편 |
| `bath` | 2 | 욕실 목욕(bath-bathroom) 2편 |
| `outdoor_poop` | 48 | 실외 똥 치우기(poop, 거실 제외) |
| `living_poop` | 13 | 실내(거실) 똥 치우기(poop, living) |
| `cherry` | 107 | 벚꽃공원 배경(cherry) |
| `living` | 121 | 거실 배경(living) |
| `walk` | 24 | 산책(walk-day/night) |
| `season` | 8 | 계절 배경(season, 레거시) |
| `premium` | 180 | 프리미엄 돌봄(특식·프리미엄 놀아주기·프리미엄 쉬기) |
| `legacy_other` | 12 | 그 외 레거시 배경(beach·blossom·cafe·camping·garden·terrace) |

각 카테고리의 파일 배열은 `manifest.json`의 `categories.<name>.files`에 그대로 있습니다. 아래 전체 목록의 "배치" 열로도 최신 차수(v35–v41)를 구분할 수 있습니다.

## 전체 파일 목록 (배경별)

열: 파일 · 동물 · 의상 · 행동 · 용량(KB) · 배치 · jsDelivr URL (`@7034859` 고정). 같은 이름의 구버전은 덮어쓰기 되어 이 목록의 파일이 최종본입니다.

### 루프탑 — `rooftop` (108편)

| 파일 | 동물 | 의상 | 행동 | 용량(KB) | 배치 | jsDelivr URL |
|---|---|---|---|---:|---|---|
| `dog-rooftop-none.mp4` | 말티즈 | 민낯(기본) | 기본(대기) | 347.6 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-none.mp4 |
| `dog-rooftop-none-eat.mp4` | 말티즈 | 민낯(기본) | 사료 먹기 | 316.0 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-none-eat.mp4 |
| `dog-rooftop-none-eat-premium.mp4` | 말티즈 | 민낯(기본) | 특식 먹기(프리미엄) | 326.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-none-eat-premium.mp4 |
| `dog-rooftop-none-pet.mp4` | 말티즈 | 민낯(기본) | 쓰다듬기 | 432.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-none-pet.mp4 |
| `dog-rooftop-none-play.mp4` | 말티즈 | 민낯(기본) | 놀아주기 | 510.0 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-none-play.mp4 |
| `dog-rooftop-none-play-premium.mp4` | 말티즈 | 민낯(기본) | 프리미엄 놀아주기 | 530.8 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-none-play-premium.mp4 |
| `dog-rooftop-none-rest.mp4` | 말티즈 | 민낯(기본) | 쉬기(방석) | 299.8 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-none-rest.mp4 |
| `dog-rooftop-none-rest-premium.mp4` | 말티즈 | 민낯(기본) | 프리미엄 쉬기(방석) | 197.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-none-rest-premium.mp4 |
| `dog-rooftop-none-poop.mp4` | 말티즈 | 민낯(기본) | 똥 치우기 | 308.6 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-none-poop.mp4 |
| `dog-rooftop-scarf.mp4` | 말티즈 | 체크 목도리 | 기본(대기) | 435.3 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-scarf.mp4 |
| `dog-rooftop-scarf-eat.mp4` | 말티즈 | 체크 목도리 | 사료 먹기 | 403.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-scarf-eat.mp4 |
| `dog-rooftop-scarf-eat-premium.mp4` | 말티즈 | 체크 목도리 | 특식 먹기(프리미엄) | 456.9 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-scarf-eat-premium.mp4 |
| `dog-rooftop-scarf-pet.mp4` | 말티즈 | 체크 목도리 | 쓰다듬기 | 425.3 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-scarf-pet.mp4 |
| `dog-rooftop-scarf-play.mp4` | 말티즈 | 체크 목도리 | 놀아주기 | 523.0 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-scarf-play.mp4 |
| `dog-rooftop-scarf-play-premium.mp4` | 말티즈 | 체크 목도리 | 프리미엄 놀아주기 | 613.9 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-scarf-play-premium.mp4 |
| `dog-rooftop-scarf-rest.mp4` | 말티즈 | 체크 목도리 | 쉬기(방석) | 321.7 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-scarf-rest.mp4 |
| `dog-rooftop-scarf-rest-premium.mp4` | 말티즈 | 체크 목도리 | 프리미엄 쉬기(방석) | 278.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-scarf-rest-premium.mp4 |
| `dog-rooftop-scarf-poop.mp4` | 말티즈 | 체크 목도리 | 똥 치우기 | 341.1 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-scarf-poop.mp4 |
| `dog-rooftop-sweatshirt.mp4` | 말티즈 | 포근 맨투맨 | 기본(대기) | 456.7 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-sweatshirt.mp4 |
| `dog-rooftop-sweatshirt-eat.mp4` | 말티즈 | 포근 맨투맨 | 사료 먹기 | 359.6 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-sweatshirt-eat.mp4 |
| `dog-rooftop-sweatshirt-eat-premium.mp4` | 말티즈 | 포근 맨투맨 | 특식 먹기(프리미엄) | 333.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-sweatshirt-eat-premium.mp4 |
| `dog-rooftop-sweatshirt-pet.mp4` | 말티즈 | 포근 맨투맨 | 쓰다듬기 | 351.3 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-sweatshirt-pet.mp4 |
| `dog-rooftop-sweatshirt-play.mp4` | 말티즈 | 포근 맨투맨 | 놀아주기 | 521.8 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-sweatshirt-play.mp4 |
| `dog-rooftop-sweatshirt-play-premium.mp4` | 말티즈 | 포근 맨투맨 | 프리미엄 놀아주기 | 543.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-sweatshirt-play-premium.mp4 |
| `dog-rooftop-sweatshirt-rest.mp4` | 말티즈 | 포근 맨투맨 | 쉬기(방석) | 371.0 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-sweatshirt-rest.mp4 |
| `dog-rooftop-sweatshirt-rest-premium.mp4` | 말티즈 | 포근 맨투맨 | 프리미엄 쉬기(방석) | 258.2 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-sweatshirt-rest-premium.mp4 |
| `dog-rooftop-sweatshirt-poop.mp4` | 말티즈 | 포근 맨투맨 | 똥 치우기 | 333.3 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-sweatshirt-poop.mp4 |
| `dog-rooftop-raincoat.mp4` | 말티즈 | 노란 우비 | 기본(대기) | 357.9 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-raincoat.mp4 |
| `dog-rooftop-raincoat-eat.mp4` | 말티즈 | 노란 우비 | 사료 먹기 | 326.7 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-raincoat-eat.mp4 |
| `dog-rooftop-raincoat-eat-premium.mp4` | 말티즈 | 노란 우비 | 특식 먹기(프리미엄) | 315.6 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-raincoat-eat-premium.mp4 |
| `dog-rooftop-raincoat-pet.mp4` | 말티즈 | 노란 우비 | 쓰다듬기 | 334.6 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-raincoat-pet.mp4 |
| `dog-rooftop-raincoat-play.mp4` | 말티즈 | 노란 우비 | 놀아주기 | 499.0 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-raincoat-play.mp4 |
| `dog-rooftop-raincoat-play-premium.mp4` | 말티즈 | 노란 우비 | 프리미엄 놀아주기 | 666.8 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-raincoat-play-premium.mp4 |
| `dog-rooftop-raincoat-rest.mp4` | 말티즈 | 노란 우비 | 쉬기(방석) | 292.6 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-raincoat-rest.mp4 |
| `dog-rooftop-raincoat-rest-premium.mp4` | 말티즈 | 노란 우비 | 프리미엄 쉬기(방석) | 228.3 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-raincoat-rest-premium.mp4 |
| `dog-rooftop-raincoat-poop.mp4` | 말티즈 | 노란 우비 | 똥 치우기 | 318.3 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-raincoat-poop.mp4 |
| `dog-rooftop-rudolph.mp4` | 말티즈 | 루돌프 머리띠 | 기본(대기) | 406.0 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-rudolph.mp4 |
| `dog-rooftop-rudolph-eat.mp4` | 말티즈 | 루돌프 머리띠 | 사료 먹기 | 455.0 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-rudolph-eat.mp4 |
| `dog-rooftop-rudolph-eat-premium.mp4` | 말티즈 | 루돌프 머리띠 | 특식 먹기(프리미엄) | 348.6 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-rudolph-eat-premium.mp4 |
| `dog-rooftop-rudolph-pet.mp4` | 말티즈 | 루돌프 머리띠 | 쓰다듬기 | 359.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-rudolph-pet.mp4 |
| `dog-rooftop-rudolph-play.mp4` | 말티즈 | 루돌프 머리띠 | 놀아주기 | 532.8 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-rudolph-play.mp4 |
| `dog-rooftop-rudolph-play-premium.mp4` | 말티즈 | 루돌프 머리띠 | 프리미엄 놀아주기 | 607.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-rudolph-play-premium.mp4 |
| `dog-rooftop-rudolph-rest.mp4` | 말티즈 | 루돌프 머리띠 | 쉬기(방석) | 306.9 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-rudolph-rest.mp4 |
| `dog-rooftop-rudolph-rest-premium.mp4` | 말티즈 | 루돌프 머리띠 | 프리미엄 쉬기(방석) | 255.2 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-rudolph-rest-premium.mp4 |
| `dog-rooftop-rudolph-poop.mp4` | 말티즈 | 루돌프 머리띠 | 똥 치우기 | 351.2 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-rudolph-poop.mp4 |
| `dog-rooftop-royal.mp4` | 말티즈 | 로열(왕관·망토) | 기본(대기) | 390.6 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-royal.mp4 |
| `dog-rooftop-royal-eat.mp4` | 말티즈 | 로열(왕관·망토) | 사료 먹기 | 368.7 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-royal-eat.mp4 |
| `dog-rooftop-royal-eat-premium.mp4` | 말티즈 | 로열(왕관·망토) | 특식 먹기(프리미엄) | 385.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-royal-eat-premium.mp4 |
| `dog-rooftop-royal-pet.mp4` | 말티즈 | 로열(왕관·망토) | 쓰다듬기 | 367.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-royal-pet.mp4 |
| `dog-rooftop-royal-play.mp4` | 말티즈 | 로열(왕관·망토) | 놀아주기 | 511.2 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-royal-play.mp4 |
| `dog-rooftop-royal-play-premium.mp4` | 말티즈 | 로열(왕관·망토) | 프리미엄 놀아주기 | 583.0 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-royal-play-premium.mp4 |
| `dog-rooftop-royal-rest.mp4` | 말티즈 | 로열(왕관·망토) | 쉬기(방석) | 331.2 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-royal-rest.mp4 |
| `dog-rooftop-royal-rest-premium.mp4` | 말티즈 | 로열(왕관·망토) | 프리미엄 쉬기(방석) | 282.5 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-royal-rest-premium.mp4 |
| `dog-rooftop-royal-poop.mp4` | 말티즈 | 로열(왕관·망토) | 똥 치우기 | 356.2 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-rooftop-royal-poop.mp4 |
| `tabby-rooftop-none.mp4` | 치즈 태비 | 민낯(기본) | 기본(대기) | 288.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-none.mp4 |
| `tabby-rooftop-none-eat.mp4` | 치즈 태비 | 민낯(기본) | 사료 먹기 | 343.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-none-eat.mp4 |
| `tabby-rooftop-none-eat-premium.mp4` | 치즈 태비 | 민낯(기본) | 특식 먹기(프리미엄) | 287.8 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-none-eat-premium.mp4 |
| `tabby-rooftop-none-pet.mp4` | 치즈 태비 | 민낯(기본) | 쓰다듬기 | 385.2 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-none-pet.mp4 |
| `tabby-rooftop-none-play.mp4` | 치즈 태비 | 민낯(기본) | 놀아주기 | 575.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-none-play.mp4 |
| `tabby-rooftop-none-play-premium.mp4` | 치즈 태비 | 민낯(기본) | 프리미엄 놀아주기 | 554.8 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-none-play-premium.mp4 |
| `tabby-rooftop-none-rest.mp4` | 치즈 태비 | 민낯(기본) | 쉬기(방석) | 254.3 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-none-rest.mp4 |
| `tabby-rooftop-none-rest-premium.mp4` | 치즈 태비 | 민낯(기본) | 프리미엄 쉬기(방석) | 217.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-none-rest-premium.mp4 |
| `tabby-rooftop-none-poop.mp4` | 치즈 태비 | 민낯(기본) | 똥 치우기 | 325.3 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-none-poop.mp4 |
| `tabby-rooftop-scarf.mp4` | 치즈 태비 | 체크 목도리 | 기본(대기) | 321.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-scarf.mp4 |
| `tabby-rooftop-scarf-eat.mp4` | 치즈 태비 | 체크 목도리 | 사료 먹기 | 338.3 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-scarf-eat.mp4 |
| `tabby-rooftop-scarf-eat-premium.mp4` | 치즈 태비 | 체크 목도리 | 특식 먹기(프리미엄) | 296.3 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-scarf-eat-premium.mp4 |
| `tabby-rooftop-scarf-pet.mp4` | 치즈 태비 | 체크 목도리 | 쓰다듬기 | 412.5 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-scarf-pet.mp4 |
| `tabby-rooftop-scarf-play.mp4` | 치즈 태비 | 체크 목도리 | 놀아주기 | 544.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-scarf-play.mp4 |
| `tabby-rooftop-scarf-play-premium.mp4` | 치즈 태비 | 체크 목도리 | 프리미엄 놀아주기 | 520.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-scarf-play-premium.mp4 |
| `tabby-rooftop-scarf-rest.mp4` | 치즈 태비 | 체크 목도리 | 쉬기(방석) | 283.2 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-scarf-rest.mp4 |
| `tabby-rooftop-scarf-rest-premium.mp4` | 치즈 태비 | 체크 목도리 | 프리미엄 쉬기(방석) | 237.9 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-scarf-rest-premium.mp4 |
| `tabby-rooftop-scarf-poop.mp4` | 치즈 태비 | 체크 목도리 | 똥 치우기 | 343.3 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-scarf-poop.mp4 |
| `tabby-rooftop-sweatshirt.mp4` | 치즈 태비 | 포근 맨투맨 | 기본(대기) | 301.6 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-sweatshirt.mp4 |
| `tabby-rooftop-sweatshirt-eat.mp4` | 치즈 태비 | 포근 맨투맨 | 사료 먹기 | 332.2 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-sweatshirt-eat.mp4 |
| `tabby-rooftop-sweatshirt-eat-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 특식 먹기(프리미엄) | 352.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-sweatshirt-eat-premium.mp4 |
| `tabby-rooftop-sweatshirt-pet.mp4` | 치즈 태비 | 포근 맨투맨 | 쓰다듬기 | 402.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-sweatshirt-pet.mp4 |
| `tabby-rooftop-sweatshirt-play.mp4` | 치즈 태비 | 포근 맨투맨 | 놀아주기 | 663.3 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-sweatshirt-play.mp4 |
| `tabby-rooftop-sweatshirt-play-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 프리미엄 놀아주기 | 637.0 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-sweatshirt-play-premium.mp4 |
| `tabby-rooftop-sweatshirt-rest.mp4` | 치즈 태비 | 포근 맨투맨 | 쉬기(방석) | 251.8 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-sweatshirt-rest.mp4 |
| `tabby-rooftop-sweatshirt-rest-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 프리미엄 쉬기(방석) | 224.8 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-sweatshirt-rest-premium.mp4 |
| `tabby-rooftop-sweatshirt-poop.mp4` | 치즈 태비 | 포근 맨투맨 | 똥 치우기 | 351.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-sweatshirt-poop.mp4 |
| `tabby-rooftop-raincoat.mp4` | 치즈 태비 | 노란 우비 | 기본(대기) | 296.7 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-raincoat.mp4 |
| `tabby-rooftop-raincoat-eat.mp4` | 치즈 태비 | 노란 우비 | 사료 먹기 | 306.0 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-raincoat-eat.mp4 |
| `tabby-rooftop-raincoat-eat-premium.mp4` | 치즈 태비 | 노란 우비 | 특식 먹기(프리미엄) | 264.2 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-raincoat-eat-premium.mp4 |
| `tabby-rooftop-raincoat-pet.mp4` | 치즈 태비 | 노란 우비 | 쓰다듬기 | 406.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-raincoat-pet.mp4 |
| `tabby-rooftop-raincoat-play.mp4` | 치즈 태비 | 노란 우비 | 놀아주기 | 539.6 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-raincoat-play.mp4 |
| `tabby-rooftop-raincoat-play-premium.mp4` | 치즈 태비 | 노란 우비 | 프리미엄 놀아주기 | 516.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-raincoat-play-premium.mp4 |
| `tabby-rooftop-raincoat-rest.mp4` | 치즈 태비 | 노란 우비 | 쉬기(방석) | 278.5 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-raincoat-rest.mp4 |
| `tabby-rooftop-raincoat-rest-premium.mp4` | 치즈 태비 | 노란 우비 | 프리미엄 쉬기(방석) | 251.5 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-raincoat-rest-premium.mp4 |
| `tabby-rooftop-raincoat-poop.mp4` | 치즈 태비 | 노란 우비 | 똥 치우기 | 356.8 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-raincoat-poop.mp4 |
| `tabby-rooftop-rudolph.mp4` | 치즈 태비 | 루돌프 머리띠 | 기본(대기) | 316.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-rudolph.mp4 |
| `tabby-rooftop-rudolph-eat.mp4` | 치즈 태비 | 루돌프 머리띠 | 사료 먹기 | 336.8 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-rudolph-eat.mp4 |
| `tabby-rooftop-rudolph-eat-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 특식 먹기(프리미엄) | 294.6 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-rudolph-eat-premium.mp4 |
| `tabby-rooftop-rudolph-pet.mp4` | 치즈 태비 | 루돌프 머리띠 | 쓰다듬기 | 404.4 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-rudolph-pet.mp4 |
| `tabby-rooftop-rudolph-play.mp4` | 치즈 태비 | 루돌프 머리띠 | 놀아주기 | 546.9 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-rudolph-play.mp4 |
| `tabby-rooftop-rudolph-play-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 프리미엄 놀아주기 | 528.9 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-rudolph-play-premium.mp4 |
| `tabby-rooftop-rudolph-rest.mp4` | 치즈 태비 | 루돌프 머리띠 | 쉬기(방석) | 269.1 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-rudolph-rest.mp4 |
| `tabby-rooftop-rudolph-rest-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 프리미엄 쉬기(방석) | 239.7 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-rudolph-rest-premium.mp4 |
| `tabby-rooftop-rudolph-poop.mp4` | 치즈 태비 | 루돌프 머리띠 | 똥 치우기 | 364.0 | v35-rooftop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-rudolph-poop.mp4 |
| `tabby-rooftop-royal.mp4` | 치즈 태비 | 로열(왕관·망토) | 기본(대기) | 330.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-royal.mp4 |
| `tabby-rooftop-royal-eat.mp4` | 치즈 태비 | 로열(왕관·망토) | 사료 먹기 | 418.8 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-royal-eat.mp4 |
| `tabby-rooftop-royal-eat-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 특식 먹기(프리미엄) | 300.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-royal-eat-premium.mp4 |
| `tabby-rooftop-royal-pet.mp4` | 치즈 태비 | 로열(왕관·망토) | 쓰다듬기 | 436.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-royal-pet.mp4 |
| `tabby-rooftop-royal-play.mp4` | 치즈 태비 | 로열(왕관·망토) | 놀아주기 | 576.5 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-royal-play.mp4 |
| `tabby-rooftop-royal-play-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 프리미엄 놀아주기 | 661.0 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-royal-play-premium.mp4 |
| `tabby-rooftop-royal-rest.mp4` | 치즈 태비 | 로열(왕관·망토) | 쉬기(방석) | 277.6 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-royal-rest.mp4 |
| `tabby-rooftop-royal-rest-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 프리미엄 쉬기(방석) | 367.5 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-royal-rest-premium.mp4 |
| `tabby-rooftop-royal-poop.mp4` | 치즈 태비 | 로열(왕관·망토) | 똥 치우기 | 358.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-rooftop-royal-poop.mp4 |

### 바다 — `ocean` (108편)

| 파일 | 동물 | 의상 | 행동 | 용량(KB) | 배치 | jsDelivr URL |
|---|---|---|---|---:|---|---|
| `dog-ocean-none.mp4` | 말티즈 | 민낯(기본) | 기본(대기) | 404.8 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-none.mp4 |
| `dog-ocean-none-eat.mp4` | 말티즈 | 민낯(기본) | 사료 먹기 | 376.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-none-eat.mp4 |
| `dog-ocean-none-eat-premium.mp4` | 말티즈 | 민낯(기본) | 특식 먹기(프리미엄) | 355.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-none-eat-premium.mp4 |
| `dog-ocean-none-pet.mp4` | 말티즈 | 민낯(기본) | 쓰다듬기 | 452.0 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-none-pet.mp4 |
| `dog-ocean-none-play.mp4` | 말티즈 | 민낯(기본) | 놀아주기 | 508.5 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-none-play.mp4 |
| `dog-ocean-none-play-premium.mp4` | 말티즈 | 민낯(기본) | 프리미엄 놀아주기 | 479.8 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-none-play-premium.mp4 |
| `dog-ocean-none-rest.mp4` | 말티즈 | 민낯(기본) | 쉬기(방석) | 307.2 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-none-rest.mp4 |
| `dog-ocean-none-rest-premium.mp4` | 말티즈 | 민낯(기본) | 프리미엄 쉬기(방석) | 219.3 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-none-rest-premium.mp4 |
| `dog-ocean-none-poop.mp4` | 말티즈 | 민낯(기본) | 똥 치우기 | 352.2 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-none-poop.mp4 |
| `dog-ocean-scarf.mp4` | 말티즈 | 체크 목도리 | 기본(대기) | 385.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-scarf.mp4 |
| `dog-ocean-scarf-eat.mp4` | 말티즈 | 체크 목도리 | 사료 먹기 | 425.0 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-scarf-eat.mp4 |
| `dog-ocean-scarf-eat-premium.mp4` | 말티즈 | 체크 목도리 | 특식 먹기(프리미엄) | 406.9 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-scarf-eat-premium.mp4 |
| `dog-ocean-scarf-pet.mp4` | 말티즈 | 체크 목도리 | 쓰다듬기 | 479.7 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-scarf-pet.mp4 |
| `dog-ocean-scarf-play.mp4` | 말티즈 | 체크 목도리 | 놀아주기 | 545.7 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-scarf-play.mp4 |
| `dog-ocean-scarf-play-premium.mp4` | 말티즈 | 체크 목도리 | 프리미엄 놀아주기 | 679.1 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-scarf-play-premium.mp4 |
| `dog-ocean-scarf-rest.mp4` | 말티즈 | 체크 목도리 | 쉬기(방석) | 394.9 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-scarf-rest.mp4 |
| `dog-ocean-scarf-rest-premium.mp4` | 말티즈 | 체크 목도리 | 프리미엄 쉬기(방석) | 264.1 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-scarf-rest-premium.mp4 |
| `dog-ocean-scarf-poop.mp4` | 말티즈 | 체크 목도리 | 똥 치우기 | 359.9 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-scarf-poop.mp4 |
| `dog-ocean-sweatshirt.mp4` | 말티즈 | 포근 맨투맨 | 기본(대기) | 381.7 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-sweatshirt.mp4 |
| `dog-ocean-sweatshirt-eat.mp4` | 말티즈 | 포근 맨투맨 | 사료 먹기 | 406.6 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-sweatshirt-eat.mp4 |
| `dog-ocean-sweatshirt-eat-premium.mp4` | 말티즈 | 포근 맨투맨 | 특식 먹기(프리미엄) | 360.2 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-sweatshirt-eat-premium.mp4 |
| `dog-ocean-sweatshirt-pet.mp4` | 말티즈 | 포근 맨투맨 | 쓰다듬기 | 474.3 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-sweatshirt-pet.mp4 |
| `dog-ocean-sweatshirt-play.mp4` | 말티즈 | 포근 맨투맨 | 놀아주기 | 561.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-sweatshirt-play.mp4 |
| `dog-ocean-sweatshirt-play-premium.mp4` | 말티즈 | 포근 맨투맨 | 프리미엄 놀아주기 | 605.7 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-sweatshirt-play-premium.mp4 |
| `dog-ocean-sweatshirt-rest.mp4` | 말티즈 | 포근 맨투맨 | 쉬기(방석) | 354.0 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-sweatshirt-rest.mp4 |
| `dog-ocean-sweatshirt-rest-premium.mp4` | 말티즈 | 포근 맨투맨 | 프리미엄 쉬기(방석) | 251.8 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-sweatshirt-rest-premium.mp4 |
| `dog-ocean-sweatshirt-poop.mp4` | 말티즈 | 포근 맨투맨 | 똥 치우기 | 352.8 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-sweatshirt-poop.mp4 |
| `dog-ocean-raincoat.mp4` | 말티즈 | 노란 우비 | 기본(대기) | 354.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-raincoat.mp4 |
| `dog-ocean-raincoat-eat.mp4` | 말티즈 | 노란 우비 | 사료 먹기 | 424.2 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-raincoat-eat.mp4 |
| `dog-ocean-raincoat-eat-premium.mp4` | 말티즈 | 노란 우비 | 특식 먹기(프리미엄) | 364.9 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-raincoat-eat-premium.mp4 |
| `dog-ocean-raincoat-pet.mp4` | 말티즈 | 노란 우비 | 쓰다듬기 | 436.1 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-raincoat-pet.mp4 |
| `dog-ocean-raincoat-play.mp4` | 말티즈 | 노란 우비 | 놀아주기 | 622.9 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-raincoat-play.mp4 |
| `dog-ocean-raincoat-play-premium.mp4` | 말티즈 | 노란 우비 | 프리미엄 놀아주기 | 547.6 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-raincoat-play-premium.mp4 |
| `dog-ocean-raincoat-rest.mp4` | 말티즈 | 노란 우비 | 쉬기(방석) | 302.1 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-raincoat-rest.mp4 |
| `dog-ocean-raincoat-rest-premium.mp4` | 말티즈 | 노란 우비 | 프리미엄 쉬기(방석) | 244.6 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-raincoat-rest-premium.mp4 |
| `dog-ocean-raincoat-poop.mp4` | 말티즈 | 노란 우비 | 똥 치우기 | 357.3 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-raincoat-poop.mp4 |
| `dog-ocean-rudolph.mp4` | 말티즈 | 루돌프 머리띠 | 기본(대기) | 401.2 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-rudolph.mp4 |
| `dog-ocean-rudolph-eat.mp4` | 말티즈 | 루돌프 머리띠 | 사료 먹기 | 441.9 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-rudolph-eat.mp4 |
| `dog-ocean-rudolph-eat-premium.mp4` | 말티즈 | 루돌프 머리띠 | 특식 먹기(프리미엄) | 395.2 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-rudolph-eat-premium.mp4 |
| `dog-ocean-rudolph-pet.mp4` | 말티즈 | 루돌프 머리띠 | 쓰다듬기 | 508.7 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-rudolph-pet.mp4 |
| `dog-ocean-rudolph-play.mp4` | 말티즈 | 루돌프 머리띠 | 놀아주기 | 595.8 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-rudolph-play.mp4 |
| `dog-ocean-rudolph-play-premium.mp4` | 말티즈 | 루돌프 머리띠 | 프리미엄 놀아주기 | 544.8 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-rudolph-play-premium.mp4 |
| `dog-ocean-rudolph-rest.mp4` | 말티즈 | 루돌프 머리띠 | 쉬기(방석) | 303.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-rudolph-rest.mp4 |
| `dog-ocean-rudolph-rest-premium.mp4` | 말티즈 | 루돌프 머리띠 | 프리미엄 쉬기(방석) | 302.0 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-rudolph-rest-premium.mp4 |
| `dog-ocean-rudolph-poop.mp4` | 말티즈 | 루돌프 머리띠 | 똥 치우기 | 372.8 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-rudolph-poop.mp4 |
| `dog-ocean-royal.mp4` | 말티즈 | 로열(왕관·망토) | 기본(대기) | 417.8 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-royal.mp4 |
| `dog-ocean-royal-eat.mp4` | 말티즈 | 로열(왕관·망토) | 사료 먹기 | 476.5 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-royal-eat.mp4 |
| `dog-ocean-royal-eat-premium.mp4` | 말티즈 | 로열(왕관·망토) | 특식 먹기(프리미엄) | 417.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-royal-eat-premium.mp4 |
| `dog-ocean-royal-pet.mp4` | 말티즈 | 로열(왕관·망토) | 쓰다듬기 | 488.7 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-royal-pet.mp4 |
| `dog-ocean-royal-play.mp4` | 말티즈 | 로열(왕관·망토) | 놀아주기 | 651.7 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-royal-play.mp4 |
| `dog-ocean-royal-play-premium.mp4` | 말티즈 | 로열(왕관·망토) | 프리미엄 놀아주기 | 620.4 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-royal-play-premium.mp4 |
| `dog-ocean-royal-rest.mp4` | 말티즈 | 로열(왕관·망토) | 쉬기(방석) | 390.6 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-royal-rest.mp4 |
| `dog-ocean-royal-rest-premium.mp4` | 말티즈 | 로열(왕관·망토) | 프리미엄 쉬기(방석) | 329.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-royal-rest-premium.mp4 |
| `dog-ocean-royal-poop.mp4` | 말티즈 | 로열(왕관·망토) | 똥 치우기 | 400.3 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-ocean-royal-poop.mp4 |
| `tabby-ocean-none.mp4` | 치즈 태비 | 민낯(기본) | 기본(대기) | 340.3 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-none.mp4 |
| `tabby-ocean-none-eat.mp4` | 치즈 태비 | 민낯(기본) | 사료 먹기 | 382.3 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-none-eat.mp4 |
| `tabby-ocean-none-eat-premium.mp4` | 치즈 태비 | 민낯(기본) | 특식 먹기(프리미엄) | 358.9 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-none-eat-premium.mp4 |
| `tabby-ocean-none-pet.mp4` | 치즈 태비 | 민낯(기본) | 쓰다듬기 | 431.1 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-none-pet.mp4 |
| `tabby-ocean-none-play.mp4` | 치즈 태비 | 민낯(기본) | 놀아주기 | 594.3 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-none-play.mp4 |
| `tabby-ocean-none-play-premium.mp4` | 치즈 태비 | 민낯(기본) | 프리미엄 놀아주기 | 540.6 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-none-play-premium.mp4 |
| `tabby-ocean-none-rest.mp4` | 치즈 태비 | 민낯(기본) | 쉬기(방석) | 399.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-none-rest.mp4 |
| `tabby-ocean-none-rest-premium.mp4` | 치즈 태비 | 민낯(기본) | 프리미엄 쉬기(방석) | 298.0 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-none-rest-premium.mp4 |
| `tabby-ocean-none-poop.mp4` | 치즈 태비 | 민낯(기본) | 똥 치우기 | 400.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-none-poop.mp4 |
| `tabby-ocean-scarf.mp4` | 치즈 태비 | 체크 목도리 | 기본(대기) | 371.0 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-scarf.mp4 |
| `tabby-ocean-scarf-eat.mp4` | 치즈 태비 | 체크 목도리 | 사료 먹기 | 419.1 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-scarf-eat.mp4 |
| `tabby-ocean-scarf-eat-premium.mp4` | 치즈 태비 | 체크 목도리 | 특식 먹기(프리미엄) | 395.0 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-scarf-eat-premium.mp4 |
| `tabby-ocean-scarf-pet.mp4` | 치즈 태비 | 체크 목도리 | 쓰다듬기 | 434.0 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-scarf-pet.mp4 |
| `tabby-ocean-scarf-play.mp4` | 치즈 태비 | 체크 목도리 | 놀아주기 | 611.1 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-scarf-play.mp4 |
| `tabby-ocean-scarf-play-premium.mp4` | 치즈 태비 | 체크 목도리 | 프리미엄 놀아주기 | 718.2 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-scarf-play-premium.mp4 |
| `tabby-ocean-scarf-rest.mp4` | 치즈 태비 | 체크 목도리 | 쉬기(방석) | 460.2 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-scarf-rest.mp4 |
| `tabby-ocean-scarf-rest-premium.mp4` | 치즈 태비 | 체크 목도리 | 프리미엄 쉬기(방석) | 294.7 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-scarf-rest-premium.mp4 |
| `tabby-ocean-scarf-poop.mp4` | 치즈 태비 | 체크 목도리 | 똥 치우기 | 448.2 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-scarf-poop.mp4 |
| `tabby-ocean-sweatshirt.mp4` | 치즈 태비 | 포근 맨투맨 | 기본(대기) | 342.5 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-sweatshirt.mp4 |
| `tabby-ocean-sweatshirt-eat.mp4` | 치즈 태비 | 포근 맨투맨 | 사료 먹기 | 400.3 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-sweatshirt-eat.mp4 |
| `tabby-ocean-sweatshirt-eat-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 특식 먹기(프리미엄) | 359.3 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-sweatshirt-eat-premium.mp4 |
| `tabby-ocean-sweatshirt-pet.mp4` | 치즈 태비 | 포근 맨투맨 | 쓰다듬기 | 416.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-sweatshirt-pet.mp4 |
| `tabby-ocean-sweatshirt-play.mp4` | 치즈 태비 | 포근 맨투맨 | 놀아주기 | 589.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-sweatshirt-play.mp4 |
| `tabby-ocean-sweatshirt-play-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 프리미엄 놀아주기 | 641.9 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-sweatshirt-play-premium.mp4 |
| `tabby-ocean-sweatshirt-rest.mp4` | 치즈 태비 | 포근 맨투맨 | 쉬기(방석) | 387.8 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-sweatshirt-rest.mp4 |
| `tabby-ocean-sweatshirt-rest-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 프리미엄 쉬기(방석) | 305.8 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-sweatshirt-rest-premium.mp4 |
| `tabby-ocean-sweatshirt-poop.mp4` | 치즈 태비 | 포근 맨투맨 | 똥 치우기 | 362.5 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-sweatshirt-poop.mp4 |
| `tabby-ocean-raincoat.mp4` | 치즈 태비 | 노란 우비 | 기본(대기) | 334.3 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-raincoat.mp4 |
| `tabby-ocean-raincoat-eat.mp4` | 치즈 태비 | 노란 우비 | 사료 먹기 | 351.2 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-raincoat-eat.mp4 |
| `tabby-ocean-raincoat-eat-premium.mp4` | 치즈 태비 | 노란 우비 | 특식 먹기(프리미엄) | 379.9 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-raincoat-eat-premium.mp4 |
| `tabby-ocean-raincoat-pet.mp4` | 치즈 태비 | 노란 우비 | 쓰다듬기 | 405.9 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-raincoat-pet.mp4 |
| `tabby-ocean-raincoat-play.mp4` | 치즈 태비 | 노란 우비 | 놀아주기 | 556.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-raincoat-play.mp4 |
| `tabby-ocean-raincoat-play-premium.mp4` | 치즈 태비 | 노란 우비 | 프리미엄 놀아주기 | 572.2 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-raincoat-play-premium.mp4 |
| `tabby-ocean-raincoat-rest.mp4` | 치즈 태비 | 노란 우비 | 쉬기(방석) | 401.6 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-raincoat-rest.mp4 |
| `tabby-ocean-raincoat-rest-premium.mp4` | 치즈 태비 | 노란 우비 | 프리미엄 쉬기(방석) | 301.7 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-raincoat-rest-premium.mp4 |
| `tabby-ocean-raincoat-poop.mp4` | 치즈 태비 | 노란 우비 | 똥 치우기 | 416.4 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-raincoat-poop.mp4 |
| `tabby-ocean-rudolph.mp4` | 치즈 태비 | 루돌프 머리띠 | 기본(대기) | 342.7 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-rudolph.mp4 |
| `tabby-ocean-rudolph-eat.mp4` | 치즈 태비 | 루돌프 머리띠 | 사료 먹기 | 437.5 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-rudolph-eat.mp4 |
| `tabby-ocean-rudolph-eat-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 특식 먹기(프리미엄) | 390.7 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-rudolph-eat-premium.mp4 |
| `tabby-ocean-rudolph-pet.mp4` | 치즈 태비 | 루돌프 머리띠 | 쓰다듬기 | 432.7 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-rudolph-pet.mp4 |
| `tabby-ocean-rudolph-play.mp4` | 치즈 태비 | 루돌프 머리띠 | 놀아주기 | 558.6 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-rudolph-play.mp4 |
| `tabby-ocean-rudolph-play-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 프리미엄 놀아주기 | 732.6 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-rudolph-play-premium.mp4 |
| `tabby-ocean-rudolph-rest.mp4` | 치즈 태비 | 루돌프 머리띠 | 쉬기(방석) | 419.3 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-rudolph-rest.mp4 |
| `tabby-ocean-rudolph-rest-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 프리미엄 쉬기(방석) | 261.3 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-rudolph-rest-premium.mp4 |
| `tabby-ocean-rudolph-poop.mp4` | 치즈 태비 | 루돌프 머리띠 | 똥 치우기 | 444.0 | v36-ocean | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-rudolph-poop.mp4 |
| `tabby-ocean-royal.mp4` | 치즈 태비 | 로열(왕관·망토) | 기본(대기) | 340.0 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-royal.mp4 |
| `tabby-ocean-royal-eat.mp4` | 치즈 태비 | 로열(왕관·망토) | 사료 먹기 | 447.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-royal-eat.mp4 |
| `tabby-ocean-royal-eat-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 특식 먹기(프리미엄) | 452.0 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-royal-eat-premium.mp4 |
| `tabby-ocean-royal-pet.mp4` | 치즈 태비 | 로열(왕관·망토) | 쓰다듬기 | 414.8 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-royal-pet.mp4 |
| `tabby-ocean-royal-play.mp4` | 치즈 태비 | 로열(왕관·망토) | 놀아주기 | 574.8 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-royal-play.mp4 |
| `tabby-ocean-royal-play-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 프리미엄 놀아주기 | 686.7 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-royal-play-premium.mp4 |
| `tabby-ocean-royal-rest.mp4` | 치즈 태비 | 로열(왕관·망토) | 쉬기(방석) | 388.5 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-royal-rest.mp4 |
| `tabby-ocean-royal-rest-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 프리미엄 쉬기(방석) | 309.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-royal-rest-premium.mp4 |
| `tabby-ocean-royal-poop.mp4` | 치즈 태비 | 로열(왕관·망토) | 똥 치우기 | 434.9 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-ocean-royal-poop.mp4 |

### 왕국 — `kingdom` (108편)

| 파일 | 동물 | 의상 | 행동 | 용량(KB) | 배치 | jsDelivr URL |
|---|---|---|---|---:|---|---|
| `dog-kingdom-none.mp4` | 말티즈 | 민낯(기본) | 기본(대기) | 299.5 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-none.mp4 |
| `dog-kingdom-none-eat.mp4` | 말티즈 | 민낯(기본) | 사료 먹기 | 364.3 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-none-eat.mp4 |
| `dog-kingdom-none-eat-premium.mp4` | 말티즈 | 민낯(기본) | 특식 먹기(프리미엄) | 298.1 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-none-eat-premium.mp4 |
| `dog-kingdom-none-pet.mp4` | 말티즈 | 민낯(기본) | 쓰다듬기 | 363.5 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-none-pet.mp4 |
| `dog-kingdom-none-play.mp4` | 말티즈 | 민낯(기본) | 놀아주기 | 478.6 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-none-play.mp4 |
| `dog-kingdom-none-play-premium.mp4` | 말티즈 | 민낯(기본) | 프리미엄 놀아주기 | 487.8 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-none-play-premium.mp4 |
| `dog-kingdom-none-rest.mp4` | 말티즈 | 민낯(기본) | 쉬기(방석) | 344.0 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-none-rest.mp4 |
| `dog-kingdom-none-rest-premium.mp4` | 말티즈 | 민낯(기본) | 프리미엄 쉬기(방석) | 214.5 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-none-rest-premium.mp4 |
| `dog-kingdom-none-poop.mp4` | 말티즈 | 민낯(기본) | 똥 치우기 | 440.2 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-none-poop.mp4 |
| `dog-kingdom-scarf.mp4` | 말티즈 | 체크 목도리 | 기본(대기) | 337.1 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-scarf.mp4 |
| `dog-kingdom-scarf-eat.mp4` | 말티즈 | 체크 목도리 | 사료 먹기 | 390.1 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-scarf-eat.mp4 |
| `dog-kingdom-scarf-eat-premium.mp4` | 말티즈 | 체크 목도리 | 특식 먹기(프리미엄) | 338.6 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-scarf-eat-premium.mp4 |
| `dog-kingdom-scarf-pet.mp4` | 말티즈 | 체크 목도리 | 쓰다듬기 | 436.3 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-scarf-pet.mp4 |
| `dog-kingdom-scarf-play.mp4` | 말티즈 | 체크 목도리 | 놀아주기 | 475.8 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-scarf-play.mp4 |
| `dog-kingdom-scarf-play-premium.mp4` | 말티즈 | 체크 목도리 | 프리미엄 놀아주기 | 491.9 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-scarf-play-premium.mp4 |
| `dog-kingdom-scarf-rest.mp4` | 말티즈 | 체크 목도리 | 쉬기(방석) | 383.5 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-scarf-rest.mp4 |
| `dog-kingdom-scarf-rest-premium.mp4` | 말티즈 | 체크 목도리 | 프리미엄 쉬기(방석) | 309.1 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-scarf-rest-premium.mp4 |
| `dog-kingdom-scarf-poop.mp4` | 말티즈 | 체크 목도리 | 똥 치우기 | 455.8 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-scarf-poop.mp4 |
| `dog-kingdom-sweatshirt.mp4` | 말티즈 | 포근 맨투맨 | 기본(대기) | 335.1 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-sweatshirt.mp4 |
| `dog-kingdom-sweatshirt-eat.mp4` | 말티즈 | 포근 맨투맨 | 사료 먹기 | 351.5 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-sweatshirt-eat.mp4 |
| `dog-kingdom-sweatshirt-eat-premium.mp4` | 말티즈 | 포근 맨투맨 | 특식 먹기(프리미엄) | 310.1 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-sweatshirt-eat-premium.mp4 |
| `dog-kingdom-sweatshirt-pet.mp4` | 말티즈 | 포근 맨투맨 | 쓰다듬기 | 362.3 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-sweatshirt-pet.mp4 |
| `dog-kingdom-sweatshirt-play.mp4` | 말티즈 | 포근 맨투맨 | 놀아주기 | 505.7 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-sweatshirt-play.mp4 |
| `dog-kingdom-sweatshirt-play-premium.mp4` | 말티즈 | 포근 맨투맨 | 프리미엄 놀아주기 | 543.6 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-sweatshirt-play-premium.mp4 |
| `dog-kingdom-sweatshirt-rest.mp4` | 말티즈 | 포근 맨투맨 | 쉬기(방석) | 399.3 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-sweatshirt-rest.mp4 |
| `dog-kingdom-sweatshirt-rest-premium.mp4` | 말티즈 | 포근 맨투맨 | 프리미엄 쉬기(방석) | 285.0 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-sweatshirt-rest-premium.mp4 |
| `dog-kingdom-sweatshirt-poop.mp4` | 말티즈 | 포근 맨투맨 | 똥 치우기 | 449.8 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-sweatshirt-poop.mp4 |
| `dog-kingdom-raincoat.mp4` | 말티즈 | 노란 우비 | 기본(대기) | 317.2 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-raincoat.mp4 |
| `dog-kingdom-raincoat-eat.mp4` | 말티즈 | 노란 우비 | 사료 먹기 | 358.0 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-raincoat-eat.mp4 |
| `dog-kingdom-raincoat-eat-premium.mp4` | 말티즈 | 노란 우비 | 특식 먹기(프리미엄) | 307.8 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-raincoat-eat-premium.mp4 |
| `dog-kingdom-raincoat-pet.mp4` | 말티즈 | 노란 우비 | 쓰다듬기 | 385.2 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-raincoat-pet.mp4 |
| `dog-kingdom-raincoat-play.mp4` | 말티즈 | 노란 우비 | 놀아주기 | 439.6 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-raincoat-play.mp4 |
| `dog-kingdom-raincoat-play-premium.mp4` | 말티즈 | 노란 우비 | 프리미엄 놀아주기 | 506.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-raincoat-play-premium.mp4 |
| `dog-kingdom-raincoat-rest.mp4` | 말티즈 | 노란 우비 | 쉬기(방석) | 309.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-raincoat-rest.mp4 |
| `dog-kingdom-raincoat-rest-premium.mp4` | 말티즈 | 노란 우비 | 프리미엄 쉬기(방석) | 221.0 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-raincoat-rest-premium.mp4 |
| `dog-kingdom-raincoat-poop.mp4` | 말티즈 | 노란 우비 | 똥 치우기 | 391.8 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-raincoat-poop.mp4 |
| `dog-kingdom-rudolph.mp4` | 말티즈 | 루돌프 머리띠 | 기본(대기) | 329.2 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-rudolph.mp4 |
| `dog-kingdom-rudolph-eat.mp4` | 말티즈 | 루돌프 머리띠 | 사료 먹기 | 401.5 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-rudolph-eat.mp4 |
| `dog-kingdom-rudolph-eat-premium.mp4` | 말티즈 | 루돌프 머리띠 | 특식 먹기(프리미엄) | 409.0 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-rudolph-eat-premium.mp4 |
| `dog-kingdom-rudolph-pet.mp4` | 말티즈 | 루돌프 머리띠 | 쓰다듬기 | 421.3 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-rudolph-pet.mp4 |
| `dog-kingdom-rudolph-play.mp4` | 말티즈 | 루돌프 머리띠 | 놀아주기 | 540.0 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-rudolph-play.mp4 |
| `dog-kingdom-rudolph-play-premium.mp4` | 말티즈 | 루돌프 머리띠 | 프리미엄 놀아주기 | 479.5 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-rudolph-play-premium.mp4 |
| `dog-kingdom-rudolph-rest.mp4` | 말티즈 | 루돌프 머리띠 | 쉬기(방석) | 290.5 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-rudolph-rest.mp4 |
| `dog-kingdom-rudolph-rest-premium.mp4` | 말티즈 | 루돌프 머리띠 | 프리미엄 쉬기(방석) | 303.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-rudolph-rest-premium.mp4 |
| `dog-kingdom-rudolph-poop.mp4` | 말티즈 | 루돌프 머리띠 | 똥 치우기 | 449.3 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-rudolph-poop.mp4 |
| `dog-kingdom-royal.mp4` | 말티즈 | 로열(왕관·망토) | 기본(대기) | 342.0 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-royal.mp4 |
| `dog-kingdom-royal-eat.mp4` | 말티즈 | 로열(왕관·망토) | 사료 먹기 | 401.5 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-royal-eat.mp4 |
| `dog-kingdom-royal-eat-premium.mp4` | 말티즈 | 로열(왕관·망토) | 특식 먹기(프리미엄) | 351.0 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-royal-eat-premium.mp4 |
| `dog-kingdom-royal-pet.mp4` | 말티즈 | 로열(왕관·망토) | 쓰다듬기 | 421.5 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-royal-pet.mp4 |
| `dog-kingdom-royal-play.mp4` | 말티즈 | 로열(왕관·망토) | 놀아주기 | 570.2 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-royal-play.mp4 |
| `dog-kingdom-royal-play-premium.mp4` | 말티즈 | 로열(왕관·망토) | 프리미엄 놀아주기 | 584.6 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-royal-play-premium.mp4 |
| `dog-kingdom-royal-rest.mp4` | 말티즈 | 로열(왕관·망토) | 쉬기(방석) | 378.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-royal-rest.mp4 |
| `dog-kingdom-royal-rest-premium.mp4` | 말티즈 | 로열(왕관·망토) | 프리미엄 쉬기(방석) | 313.4 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-royal-rest-premium.mp4 |
| `dog-kingdom-royal-poop.mp4` | 말티즈 | 로열(왕관·망토) | 똥 치우기 | 447.9 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-kingdom-royal-poop.mp4 |
| `tabby-kingdom-none.mp4` | 치즈 태비 | 민낯(기본) | 기본(대기) | 351.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-none.mp4 |
| `tabby-kingdom-none-eat.mp4` | 치즈 태비 | 민낯(기본) | 사료 먹기 | 380.5 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-none-eat.mp4 |
| `tabby-kingdom-none-eat-premium.mp4` | 치즈 태비 | 민낯(기본) | 특식 먹기(프리미엄) | 358.8 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-none-eat-premium.mp4 |
| `tabby-kingdom-none-pet.mp4` | 치즈 태비 | 민낯(기본) | 쓰다듬기 | 515.6 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-none-pet.mp4 |
| `tabby-kingdom-none-play.mp4` | 치즈 태비 | 민낯(기본) | 놀아주기 | 580.6 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-none-play.mp4 |
| `tabby-kingdom-none-play-premium.mp4` | 치즈 태비 | 민낯(기본) | 프리미엄 놀아주기 | 622.5 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-none-play-premium.mp4 |
| `tabby-kingdom-none-rest.mp4` | 치즈 태비 | 민낯(기본) | 쉬기(방석) | 367.8 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-none-rest.mp4 |
| `tabby-kingdom-none-rest-premium.mp4` | 치즈 태비 | 민낯(기본) | 프리미엄 쉬기(방석) | 258.0 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-none-rest-premium.mp4 |
| `tabby-kingdom-none-poop.mp4` | 치즈 태비 | 민낯(기본) | 똥 치우기 | 446.3 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-none-poop.mp4 |
| `tabby-kingdom-scarf.mp4` | 치즈 태비 | 체크 목도리 | 기본(대기) | 368.9 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-scarf.mp4 |
| `tabby-kingdom-scarf-eat.mp4` | 치즈 태비 | 체크 목도리 | 사료 먹기 | 422.7 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-scarf-eat.mp4 |
| `tabby-kingdom-scarf-eat-premium.mp4` | 치즈 태비 | 체크 목도리 | 특식 먹기(프리미엄) | 393.2 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-scarf-eat-premium.mp4 |
| `tabby-kingdom-scarf-pet.mp4` | 치즈 태비 | 체크 목도리 | 쓰다듬기 | 533.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-scarf-pet.mp4 |
| `tabby-kingdom-scarf-play.mp4` | 치즈 태비 | 체크 목도리 | 놀아주기 | 569.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-scarf-play.mp4 |
| `tabby-kingdom-scarf-play-premium.mp4` | 치즈 태비 | 체크 목도리 | 프리미엄 놀아주기 | 508.8 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-scarf-play-premium.mp4 |
| `tabby-kingdom-scarf-rest.mp4` | 치즈 태비 | 체크 목도리 | 쉬기(방석) | 389.8 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-scarf-rest.mp4 |
| `tabby-kingdom-scarf-rest-premium.mp4` | 치즈 태비 | 체크 목도리 | 프리미엄 쉬기(방석) | 300.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-scarf-rest-premium.mp4 |
| `tabby-kingdom-scarf-poop.mp4` | 치즈 태비 | 체크 목도리 | 똥 치우기 | 386.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-scarf-poop.mp4 |
| `tabby-kingdom-sweatshirt.mp4` | 치즈 태비 | 포근 맨투맨 | 기본(대기) | 380.7 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-sweatshirt.mp4 |
| `tabby-kingdom-sweatshirt-eat.mp4` | 치즈 태비 | 포근 맨투맨 | 사료 먹기 | 431.3 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-sweatshirt-eat.mp4 |
| `tabby-kingdom-sweatshirt-eat-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 특식 먹기(프리미엄) | 376.7 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-sweatshirt-eat-premium.mp4 |
| `tabby-kingdom-sweatshirt-pet.mp4` | 치즈 태비 | 포근 맨투맨 | 쓰다듬기 | 532.1 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-sweatshirt-pet.mp4 |
| `tabby-kingdom-sweatshirt-play.mp4` | 치즈 태비 | 포근 맨투맨 | 놀아주기 | 537.7 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-sweatshirt-play.mp4 |
| `tabby-kingdom-sweatshirt-play-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 프리미엄 놀아주기 | 581.8 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-sweatshirt-play-premium.mp4 |
| `tabby-kingdom-sweatshirt-rest.mp4` | 치즈 태비 | 포근 맨투맨 | 쉬기(방석) | 419.1 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-sweatshirt-rest.mp4 |
| `tabby-kingdom-sweatshirt-rest-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 프리미엄 쉬기(방석) | 275.8 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-sweatshirt-rest-premium.mp4 |
| `tabby-kingdom-sweatshirt-poop.mp4` | 치즈 태비 | 포근 맨투맨 | 똥 치우기 | 379.9 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-sweatshirt-poop.mp4 |
| `tabby-kingdom-raincoat.mp4` | 치즈 태비 | 노란 우비 | 기본(대기) | 381.6 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-raincoat.mp4 |
| `tabby-kingdom-raincoat-eat.mp4` | 치즈 태비 | 노란 우비 | 사료 먹기 | 344.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-raincoat-eat.mp4 |
| `tabby-kingdom-raincoat-eat-premium.mp4` | 치즈 태비 | 노란 우비 | 특식 먹기(프리미엄) | 375.2 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-raincoat-eat-premium.mp4 |
| `tabby-kingdom-raincoat-pet.mp4` | 치즈 태비 | 노란 우비 | 쓰다듬기 | 483.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-raincoat-pet.mp4 |
| `tabby-kingdom-raincoat-play.mp4` | 치즈 태비 | 노란 우비 | 놀아주기 | 569.3 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-raincoat-play.mp4 |
| `tabby-kingdom-raincoat-play-premium.mp4` | 치즈 태비 | 노란 우비 | 프리미엄 놀아주기 | 528.2 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-raincoat-play-premium.mp4 |
| `tabby-kingdom-raincoat-rest.mp4` | 치즈 태비 | 노란 우비 | 쉬기(방석) | 377.2 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-raincoat-rest.mp4 |
| `tabby-kingdom-raincoat-rest-premium.mp4` | 치즈 태비 | 노란 우비 | 프리미엄 쉬기(방석) | 288.6 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-raincoat-rest-premium.mp4 |
| `tabby-kingdom-raincoat-poop.mp4` | 치즈 태비 | 노란 우비 | 똥 치우기 | 384.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-raincoat-poop.mp4 |
| `tabby-kingdom-rudolph.mp4` | 치즈 태비 | 루돌프 머리띠 | 기본(대기) | 374.6 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-rudolph.mp4 |
| `tabby-kingdom-rudolph-eat.mp4` | 치즈 태비 | 루돌프 머리띠 | 사료 먹기 | 411.8 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-rudolph-eat.mp4 |
| `tabby-kingdom-rudolph-eat-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 특식 먹기(프리미엄) | 381.1 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-rudolph-eat-premium.mp4 |
| `tabby-kingdom-rudolph-pet.mp4` | 치즈 태비 | 루돌프 머리띠 | 쓰다듬기 | 479.2 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-rudolph-pet.mp4 |
| `tabby-kingdom-rudolph-play.mp4` | 치즈 태비 | 루돌프 머리띠 | 놀아주기 | 654.2 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-rudolph-play.mp4 |
| `tabby-kingdom-rudolph-play-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 프리미엄 놀아주기 | 587.4 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-rudolph-play-premium.mp4 |
| `tabby-kingdom-rudolph-rest.mp4` | 치즈 태비 | 루돌프 머리띠 | 쉬기(방석) | 354.7 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-rudolph-rest.mp4 |
| `tabby-kingdom-rudolph-rest-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 프리미엄 쉬기(방석) | 264.2 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-rudolph-rest-premium.mp4 |
| `tabby-kingdom-rudolph-poop.mp4` | 치즈 태비 | 루돌프 머리띠 | 똥 치우기 | 399.6 | v38-kingdom | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-rudolph-poop.mp4 |
| `tabby-kingdom-royal.mp4` | 치즈 태비 | 로열(왕관·망토) | 기본(대기) | 391.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-royal.mp4 |
| `tabby-kingdom-royal-eat.mp4` | 치즈 태비 | 로열(왕관·망토) | 사료 먹기 | 440.6 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-royal-eat.mp4 |
| `tabby-kingdom-royal-eat-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 특식 먹기(프리미엄) | 384.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-royal-eat-premium.mp4 |
| `tabby-kingdom-royal-pet.mp4` | 치즈 태비 | 로열(왕관·망토) | 쓰다듬기 | 533.4 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-royal-pet.mp4 |
| `tabby-kingdom-royal-play.mp4` | 치즈 태비 | 로열(왕관·망토) | 놀아주기 | 604.6 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-royal-play.mp4 |
| `tabby-kingdom-royal-play-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 프리미엄 놀아주기 | 627.6 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-royal-play-premium.mp4 |
| `tabby-kingdom-royal-rest.mp4` | 치즈 태비 | 로열(왕관·망토) | 쉬기(방석) | 373.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-royal-rest.mp4 |
| `tabby-kingdom-royal-rest-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 프리미엄 쉬기(방석) | 291.9 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-royal-rest-premium.mp4 |
| `tabby-kingdom-royal-poop.mp4` | 치즈 태비 | 로열(왕관·망토) | 똥 치우기 | 392.6 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-kingdom-royal-poop.mp4 |

### 벚꽃공원 — `cherry` (107편)

| 파일 | 동물 | 의상 | 행동 | 용량(KB) | 배치 | jsDelivr URL |
|---|---|---|---|---:|---|---|
| `dog-cherry-none-eat.mp4` | 말티즈 | 민낯(기본) | 사료 먹기 | 397.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-none-eat.mp4 |
| `dog-cherry-none-eat-premium.mp4` | 말티즈 | 민낯(기본) | 특식 먹기(프리미엄) | 488.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-none-eat-premium.mp4 |
| `dog-cherry-none-pet.mp4` | 말티즈 | 민낯(기본) | 쓰다듬기 | 442.4 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-none-pet.mp4 |
| `dog-cherry-none-play.mp4` | 말티즈 | 민낯(기본) | 놀아주기 | 485.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-none-play.mp4 |
| `dog-cherry-none-play-premium.mp4` | 말티즈 | 민낯(기본) | 프리미엄 놀아주기 | 712.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-none-play-premium.mp4 |
| `dog-cherry-none-rest.mp4` | 말티즈 | 민낯(기본) | 쉬기(방석) | 414.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-none-rest.mp4 |
| `dog-cherry-none-rest-premium.mp4` | 말티즈 | 민낯(기본) | 프리미엄 쉬기(방석) | 662.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-none-rest-premium.mp4 |
| `dog-cherry-none-poop.mp4` | 말티즈 | 민낯(기본) | 똥 치우기 | 453.6 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-none-poop.mp4 |
| `dog-cherry-scarf.mp4` | 말티즈 | 체크 목도리 | 기본(대기) | 428.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-scarf.mp4 |
| `dog-cherry-scarf-eat.mp4` | 말티즈 | 체크 목도리 | 사료 먹기 | 583.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-scarf-eat.mp4 |
| `dog-cherry-scarf-eat-premium.mp4` | 말티즈 | 체크 목도리 | 특식 먹기(프리미엄) | 323.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-scarf-eat-premium.mp4 |
| `dog-cherry-scarf-pet.mp4` | 말티즈 | 체크 목도리 | 쓰다듬기 | 605.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-scarf-pet.mp4 |
| `dog-cherry-scarf-play.mp4` | 말티즈 | 체크 목도리 | 놀아주기 | 749.4 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-scarf-play.mp4 |
| `dog-cherry-scarf-play-premium.mp4` | 말티즈 | 체크 목도리 | 프리미엄 놀아주기 | 818.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-scarf-play-premium.mp4 |
| `dog-cherry-scarf-rest.mp4` | 말티즈 | 체크 목도리 | 쉬기(방석) | 523.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-scarf-rest.mp4 |
| `dog-cherry-scarf-rest-premium.mp4` | 말티즈 | 체크 목도리 | 프리미엄 쉬기(방석) | 380.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-scarf-rest-premium.mp4 |
| `dog-cherry-scarf-poop.mp4` | 말티즈 | 체크 목도리 | 똥 치우기 | 538.7 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-scarf-poop.mp4 |
| `dog-cherry-sweatshirt.mp4` | 말티즈 | 포근 맨투맨 | 기본(대기) | 346.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-sweatshirt.mp4 |
| `dog-cherry-sweatshirt-eat.mp4` | 말티즈 | 포근 맨투맨 | 사료 먹기 | 447.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-sweatshirt-eat.mp4 |
| `dog-cherry-sweatshirt-eat-premium.mp4` | 말티즈 | 포근 맨투맨 | 특식 먹기(프리미엄) | 393.4 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-sweatshirt-eat-premium.mp4 |
| `dog-cherry-sweatshirt-pet.mp4` | 말티즈 | 포근 맨투맨 | 쓰다듬기 | 553.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-sweatshirt-pet.mp4 |
| `dog-cherry-sweatshirt-play.mp4` | 말티즈 | 포근 맨투맨 | 놀아주기 | 736.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-sweatshirt-play.mp4 |
| `dog-cherry-sweatshirt-play-premium.mp4` | 말티즈 | 포근 맨투맨 | 프리미엄 놀아주기 | 784.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-sweatshirt-play-premium.mp4 |
| `dog-cherry-sweatshirt-rest.mp4` | 말티즈 | 포근 맨투맨 | 쉬기(방석) | 508.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-sweatshirt-rest.mp4 |
| `dog-cherry-sweatshirt-rest-premium.mp4` | 말티즈 | 포근 맨투맨 | 프리미엄 쉬기(방석) | 328.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-sweatshirt-rest-premium.mp4 |
| `dog-cherry-sweatshirt-poop.mp4` | 말티즈 | 포근 맨투맨 | 똥 치우기 | 485.5 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-sweatshirt-poop.mp4 |
| `dog-cherry-raincoat.mp4` | 말티즈 | 노란 우비 | 기본(대기) | 606.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-raincoat.mp4 |
| `dog-cherry-raincoat-eat.mp4` | 말티즈 | 노란 우비 | 사료 먹기 | 475.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-raincoat-eat.mp4 |
| `dog-cherry-raincoat-eat-premium.mp4` | 말티즈 | 노란 우비 | 특식 먹기(프리미엄) | 338.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-raincoat-eat-premium.mp4 |
| `dog-cherry-raincoat-pet.mp4` | 말티즈 | 노란 우비 | 쓰다듬기 | 599.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-raincoat-pet.mp4 |
| `dog-cherry-raincoat-play.mp4` | 말티즈 | 노란 우비 | 놀아주기 | 652.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-raincoat-play.mp4 |
| `dog-cherry-raincoat-play-premium.mp4` | 말티즈 | 노란 우비 | 프리미엄 놀아주기 | 542.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-raincoat-play-premium.mp4 |
| `dog-cherry-raincoat-rest.mp4` | 말티즈 | 노란 우비 | 쉬기(방석) | 525.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-raincoat-rest.mp4 |
| `dog-cherry-raincoat-rest-premium.mp4` | 말티즈 | 노란 우비 | 프리미엄 쉬기(방석) | 351.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-raincoat-rest-premium.mp4 |
| `dog-cherry-raincoat-poop.mp4` | 말티즈 | 노란 우비 | 똥 치우기 | 495.0 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-raincoat-poop.mp4 |
| `dog-cherry-rudolph.mp4` | 말티즈 | 루돌프 머리띠 | 기본(대기) | 639.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-rudolph.mp4 |
| `dog-cherry-rudolph-eat.mp4` | 말티즈 | 루돌프 머리띠 | 사료 먹기 | 426.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-rudolph-eat.mp4 |
| `dog-cherry-rudolph-eat-premium.mp4` | 말티즈 | 루돌프 머리띠 | 특식 먹기(프리미엄) | 414.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-rudolph-eat-premium.mp4 |
| `dog-cherry-rudolph-pet.mp4` | 말티즈 | 루돌프 머리띠 | 쓰다듬기 | 530.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-rudolph-pet.mp4 |
| `dog-cherry-rudolph-play.mp4` | 말티즈 | 루돌프 머리띠 | 놀아주기 | 676.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-rudolph-play.mp4 |
| `dog-cherry-rudolph-play-premium.mp4` | 말티즈 | 루돌프 머리띠 | 프리미엄 놀아주기 | 643.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-rudolph-play-premium.mp4 |
| `dog-cherry-rudolph-rest.mp4` | 말티즈 | 루돌프 머리띠 | 쉬기(방석) | 541.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-rudolph-rest.mp4 |
| `dog-cherry-rudolph-rest-premium.mp4` | 말티즈 | 루돌프 머리띠 | 프리미엄 쉬기(방석) | 345.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-rudolph-rest-premium.mp4 |
| `dog-cherry-rudolph-poop.mp4` | 말티즈 | 루돌프 머리띠 | 똥 치우기 | 491.4 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-rudolph-poop.mp4 |
| `dog-cherry-royal.mp4` | 말티즈 | 로열(왕관·망토) | 기본(대기) | 604.6 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-royal.mp4 |
| `dog-cherry-royal-eat.mp4` | 말티즈 | 로열(왕관·망토) | 사료 먹기 | 654.9 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-royal-eat.mp4 |
| `dog-cherry-royal-eat-premium.mp4` | 말티즈 | 로열(왕관·망토) | 특식 먹기(프리미엄) | 411.7 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-royal-eat-premium.mp4 |
| `dog-cherry-royal-pet.mp4` | 말티즈 | 로열(왕관·망토) | 쓰다듬기 | 542.9 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-royal-pet.mp4 |
| `dog-cherry-royal-play.mp4` | 말티즈 | 로열(왕관·망토) | 놀아주기 | 787.4 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-royal-play.mp4 |
| `dog-cherry-royal-play-premium.mp4` | 말티즈 | 로열(왕관·망토) | 프리미엄 놀아주기 | 707.4 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-royal-play-premium.mp4 |
| `dog-cherry-royal-rest.mp4` | 말티즈 | 로열(왕관·망토) | 쉬기(방석) | 509.4 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-royal-rest.mp4 |
| `dog-cherry-royal-rest-premium.mp4` | 말티즈 | 로열(왕관·망토) | 프리미엄 쉬기(방석) | 334.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-royal-rest-premium.mp4 |
| `dog-cherry-royal-poop.mp4` | 말티즈 | 로열(왕관·망토) | 똥 치우기 | 502.8 | v41-poop-scoop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cherry-royal-poop.mp4 |
| `tabby-cherry-none.mp4` | 치즈 태비 | 민낯(기본) | 기본(대기) | 315.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-none.mp4 |
| `tabby-cherry-none-eat.mp4` | 치즈 태비 | 민낯(기본) | 사료 먹기 | 581.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-none-eat.mp4 |
| `tabby-cherry-none-eat-premium.mp4` | 치즈 태비 | 민낯(기본) | 특식 먹기(프리미엄) | 549.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-none-eat-premium.mp4 |
| `tabby-cherry-none-pet.mp4` | 치즈 태비 | 민낯(기본) | 쓰다듬기 | 468.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-none-pet.mp4 |
| `tabby-cherry-none-play.mp4` | 치즈 태비 | 민낯(기본) | 놀아주기 | 625.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-none-play.mp4 |
| `tabby-cherry-none-play-premium.mp4` | 치즈 태비 | 민낯(기본) | 프리미엄 놀아주기 | 782.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-none-play-premium.mp4 |
| `tabby-cherry-none-rest.mp4` | 치즈 태비 | 민낯(기본) | 쉬기(방석) | 600.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-none-rest.mp4 |
| `tabby-cherry-none-rest-premium.mp4` | 치즈 태비 | 민낯(기본) | 프리미엄 쉬기(방석) | 700.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-none-rest-premium.mp4 |
| `tabby-cherry-none-poop.mp4` | 치즈 태비 | 민낯(기본) | 똥 치우기 | 539.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-none-poop.mp4 |
| `tabby-cherry-scarf.mp4` | 치즈 태비 | 체크 목도리 | 기본(대기) | 447.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-scarf.mp4 |
| `tabby-cherry-scarf-eat.mp4` | 치즈 태비 | 체크 목도리 | 사료 먹기 | 451.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-scarf-eat.mp4 |
| `tabby-cherry-scarf-eat-premium.mp4` | 치즈 태비 | 체크 목도리 | 특식 먹기(프리미엄) | 477.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-scarf-eat-premium.mp4 |
| `tabby-cherry-scarf-pet.mp4` | 치즈 태비 | 체크 목도리 | 쓰다듬기 | 501.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-scarf-pet.mp4 |
| `tabby-cherry-scarf-play.mp4` | 치즈 태비 | 체크 목도리 | 놀아주기 | 735.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-scarf-play.mp4 |
| `tabby-cherry-scarf-play-premium.mp4` | 치즈 태비 | 체크 목도리 | 프리미엄 놀아주기 | 730.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-scarf-play-premium.mp4 |
| `tabby-cherry-scarf-rest.mp4` | 치즈 태비 | 체크 목도리 | 쉬기(방석) | 704.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-scarf-rest.mp4 |
| `tabby-cherry-scarf-rest-premium.mp4` | 치즈 태비 | 체크 목도리 | 프리미엄 쉬기(방석) | 417.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-scarf-rest-premium.mp4 |
| `tabby-cherry-scarf-poop.mp4` | 치즈 태비 | 체크 목도리 | 똥 치우기 | 791.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-scarf-poop.mp4 |
| `tabby-cherry-sweatshirt.mp4` | 치즈 태비 | 포근 맨투맨 | 기본(대기) | 412.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-sweatshirt.mp4 |
| `tabby-cherry-sweatshirt-eat.mp4` | 치즈 태비 | 포근 맨투맨 | 사료 먹기 | 414.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-sweatshirt-eat.mp4 |
| `tabby-cherry-sweatshirt-eat-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 특식 먹기(프리미엄) | 389.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-sweatshirt-eat-premium.mp4 |
| `tabby-cherry-sweatshirt-pet.mp4` | 치즈 태비 | 포근 맨투맨 | 쓰다듬기 | 432.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-sweatshirt-pet.mp4 |
| `tabby-cherry-sweatshirt-play.mp4` | 치즈 태비 | 포근 맨투맨 | 놀아주기 | 634.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-sweatshirt-play.mp4 |
| `tabby-cherry-sweatshirt-play-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 프리미엄 놀아주기 | 636.4 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-sweatshirt-play-premium.mp4 |
| `tabby-cherry-sweatshirt-rest.mp4` | 치즈 태비 | 포근 맨투맨 | 쉬기(방석) | 578.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-sweatshirt-rest.mp4 |
| `tabby-cherry-sweatshirt-rest-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 프리미엄 쉬기(방석) | 360.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-sweatshirt-rest-premium.mp4 |
| `tabby-cherry-sweatshirt-poop.mp4` | 치즈 태비 | 포근 맨투맨 | 똥 치우기 | 607.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-sweatshirt-poop.mp4 |
| `tabby-cherry-raincoat.mp4` | 치즈 태비 | 노란 우비 | 기본(대기) | 587.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-raincoat.mp4 |
| `tabby-cherry-raincoat-eat.mp4` | 치즈 태비 | 노란 우비 | 사료 먹기 | 556.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-raincoat-eat.mp4 |
| `tabby-cherry-raincoat-eat-premium.mp4` | 치즈 태비 | 노란 우비 | 특식 먹기(프리미엄) | 322.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-raincoat-eat-premium.mp4 |
| `tabby-cherry-raincoat-pet.mp4` | 치즈 태비 | 노란 우비 | 쓰다듬기 | 485.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-raincoat-pet.mp4 |
| `tabby-cherry-raincoat-play.mp4` | 치즈 태비 | 노란 우비 | 놀아주기 | 730.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-raincoat-play.mp4 |
| `tabby-cherry-raincoat-play-premium.mp4` | 치즈 태비 | 노란 우비 | 프리미엄 놀아주기 | 533.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-raincoat-play-premium.mp4 |
| `tabby-cherry-raincoat-rest.mp4` | 치즈 태비 | 노란 우비 | 쉬기(방석) | 551.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-raincoat-rest.mp4 |
| `tabby-cherry-raincoat-rest-premium.mp4` | 치즈 태비 | 노란 우비 | 프리미엄 쉬기(방석) | 334.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-raincoat-rest-premium.mp4 |
| `tabby-cherry-raincoat-poop.mp4` | 치즈 태비 | 노란 우비 | 똥 치우기 | 500.4 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-raincoat-poop.mp4 |
| `tabby-cherry-rudolph.mp4` | 치즈 태비 | 루돌프 머리띠 | 기본(대기) | 521.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-rudolph.mp4 |
| `tabby-cherry-rudolph-eat.mp4` | 치즈 태비 | 루돌프 머리띠 | 사료 먹기 | 570.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-rudolph-eat.mp4 |
| `tabby-cherry-rudolph-eat-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 특식 먹기(프리미엄) | 329.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-rudolph-eat-premium.mp4 |
| `tabby-cherry-rudolph-pet.mp4` | 치즈 태비 | 루돌프 머리띠 | 쓰다듬기 | 501.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-rudolph-pet.mp4 |
| `tabby-cherry-rudolph-play.mp4` | 치즈 태비 | 루돌프 머리띠 | 놀아주기 | 696.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-rudolph-play.mp4 |
| `tabby-cherry-rudolph-play-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 프리미엄 놀아주기 | 564.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-rudolph-play-premium.mp4 |
| `tabby-cherry-rudolph-rest.mp4` | 치즈 태비 | 루돌프 머리띠 | 쉬기(방석) | 578.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-rudolph-rest.mp4 |
| `tabby-cherry-rudolph-rest-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 프리미엄 쉬기(방석) | 289.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-rudolph-rest-premium.mp4 |
| `tabby-cherry-rudolph-poop.mp4` | 치즈 태비 | 루돌프 머리띠 | 똥 치우기 | 470.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-rudolph-poop.mp4 |
| `tabby-cherry-royal.mp4` | 치즈 태비 | 로열(왕관·망토) | 기본(대기) | 580.6 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-royal.mp4 |
| `tabby-cherry-royal-eat.mp4` | 치즈 태비 | 로열(왕관·망토) | 사료 먹기 | 529.7 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-royal-eat.mp4 |
| `tabby-cherry-royal-eat-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 특식 먹기(프리미엄) | 355.2 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-royal-eat-premium.mp4 |
| `tabby-cherry-royal-pet.mp4` | 치즈 태비 | 로열(왕관·망토) | 쓰다듬기 | 543.8 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-royal-pet.mp4 |
| `tabby-cherry-royal-play.mp4` | 치즈 태비 | 로열(왕관·망토) | 놀아주기 | 817.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-royal-play.mp4 |
| `tabby-cherry-royal-play-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 프리미엄 놀아주기 | 480.5 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-royal-play-premium.mp4 |
| `tabby-cherry-royal-rest.mp4` | 치즈 태비 | 로열(왕관·망토) | 쉬기(방석) | 575.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-royal-rest.mp4 |
| `tabby-cherry-royal-rest-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 프리미엄 쉬기(방석) | 324.8 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-royal-rest-premium.mp4 |
| `tabby-cherry-royal-poop.mp4` | 치즈 태비 | 로열(왕관·망토) | 똥 치우기 | 470.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-cherry-royal-poop.mp4 |

### 거실 — `living` (121편)

| 파일 | 동물 | 의상 | 행동 | 용량(KB) | 배치 | jsDelivr URL |
|---|---|---|---|---:|---|---|
| `dog-living-idle.mp4` | 말티즈 | 민낯(기본) | 기본(대기) | 202.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-idle.mp4 |
| `dog-living-eat.mp4` | 말티즈 | 민낯(기본) | 사료 먹기 | 341.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-eat.mp4 |
| `dog-living-eat-premium.mp4` | 말티즈 | 민낯(기본) | 특식 먹기(프리미엄) | 187.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-eat-premium.mp4 |
| `dog-living-pet.mp4` | 말티즈 | 민낯(기본) | 쓰다듬기 | 268.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-pet.mp4 |
| `dog-living-play.mp4` | 말티즈 | 민낯(기본) | 놀아주기 | 274.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-play.mp4 |
| `dog-living-play-premium.mp4` | 말티즈 | 민낯(기본) | 프리미엄 놀아주기 | 301.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-play-premium.mp4 |
| `dog-living-rest.mp4` | 말티즈 | 민낯(기본) | 쉬기(방석) | 196.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-rest.mp4 |
| `dog-living-rest-premium.mp4` | 말티즈 | 민낯(기본) | 프리미엄 쉬기(방석) | 139.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-rest-premium.mp4 |
| `dog-living-none-poop.mp4` | 말티즈 | 민낯(기본) | 똥 치우기 | 378.7 | v37-bath-poop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-none-poop.mp4 |
| `dog-living-poop.mp4` | 말티즈 | 민낯(기본) | 똥 치우기 | 298.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-poop.mp4 |
| `dog-living-shower.mp4` | 말티즈 | 민낯(기본) | 샤워 | 330.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-shower.mp4 |
| `dog-living-outfit-scarf.mp4` | 말티즈 | 체크 목도리 | 기본(대기) | 333.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-outfit-scarf.mp4 |
| `dog-living-scarf-eat.mp4` | 말티즈 | 체크 목도리 | 사료 먹기 | 474.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-scarf-eat.mp4 |
| `dog-living-scarf-eat-premium.mp4` | 말티즈 | 체크 목도리 | 특식 먹기(프리미엄) | 329.4 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-scarf-eat-premium.mp4 |
| `dog-living-scarf-pet.mp4` | 말티즈 | 체크 목도리 | 쓰다듬기 | 373.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-scarf-pet.mp4 |
| `dog-living-scarf-play.mp4` | 말티즈 | 체크 목도리 | 놀아주기 | 453.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-scarf-play.mp4 |
| `dog-living-scarf-play-premium.mp4` | 말티즈 | 체크 목도리 | 프리미엄 놀아주기 | 533.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-scarf-play-premium.mp4 |
| `dog-living-scarf-rest.mp4` | 말티즈 | 체크 목도리 | 쉬기(방석) | 235.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-scarf-rest.mp4 |
| `dog-living-scarf-rest-premium.mp4` | 말티즈 | 체크 목도리 | 프리미엄 쉬기(방석) | 187.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-scarf-rest-premium.mp4 |
| `dog-living-scarf-poop.mp4` | 말티즈 | 체크 목도리 | 똥 치우기 | 319.2 | v37-bath-poop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-scarf-poop.mp4 |
| `dog-living-sweatshirt-eat.mp4` | 말티즈 | 포근 맨투맨 | 사료 먹기 | 399.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-sweatshirt-eat.mp4 |
| `dog-living-sweatshirt-eat-premium.mp4` | 말티즈 | 포근 맨투맨 | 특식 먹기(프리미엄) | 267.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-sweatshirt-eat-premium.mp4 |
| `dog-living-sweatshirt-pet.mp4` | 말티즈 | 포근 맨투맨 | 쓰다듬기 | 283.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-sweatshirt-pet.mp4 |
| `dog-living-sweatshirt-play.mp4` | 말티즈 | 포근 맨투맨 | 놀아주기 | 471.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-sweatshirt-play.mp4 |
| `dog-living-sweatshirt-play-premium.mp4` | 말티즈 | 포근 맨투맨 | 프리미엄 놀아주기 | 483.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-sweatshirt-play-premium.mp4 |
| `dog-living-sweatshirt-rest.mp4` | 말티즈 | 포근 맨투맨 | 쉬기(방석) | 137.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-sweatshirt-rest.mp4 |
| `dog-living-sweatshirt-rest-premium.mp4` | 말티즈 | 포근 맨투맨 | 프리미엄 쉬기(방석) | 147.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-sweatshirt-rest-premium.mp4 |
| `dog-living-sweatshirt-poop.mp4` | 말티즈 | 포근 맨투맨 | 똥 치우기 | 356.3 | v37-bath-poop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-sweatshirt-poop.mp4 |
| `dog-living-outfit-raincoat.mp4` | 말티즈 | 노란 우비 | 기본(대기) | 348.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-outfit-raincoat.mp4 |
| `dog-living-raincoat.mp4` | 말티즈 | 노란 우비 | 기본(대기) | 348.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-raincoat.mp4 |
| `dog-living-raincoat-eat.mp4` | 말티즈 | 노란 우비 | 사료 먹기 | 338.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-raincoat-eat.mp4 |
| `dog-living-raincoat-eat-premium.mp4` | 말티즈 | 노란 우비 | 특식 먹기(프리미엄) | 221.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-raincoat-eat-premium.mp4 |
| `dog-living-raincoat-pet.mp4` | 말티즈 | 노란 우비 | 쓰다듬기 | 316.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-raincoat-pet.mp4 |
| `dog-living-raincoat-play.mp4` | 말티즈 | 노란 우비 | 놀아주기 | 435.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-raincoat-play.mp4 |
| `dog-living-raincoat-play-premium.mp4` | 말티즈 | 노란 우비 | 프리미엄 놀아주기 | 456.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-raincoat-play-premium.mp4 |
| `dog-living-raincoat-rest.mp4` | 말티즈 | 노란 우비 | 쉬기(방석) | 214.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-raincoat-rest.mp4 |
| `dog-living-raincoat-rest-premium.mp4` | 말티즈 | 노란 우비 | 프리미엄 쉬기(방석) | 230.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-raincoat-rest-premium.mp4 |
| `dog-living-raincoat-poop.mp4` | 말티즈 | 노란 우비 | 똥 치우기 | 314.6 | v37-bath-poop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-raincoat-poop.mp4 |
| `dog-living-rudolph.mp4` | 말티즈 | 루돌프 머리띠 | 기본(대기) | 260.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-rudolph.mp4 |
| `dog-living-rudolph-eat.mp4` | 말티즈 | 루돌프 머리띠 | 사료 먹기 | 367.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-rudolph-eat.mp4 |
| `dog-living-rudolph-eat-premium.mp4` | 말티즈 | 루돌프 머리띠 | 특식 먹기(프리미엄) | 242.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-rudolph-eat-premium.mp4 |
| `dog-living-rudolph-pet.mp4` | 말티즈 | 루돌프 머리띠 | 쓰다듬기 | 418.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-rudolph-pet.mp4 |
| `dog-living-rudolph-play.mp4` | 말티즈 | 루돌프 머리띠 | 놀아주기 | 462.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-rudolph-play.mp4 |
| `dog-living-rudolph-play-premium.mp4` | 말티즈 | 루돌프 머리띠 | 프리미엄 놀아주기 | 445.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-rudolph-play-premium.mp4 |
| `dog-living-rudolph-rest.mp4` | 말티즈 | 루돌프 머리띠 | 쉬기(방석) | 249.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-rudolph-rest.mp4 |
| `dog-living-rudolph-rest-premium.mp4` | 말티즈 | 루돌프 머리띠 | 프리미엄 쉬기(방석) | 239.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-rudolph-rest-premium.mp4 |
| `dog-living-rudolph-poop.mp4` | 말티즈 | 루돌프 머리띠 | 똥 치우기 | 259.5 | v37-bath-poop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-rudolph-poop.mp4 |
| `dog-living-outfit-royal.mp4` | 말티즈 | 로열(왕관·망토) | 기본(대기) | 369.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-outfit-royal.mp4 |
| `dog-living-royal.mp4` | 말티즈 | 로열(왕관·망토) | 기본(대기) | 244.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-royal.mp4 |
| `dog-living-royal-eat.mp4` | 말티즈 | 로열(왕관·망토) | 사료 먹기 | 388.5 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-royal-eat.mp4 |
| `dog-living-royal-eat-premium.mp4` | 말티즈 | 로열(왕관·망토) | 특식 먹기(프리미엄) | 240.7 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-royal-eat-premium.mp4 |
| `dog-living-royal-pet.mp4` | 말티즈 | 로열(왕관·망토) | 쓰다듬기 | 399.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-royal-pet.mp4 |
| `dog-living-royal-play.mp4` | 말티즈 | 로열(왕관·망토) | 놀아주기 | 446.7 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-royal-play.mp4 |
| `dog-living-royal-play-premium.mp4` | 말티즈 | 로열(왕관·망토) | 프리미엄 놀아주기 | 458.7 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-royal-play-premium.mp4 |
| `dog-living-royal-rest.mp4` | 말티즈 | 로열(왕관·망토) | 쉬기(방석) | 339.4 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-royal-rest.mp4 |
| `dog-living-royal-rest-premium.mp4` | 말티즈 | 로열(왕관·망토) | 프리미엄 쉬기(방석) | 372.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-royal-rest-premium.mp4 |
| `dog-living-royal-poop.mp4` | 말티즈 | 로열(왕관·망토) | 똥 치우기 | 414.5 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-royal-poop.mp4 |
| `dog-living-outfit-hoodie.mp4` | 말티즈 | 후디(레거시) | 기본(대기) | 323.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-outfit-hoodie.mp4 |
| `dog-living-outfit-vest.mp4` | 말티즈 | 조끼(레거시) | 기본(대기) | 237.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-outfit-vest.mp4 |
| `dog-living-outfit-sailor.mp4` | 말티즈 | 세일러(레거시) | 기본(대기) | 270.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-outfit-sailor.mp4 |
| `dog-living-outfit-gold.mp4` | 말티즈 | 골드(레거시) | 기본(대기) | 278.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-outfit-gold.mp4 |
| `dog-living-headband.mp4` | 말티즈 | 머리띠(레거시) | 기본(대기) | 201.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-headband.mp4 |
| `dog-living-memtop.mp4` | 말티즈 | 멤탑(레거시) | 기본(대기) | 220.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-memtop.mp4 |
| `dog-living-set.mp4` | 말티즈 | 세트(레거시) | 기본(대기) | 220.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-living-set.mp4 |
| `tabby-living-idle.mp4` | 치즈 태비 | 민낯(기본) | 기본(대기) | 203.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-idle.mp4 |
| `tabby-living-eat.mp4` | 치즈 태비 | 민낯(기본) | 사료 먹기 | 245.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-eat.mp4 |
| `tabby-living-none-eat-premium.mp4` | 치즈 태비 | 민낯(기본) | 특식 먹기(프리미엄) | 445.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-none-eat-premium.mp4 |
| `tabby-living-none-pet.mp4` | 치즈 태비 | 민낯(기본) | 쓰다듬기 | 386.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-none-pet.mp4 |
| `tabby-living-play.mp4` | 치즈 태비 | 민낯(기본) | 놀아주기 | 420.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-play.mp4 |
| `tabby-living-none-play-premium.mp4` | 치즈 태비 | 민낯(기본) | 프리미엄 놀아주기 | 571.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-none-play-premium.mp4 |
| `tabby-living-rest.mp4` | 치즈 태비 | 민낯(기본) | 쉬기(방석) | 157.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-rest.mp4 |
| `tabby-living-none-rest-premium.mp4` | 치즈 태비 | 민낯(기본) | 프리미엄 쉬기(방석) | 290.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-none-rest-premium.mp4 |
| `tabby-living-none-poop.mp4` | 치즈 태비 | 민낯(기본) | 똥 치우기 | 457.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-none-poop.mp4 |
| `tabby-living-scarf.mp4` | 치즈 태비 | 체크 목도리 | 기본(대기) | 357.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-scarf.mp4 |
| `tabby-living-scarf-eat.mp4` | 치즈 태비 | 체크 목도리 | 사료 먹기 | 386.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-scarf-eat.mp4 |
| `tabby-living-scarf-eat-premium.mp4` | 치즈 태비 | 체크 목도리 | 특식 먹기(프리미엄) | 294.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-scarf-eat-premium.mp4 |
| `tabby-living-scarf-pet.mp4` | 치즈 태비 | 체크 목도리 | 쓰다듬기 | 466.4 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-scarf-pet.mp4 |
| `tabby-living-scarf-play.mp4` | 치즈 태비 | 체크 목도리 | 놀아주기 | 430.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-scarf-play.mp4 |
| `tabby-living-scarf-play-premium.mp4` | 치즈 태비 | 체크 목도리 | 프리미엄 놀아주기 | 505.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-scarf-play-premium.mp4 |
| `tabby-living-scarf-rest.mp4` | 치즈 태비 | 체크 목도리 | 쉬기(방석) | 285.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-scarf-rest.mp4 |
| `tabby-living-scarf-rest-premium.mp4` | 치즈 태비 | 체크 목도리 | 프리미엄 쉬기(방석) | 246.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-scarf-rest-premium.mp4 |
| `tabby-living-scarf-poop.mp4` | 치즈 태비 | 체크 목도리 | 똥 치우기 | 234.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-scarf-poop.mp4 |
| `tabby-living-sweatshirt.mp4` | 치즈 태비 | 포근 맨투맨 | 기본(대기) | 266.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-sweatshirt.mp4 |
| `tabby-living-sweatshirt-eat.mp4` | 치즈 태비 | 포근 맨투맨 | 사료 먹기 | 322.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-sweatshirt-eat.mp4 |
| `tabby-living-sweatshirt-eat-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 특식 먹기(프리미엄) | 259.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-sweatshirt-eat-premium.mp4 |
| `tabby-living-sweatshirt-pet.mp4` | 치즈 태비 | 포근 맨투맨 | 쓰다듬기 | 381.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-sweatshirt-pet.mp4 |
| `tabby-living-sweatshirt-play.mp4` | 치즈 태비 | 포근 맨투맨 | 놀아주기 | 522.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-sweatshirt-play.mp4 |
| `tabby-living-sweatshirt-play-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 프리미엄 놀아주기 | 521.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-sweatshirt-play-premium.mp4 |
| `tabby-living-sweatshirt-rest.mp4` | 치즈 태비 | 포근 맨투맨 | 쉬기(방석) | 178.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-sweatshirt-rest.mp4 |
| `tabby-living-sweatshirt-rest-premium.mp4` | 치즈 태비 | 포근 맨투맨 | 프리미엄 쉬기(방석) | 224.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-sweatshirt-rest-premium.mp4 |
| `tabby-living-sweatshirt-poop.mp4` | 치즈 태비 | 포근 맨투맨 | 똥 치우기 | 304.4 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-sweatshirt-poop.mp4 |
| `tabby-living-raincoat.mp4` | 치즈 태비 | 노란 우비 | 기본(대기) | 260.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-raincoat.mp4 |
| `tabby-living-raincoat-eat.mp4` | 치즈 태비 | 노란 우비 | 사료 먹기 | 280.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-raincoat-eat.mp4 |
| `tabby-living-raincoat-eat-premium.mp4` | 치즈 태비 | 노란 우비 | 특식 먹기(프리미엄) | 296.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-raincoat-eat-premium.mp4 |
| `tabby-living-raincoat-pet.mp4` | 치즈 태비 | 노란 우비 | 쓰다듬기 | 345.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-raincoat-pet.mp4 |
| `tabby-living-raincoat-play.mp4` | 치즈 태비 | 노란 우비 | 놀아주기 | 477.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-raincoat-play.mp4 |
| `tabby-living-raincoat-play-premium.mp4` | 치즈 태비 | 노란 우비 | 프리미엄 놀아주기 | 476.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-raincoat-play-premium.mp4 |
| `tabby-living-raincoat-rest.mp4` | 치즈 태비 | 노란 우비 | 쉬기(방석) | 207.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-raincoat-rest.mp4 |
| `tabby-living-raincoat-rest-premium.mp4` | 치즈 태비 | 노란 우비 | 프리미엄 쉬기(방석) | 155.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-raincoat-rest-premium.mp4 |
| `tabby-living-raincoat-poop.mp4` | 치즈 태비 | 노란 우비 | 똥 치우기 | 397.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-raincoat-poop.mp4 |
| `tabby-living-rudolph.mp4` | 치즈 태비 | 루돌프 머리띠 | 기본(대기) | 287.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-rudolph.mp4 |
| `tabby-living-rudolph-eat.mp4` | 치즈 태비 | 루돌프 머리띠 | 사료 먹기 | 294.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-rudolph-eat.mp4 |
| `tabby-living-rudolph-eat-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 특식 먹기(프리미엄) | 334.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-rudolph-eat-premium.mp4 |
| `tabby-living-rudolph-pet.mp4` | 치즈 태비 | 루돌프 머리띠 | 쓰다듬기 | 328.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-rudolph-pet.mp4 |
| `tabby-living-rudolph-play.mp4` | 치즈 태비 | 루돌프 머리띠 | 놀아주기 | 443.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-rudolph-play.mp4 |
| `tabby-living-rudolph-play-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 프리미엄 놀아주기 | 465.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-rudolph-play-premium.mp4 |
| `tabby-living-rudolph-rest.mp4` | 치즈 태비 | 루돌프 머리띠 | 쉬기(방석) | 270.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-rudolph-rest.mp4 |
| `tabby-living-rudolph-rest-premium.mp4` | 치즈 태비 | 루돌프 머리띠 | 프리미엄 쉬기(방석) | 171.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-rudolph-rest-premium.mp4 |
| `tabby-living-rudolph-poop.mp4` | 치즈 태비 | 루돌프 머리띠 | 똥 치우기 | 394.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-rudolph-poop.mp4 |
| `tabby-living-royal.mp4` | 치즈 태비 | 로열(왕관·망토) | 기본(대기) | 310.2 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-royal.mp4 |
| `tabby-living-royal-eat.mp4` | 치즈 태비 | 로열(왕관·망토) | 사료 먹기 | 321.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-royal-eat.mp4 |
| `tabby-living-royal-eat-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 특식 먹기(프리미엄) | 365.7 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-royal-eat-premium.mp4 |
| `tabby-living-royal-pet.mp4` | 치즈 태비 | 로열(왕관·망토) | 쓰다듬기 | 403.9 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-royal-pet.mp4 |
| `tabby-living-royal-play.mp4` | 치즈 태비 | 로열(왕관·망토) | 놀아주기 | 472.8 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-royal-play.mp4 |
| `tabby-living-royal-play-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 프리미엄 놀아주기 | 534.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-royal-play-premium.mp4 |
| `tabby-living-royal-rest.mp4` | 치즈 태비 | 로열(왕관·망토) | 쉬기(방석) | 270.8 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-royal-rest.mp4 |
| `tabby-living-royal-rest-premium.mp4` | 치즈 태비 | 로열(왕관·망토) | 프리미엄 쉬기(방석) | 187.3 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-royal-rest-premium.mp4 |
| `tabby-living-royal-poop.mp4` | 치즈 태비 | 로열(왕관·망토) | 똥 치우기 | 418.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-royal-poop.mp4 |
| `tabby-living-hoodie.mp4` | 치즈 태비 | 후디(레거시) | 기본(대기) | 288.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-living-hoodie.mp4 |
| `husky-living-idle.mp4` | 허스키(레거시) | 민낯(기본) | 기본(대기) | 203.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/husky-living-idle.mp4 |
| `rusblue-living-idle.mp4` | 러시안 블루(레거시) | 민낯(기본) | 기본(대기) | 198.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/rusblue-living-idle.mp4 |

### 산책 — `walk` (24편)

| 파일 | 동물 | 의상 | 행동 | 용량(KB) | 배치 | jsDelivr URL |
|---|---|---|---|---:|---|---|
| `dog-walk-day.mp4` | 말티즈 | 민낯(기본) | 산책(낮) | 759.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-day.mp4 |
| `dog-walk-night.mp4` | 말티즈 | 민낯(기본) | 산책(밤) | 444.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-night.mp4 |
| `dog-walk-day-scarf.mp4` | 말티즈 | 체크 목도리 | 산책(낮) | 963.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-day-scarf.mp4 |
| `dog-walk-night-scarf.mp4` | 말티즈 | 체크 목도리 | 산책(밤) | 664.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-night-scarf.mp4 |
| `dog-walk-day-sweatshirt.mp4` | 말티즈 | 포근 맨투맨 | 산책(낮) | 1021.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-day-sweatshirt.mp4 |
| `dog-walk-night-sweatshirt.mp4` | 말티즈 | 포근 맨투맨 | 산책(밤) | 609.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-night-sweatshirt.mp4 |
| `dog-walk-day-raincoat.mp4` | 말티즈 | 노란 우비 | 산책(낮) | 1112.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-day-raincoat.mp4 |
| `dog-walk-night-raincoat.mp4` | 말티즈 | 노란 우비 | 산책(밤) | 700.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-night-raincoat.mp4 |
| `dog-walk-day-rudolph.mp4` | 말티즈 | 루돌프 머리띠 | 산책(낮) | 875.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-day-rudolph.mp4 |
| `dog-walk-night-rudolph.mp4` | 말티즈 | 루돌프 머리띠 | 산책(밤) | 593.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-night-rudolph.mp4 |
| `dog-walk-day-royal.mp4` | 말티즈 | 로열(왕관·망토) | 산책(낮) | 755.5 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-day-royal.mp4 |
| `dog-walk-night-royal.mp4` | 말티즈 | 로열(왕관·망토) | 산책(밤) | 698.1 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-walk-night-royal.mp4 |
| `tabby-walk-day.mp4` | 치즈 태비 | 민낯(기본) | 산책(낮) | 598.0 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-day.mp4 |
| `tabby-walk-night.mp4` | 치즈 태비 | 민낯(기본) | 산책(밤) | 451.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-night.mp4 |
| `tabby-walk-day-scarf.mp4` | 치즈 태비 | 체크 목도리 | 산책(낮) | 837.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-day-scarf.mp4 |
| `tabby-walk-night-scarf.mp4` | 치즈 태비 | 체크 목도리 | 산책(밤) | 592.5 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-night-scarf.mp4 |
| `tabby-walk-day-sweatshirt.mp4` | 치즈 태비 | 포근 맨투맨 | 산책(낮) | 1192.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-day-sweatshirt.mp4 |
| `tabby-walk-night-sweatshirt.mp4` | 치즈 태비 | 포근 맨투맨 | 산책(밤) | 629.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-night-sweatshirt.mp4 |
| `tabby-walk-day-raincoat.mp4` | 치즈 태비 | 노란 우비 | 산책(낮) | 1278.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-day-raincoat.mp4 |
| `tabby-walk-night-raincoat.mp4` | 치즈 태비 | 노란 우비 | 산책(밤) | 621.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-night-raincoat.mp4 |
| `tabby-walk-day-rudolph.mp4` | 치즈 태비 | 루돌프 머리띠 | 산책(낮) | 1204.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-day-rudolph.mp4 |
| `tabby-walk-night-rudolph.mp4` | 치즈 태비 | 루돌프 머리띠 | 산책(밤) | 620.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-night-rudolph.mp4 |
| `tabby-walk-day-royal.mp4` | 치즈 태비 | 로열(왕관·망토) | 산책(낮) | 932.8 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-day-royal.mp4 |
| `tabby-walk-night-royal.mp4` | 치즈 태비 | 로열(왕관·망토) | 산책(밤) | 565.8 | v39-royal | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-walk-night-royal.mp4 |

### 욕실 — `bath` (2편)

| 파일 | 동물 | 의상 | 행동 | 용량(KB) | 배치 | jsDelivr URL |
|---|---|---|---|---:|---|---|
| `dog-bath-bathroom.mp4` | 말티즈 | 민낯(기본) | 욕실 목욕 | 235.3 | v37-bath-poop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-bath-bathroom.mp4 |
| `tabby-bath-bathroom.mp4` | 치즈 태비 | 민낯(기본) | 욕실 목욕 | 230.9 | v37-bath-poop | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-bath-bathroom.mp4 |

### 레거시 배경 — season · beach · blossom · cafe · camping · garden · terrace (20편)

| 파일 | 동물 | 의상 | 행동 | 용량(KB) | 배치 | jsDelivr URL |
|---|---|---|---|---:|---|---|
| `tabby-season-autumn.mp4` | 치즈 태비 | 민낯(기본) | 계절 장면 | 553.4 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-season-autumn.mp4 |
| `tabby-season-spring.mp4` | 치즈 태비 | 민낯(기본) | 계절 장면 | 428.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-season-spring.mp4 |
| `tabby-season-summer.mp4` | 치즈 태비 | 민낯(기본) | 계절 장면 | 455.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-season-summer.mp4 |
| `tabby-season-winter.mp4` | 치즈 태비 | 민낯(기본) | 계절 장면 | 311.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/tabby-season-winter.mp4 |
| `season-autumn-mountain.mp4` | 공용(계절 배경) | 민낯(기본) | 계절 장면 | 310.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/season-autumn-mountain.mp4 |
| `season-spring-lake.mp4` | 공용(계절 배경) | 민낯(기본) | 계절 장면 | 263.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/season-spring-lake.mp4 |
| `season-summer-sea.mp4` | 공용(계절 배경) | 민낯(기본) | 계절 장면 | 328.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/season-summer-sea.mp4 |
| `season-winter-field.mp4` | 공용(계절 배경) | 민낯(기본) | 계절 장면 | 143.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/season-winter-field.mp4 |
| `dog-beach-idle.mp4` | 말티즈 | 민낯(기본) | 기본(대기) | 239.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-beach-idle.mp4 |
| `dog-beach-raincoat.mp4` | 말티즈 | 노란 우비 | 기본(대기) | 271.7 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-beach-raincoat.mp4 |
| `dog-blossom-idle.mp4` | 말티즈 | 민낯(기본) | 기본(대기) | 419.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-blossom-idle.mp4 |
| `dog-blossom-set.mp4` | 말티즈 | 세트(레거시) | 기본(대기) | 371.8 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-blossom-set.mp4 |
| `dog-cafe-idle.mp4` | 말티즈 | 민낯(기본) | 기본(대기) | 273.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cafe-idle.mp4 |
| `dog-cafe-memtop.mp4` | 말티즈 | 멤탑(레거시) | 기본(대기) | 175.4 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-cafe-memtop.mp4 |
| `dog-camping-idle.mp4` | 말티즈 | 민낯(기본) | 기본(대기) | 327.3 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-camping-idle.mp4 |
| `dog-camping-hoodie.mp4` | 말티즈 | 후디(레거시) | 기본(대기) | 331.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-camping-hoodie.mp4 |
| `dog-garden-idle.mp4` | 말티즈 | 민낯(기본) | 기본(대기) | 402.6 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-garden-idle.mp4 |
| `dog-garden-royal.mp4` | 말티즈 | 로열(왕관·망토) | 기본(대기) | 485.1 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-garden-royal.mp4 |
| `dog-terrace-idle.mp4` | 말티즈 | 민낯(기본) | 기본(대기) | 259.2 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-terrace-idle.mp4 |
| `dog-terrace-scarf.mp4` | 말티즈 | 체크 목도리 | 기본(대기) | 269.9 | legacy | https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@7034859b6d18fb5e7108390f52ff83f540075c01/videos/dog-terrace-scarf.mp4 |

## 카테고리별 파일명 색인

### `rooftop` — 루프탑 배경(rooftop) (108편)


`dog-rooftop-none.mp4`, `dog-rooftop-none-eat.mp4`, `dog-rooftop-none-eat-premium.mp4`, `dog-rooftop-none-pet.mp4`, `dog-rooftop-none-play.mp4`, `dog-rooftop-none-play-premium.mp4`, `dog-rooftop-none-rest.mp4`, `dog-rooftop-none-rest-premium.mp4`, `dog-rooftop-none-poop.mp4`, `dog-rooftop-scarf.mp4`, `dog-rooftop-scarf-eat.mp4`, `dog-rooftop-scarf-eat-premium.mp4`, `dog-rooftop-scarf-pet.mp4`, `dog-rooftop-scarf-play.mp4`, `dog-rooftop-scarf-play-premium.mp4`, `dog-rooftop-scarf-rest.mp4`, `dog-rooftop-scarf-rest-premium.mp4`, `dog-rooftop-scarf-poop.mp4`, `dog-rooftop-sweatshirt.mp4`, `dog-rooftop-sweatshirt-eat.mp4`, `dog-rooftop-sweatshirt-eat-premium.mp4`, `dog-rooftop-sweatshirt-pet.mp4`, `dog-rooftop-sweatshirt-play.mp4`, `dog-rooftop-sweatshirt-play-premium.mp4`, `dog-rooftop-sweatshirt-rest.mp4`, `dog-rooftop-sweatshirt-rest-premium.mp4`, `dog-rooftop-sweatshirt-poop.mp4`, `dog-rooftop-raincoat.mp4`, `dog-rooftop-raincoat-eat.mp4`, `dog-rooftop-raincoat-eat-premium.mp4`, `dog-rooftop-raincoat-pet.mp4`, `dog-rooftop-raincoat-play.mp4`, `dog-rooftop-raincoat-play-premium.mp4`, `dog-rooftop-raincoat-rest.mp4`, `dog-rooftop-raincoat-rest-premium.mp4`, `dog-rooftop-raincoat-poop.mp4`, `dog-rooftop-rudolph.mp4`, `dog-rooftop-rudolph-eat.mp4`, `dog-rooftop-rudolph-eat-premium.mp4`, `dog-rooftop-rudolph-pet.mp4`, `dog-rooftop-rudolph-play.mp4`, `dog-rooftop-rudolph-play-premium.mp4`, `dog-rooftop-rudolph-rest.mp4`, `dog-rooftop-rudolph-rest-premium.mp4`, `dog-rooftop-rudolph-poop.mp4`, `dog-rooftop-royal.mp4`, `dog-rooftop-royal-eat.mp4`, `dog-rooftop-royal-eat-premium.mp4`, `dog-rooftop-royal-pet.mp4`, `dog-rooftop-royal-play.mp4`, `dog-rooftop-royal-play-premium.mp4`, `dog-rooftop-royal-rest.mp4`, `dog-rooftop-royal-rest-premium.mp4`, `dog-rooftop-royal-poop.mp4`, `tabby-rooftop-none.mp4`, `tabby-rooftop-none-eat.mp4`, `tabby-rooftop-none-eat-premium.mp4`, `tabby-rooftop-none-pet.mp4`, `tabby-rooftop-none-play.mp4`, `tabby-rooftop-none-play-premium.mp4`, `tabby-rooftop-none-rest.mp4`, `tabby-rooftop-none-rest-premium.mp4`, `tabby-rooftop-none-poop.mp4`, `tabby-rooftop-scarf.mp4`, `tabby-rooftop-scarf-eat.mp4`, `tabby-rooftop-scarf-eat-premium.mp4`, `tabby-rooftop-scarf-pet.mp4`, `tabby-rooftop-scarf-play.mp4`, `tabby-rooftop-scarf-play-premium.mp4`, `tabby-rooftop-scarf-rest.mp4`, `tabby-rooftop-scarf-rest-premium.mp4`, `tabby-rooftop-scarf-poop.mp4`, `tabby-rooftop-sweatshirt.mp4`, `tabby-rooftop-sweatshirt-eat.mp4`, `tabby-rooftop-sweatshirt-eat-premium.mp4`, `tabby-rooftop-sweatshirt-pet.mp4`, `tabby-rooftop-sweatshirt-play.mp4`, `tabby-rooftop-sweatshirt-play-premium.mp4`, `tabby-rooftop-sweatshirt-rest.mp4`, `tabby-rooftop-sweatshirt-rest-premium.mp4`, `tabby-rooftop-sweatshirt-poop.mp4`, `tabby-rooftop-raincoat.mp4`, `tabby-rooftop-raincoat-eat.mp4`, `tabby-rooftop-raincoat-eat-premium.mp4`, `tabby-rooftop-raincoat-pet.mp4`, `tabby-rooftop-raincoat-play.mp4`, `tabby-rooftop-raincoat-play-premium.mp4`, `tabby-rooftop-raincoat-rest.mp4`, `tabby-rooftop-raincoat-rest-premium.mp4`, `tabby-rooftop-raincoat-poop.mp4`, `tabby-rooftop-rudolph.mp4`, `tabby-rooftop-rudolph-eat.mp4`, `tabby-rooftop-rudolph-eat-premium.mp4`, `tabby-rooftop-rudolph-pet.mp4`, `tabby-rooftop-rudolph-play.mp4`, `tabby-rooftop-rudolph-play-premium.mp4`, `tabby-rooftop-rudolph-rest.mp4`, `tabby-rooftop-rudolph-rest-premium.mp4`, `tabby-rooftop-rudolph-poop.mp4`, `tabby-rooftop-royal.mp4`, `tabby-rooftop-royal-eat.mp4`, `tabby-rooftop-royal-eat-premium.mp4`, `tabby-rooftop-royal-pet.mp4`, `tabby-rooftop-royal-play.mp4`, `tabby-rooftop-royal-play-premium.mp4`, `tabby-rooftop-royal-rest.mp4`, `tabby-rooftop-royal-rest-premium.mp4`, `tabby-rooftop-royal-poop.mp4`

### `ocean` — 바다 배경(ocean) (108편)


`dog-ocean-none.mp4`, `dog-ocean-none-eat.mp4`, `dog-ocean-none-eat-premium.mp4`, `dog-ocean-none-pet.mp4`, `dog-ocean-none-play.mp4`, `dog-ocean-none-play-premium.mp4`, `dog-ocean-none-rest.mp4`, `dog-ocean-none-rest-premium.mp4`, `dog-ocean-none-poop.mp4`, `dog-ocean-scarf.mp4`, `dog-ocean-scarf-eat.mp4`, `dog-ocean-scarf-eat-premium.mp4`, `dog-ocean-scarf-pet.mp4`, `dog-ocean-scarf-play.mp4`, `dog-ocean-scarf-play-premium.mp4`, `dog-ocean-scarf-rest.mp4`, `dog-ocean-scarf-rest-premium.mp4`, `dog-ocean-scarf-poop.mp4`, `dog-ocean-sweatshirt.mp4`, `dog-ocean-sweatshirt-eat.mp4`, `dog-ocean-sweatshirt-eat-premium.mp4`, `dog-ocean-sweatshirt-pet.mp4`, `dog-ocean-sweatshirt-play.mp4`, `dog-ocean-sweatshirt-play-premium.mp4`, `dog-ocean-sweatshirt-rest.mp4`, `dog-ocean-sweatshirt-rest-premium.mp4`, `dog-ocean-sweatshirt-poop.mp4`, `dog-ocean-raincoat.mp4`, `dog-ocean-raincoat-eat.mp4`, `dog-ocean-raincoat-eat-premium.mp4`, `dog-ocean-raincoat-pet.mp4`, `dog-ocean-raincoat-play.mp4`, `dog-ocean-raincoat-play-premium.mp4`, `dog-ocean-raincoat-rest.mp4`, `dog-ocean-raincoat-rest-premium.mp4`, `dog-ocean-raincoat-poop.mp4`, `dog-ocean-rudolph.mp4`, `dog-ocean-rudolph-eat.mp4`, `dog-ocean-rudolph-eat-premium.mp4`, `dog-ocean-rudolph-pet.mp4`, `dog-ocean-rudolph-play.mp4`, `dog-ocean-rudolph-play-premium.mp4`, `dog-ocean-rudolph-rest.mp4`, `dog-ocean-rudolph-rest-premium.mp4`, `dog-ocean-rudolph-poop.mp4`, `dog-ocean-royal.mp4`, `dog-ocean-royal-eat.mp4`, `dog-ocean-royal-eat-premium.mp4`, `dog-ocean-royal-pet.mp4`, `dog-ocean-royal-play.mp4`, `dog-ocean-royal-play-premium.mp4`, `dog-ocean-royal-rest.mp4`, `dog-ocean-royal-rest-premium.mp4`, `dog-ocean-royal-poop.mp4`, `tabby-ocean-none.mp4`, `tabby-ocean-none-eat.mp4`, `tabby-ocean-none-eat-premium.mp4`, `tabby-ocean-none-pet.mp4`, `tabby-ocean-none-play.mp4`, `tabby-ocean-none-play-premium.mp4`, `tabby-ocean-none-rest.mp4`, `tabby-ocean-none-rest-premium.mp4`, `tabby-ocean-none-poop.mp4`, `tabby-ocean-scarf.mp4`, `tabby-ocean-scarf-eat.mp4`, `tabby-ocean-scarf-eat-premium.mp4`, `tabby-ocean-scarf-pet.mp4`, `tabby-ocean-scarf-play.mp4`, `tabby-ocean-scarf-play-premium.mp4`, `tabby-ocean-scarf-rest.mp4`, `tabby-ocean-scarf-rest-premium.mp4`, `tabby-ocean-scarf-poop.mp4`, `tabby-ocean-sweatshirt.mp4`, `tabby-ocean-sweatshirt-eat.mp4`, `tabby-ocean-sweatshirt-eat-premium.mp4`, `tabby-ocean-sweatshirt-pet.mp4`, `tabby-ocean-sweatshirt-play.mp4`, `tabby-ocean-sweatshirt-play-premium.mp4`, `tabby-ocean-sweatshirt-rest.mp4`, `tabby-ocean-sweatshirt-rest-premium.mp4`, `tabby-ocean-sweatshirt-poop.mp4`, `tabby-ocean-raincoat.mp4`, `tabby-ocean-raincoat-eat.mp4`, `tabby-ocean-raincoat-eat-premium.mp4`, `tabby-ocean-raincoat-pet.mp4`, `tabby-ocean-raincoat-play.mp4`, `tabby-ocean-raincoat-play-premium.mp4`, `tabby-ocean-raincoat-rest.mp4`, `tabby-ocean-raincoat-rest-premium.mp4`, `tabby-ocean-raincoat-poop.mp4`, `tabby-ocean-rudolph.mp4`, `tabby-ocean-rudolph-eat.mp4`, `tabby-ocean-rudolph-eat-premium.mp4`, `tabby-ocean-rudolph-pet.mp4`, `tabby-ocean-rudolph-play.mp4`, `tabby-ocean-rudolph-play-premium.mp4`, `tabby-ocean-rudolph-rest.mp4`, `tabby-ocean-rudolph-rest-premium.mp4`, `tabby-ocean-rudolph-poop.mp4`, `tabby-ocean-royal.mp4`, `tabby-ocean-royal-eat.mp4`, `tabby-ocean-royal-eat-premium.mp4`, `tabby-ocean-royal-pet.mp4`, `tabby-ocean-royal-play.mp4`, `tabby-ocean-royal-play-premium.mp4`, `tabby-ocean-royal-rest.mp4`, `tabby-ocean-royal-rest-premium.mp4`, `tabby-ocean-royal-poop.mp4`

### `kingdom` — 왕국 배경(kingdom, 멤버십) (108편)


`dog-kingdom-none.mp4`, `dog-kingdom-none-eat.mp4`, `dog-kingdom-none-eat-premium.mp4`, `dog-kingdom-none-pet.mp4`, `dog-kingdom-none-play.mp4`, `dog-kingdom-none-play-premium.mp4`, `dog-kingdom-none-rest.mp4`, `dog-kingdom-none-rest-premium.mp4`, `dog-kingdom-none-poop.mp4`, `dog-kingdom-scarf.mp4`, `dog-kingdom-scarf-eat.mp4`, `dog-kingdom-scarf-eat-premium.mp4`, `dog-kingdom-scarf-pet.mp4`, `dog-kingdom-scarf-play.mp4`, `dog-kingdom-scarf-play-premium.mp4`, `dog-kingdom-scarf-rest.mp4`, `dog-kingdom-scarf-rest-premium.mp4`, `dog-kingdom-scarf-poop.mp4`, `dog-kingdom-sweatshirt.mp4`, `dog-kingdom-sweatshirt-eat.mp4`, `dog-kingdom-sweatshirt-eat-premium.mp4`, `dog-kingdom-sweatshirt-pet.mp4`, `dog-kingdom-sweatshirt-play.mp4`, `dog-kingdom-sweatshirt-play-premium.mp4`, `dog-kingdom-sweatshirt-rest.mp4`, `dog-kingdom-sweatshirt-rest-premium.mp4`, `dog-kingdom-sweatshirt-poop.mp4`, `dog-kingdom-raincoat.mp4`, `dog-kingdom-raincoat-eat.mp4`, `dog-kingdom-raincoat-eat-premium.mp4`, `dog-kingdom-raincoat-pet.mp4`, `dog-kingdom-raincoat-play.mp4`, `dog-kingdom-raincoat-play-premium.mp4`, `dog-kingdom-raincoat-rest.mp4`, `dog-kingdom-raincoat-rest-premium.mp4`, `dog-kingdom-raincoat-poop.mp4`, `dog-kingdom-rudolph.mp4`, `dog-kingdom-rudolph-eat.mp4`, `dog-kingdom-rudolph-eat-premium.mp4`, `dog-kingdom-rudolph-pet.mp4`, `dog-kingdom-rudolph-play.mp4`, `dog-kingdom-rudolph-play-premium.mp4`, `dog-kingdom-rudolph-rest.mp4`, `dog-kingdom-rudolph-rest-premium.mp4`, `dog-kingdom-rudolph-poop.mp4`, `dog-kingdom-royal.mp4`, `dog-kingdom-royal-eat.mp4`, `dog-kingdom-royal-eat-premium.mp4`, `dog-kingdom-royal-pet.mp4`, `dog-kingdom-royal-play.mp4`, `dog-kingdom-royal-play-premium.mp4`, `dog-kingdom-royal-rest.mp4`, `dog-kingdom-royal-rest-premium.mp4`, `dog-kingdom-royal-poop.mp4`, `tabby-kingdom-none.mp4`, `tabby-kingdom-none-eat.mp4`, `tabby-kingdom-none-eat-premium.mp4`, `tabby-kingdom-none-pet.mp4`, `tabby-kingdom-none-play.mp4`, `tabby-kingdom-none-play-premium.mp4`, `tabby-kingdom-none-rest.mp4`, `tabby-kingdom-none-rest-premium.mp4`, `tabby-kingdom-none-poop.mp4`, `tabby-kingdom-scarf.mp4`, `tabby-kingdom-scarf-eat.mp4`, `tabby-kingdom-scarf-eat-premium.mp4`, `tabby-kingdom-scarf-pet.mp4`, `tabby-kingdom-scarf-play.mp4`, `tabby-kingdom-scarf-play-premium.mp4`, `tabby-kingdom-scarf-rest.mp4`, `tabby-kingdom-scarf-rest-premium.mp4`, `tabby-kingdom-scarf-poop.mp4`, `tabby-kingdom-sweatshirt.mp4`, `tabby-kingdom-sweatshirt-eat.mp4`, `tabby-kingdom-sweatshirt-eat-premium.mp4`, `tabby-kingdom-sweatshirt-pet.mp4`, `tabby-kingdom-sweatshirt-play.mp4`, `tabby-kingdom-sweatshirt-play-premium.mp4`, `tabby-kingdom-sweatshirt-rest.mp4`, `tabby-kingdom-sweatshirt-rest-premium.mp4`, `tabby-kingdom-sweatshirt-poop.mp4`, `tabby-kingdom-raincoat.mp4`, `tabby-kingdom-raincoat-eat.mp4`, `tabby-kingdom-raincoat-eat-premium.mp4`, `tabby-kingdom-raincoat-pet.mp4`, `tabby-kingdom-raincoat-play.mp4`, `tabby-kingdom-raincoat-play-premium.mp4`, `tabby-kingdom-raincoat-rest.mp4`, `tabby-kingdom-raincoat-rest-premium.mp4`, `tabby-kingdom-raincoat-poop.mp4`, `tabby-kingdom-rudolph.mp4`, `tabby-kingdom-rudolph-eat.mp4`, `tabby-kingdom-rudolph-eat-premium.mp4`, `tabby-kingdom-rudolph-pet.mp4`, `tabby-kingdom-rudolph-play.mp4`, `tabby-kingdom-rudolph-play-premium.mp4`, `tabby-kingdom-rudolph-rest.mp4`, `tabby-kingdom-rudolph-rest-premium.mp4`, `tabby-kingdom-rudolph-poop.mp4`, `tabby-kingdom-royal.mp4`, `tabby-kingdom-royal-eat.mp4`, `tabby-kingdom-royal-eat-premium.mp4`, `tabby-kingdom-royal-pet.mp4`, `tabby-kingdom-royal-play.mp4`, `tabby-kingdom-royal-play-premium.mp4`, `tabby-kingdom-royal-rest.mp4`, `tabby-kingdom-royal-rest-premium.mp4`, `tabby-kingdom-royal-poop.mp4`

### `royal` — 로열 의상(royal): v39 94편 + 레거시 2편 (96편)


`dog-rooftop-royal.mp4`, `dog-rooftop-royal-eat.mp4`, `dog-rooftop-royal-eat-premium.mp4`, `dog-rooftop-royal-pet.mp4`, `dog-rooftop-royal-play.mp4`, `dog-rooftop-royal-play-premium.mp4`, `dog-rooftop-royal-rest.mp4`, `dog-rooftop-royal-rest-premium.mp4`, `dog-rooftop-royal-poop.mp4`, `tabby-rooftop-royal.mp4`, `tabby-rooftop-royal-eat.mp4`, `tabby-rooftop-royal-eat-premium.mp4`, `tabby-rooftop-royal-pet.mp4`, `tabby-rooftop-royal-play.mp4`, `tabby-rooftop-royal-play-premium.mp4`, `tabby-rooftop-royal-rest.mp4`, `tabby-rooftop-royal-rest-premium.mp4`, `tabby-rooftop-royal-poop.mp4`, `dog-ocean-royal.mp4`, `dog-ocean-royal-eat.mp4`, `dog-ocean-royal-eat-premium.mp4`, `dog-ocean-royal-pet.mp4`, `dog-ocean-royal-play.mp4`, `dog-ocean-royal-play-premium.mp4`, `dog-ocean-royal-rest.mp4`, `dog-ocean-royal-rest-premium.mp4`, `dog-ocean-royal-poop.mp4`, `tabby-ocean-royal.mp4`, `tabby-ocean-royal-eat.mp4`, `tabby-ocean-royal-eat-premium.mp4`, `tabby-ocean-royal-pet.mp4`, `tabby-ocean-royal-play.mp4`, `tabby-ocean-royal-play-premium.mp4`, `tabby-ocean-royal-rest.mp4`, `tabby-ocean-royal-rest-premium.mp4`, `tabby-ocean-royal-poop.mp4`, `dog-kingdom-royal.mp4`, `dog-kingdom-royal-eat.mp4`, `dog-kingdom-royal-eat-premium.mp4`, `dog-kingdom-royal-pet.mp4`, `dog-kingdom-royal-play.mp4`, `dog-kingdom-royal-play-premium.mp4`, `dog-kingdom-royal-rest.mp4`, `dog-kingdom-royal-rest-premium.mp4`, `dog-kingdom-royal-poop.mp4`, `tabby-kingdom-royal.mp4`, `tabby-kingdom-royal-eat.mp4`, `tabby-kingdom-royal-eat-premium.mp4`, `tabby-kingdom-royal-pet.mp4`, `tabby-kingdom-royal-play.mp4`, `tabby-kingdom-royal-play-premium.mp4`, `tabby-kingdom-royal-rest.mp4`, `tabby-kingdom-royal-rest-premium.mp4`, `tabby-kingdom-royal-poop.mp4`, `dog-cherry-royal.mp4`, `dog-cherry-royal-eat.mp4`, `dog-cherry-royal-eat-premium.mp4`, `dog-cherry-royal-pet.mp4`, `dog-cherry-royal-play.mp4`, `dog-cherry-royal-play-premium.mp4`, `dog-cherry-royal-rest.mp4`, `dog-cherry-royal-rest-premium.mp4`, `dog-cherry-royal-poop.mp4`, `tabby-cherry-royal.mp4`, `tabby-cherry-royal-eat.mp4`, `tabby-cherry-royal-eat-premium.mp4`, `tabby-cherry-royal-pet.mp4`, `tabby-cherry-royal-play.mp4`, `tabby-cherry-royal-play-premium.mp4`, `tabby-cherry-royal-rest.mp4`, `tabby-cherry-royal-rest-premium.mp4`, `tabby-cherry-royal-poop.mp4`, `dog-living-outfit-royal.mp4`, `dog-living-royal.mp4`, `dog-living-royal-eat.mp4`, `dog-living-royal-eat-premium.mp4`, `dog-living-royal-pet.mp4`, `dog-living-royal-play.mp4`, `dog-living-royal-play-premium.mp4`, `dog-living-royal-rest.mp4`, `dog-living-royal-rest-premium.mp4`, `dog-living-royal-poop.mp4`, `tabby-living-royal.mp4`, `tabby-living-royal-eat.mp4`, `tabby-living-royal-eat-premium.mp4`, `tabby-living-royal-pet.mp4`, `tabby-living-royal-play.mp4`, `tabby-living-royal-play-premium.mp4`, `tabby-living-royal-rest.mp4`, `tabby-living-royal-rest-premium.mp4`, `tabby-living-royal-poop.mp4`, `dog-walk-day-royal.mp4`, `dog-walk-night-royal.mp4`, `tabby-walk-day-royal.mp4`, `tabby-walk-night-royal.mp4`, `dog-garden-royal.mp4`

### `bath` — 욕실 목욕(bath-bathroom) 2편 (2편)


`dog-bath-bathroom.mp4`, `tabby-bath-bathroom.mp4`

### `outdoor_poop` — 실외 똥 치우기(poop, 거실 제외) (48편)


`dog-rooftop-none-poop.mp4`, `dog-rooftop-scarf-poop.mp4`, `dog-rooftop-sweatshirt-poop.mp4`, `dog-rooftop-raincoat-poop.mp4`, `dog-rooftop-rudolph-poop.mp4`, `dog-rooftop-royal-poop.mp4`, `tabby-rooftop-none-poop.mp4`, `tabby-rooftop-scarf-poop.mp4`, `tabby-rooftop-sweatshirt-poop.mp4`, `tabby-rooftop-raincoat-poop.mp4`, `tabby-rooftop-rudolph-poop.mp4`, `tabby-rooftop-royal-poop.mp4`, `dog-ocean-none-poop.mp4`, `dog-ocean-scarf-poop.mp4`, `dog-ocean-sweatshirt-poop.mp4`, `dog-ocean-raincoat-poop.mp4`, `dog-ocean-rudolph-poop.mp4`, `dog-ocean-royal-poop.mp4`, `tabby-ocean-none-poop.mp4`, `tabby-ocean-scarf-poop.mp4`, `tabby-ocean-sweatshirt-poop.mp4`, `tabby-ocean-raincoat-poop.mp4`, `tabby-ocean-rudolph-poop.mp4`, `tabby-ocean-royal-poop.mp4`, `dog-kingdom-none-poop.mp4`, `dog-kingdom-scarf-poop.mp4`, `dog-kingdom-sweatshirt-poop.mp4`, `dog-kingdom-raincoat-poop.mp4`, `dog-kingdom-rudolph-poop.mp4`, `dog-kingdom-royal-poop.mp4`, `tabby-kingdom-none-poop.mp4`, `tabby-kingdom-scarf-poop.mp4`, `tabby-kingdom-sweatshirt-poop.mp4`, `tabby-kingdom-raincoat-poop.mp4`, `tabby-kingdom-rudolph-poop.mp4`, `tabby-kingdom-royal-poop.mp4`, `dog-cherry-none-poop.mp4`, `dog-cherry-scarf-poop.mp4`, `dog-cherry-sweatshirt-poop.mp4`, `dog-cherry-raincoat-poop.mp4`, `dog-cherry-rudolph-poop.mp4`, `dog-cherry-royal-poop.mp4`, `tabby-cherry-none-poop.mp4`, `tabby-cherry-scarf-poop.mp4`, `tabby-cherry-sweatshirt-poop.mp4`, `tabby-cherry-raincoat-poop.mp4`, `tabby-cherry-rudolph-poop.mp4`, `tabby-cherry-royal-poop.mp4`

### `living_poop` — 실내(거실) 똥 치우기(poop, living) (13편)


`dog-living-none-poop.mp4`, `dog-living-poop.mp4`, `dog-living-scarf-poop.mp4`, `dog-living-sweatshirt-poop.mp4`, `dog-living-raincoat-poop.mp4`, `dog-living-rudolph-poop.mp4`, `dog-living-royal-poop.mp4`, `tabby-living-none-poop.mp4`, `tabby-living-scarf-poop.mp4`, `tabby-living-sweatshirt-poop.mp4`, `tabby-living-raincoat-poop.mp4`, `tabby-living-rudolph-poop.mp4`, `tabby-living-royal-poop.mp4`

### `walk` — 산책(walk-day/night) (24편)


`dog-walk-day.mp4`, `dog-walk-night.mp4`, `dog-walk-day-scarf.mp4`, `dog-walk-night-scarf.mp4`, `dog-walk-day-sweatshirt.mp4`, `dog-walk-night-sweatshirt.mp4`, `dog-walk-day-raincoat.mp4`, `dog-walk-night-raincoat.mp4`, `dog-walk-day-rudolph.mp4`, `dog-walk-night-rudolph.mp4`, `dog-walk-day-royal.mp4`, `dog-walk-night-royal.mp4`, `tabby-walk-day.mp4`, `tabby-walk-night.mp4`, `tabby-walk-day-scarf.mp4`, `tabby-walk-night-scarf.mp4`, `tabby-walk-day-sweatshirt.mp4`, `tabby-walk-night-sweatshirt.mp4`, `tabby-walk-day-raincoat.mp4`, `tabby-walk-night-raincoat.mp4`, `tabby-walk-day-rudolph.mp4`, `tabby-walk-night-rudolph.mp4`, `tabby-walk-day-royal.mp4`, `tabby-walk-night-royal.mp4`

### `season` — 계절 배경(season, 레거시) (8편)


`tabby-season-autumn.mp4`, `tabby-season-spring.mp4`, `tabby-season-summer.mp4`, `tabby-season-winter.mp4`, `season-autumn-mountain.mp4`, `season-spring-lake.mp4`, `season-summer-sea.mp4`, `season-winter-field.mp4`

### `premium` — 프리미엄 돌봄(특식·프리미엄 놀아주기·프리미엄 쉬기) (180편)


`dog-rooftop-none-eat-premium.mp4`, `dog-rooftop-none-play-premium.mp4`, `dog-rooftop-none-rest-premium.mp4`, `dog-rooftop-scarf-eat-premium.mp4`, `dog-rooftop-scarf-play-premium.mp4`, `dog-rooftop-scarf-rest-premium.mp4`, `dog-rooftop-sweatshirt-eat-premium.mp4`, `dog-rooftop-sweatshirt-play-premium.mp4`, `dog-rooftop-sweatshirt-rest-premium.mp4`, `dog-rooftop-raincoat-eat-premium.mp4`, `dog-rooftop-raincoat-play-premium.mp4`, `dog-rooftop-raincoat-rest-premium.mp4`, `dog-rooftop-rudolph-eat-premium.mp4`, `dog-rooftop-rudolph-play-premium.mp4`, `dog-rooftop-rudolph-rest-premium.mp4`, `dog-rooftop-royal-eat-premium.mp4`, `dog-rooftop-royal-play-premium.mp4`, `dog-rooftop-royal-rest-premium.mp4`, `tabby-rooftop-none-eat-premium.mp4`, `tabby-rooftop-none-play-premium.mp4`, `tabby-rooftop-none-rest-premium.mp4`, `tabby-rooftop-scarf-eat-premium.mp4`, `tabby-rooftop-scarf-play-premium.mp4`, `tabby-rooftop-scarf-rest-premium.mp4`, `tabby-rooftop-sweatshirt-eat-premium.mp4`, `tabby-rooftop-sweatshirt-play-premium.mp4`, `tabby-rooftop-sweatshirt-rest-premium.mp4`, `tabby-rooftop-raincoat-eat-premium.mp4`, `tabby-rooftop-raincoat-play-premium.mp4`, `tabby-rooftop-raincoat-rest-premium.mp4`, `tabby-rooftop-rudolph-eat-premium.mp4`, `tabby-rooftop-rudolph-play-premium.mp4`, `tabby-rooftop-rudolph-rest-premium.mp4`, `tabby-rooftop-royal-eat-premium.mp4`, `tabby-rooftop-royal-play-premium.mp4`, `tabby-rooftop-royal-rest-premium.mp4`, `dog-ocean-none-eat-premium.mp4`, `dog-ocean-none-play-premium.mp4`, `dog-ocean-none-rest-premium.mp4`, `dog-ocean-scarf-eat-premium.mp4`, `dog-ocean-scarf-play-premium.mp4`, `dog-ocean-scarf-rest-premium.mp4`, `dog-ocean-sweatshirt-eat-premium.mp4`, `dog-ocean-sweatshirt-play-premium.mp4`, `dog-ocean-sweatshirt-rest-premium.mp4`, `dog-ocean-raincoat-eat-premium.mp4`, `dog-ocean-raincoat-play-premium.mp4`, `dog-ocean-raincoat-rest-premium.mp4`, `dog-ocean-rudolph-eat-premium.mp4`, `dog-ocean-rudolph-play-premium.mp4`, `dog-ocean-rudolph-rest-premium.mp4`, `dog-ocean-royal-eat-premium.mp4`, `dog-ocean-royal-play-premium.mp4`, `dog-ocean-royal-rest-premium.mp4`, `tabby-ocean-none-eat-premium.mp4`, `tabby-ocean-none-play-premium.mp4`, `tabby-ocean-none-rest-premium.mp4`, `tabby-ocean-scarf-eat-premium.mp4`, `tabby-ocean-scarf-play-premium.mp4`, `tabby-ocean-scarf-rest-premium.mp4`, `tabby-ocean-sweatshirt-eat-premium.mp4`, `tabby-ocean-sweatshirt-play-premium.mp4`, `tabby-ocean-sweatshirt-rest-premium.mp4`, `tabby-ocean-raincoat-eat-premium.mp4`, `tabby-ocean-raincoat-play-premium.mp4`, `tabby-ocean-raincoat-rest-premium.mp4`, `tabby-ocean-rudolph-eat-premium.mp4`, `tabby-ocean-rudolph-play-premium.mp4`, `tabby-ocean-rudolph-rest-premium.mp4`, `tabby-ocean-royal-eat-premium.mp4`, `tabby-ocean-royal-play-premium.mp4`, `tabby-ocean-royal-rest-premium.mp4`, `dog-kingdom-none-eat-premium.mp4`, `dog-kingdom-none-play-premium.mp4`, `dog-kingdom-none-rest-premium.mp4`, `dog-kingdom-scarf-eat-premium.mp4`, `dog-kingdom-scarf-play-premium.mp4`, `dog-kingdom-scarf-rest-premium.mp4`, `dog-kingdom-sweatshirt-eat-premium.mp4`, `dog-kingdom-sweatshirt-play-premium.mp4`, `dog-kingdom-sweatshirt-rest-premium.mp4`, `dog-kingdom-raincoat-eat-premium.mp4`, `dog-kingdom-raincoat-play-premium.mp4`, `dog-kingdom-raincoat-rest-premium.mp4`, `dog-kingdom-rudolph-eat-premium.mp4`, `dog-kingdom-rudolph-play-premium.mp4`, `dog-kingdom-rudolph-rest-premium.mp4`, `dog-kingdom-royal-eat-premium.mp4`, `dog-kingdom-royal-play-premium.mp4`, `dog-kingdom-royal-rest-premium.mp4`, `tabby-kingdom-none-eat-premium.mp4`, `tabby-kingdom-none-play-premium.mp4`, `tabby-kingdom-none-rest-premium.mp4`, `tabby-kingdom-scarf-eat-premium.mp4`, `tabby-kingdom-scarf-play-premium.mp4`, `tabby-kingdom-scarf-rest-premium.mp4`, `tabby-kingdom-sweatshirt-eat-premium.mp4`, `tabby-kingdom-sweatshirt-play-premium.mp4`, `tabby-kingdom-sweatshirt-rest-premium.mp4`, `tabby-kingdom-raincoat-eat-premium.mp4`, `tabby-kingdom-raincoat-play-premium.mp4`, `tabby-kingdom-raincoat-rest-premium.mp4`, `tabby-kingdom-rudolph-eat-premium.mp4`, `tabby-kingdom-rudolph-play-premium.mp4`, `tabby-kingdom-rudolph-rest-premium.mp4`, `tabby-kingdom-royal-eat-premium.mp4`, `tabby-kingdom-royal-play-premium.mp4`, `tabby-kingdom-royal-rest-premium.mp4`, `dog-cherry-none-eat-premium.mp4`, `dog-cherry-none-play-premium.mp4`, `dog-cherry-none-rest-premium.mp4`, `dog-cherry-scarf-eat-premium.mp4`, `dog-cherry-scarf-play-premium.mp4`, `dog-cherry-scarf-rest-premium.mp4`, `dog-cherry-sweatshirt-eat-premium.mp4`, `dog-cherry-sweatshirt-play-premium.mp4`, `dog-cherry-sweatshirt-rest-premium.mp4`, `dog-cherry-raincoat-eat-premium.mp4`, `dog-cherry-raincoat-play-premium.mp4`, `dog-cherry-raincoat-rest-premium.mp4`, `dog-cherry-rudolph-eat-premium.mp4`, `dog-cherry-rudolph-play-premium.mp4`, `dog-cherry-rudolph-rest-premium.mp4`, `dog-cherry-royal-eat-premium.mp4`, `dog-cherry-royal-play-premium.mp4`, `dog-cherry-royal-rest-premium.mp4`, `tabby-cherry-none-eat-premium.mp4`, `tabby-cherry-none-play-premium.mp4`, `tabby-cherry-none-rest-premium.mp4`, `tabby-cherry-scarf-eat-premium.mp4`, `tabby-cherry-scarf-play-premium.mp4`, `tabby-cherry-scarf-rest-premium.mp4`, `tabby-cherry-sweatshirt-eat-premium.mp4`, `tabby-cherry-sweatshirt-play-premium.mp4`, `tabby-cherry-sweatshirt-rest-premium.mp4`, `tabby-cherry-raincoat-eat-premium.mp4`, `tabby-cherry-raincoat-play-premium.mp4`, `tabby-cherry-raincoat-rest-premium.mp4`, `tabby-cherry-rudolph-eat-premium.mp4`, `tabby-cherry-rudolph-play-premium.mp4`, `tabby-cherry-rudolph-rest-premium.mp4`, `tabby-cherry-royal-eat-premium.mp4`, `tabby-cherry-royal-play-premium.mp4`, `tabby-cherry-royal-rest-premium.mp4`, `dog-living-eat-premium.mp4`, `dog-living-play-premium.mp4`, `dog-living-rest-premium.mp4`, `dog-living-scarf-eat-premium.mp4`, `dog-living-scarf-play-premium.mp4`, `dog-living-scarf-rest-premium.mp4`, `dog-living-sweatshirt-eat-premium.mp4`, `dog-living-sweatshirt-play-premium.mp4`, `dog-living-sweatshirt-rest-premium.mp4`, `dog-living-raincoat-eat-premium.mp4`, `dog-living-raincoat-play-premium.mp4`, `dog-living-raincoat-rest-premium.mp4`, `dog-living-rudolph-eat-premium.mp4`, `dog-living-rudolph-play-premium.mp4`, `dog-living-rudolph-rest-premium.mp4`, `dog-living-royal-eat-premium.mp4`, `dog-living-royal-play-premium.mp4`, `dog-living-royal-rest-premium.mp4`, `tabby-living-none-eat-premium.mp4`, `tabby-living-none-play-premium.mp4`, `tabby-living-none-rest-premium.mp4`, `tabby-living-scarf-eat-premium.mp4`, `tabby-living-scarf-play-premium.mp4`, `tabby-living-scarf-rest-premium.mp4`, `tabby-living-sweatshirt-eat-premium.mp4`, `tabby-living-sweatshirt-play-premium.mp4`, `tabby-living-sweatshirt-rest-premium.mp4`, `tabby-living-raincoat-eat-premium.mp4`, `tabby-living-raincoat-play-premium.mp4`, `tabby-living-raincoat-rest-premium.mp4`, `tabby-living-rudolph-eat-premium.mp4`, `tabby-living-rudolph-play-premium.mp4`, `tabby-living-rudolph-rest-premium.mp4`, `tabby-living-royal-eat-premium.mp4`, `tabby-living-royal-play-premium.mp4`, `tabby-living-royal-rest-premium.mp4`

