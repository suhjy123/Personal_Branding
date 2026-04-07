# AI 협업 전문가 — 개인 브랜딩 랜딩 페이지

AI 활용이 막막한 직장인을 위한 개인 브랜딩 모바일 랜딩 페이지입니다.

---

## 실행 방법

별도 설치 없이 `index.html` 파일을 브라우저에서 바로 열면 됩니다.

```
index.html 더블클릭 → 기본 브라우저에서 열림
```

---

## 페이지 구성

| 섹션 | 내용 |
|---|---|
| Hero | 슬로건, 가치 제안, 커피챗 신청 버튼 |
| About | 미션 인용구, 핵심 지표 카드 |
| Topics | 3가지 콘텐츠 주제 카드 |
| CTA | 커피챗 신청 버튼 (Google Form 연결) |
| Footer | 카피라이트 |

### 콘텐츠 주제

1. **AI 워크 스마트** — 실전 AI 활용법 & 성공 사례
2. **AI 동료 만들기** — No-code/Low-code 업무 자동화
3. **AI로 데이터 인사이트 발견** — 데이터 분석 & 시각화

---

## 기술 스택

- HTML / CSS / JavaScript (순수 바닐라, 외부 라이브러리 없음)
- Google Fonts — Noto Sans KR
- CSS 변수 기반 디자인 토큰
- Intersection Observer API — 스크롤 fade-in 애니메이션
- 반응형: 모바일(< 768px) / 태블릿·PC(768px+) / 와이드(1100px+)

---

## 커스터마이징

### 커피챗 링크 변경

`index.html` 에서 아래 두 곳의 `href` 값을 교체합니다.

```html
<!-- Hero 버튼 -->
<a href="https://forms.gle/TKniXWMwYWUXFSqWA" ...>☕ 커피챗 신청하기</a>

<!-- CTA 버튼 -->
<a href="https://forms.gle/TKniXWMwYWUXFSqWA" ...>✨ 커피챗 신청하기</a>
```

### 이름 / 슬로건 변경

`index.html` 상단 Hero 섹션의 `.hero-name`, `.hero-tagline` 텍스트를 수정합니다.

### 컬러 변경

`<style>` 블록 최상단 `:root` 변수를 수정합니다.

```css
:root {
  --primary: #7c5cbf;       /* 메인 포인트 컬러 */
  --primary-light: #a78bdc; /* 연한 포인트 */
  --accent: #f472b6;        /* 강조 (핑크) */
}
```

---

## 파일 구조

```
7. pr/
└── index.html   # 전체 랜딩 페이지 (HTML + CSS + JS 단일 파일)
└── README.md
```
