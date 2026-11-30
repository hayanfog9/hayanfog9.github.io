# 시침이네 테마가게 디자인

브랜드 표기는 **시침이네 테마가게 · 무료 카톡테마**예요. 양 시침이가 바느질 가게에서 무료 카톡테마와 배경화면을 지어 나눠 줘요. 소개글에는 테마의 그림, 색, 쓰임을 적어요. 그림 제작 도구 안내는 바닥글 문구를 사용해요.

## 공통 스타일

| 용도 | 값 |
| --- | --- |
| 페이지 바탕 | `--cream` `#FFF8EE` |
| 카드 바탕 | `--paper` `#FFFCF7` |
| 본문 글자 | `--ink` `#5A4636` |
| 기본 버튼과 강조선 | `--lavender` `#C9A6D8` |
| 블로그 버튼 | `--pink` `#F4C6D6` |
| 배경화면과 아이폰 버튼 | `--mint` `#CFEADF` |

제목과 머리 띠의 가게 이름은 Google Fonts의 `Jua`, 본문은 `Noto Sans KR`을 써요. 카드 모서리는 16px, 그림과 작은 버튼은 12px이 기본이에요. 카드 그림자는 `0 3px 12px rgb(90 70 54 / 7%)`로 옅게 쓰고, 구분선은 갈색 점선으로 그려요.

아래 두 줄을 `<head>`에 넣으면 공통 색, 글꼴, 모바일 그리드를 사용할 수 있어요. 공통 CSS 경로는 사이트 루트 기준이에요.

```html
<meta name="viewport" content="width=device-width,initial-scale=1">
<link rel="stylesheet" href="/assets/sichim.css">
```

375px 화면에서 미리보기는 두 열, 기기별 다운로드는 한 열이에요. 긴 파일명과 SHA-256 값은 줄바꿈돼요. 추가 문구와 링크도 좁은 화면에서 줄바꿈되게 두고, 고정 너비나 `white-space: nowrap`은 피하세요.

## 공통 머리 띠

테마 도서관, 전체 보기, 테마 상세, 배경화면 다운로드 페이지에서 `<div class="wrap">`의 첫 요소로 넣어요. 가게 이름은 첫 화면으로 연결해요.

```html
<header class="brand-strip">
  <a class="brand-home" href="/">
    <img src="/assets/sichim-profile-800.png" alt="" width="48" height="48">
    <span><span class="brand-name">시침이네 테마가게</span><span class="brand-subtitle">무료 카톡테마</span></span>
  </a>
  <a class="btn btn--pink btn--small" href="https://blog.naver.com/hayanfog" target="_blank" rel="noopener">네이버 블로그</a>
</header>
```

첫 화면에서는 머리 띠 대신 `assets/sichim-shop-header-1500x450.jpg`과 `assets/sichim-profile-800.png`를 써요. 넓은 화면과 고해상도 화면용 머리 그림은 `assets/sichim-shop-header-3000x900.jpg`예요. 최신 카드 6개의 순서는 `talk-theme-8v2q/all.html`의 목차를 따르고, 카드 링크와 미리보기는 `talk-theme-8v2q/index.html`에서 가져와요.

## 바닥글

```html
<footer>
  <p>© 시침이네 테마가게 · 카카오와 관계없는 개인 제작물이에요 · 그림 일부는 AI 도구를 활용해 만들었어요</p>
  <p>방문 횟수 통계는 쿠키를 쓰지 않는 GoatCounter로 집계해요</p>
</footer>
```

방문 통계를 사용하는 페이지에는 안내 문구와 아래 기존 스크립트를 함께 둬요. 방문 통계를 사용하지 않는 배경화면 페이지에서는 바닥글의 첫 문장만 사용해요. 스크립트 위치는 `.wrap`을 닫은 뒤, `</body>` 앞이에요.

```html
<script data-goatcounter="https://hayanfog.goatcounter.com/count" async src="//gc.zgo.at/count.js"></script>
```

## 테마 칸 HTML

