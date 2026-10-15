---
title: CSS기초
subject: 웹프로그래밍
order: 4
tags: [웹프로그래밍, CSS, 선택자]
aliases: [CSS 기초, 선택자, 캐스캐이딩]
source: 04 CSS기초 PPT (66장) — 04_CSS기초.md
---

# CSS기초

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_03_HTML_form태그]] | 다음: [[웹_05_레이아웃을_위한_스타일]]

## 한눈에 보기
- 스타일 지정 3방법: **내부**(`<style>`) / **외부**(`<link>`, 일반적) / **인라인**(`style=""`)
- 선택자: `*` · 태그 · `.class`(여러 번) · `#id`(한 번) · 그룹 `,`
- **캐스캐이딩** = ① 우선순위 ② 상속. 우선순위 **인라인 > id > 클래스 > 태그 > 전체**, 같으면 **나중 것**
- 연결 선택자: 하위(공백) · 자식(`>`) · 인접 형제(`+`) · 형제(`~`) / 속성 `[attr]`, `[attr="v"]`
- 가상 클래스 `:hover` `:focus` `:nth-child()` `:nth-of-type()` / 가상 요소 `::before` `::after`
- 텍스트: `font-family`(상속), `font-size`(px·pt·**em=부모 기준**·**rem=루트 기준**), `font-weight`(400/700), `color`, `text-align`, `text-decoration`, `font` 단축

## 스타일과 스타일 시트 (s.2~6)
- **스타일** = 꾸미기 + 요소 배치(캐릭터 스킨), 사용 편의성 결정, **반응형 웹**의 중요한 도구
- **스타일 시트** = HTML에 적용할 스타일을 일괄 정의한 것
- 형식: `선택자 { 속성: 값; 속성: 값; }` — 쌍이 여럿이면 **세미콜론**, 주석 `/* */`

| 방법 | 위치 | 특징 |
|---|---|---|
| **내부 스타일 시트** | `<head>` 안 `<style>` | 문서 안에 정리 |
| **외부 스타일 시트** | `<link href="css/style.css" rel="stylesheet">` | **일반적인 방법**, 여러 문서 공유, `<style>` 없이 `<link>`만 |
| **인라인 스타일** | 태그의 `style="속성: 값;"` | 간단하거나 특정 요소에만 |

## 선택자 (s.8~15)
| 종류 | 설명 | 기호 |
|---|---|---|
| 전체 | 모든 요소 | `*` |
| 태그 | 특정 태그 모든 요소 | `h2`, `p` |
| **클래스** | 특정 부분, **여러 요소** | `.클래스명` |
| **id** | 문서에서 **한 요소에만** | `#아이디명` |
| 그룹 | 여러 선택자에 동일 스타일 | `선택자1, 선택자2` |

- 전체 선택자: 디폴트 세팅처럼, **CSS reset**(브라우저마다 다른 기본 스타일 초기화)에 사용 — `* { margin:0; padding:0; box-sizing:border-box; }`
- 한 요소에 **클래스 여러 개** 지정 가능 (`class="redtext itext"`)
- `margin: 0 auto;` → 가로 중앙 배치(id 예제)

## 캐스캐이딩 (s.17~23)
- **CSS = Cascading Style Sheet**, Cascading = 위에서 아래로 흐름(계단식 폭포)
- 한 요소에 스타일이 여럿일 때 기준: **① 우선순위 ② 상속**

### 우선순위
**인라인 > id > 클래스 > 태그 > 전체**
- 우선순위가 같으면 **나중에 정의한 스타일**이 덮어씀 (CSS 파일 여러 개면 **나중에 링크한 파일**)
- 여러 클래스를 적용하면 **태그에 쓴 순서가 아니라 스타일 시트에 정의된 순서**가 중요

> [!example] 스타일 충돌 (s.19~20)
> ```css
> h1 { color:blue; }  #title_text { color:green; }  .heading { color:red; }
> ul { color:red; }   ul { color:darkorange; }
> ```
> - `<h1 class="heading" id="title_text">` → **id(green)가 클래스보다 우선** (슬라이드 설명문에는 ".heading이 적용"으로 적혀 있음 — 아래 주의 참고)
> - `<h1 style="color: blue;">` → **인라인** 최우선
> - `ul`은 둘 다 태그 선택자 → **나중 것 darkorange**, li로 상속(흘러내림)

