---
title: Flexbox
subject: 웹프로그래밍
order: 6
tags: [웹프로그래밍, CSS, Flexbox]
aliases: [플렉스박스, 반응형 웹, 미디어 쿼리]
source: 06 Flexbox PPT (59장) — 06_Flexbox.md
---

# Flexbox

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_05_레이아웃을_위한_스타일]] | 다음: [[웹_07_Javascript_기초]]

## 한눈에 보기
- 이전 레이아웃 방법: position, float(clear), table → **Flexbox**
- 구조: 부모 **Flex Container**(`display:flex`) + 자식 **Flex Item**
- 컨테이너 속성: `flex-direction`, `flex-wrap`, `flex-flow`, `justify-content`(**메인축**), `align-items`(**교차축**), `align-content`(**여러 줄**)
- 아이템 속성: `flex-basis`(기본 크기), `flex-grow`(늘리기, 기본 0), `flex-shrink`(줄이기, 기본 1), `flex` 단축, `order`, `align-self`
- 반응형 웹: `<meta name="viewport">`, **미디어 쿼리** `@media`, break point, **Mobile First = min-width**

## 컨테이너 시작 (s.3~10)
| 컨테이너 속성 | 아이템 속성 |
|---|---|
| flex-direction, flex-wrap, flex-flow, justify-content, align-items, align-content | order, flex-grow, flex-shrink, flex-basis, flex, align-self |

- **`display: flex`**: 컨테이너에 적용하는 게 시작
  - 아이템이 **가로 배치**, 내용물 width만큼(inline처럼), height는 **컨테이너 높이만큼**
  - **상속되지 않음** → float처럼 clear 필요 없음
  - inline-block은 나열될 **요소에** 지정, flex는 **컨테이너에** 지정
- **`display: inline-flex`**: flex는 아이템을 inline처럼, inline-flex는 **컨테이너 자체를 inline**으로
  - 대안: 바깥 `.outer { display:flex; }`로 컨테이너 2개를 감싸기 (**컨테이너 안에 컨테이너**)

## 축 (s.11)
- **메인축(Main Axis)**: 아이템이 배치된 방향
- **교차축(Cross Axis)**: 메인축에 수직
- 비유: justify = **오뎅꼬치 방향**(메인축), align = **오뎅을 뜯어내는 방향**(수직축)

## 컨테이너 속성 (s.12~21)
| 속성 | 값 | 설명 |
|---|---|---|
| `flex-direction` | **row**(기본) / column / row-reverse / column-reverse | 메인축 방향 |
| `flex-wrap` | **nowrap**(기본) / wrap / wrap-reverse | 한 줄에 못 담을 때 줄바꿈 (부모 width 지정 시) |
| `flex-flow` | `row wrap` | **direction + wrap 순서** 단축 |
| `justify-content` | **flex-start** / flex-end / center / space-between / space-around / space-evenly | **메인축** 정렬, 아이템 전체를 한 덩어리로 |
| `align-items` | **stretch**(기본) / flex-start / flex-end / center / baseline | **교차축** 정렬 |
| `align-content` | stretch / flex-start / flex-end / center / space-between / space-around / space-evenly | **wrap으로 여러 줄**일 때 줄 사이 배치 |

- `align-items: stretch`만 교차축 끝까지 늘어남, 나머지는 content 높이(또는 지정 높이)만큼 → 필요하면 컨테이너 높이 + 아이템 `height:100%`
- `align-content: stretch`여도 아이템에 height가 있으면 **height가 우선**
- **정가운데**: `justify-content: center` + `align-items: center`

| 상황 | 속성 |
|---|---|
| 한 줄, 주축 정렬 | `justify-content` |
| 한 줄, 교차축 정렬 | `align-items` |
| 여러 줄, 줄과 줄 사이 | `align-content` |

### 긴 텍스트 처리 (s.14)
- `white-space`: 공백 문자 처리
- `word-break: break-all`: 블록 가로 크기에 맞춰 줄바꿈
- `overflow: hidden; text-overflow: ellipsis;`: 긴 문자열 **…**로 자르기