`.wrap` 안에 머리 띠, `<main>`, 바닥글을 순서대로 둬요. 테마 상세에서는 도서관 링크와 안내문 다음에 아래 칸을 넣어요. 예시의 제목, 경로, 파일 정보, ID는 실제 테마 값으로 채우세요. 같은 테마를 `all.html`에 넣을 때는 칸의 제목을 `h2`로 바꾸고 파일 경로 앞에 테마 폴더명을 붙이세요. 한 문서 안의 제목 ID와 기기별 상자의 ID는 각각 고유해야 해요.

```html
<main>
  <nav class="top" aria-label="도서관"><a href="/talk-theme-8v2q/">카톡 테마 도서관</a></nav>
  <div class="notice">
    <p>카카오와 관계없는 개인 제작물이며, 카카오톡 업데이트로 일부가 달라질 수 있습니다.</p>
    <p>갤럭시(안드로이드)는 앱 파일(APK), 아이폰은 테마 파일(.ktheme)로 따로 받아요.</p>
  </div>
  <p class="lead">갤럭시와 아이폰에서 쓸 수 있는 무료 카톡테마예요.</p>

  <section class="theme" id="theme-slug" aria-labelledby="t-theme-slug">
    <h1 id="t-theme-slug">테마 이름 (갤럭시·아이폰)</h1>
    <p class="desc">그림과 색, 화면에서 보이는 특징을 소개해요.</p>
    <div class="shots">
      <figure>
        <img src="preview-1.jpg" alt="테마 친구 목록 미리보기" width="540" height="1080" loading="lazy">
        <figcaption>친구 목록</figcaption>
      </figure>
      <figure>
        <img src="preview-2.jpg" alt="테마 채팅방 미리보기" width="540" height="1080" loading="lazy">
        <figcaption>채팅방</figcaption>
      </figure>
      <figure>
        <img src="preview-3.jpg" alt="테마 잠금 화면 미리보기" width="540" height="1080" loading="lazy">
        <figcaption>잠금 화면</figcaption>
      </figure>
      <figure>
        <img src="preview-4.jpg" alt="테마 앱 첫 화면 미리보기" width="540" height="1080" loading="lazy">
        <figcaption>테마 앱 첫 화면</figcaption>
      </figure>
    </div>
    <p class="cap">테마 그림과 색으로 그린 미리보기예요(실제 화면 캡처가 아니에요).</p>

    <div class="dev">
      <div class="devbox" aria-labelledby="gal-theme-slug">
        <h3 id="gal-theme-slug">갤럭시(안드로이드)</h3>
        <div class="dl">
          <a class="btn" href="theme-slug-1.0.0.apk" download>갤럭시판 내려받기</a>
          <small>theme-slug-1.0.0.apk</small>
        </div>
        <!-- 기존 기기 안내는 .untested, 버전·크기·SHA-256·권한·서명·패키지명은 table에 넣어요. -->
      </div>
      <div class="devbox" aria-labelledby="ios-theme-slug">
        <h3 id="ios-theme-slug">아이폰</h3>
        <div class="dl">
          <a class="btn" href="theme-slug-ios-1.0.0.ktheme" download>아이폰판 내려받기</a>
          <small>theme-slug-ios-1.0.0.ktheme</small>
        </div>
        <!-- 기존 기기 안내와 파일 정보 표를 넣어요. -->
      </div>
    </div>

    <!-- 아이콘과 배경화면이 있으면 .devbox.iconbox와 .devbox.wpbox를 추가해요. -->
  </section>

  <h2 class="sec">같은 장르 테마</h2>
  <ul>
    <li><a href="../related-theme/">비슷한 테마 이름</a></li>
  </ul>
  <!-- 갤럭시·아이폰 설치 순서, 파일 확인, 지우는 방법, 이용 안내를 이어 붙여요. -->
</main>
```

기존 페이지를 편집할 때는 내려받기 주소와 파일명, 이미지 경로, 같은 장르 링크, 목차와 제목 ID를 유지해요. 설치·삭제 순서와 기기 확인 안내도 실제 문구를 그대로 옮겨요. 완성된 상세 페이지는 아래 예시와 같은 구조예요. [파스텔 눈사람 테마](talk-theme-8v2q/pastelsnowman/index.html)
