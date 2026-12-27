# my-profile

CFD 투자자 Ryan Lee의 이름, 하는 일, 연락처를 한 장에 담은 디지털 명함·프로필 사이트입니다.

**사이트 주소:** https://chadols79-dotcom.github.io/my-profile/

## 페이지 구성

- **소개:** 이름과 직무 한 줄 소개
- **연락처·링크:** 이메일, GitHub 버튼
- **하는 일:** CFD 투자, 리츠 투자 카드

휴대폰과 PC 화면 크기에 맞춰 배치가 바뀌고, 기기의 라이트/다크 모드 설정을 따릅니다.

## 보는 방법

위 사이트 주소로 접속하거나, 저장소를 내려받아 `index.html`을 브라우저로 엽니다. 따로 설치할 것은 없습니다.

## 내용 바꾸기

`index.html`에서 `[수정]`을 검색하면 바꿀 곳을 찾을 수 있습니다.

| 바꿀 내용 | 위치 |
| --- | --- |
| 탭 제목과 검색·공유용 설명 | `<title>`, `<meta name="description">` |
| 이름과 직무 소개 | `<h1>`, `class="role"` |
| 연락처와 링크 주소 | `class="links"` 안의 `href` |
| 하는 일 카드 | `class="cards"` 안의 `<h3>`, `<p>` |

색상은 `<style>` 맨 위의 `:root`에서 바꿉니다. 다크 모드 색상은 바로 아래 `prefers-color-scheme: dark`에 따로 있습니다.

## 사용 기술

HTML과 CSS만 사용했습니다.
