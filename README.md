# 마이사주캘 공유 결과 보기 페이지

마이사주캘 앱에서 공유한 운세 링크(`https://dusaramsplus-lab.github.io/#r…`)를 여는 페이지예요.
링크의 `#` 뒤에는 계산이 끝난 운세 결과만 담겨 있고, 브라우저가 서버로 보내지 않아요. 이 저장소에는 개인 정보가 없어요.

앱 1.1.0부터 보내는 링크는 `https://mycalseries.com/s/#…`(mycal-homepage 저장소 `site/s/`)예요. 여기 맨 위 페이지는 그 전에 보낸 링크가 계속 열리도록 남겨 두고, 공유 페이지를 바꿀 때 두 곳에 같은 파일을 올려요.

이 폴더는 앱 저장소(mysajucal-app)에서 `npm run build:share`로 만든 `dist-share`를 그대로 올린 것이에요. 직접 고치지 마세요.

`g/`는 친구 초대 궁합 전용 주소예요(1.0.42). 같은 페이지를 쓰고 카카오톡 미리보기 제목만 '우리 궁합 보기'로 달라요. 예전 긴 초대 링크(`/#gs…`)도 맨 위 페이지에서 그대로 열려요.

## 꾸미기 스티커 (`stickers/mysajucal/`)

앱의 공유 이미지 꾸미기 스티커예요. 앱 크기를 줄이려고 앱에 넣지 않고, 앱이 처음 켤 때 여기서 받아 폰에 저장해요.
`index.json`(버전 · 목록 · 파일 해시)과 `*.webp` 그림은 앱 저장소에서 `npm run pack:stickers`로 만든 `dist-stickers`를 그대로 올린 것이에요. 스티커를 더하면 앱 저장소 `stickers-web/list.json`의 version을 올리고 다시 만들어 올려요.

## 마이타로캘 공유 결과 보기 페이지 (`tarot/`)

마이타로캘 앱에서 공유한 타로 링크(`https://dusaramsplus-lab.github.io/tarot/#…`)를 여는 페이지예요. 카드 결과는 링크의 `#` 뒤에만 담겨 있고 서버로 보내지 않아요.
앱 저장소(mytarocal-app)에서 `npm run build:share`로 만든 `dist-share`를 `tarot/` 안에만 그대로 올려요. 맨 위 폴더(마이사주캘 페이지)는 건드리지 않아요.

## 마이별자리캘 공유 결과 보기 페이지 (`star/`)

마이별자리캘 앱에서 공유한 별자리 링크(`https://dusaramsplus-lab.github.io/star/#…`)와 친구 초대 궁합 링크(`https://dusaramsplus-lab.github.io/star/g/#i…`)를 여는 페이지예요.
초대 링크에는 별자리 번호(태양 · 달 · 수성 · 금성 · 화성 · 상승) · 별명 · 성별 · 30일 만료일만 담기고, 생년월일은 없어요. 친구가 넣는 생일은 친구 폰 화면에서만 계산하고 보내지 않아요.
앱 저장소(mystarcal-app)에서 `npm run build:share`로 만든 `dist-share`를 `star/` 안에만 그대로 올려요. 맨 위 폴더(마이사주캘) · `g/` · `tarot/`은 건드리지 않아요.
