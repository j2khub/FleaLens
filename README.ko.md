<p align="center"><img src="icons/icon128.png" width="88" alt="플리렌즈 아이콘"></p>

<h1 align="center">플리렌즈 (FleaLens)</h1>

<p align="center"><b>지금 보고 있는 중고 상품의 시세를 3대 중고거래 플랫폼에서 한 번에 비교합니다.</b><br>
당근, 번개장터, 중고나라의 시세를 크롬 사이드패널에서 나란히 보여 줍니다.</p>

<p align="center">
  <img alt="Chrome Manifest V3" src="https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="자체 서버 없음" src="https://img.shields.io/badge/server-none-2ea44f">
</p>

<p align="center"><a href="README.md">English</a> · <b>한국어</b> · <a href="README.ja.md">日本語</a> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center"><img src="docs/images/verdict.webp" width="860" alt="당근 상품 페이지의 플리렌즈 사이드패널: 3대 플랫폼 평균보다 21% 비싸다는 판정"></p>

## 만든 이유

같은 중고 상품이 당근, 번개장터, 중고나라에 서로 다른 가격으로 올라오는 경우가 많습니다. 가격이 적정한지 판단하려면 세 곳을 각각 검색하고 직접 비교해야 합니다. 플리렌즈는 이 검색을 대신하고, 판정 결과를 상품 옆에 보여 줍니다.

## 기능

| 기능 | 내용 |
|---|---|
| **자동 감지** | 당근, 번개장터, 중고나라의 상품 페이지와 검색 페이지에서 상품명을 읽습니다 |
| **검색어 자동 정제** | 상품명에서 브랜드, 모델, 사양을 골라 검색어를 만듭니다 |
| **시세 요약** | 플랫폼별, 전체 기준의 최저가, 평균가, 최고가 |
| **가격 판정** | 현재 상품 가격을 평균과 비교해 저렴, 적정, 비쌈을 비율과 함께 표시합니다 |
| **직접 검색** | 상품 페이지를 열지 않아도 사이드패널에서 검색어로 비교할 수 있습니다 |
| **결과 캐시** | 같은 검색을 반복 요청하지 않도록 결과를 메모리에 5분간(최대 100건) 보관합니다 |
| **테마** | 라이트, 다크, 시스템 설정 따르기 |

<p align="center"><img src="docs/images/search.webp" width="860" alt="당근 검색 결과 화면과 3대 플랫폼 시세 요약"></p>

## 개인정보

플리렌즈에는 자체 서버가 없습니다. 검색은 브라우저에서 세 플랫폼으로 직접 요청합니다. 결과는 메모리에 5분간만 보관하고, 저장하는 것은 테마 설정(`chrome.storage.local`) 하나뿐입니다. 수집하거나 외부로 보내는 정보는 없습니다. 자세한 내용은 [개인정보 처리방침](privacy-policy.html)에 있습니다.

| 권한 | 용도 |
|---|---|
| `sidePanel` | 페이지 옆에 비교 결과를 표시 |
| `tabs`, `scripting` | 현재 열린 플랫폼 페이지에서 상품명을 확인 |
| `storage` | 테마 설정 저장 |
| 당근, 번개장터, 중고나라 접근 | 이 세 사이트만 검색 |

## 소스에서 설치

1. 이 저장소를 복제하거나 내려받습니다.
2. `chrome://extensions` 에서 **개발자 모드**를 켭니다.
3. **압축해제된 확장 프로그램을 로드합니다**를 눌러 저장소 폴더를 선택합니다.
4. 당근, 번개장터, 중고나라의 상품을 열고 플리렌즈 사이드패널을 엽니다.

빌드된 스타일 파일 `dist/output.css` 가 포함되어 있습니다. 스타일을 수정한 경우에만 다시 빌드합니다.

```bash
npm install
npm run build:css
```

## 구성

| 파일 | 역할 |
|---|---|
| `content.js` | 플랫폼 페이지를 감지하고 상품명과 가격을 추출 |
| `background.js` | 서비스 워커. 세 플랫폼 검색, 가격 분석, 결과 캐시 |
| `sidepanel.html`, `sidepanel.js` | 비교 패널과 가격 판정 |
| `manifest.json` | Manifest V3 설정과 권한 |

플리렌즈는 당근, 번개장터, 중고나라와 관계가 없는 개인 프로젝트입니다. 각 사이트의 화면 구조가 바뀌면 분석 코드를 수정하기 전까지 일부 검색이 동작하지 않을 수 있습니다.

## 문의

[이슈](https://github.com/j2khub/FleaLens/issues)로 남겨 주십시오.