> [!example] 여러 클래스 (s.21)
> `.bluetext`(먼저 정의), `.redtext`(나중 정의) → `class="bluetext redtext"`든 `class="redtext bluetext"`든 **둘 다 red**

### 상속
- 자식에 별도 지정이 없으면 부모 스타일이 전달됨 → 스타일 시트를 효율적으로
- **모든 속성이 상속되진 않음**: 글자 색·font는 상속, **배경 색·border·margin은 상속 안 됨**
- `inherit`: 부모의 **계산된 값(computed value)**으로 강제 상속 (`<p style="border: inherit">`)

## 다양한 선택자 (s.24~46)
- DOM 구조: 부모·자식, 형제 관계. 선택자 지식은 **크롤링**의 기본

| 선택자 | 표기 | 대상 |
|---|---|---|
| **하위** | `A B` (공백) | A 안 **모든 후손** B (가장 많이 사용) |
| **자식** | `A > B` | A **바로 아래 자식** B만 |
| **인접 형제** | `A + B` | A 바로 다음 형제 B **하나** |
| **형제** | `A ~ B` | A 다음 **모든** 형제 B |
| 속성 | `a[href]` | 해당 속성을 가진 요소 |
| 속성=값 | `a[target="_blank"]` | 속성 값이 일치하는 요소 |

- 조합 예: `h1#title`(h1이면서 id title), `ul li.item`(ul 후손 중 class item인 li)
- Emmet: `ul>(li>a{메뉴$})*5`, `div.box*5{box$}`

### 가상 클래스
| 표기 | 설명 |
|---|---|
| `:link` | 방문하지 않은 링크 |
| `:visited` | 방문한 링크(보통 reset) |
| `:active` | 활성화(클릭 중) |
| `:hover` | 마우스 올림 |
| `:focus` | 초점(입력창 클릭) |
| `:enabled` / `:disabled` | 사용 가능/불가 |
| `:checked` | 라디오·체크박스 선택됨 |
| `:nth-child(n)` / `:nth-last-child(n)` | 앞/뒤에서 n번째 **자식**, `an+b` 수식 가능(게시판 줄무늬) |
| `:nth-of-type(n)` | **같은 타입** 중 n번째 |
| `:first-child` / `:last-child` | 첫/마지막 자식 |
| `:first-of-type` / `:last-of-type` | 형제 중 같은 타입 첫/마지막 |
| `:only-child` / `:only-of-type` | 유일한 자식 / 그 타입이 하나뿐 |
| `:target` / `:not()` | 앵커 목적지 / 특정 요소가 아닐 때 |

> [!example] nth-child vs nth-of-type (s.40~43)
> body 자식: `div.box1`, `p`, `div.box2`, `div.box3` …
> - `div:nth-child(1)` → box1 ✓ / `div:nth-child(2)` → 2번째 자식이 **p라서 적용 ✗**
> - `div:nth-child(3)` → box2 / `div:nth-of-type(2)` → **div 중 2번째 = box2**
> - `nth-child`는 "부모의 n번째 자식이 **그 타입이면**" 적용

### 가상 요소
- `::before` / `::after`: 요소 앞/뒤에 `content` 추가 (예전 레이아웃에 많이 사용), CSS에서 요소 정의
- `::first-letter`: 첫 글자
- 콜론 1개 = **레거시**, 2개 = **CSS3**, 의미 동일
- 예: `label::before { content: "*"; color: red; }` → 필수 항목 표시

