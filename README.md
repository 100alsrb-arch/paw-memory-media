# paw-memory-media

포우메모리(Paw Memory) 앱이 쓰는 실사 영상 파일을 담는 공개 미디어 저장소입니다.
앱 화면의 `<video>` 태그가 이 저장소의 파일을 무료 CDN(jsDelivr)으로 직접 불러옵니다.

## CDN 베이스 URL

```
https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@main/videos/
```

사용 예:

```html
<video src="https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@main/videos/dog-living-idle.mp4"
       autoplay loop muted playsinline></video>
```

## 파일 형식

- 파일 내용은 모두 H.264 / MP4 비디오(640×640, 5초 안팎)입니다.
- 같은 파일을 `.m4a` 이름과 `.mp4` 이름으로 함께 올려 두었습니다.
  기존 앱 코드가 `.m4a` 이름을 참조하므로 둘 다 같은 내용으로 제공합니다.
  확장자를 새로 고를 때는 `Content-Type: video/mp4`로 응답하는 `.mp4`를 권장합니다.
- 파일 이름은 앱 코드의 참조 이름과 같습니다(예: `dog-living-idle`, `dog-living-eat`,
  `dog-living-outfit-hoodie`, `season-spring-lake`, `dog-cafe-idle`).

## 갱신

파일을 추가하거나 교체하면 이 저장소에 커밋·푸시합니다.
jsDelivr는 `@main` 브랜치를 따라가지만 캐시가 남으므로, 교체 직후에는
`https://cdn.jsdelivr.net/gh/100alsrb-arch/paw-memory-media@<커밋해시>/videos/<파일>`로
확인하거나 jsDelivr의 purge(https://www.jsdelivr.com/tools/purge)를 사용합니다.

## v24 추가 (2026-12-16)

새 1차 묶음 9편을 `videos/`에 추가했습니다(`.mp4`만, 640×640·5초·H.264·무음).
`husky-living-idle`, `tabby-living-idle`, `rusblue-living-idle`,
`dog-beach-raincoat`, `dog-camping-hoodie`, `dog-garden-royal`,
`dog-blossom-set`, `dog-cafe-memtop`, `dog-terrace-scarf`.
`dog-living-headband`, `dog-living-memtop`, `dog-living-set`도 함께 올렸습니다(포인트 상점 새 룩 3종).
총 12편이 v24 1차 묶음입니다.

## v25 추가 (2026-12-16) — 말티즈 낮·밤 산책 / 욕실 목욕 + 치즈 태비 1차 배치 6편

`videos/`에 9편을 추가했습니다(`.mp4`, 640×640·5초·H.264·무음).

- 말티즈: `dog-walk-day`, `dog-walk-night`, `dog-bath-bathroom`
- 치즈 태비: `tabby-living-eat`, `tabby-living-play`, `tabby-living-rest`,
  `tabby-bath-bathroom`, `tabby-walk-day`, `tabby-walk-night`

제작 메모: 앱 스프라이트(`custom_dog_*.png`, `cat-*.png`)를 실사 배경에 합성하거나
같은 개·고양이로 장면을 편집해 첫 프레임을 만들고, 그 프레임에서 5초 영상을 생성한 뒤
중앙 정사각 640×640 크롭·무음 인코딩했습니다. 첫 프레임 페이드인·반투명 프레임 없음(트림 불필요).

미완료: `tabby-living-raincoat`, `tabby-living-hoodie` — 생성 크레딧 소진으로 다음 차수에서 추가.
첫 프레임은 `work/paw-v25/raw/f-tabby-raincoat.png`, `f-tabby-hoodie.png`에 준비되어 있습니다.

## v26 추가 (2026-12-16) — 정예 구성 7편 (말티즈·치즈 태비 × 거실·벚꽃공원 × 민낯·체크 목도리·포근 맨투맨)

`videos/`에 7편을 추가했습니다(`.mp4`, 640×640·5초·24fps·H.264·무음·faststart).

- 말티즈 벚꽃공원: `dog-cherry-scarf`, `dog-cherry-sweatshirt` (기존 `dog-blossom-idle` = 민낯)
- 치즈 태비 거실: `tabby-living-scarf`, `tabby-living-sweatshirt` (기존 `tabby-living-idle` = 민낯)
- 치즈 태비 벚꽃공원: `tabby-cherry-none`, `tabby-cherry-scarf`, `tabby-cherry-sweatshirt`

제작 메모: 기존 벚꽃공원·거실 클립 첫 프레임(또는 앱 스프라이트 합성 프레임)을 기본으로,
같은 개·고양이·배경을 유지한 채 체크 목도리(빨강·흰색 깅엄 니트)와 크림 니트 맨투맨을 입혀
첫 프레임을 만들고(치즈 태비 벚꽃 민낯은 `cat-sit.png`를 `bg-blossom.jpg`에 합성),
그 프레임에서 5초 영상을 생성한 뒤 중앙 정사각 640×640 크롭·무음 인코딩했습니다.
첫 프레임 페이드/반투명 없음.

## v26 추가 2 (2026-12-16) — 체크 목도리·포근 맨투맨 거실 사료먹기·놀기 8편

`videos/`에 8편을 추가했습니다(`.mp4`, 640×640·5초·24fps·H.264·무음·faststart).

- 말티즈 거실: `dog-living-scarf-eat`, `dog-living-scarf-play`, `dog-living-sweatshirt-eat`, `dog-living-sweatshirt-play`
- 치즈 태비 거실: `tabby-living-scarf-eat`, `tabby-living-scarf-play`, `tabby-living-sweatshirt-eat`, `tabby-living-sweatshirt-play`

제작 메모: 기존 거실 사료먹기·놀기 클립 프레임(말티즈는 `base-eat`/`base-play`)에 같은 개·고양이·방을 유지한 채
체크 목도리(빨강·흰색 깅엄 니트)와 크림 니트 맨투맨을 입혀 첫 프레임을 만들고 5초 영상을 생성했습니다.
치즈 태비 놀기 2편(`tabby-living-scarf-play`, `tabby-living-sweatshirt-play`)은 생성 영상 0.12초 지점의
장면 전환이 있어 앞 3프레임을 잘라내 4.875초(117프레임)로 인코딩했습니다. 첫 프레임 페이드/반투명 없음.

## v27 추가 (2026-12-16) — 거실 의상별 쉬기 + 벚꽃공원 말티즈 목도리 쉬기

`videos/`에 5편을 추가했습니다(640×640·H.264·무음·faststart).

- `dog-living-scarf-rest`, `dog-living-sweatshirt-rest` — 거실에서 목도리/맨투맨 말티즈가 엎드려 쉬기
- `tabby-living-scarf-rest`, `tabby-living-sweatshirt-rest` — 거실에서 목도리/맨투맨 치즈 태비가 몸을 말고 쉬기
- `dog-cherry-scarf-rest` — 벚꽃공원 벚꽃길에서 목도리 말티즈가 엎드려 쉬기(넓은 16:9 원본을 가운데 정사각 크롭)

`dog-living-sweatshirt-rest`, `tabby-living-sweatshirt-rest` 2편은 원본 앞부분에 피사체가 프레임 아래로 잘린 구간이 있어 앞 48프레임을 트림해 3.0초(72프레임)로 올렸습니다.
나머지 3편은 5.0초(120프레임)입니다.

## v34 추가 (2026-12-20) — 루돌프 머리띠(rudolph) 풀영상 40편

`videos/`에 40편을 추가했습니다(`-rudolph` 이름, 640×640·24fps·120f·5.0s·H.264 Main·무음·faststart).

- 말티즈(20): 거실 9(`dog-living-rudolph` + eat/play/rest/pet/eat-premium/play-premium/rest-premium/poop),
  산책 2(`dog-walk-day-rudolph`, `dog-walk-night-rudolph`), 벚꽃공원 9(`dog-cherry-rudolph` + 8행동)
- 치즈 태비(20): 거실 9(`tabby-living-rudolph` + 8행동), 산책 2(`tabby-walk-day-rudolph`, `tabby-walk-night-rudolph`),
  벚꽃공원 9(`tabby-cherry-rudolph` + 8행동)

제작 메모: v33 노란 우비 스펙의 base(민낯 동물+소품)에서 옷만 루돌프 머리띠(갈색 뿔·금방울 2·빨간 리본·호랑가시잎)로 바꿔
첫 프레임을 `images --edit`로 만들고 5초 영상을 생성한 뒤 16:9→중앙 정사각 640×640 크롭·무음 인코딩했습니다.
`dog-living-rudolph-eat`(x=337), `dog-living-rudolph-poop`(x=305), `dog-cherry-rudolph-rest-premium`(x=255)만
소품 위치에 맞춰 크롭 x를 조정했습니다. 첫 프레임 페이드 없음.
