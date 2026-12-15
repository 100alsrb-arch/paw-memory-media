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