## 텍스트 꾸미기 (s.52~65)
| 속성 | 핵심 |
|---|---|
| `font-family` | 쉼표로 여러 글꼴(없으면 다음), **상속** → body에 한 번. **웹 폰트**: `@import url(...)` 후 이름 사용 |
| `font-size` | 기본 **medium**, **상속**. 절대(xx-small~xx-large), 숫자, 상대(larger, smaller, em, rem), % |
| `font-weight` | normal = **400**, bold = **700**, bolder/lighter(상속값 기준), 100~900 |
| `color` | 이름 / `#ff0000` / `rgb(0,200,0)` / `rgba(255,0,0,.3)`(알파 **1 불투명, 0 투명**). 유사: `opacity` |
| `text-align` | 수평 정렬 left/center/right/justify(`text-justify`로 간격) |
| `vertical-align` | **여러 요소 사이** 줄맞춤(한 요소 안 아님) |
| `text-decoration` | none(링크 밑줄 제거, reset) / underline / overline / line-through |
| `font-style` | normal / italic / oblique |
| `font-variant` | small-caps(소문자 → 작은 대문자) |
| `font` | 단축: **style variant weight size/line-height family 순서**, **size·family 필수** |

### 단위
| 단위 | 기준 |
|---|---|
| px | 모니터 화소 하나 |
| pt | 포인트(슬라이드: 1pt = 0.72인치로 표기) |
| **em** | **부모** 글자 크기 배율(1em = 16px 기본), 깊어지면 계산 어려움 |
| **rem** | **루트(html)** 글자 크기 배율 |

- 최근엔 반응형·모바일 고려해 **em, rem** 선호

> [!example] em vs rem (s.56)
> | 요소 | em | rem |
> |---|---|---|
> | html | 16px | 16px |
> | body 0.5 | 8px | 8px |
> | div 0.5 | **4px** | **8px** |
> | p 1 | **4px** | **16px** |

- 패턴(s.57): `html{16px}`, `h1 2.5rem = 40px`, `h2 2rem = 32px`, `p 1rem`, `small 0.875rem = 14px`

### 수직 가운데 정렬 (s.61~62)
- 한 줄: `height`와 **`line-height`를 같게**
- 부모 `display: table;` + 자식 `display: table-cell; vertical-align: middle;`
- 추천: **Flexbox** `display:flex; justify-content:center; align-items:center;`

## 실습 (s.47~50, 66)
- 메뉴: `ul { list-style-type: none; }`, `li:hover`에 배경 `#FF8D3F`·글자 `#FFFFFF`, `cursor: pointer`
- 폼: `[type=text]:focus`, `[type=submit]`, `[type=submit]:hover`
- 표: `table { border-collapse: collapse; }`, `thead th` 배경, `tbody tr:hover`, `tr:nth-child(even)` 줄무늬
- 카테고리 색은 클래스(`.red-text` 등)로

## 시험 포인트
> [!tip] 시험
> - 스타일 지정 3방법과 태그(`<style>`, `<link rel="stylesheet">`, `style=""`)
> - class(.) vs id(#), 그룹(,)
> - 우선순위 순서, 동순위면 나중 것, 여러 클래스는 정의 순서
> - 상속되는 것/안 되는 것, inherit
> - 하위/자식/인접 형제/형제 기호
> - nth-child vs nth-of-type 결과
> - em vs rem 계산, font-weight 숫자, rgba 알파, font 단축 순서

> [!warning] 주의
> - 슬라이드 s.20 설명은 "`.heading`이 적용"이라 적혀 있지만 규칙상 **id(#title_text, green)가 클래스보다 우선**. 시험에선 **우선순위 규칙** 기준으로 답하고, 슬라이드 결과 화면(그림)은 원본으로 확인할 것
> - `A + B`는 바로 다음 **하나**, `A ~ B`는 다음 **모두**
> - `div:nth-child(2)`는 "두 번째 div"가 아님
> - 배경색은 **상속 안 됨**
> - `font` 단축에서 size·family 빠지면 무효
> - 슬라이드의 "1포인트 = 0.72인치"는 오기로 보임 — 실제 1pt = **1/72인치** (보충)

## 관련 노트
- 박스 모델·배치: [[웹_05_레이아웃을_위한_스타일]]
- Flex 정렬: [[웹_06_Flexbox]]
- 폼 요소(속성 선택자 대상): [[웹_03_HTML_form태그]]
- JS에서 선택자 사용(`querySelector`): [[웹_07_Javascript_기초]]