## 아이템 속성 (s.23~32)
### flex-basis — 기본 크기
- row면 **너비**, column이면 **높이**
- `auto`(기본): 아이템의 width 사용 / `content`: 내용 크기(width 미지정과 같음) / `0`, `50%`, `300px`, `10rem`
- 반응형은 **%** 권장
- `flex-basis: 100px` → 100px 안 되는 AAA·CCC는 100px로 **늘어나고**, 내용이 더 긴 BBB는 **내용 길이만큼**(auto처럼) / `width: 100px`은 BBB도 100px로 고정

### flex-grow — 늘리기
- 남는 여백을 어떻게 분배할지, **flex-basis보다 커질 수 있는지** 결정
- **기본값 0**, 0보다 크면 유연한 박스
- 숫자 = **basis를 제외한 여백을 grow 비율로 나눔**
- 예 (s.26): basis 100px, grow `1, 1, 0, 2` → 여백을 1:1:0:2로 분배, 3번째는 100px 유지

### flex-shrink — 줄이기
- 아이템 기본 크기 합 > 컨테이너일 때 줄어드는 비율, **flex-basis보다 작아질 수 있는지**
- **기본값 1** → 따로 안 써도 줄어듦, **안 줄게 하려면 `flex-shrink: 0`**(고정폭 컬럼)
- **`flex-wrap: wrap`이면 적용 안 됨**(nowrap일 때만 의미)

> [!example] flex-shrink 계산 (s.28~29)
> `.layout { max-width:600px }`, `.flexbox { padding:10px }`, 아이템 4개 `flex-basis:200px`
> - 넘친 너비 = 800 − 580 = **220px** (패딩도 넘어간 것으로 간주)
> - 모두 shrink 1 → 220/4 = 55 → 각 **145px**
> - shrink `1, 0, 1, 2` → 합 4 → 단위 55px → **145, 200, 145, 90px**

### flex 단축 (s.30~31)
| 표기 | 의미 |
|---|---|
| `flex: 1` | grow 1, shrink 1, **basis 0%** |
| `flex: 1 1 auto` | grow 1, shrink 1, basis auto |
| `flex: 1 500px` | grow 1, shrink 1, basis 500px |

- 2단 컬럼 사각형 목록: 컨테이너 `flex-wrap: wrap` + 아이템 `flex: 1 1 40%`

### order (s.32)
- **시각적** 나열 순서, **작은 숫자가 먼저**
- HTML 구조 자체는 안 바뀜 (모바일/PC 순서 변경에 활용)

## 실습 (s.33~38)
> [!example] 실습 1: 메뉴를 flex로
> `.hd_fixed { max-width:1170px; margin:10px auto; }` → `.hd_content { display:flex; height:90px; }` → `.logo { width:170px; line-height:90px; }` → `.gnb_menu { width:900px; margin:0 auto; }` → `.gnb_menu ul { display:flex; justify-content:center; height:100%; }` → `li { width:13%; line-height:90px; }` (100/7 ≈ 14.28)

> [!example] 실습 2: 페이지 레이아웃
> - 요구: 1200px 넘으면 안 늘고 가운데 / 600px 아래로 안 줄어듦 / aside 200px 고정 / article은 늘고 줄되 200px 이하 X
> ```css
> .container { max-width:1200px; min-width:600px; margin:0 auto; }
> .row { display:flex; height:300px; }
> aside { flex-basis:200px; flex-shrink:0; }
> article { flex-grow:1; flex-shrink:1; min-width:200px; }
> ```

## 반응형 웹 (s.40~43)
- **반응형 웹**: 화면 크기(viewport)에 따라 레이아웃·디자인이 적절히 변경되는 **하나의** 웹페이지 (보통 2~3단, 전부 반응형일 필요 없음)
- **적응형 웹**: 특정 viewport용으로 PC·모바일 **각각** 제작

| 장점 | 단점 |
|---|---|
| 화면 크기·해상도와 무관하게 잘 보임 | 브라우저 호환성 문제 |
| **유지보수 편리**(적응형은 여러 번 수정) | 성능 문제 가능 |
| **검색엔진 최적화(SEO)**: 어디서든 URL 동일 (적응형은 다른 사이트로 인식될 수 있음) | 작업량 증가 |

- **뷰포트**: 사용자에게 보이는 영역(body 콘텐츠 표시 영역), 기기마다 다름. **모든 페이지에**
  ```html
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  ```
  - `width=device-width`: 화면에 맞게 scaling / `initial-scale=1.0`: 최초 zoom-level
