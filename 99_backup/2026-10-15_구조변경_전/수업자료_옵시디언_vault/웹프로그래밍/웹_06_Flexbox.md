---
title: Flexbox와 반응형 웹
subject: 웹프로그래밍
order: 6
tags:
  - 웹프로그래밍
  - CSS
  - Flexbox
  - 반응형
aliases:
  - Flexbox
  - 미디어 쿼리
source: 06_Flexbox.md
---

# Flexbox와 반응형 웹

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_05_레이아웃을_위한_스타일]] | 다음: [[웹_07_Javascript_기초]]

## 개요
- 이전 레이아웃 방법: position, float(clear), table → Flexbox가 대체
- 구성
  - **Flex Container**: 부모 요소 (`display: flex`)
  - **Flex Item**: 자식 요소
- 속성은 컨테이너용과 아이템용으로 나뉨
- 하나의 컨테이너로 해결이 안 되면 **컨테이너 안에 컨테이너**를 넣음

## 컨테이너 속성
### display
- `display: flex`: 아이템이 가로로 배치되고 내용물 너비만큼만 차지(inline처럼), 높이는 컨테이너 높이만큼
  - **display:flex는 상속되지 않음** (float처럼 clear 불필요)
  - inline-block은 정렬된 요소에 지정하지만 flexbox는 **컨테이너에** 지정
- `display: inline-flex`: **컨테이너 자체를 inline**으로 만듦

### 축
- **메인축(Main Axis)**: 아이템이 배치되는 방향의 축
- **교차축(Cross Axis)**: 메인축에 수직

### 배치/줄바꿈
| 속성 | 값 |
|---|---|
| `flex-direction` | row(기본), column, row-reverse, column-reverse |
| `flex-wrap` | nowrap(기본), wrap, wrap-reverse |
| `flex-flow` | `flex-direction` + `flex-wrap` 단축 (순서대로) |

### 정렬
> [!important] 정렬 속성 구분
> - `justify-content`: **메인축** 방향 정렬 (한 줄 내)
> - `align-items`: **교차축** 방향 정렬 (한 줄 내)
> - `align-content`: **여러 줄** 사이의 정렬 (flex-wrap: wrap으로 두 줄 이상일 때)

- `justify-content`: flex-start, flex-end, center, space-between, space-around, space-evenly
- `align-items`: **stretch(기본값)**, flex-start, flex-end, center, baseline
  - stretch만 아이템이 교차축으로 끝까지 늘어남. 나머지는 content 높이(또는 지정 height)만큼만
- `align-content`: stretch, flex-start, flex-end, center, space-between, space-around, space-evenly
  - stretch여도 item에 height가 있으면 height 우선
- 완전 가운데: `justify-content: center` + `align-items: center`

### 텍스트가 길 때
- `white-space`, `word-break: break-all`, `overflow: hidden; text-overflow: ellipsis`

## 아이템 속성
| 속성 | 설명 |
|---|---|
| `flex-basis` | 아이템 기본 크기. row면 너비, column이면 높이. 기본 `auto`(width 값 사용). content 길이가 basis보다 길면 auto처럼 동작. 반응형은 % 권장 |
| `flex-grow` | 남는 여백을 **flex-grow 숫자 비율**로 나눠 가짐. 기본 0 |
| `flex-shrink` | 공간이 모자랄 때 줄어드는 비율. **기본값 1**. `flex-wrap: wrap`이면 적용 안 됨. 줄어들지 않게 하려면 `flex-shrink: 0` |
| `flex` | grow, shrink, basis 단축형 (`flex: 1` = `1 1 0%`) |
| `order` | **시각적** 순서 (작은 숫자가 먼저). HTML 구조는 안 바뀜 |
| `align-self` | 아이템 개별 교차축 정렬 |

### flex-shrink 계산 예 (수업 예제)
- basis 200px 아이템 4개, 컨테이너에서 넘친 너비 220px, shrink = 1, 0, 1, 2 (합 4)
- 220 ÷ 4 = 55px → 각 너비: 145, 200, 145, 90 (px)

### 자주 쓰는 패턴
- 2단 컬럼 목록: `flex-wrap: wrap` + 아이템 `flex: 1 1 40%`
- 고정폭 사이드 + 유연한 본문: aside `flex-basis: 200px; flex-shrink: 0`, article `flex-grow: 1; min-width: 200px`
- 전체 폭 제한: container `max-width: 1200px; margin: 0 auto; min-width: 600px`

## 반응형 웹 (Responsive web)
- 하나의 웹페이지가 **viewport** 크기에 따라 레이아웃/디자인이 변경되는 웹
- **적응형 웹**: 특정 viewport에만 적합 (PC/모바일 버전을 각각 제작)

| | 내용 |
|---|---|
| 장점 | 다양한 화면에서 잘 보임, 유지보수 편리, 검색엔진 최적화(SEO)에 유리, 기기 무관 URL 동일 |
| 단점 | 브라우저 호환성 문제, 성능 문제 가능, 작업량 증가 |

### 뷰포트 설정
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
- `width=device-width`: 사용자의 화면에 맞게 scaling
- `initial-scale=1.0`: 최초 로딩 시 zoom level
- 수평 스크롤링을 만들지 않는다: 큰 고정 너비 지양, `img { width: 100% }`, 비율 기반 레이아웃

### 미디어 쿼리 (CSS3)
```css
@media only screen and (max-width: 600px) { ... }
@media (width < 400px) { ... }          /* Level 4 범위 구문 */
@media (400px <= width <= 700px) { ... }
```
- 문법: `@media 연산자 | 미디어 종류 and (조건) { CSS }` (대소문자 구분 안 함)
- 미디어 종류: `print`, `screen`, `speech`, `all`(**생략 시 기본값**)
- 연산자
  - `and`: 여러 특징 결합
  - `,` (or): 또는
  - `not`: 전체 쿼리 부정
  - `only`: 미디어 쿼리를 지원하지 않는 구형 브라우저에서 쿼리 숨기기
- 조건: `min-width`, `max-width`, `width`, `height`, `orientation`(portrait/landscape), `resolution`
- 외부 파일 적용: `<link rel="stylesheet" media="..." href="">` 또는 `@import`

### Mobile First vs Desktop First
- **Mobile First**: 모바일 레이아웃을 기본값으로 → 화면이 커질 때 `min-width`로 확장
  - min-width는 **작은 화면 → 큰 화면 순**으로 작성. CSS는 뒤에 정의된 것이 덮어쓰므로 순서가 바뀌면 오동작 가능
- **Desktop First**: `max-width` 중심
- 브레이크포인트 예: 320~480(모바일), 481~768(태블릿), 769~1024(작은 노트북), 1025~1200(데스크톱), 1201~(TV 등)
- 모바일 우선이면 모바일 브레이크포인트는 따로 필요 없고 태블릿·노트북 두 개 정도

## 연결
- 이전: [[웹_05_레이아웃을_위한_스타일]] (position, float 방식)
- `window.onresize`로 창 크기 확인: [[웹_07_Javascript_기초]]