- 주의: **수평 스크롤 만들지 말 것** — 큰 고정폭 요소 금지, 미디어 쿼리 사용, **%** 비율 레이아웃(`img { width:100%; }`), absolute 같은 고정 설정 조심
- **Mobile First**: 모바일이 가장 중요한 접근 방식, PC용을 모바일에서 repainting하면 느림

## 미디어 쿼리 (s.44~59)
- CSS3 기술, `@media` 조건을 만족하는 장치에서만 CSS 블록 적용
- 문법(대소문자 구분 X): `@media [연산자] [미디어 종류] and (조건) { CSS }`
- 미디어 종류: **print**(인쇄·미리보기) / **screen** / speech(음성 합성) / **all**(생략 시 기본)

| 연산자 | 의미 |
|---|---|
| `and` | 여러 조건 결합 |
| `,` | or |
| `not` | 전체 쿼리 부정 |
| `only` | 미디어 쿼리 **미지원 구형 브라우저**가 스타일 적용하지 않게(요즘 거의 안 씀) |

- 조건: `min-width`, `max-width`, `width`, `height`, `orientation`(portrait 세로 / landscape 가로), `resolution`
- Level 4 범위 구문: `@media (height > 600px)`, `@media (400px <= width <= 700px)`
- 적용 방법: CSS 안 `@media`, `<link rel="stylesheet" media="screen and (color)" href="...">`, `@import url("style.css")`

> [!example] 조건 해석 (s.48~49)
> - `@media all and (min-width:768px) and (max-width:1024px)` → 768 이상 **그리고** 1024 이하
> - `@media all and (width:768px), (width:1024px)` → 768 **또는** 1024
> - `@media not all and (min-width:768px) and (max-width:1024px)` → 그 범위가 **아니면**
> - `@media (min-width:700px), print and (orientation:landscape)` → 모든 장치 700 이상 **또는** 프린터 가로

| Break point | 대상 |
|---|---|
| 320~480px | Mobile |
| 481~768px | iPad, Tablet |
| 769~1024px | 작은 화면, 노트북 |
| 1025~1200px | Desktop |
| 1201px~ | 초대형, TV |

- **min-width 방식 = 작은 화면 → 큰 화면 순**으로 정의(나중 것이 덮어쓰므로 순서 중요)
- **Mobile First → min-width 중심**, Desktop First → max-width 중심
- Mobile First면 모바일용 break point 불필요, 태블릿·노트북 **2개**면 충분
- flex, grid, `clamp()`, %, rem, vw를 잘 쓰면 미디어 쿼리를 많이 안 넣어도 됨

> [!example] 실습 (s.56~58)
> 기본: 3열 flex(`flex:33%`) / `600px <= width < 800px`: `flex-direction:column`, order 2·1·3 / `width < 600px`: column, order 2·1, 3번 `display:none`
> JS: `window.onresize`로 `innerHeight`·`innerWidth` 표시

## 시험 포인트
> [!tip] 시험
> - 컨테이너 속성 vs 아이템 속성 구분
> - justify-content(메인축) / align-items(교차축) / align-content(여러 줄)
> - flex-direction에 따라 축이 바뀜
> - grow 기본 0, shrink 기본 1, `flex:1`의 basis는 0%
> - flex-shrink 계산, wrap이면 shrink 무효
> - order는 시각적 순서만
> - viewport meta 내용, 반응형 vs 적응형, SEO
> - 미디어 쿼리 연산자·종류, Mobile First = min-width

> [!warning] 주의
> - `flex-direction: column`이면 justify-content가 **세로**, align-items가 **가로**
> - `display:flex`는 **컨테이너**에, 자식에게 상속 X
> - `flex-basis`는 내용이 더 길면 auto처럼 늘어남(width는 고정)
> - `align-content`는 **한 줄이면 효과 없음**(wrap 필요)
> - min-width 쿼리는 **작은 것부터** 써야 덮어쓰기가 올바름

## 관련 노트
- position·float 등 이전 방식: [[웹_05_레이아웃을_위한_스타일]]
- 수직 가운데 정렬 대안: [[웹_04_CSS기초]]
- window 이벤트(onresize): [[웹_07_Javascript_기초]]
