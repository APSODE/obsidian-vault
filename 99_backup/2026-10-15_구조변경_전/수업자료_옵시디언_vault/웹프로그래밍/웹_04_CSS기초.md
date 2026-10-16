---
title: CSS 기초
subject: 웹프로그래밍
order: 4
tags:
  - 웹프로그래밍
  - CSS
  - 선택자
aliases:
  - CSS
source: 04_CSS기초.md
---

# CSS 기초

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_03_HTML_form태그]] | 다음: [[웹_05_레이아웃을_위한_스타일]]

## 스타일과 스타일 시트
- 스타일: 꾸미기 + 요소 배치. 반응형 웹을 위한 중요한 도구
- 스타일 시트: HTML에 적용할 스타일을 일괄 정의한 것
- 형식: `선택자 { 속성: 속성값; }` — 속성/값 쌍이 여럿이면 **세미콜론(;)** 으로 구분
- 주석: `/* ... */`

### 스타일 지정 방법 3가지
| 방법 | 설명 |
|---|---|
| 내부 스타일 시트 | `<head>` 안 `<style>` 태그에 정의 |
| **외부 스타일 시트** (일반적) | `<link href="style.css" rel="stylesheet">` 로 연결 (`<style>` 없이 link만) |
| 인라인 스타일 | 태그의 `style="속성: 값;"` 속성 |

## 선택자 종류
| 종류 | 기호 | 설명 |
|---|---|---|
| 전체 선택자 | `*` | 모든 요소 (CSS reset에서 주로 사용) |
| 태그 선택자 | 태그명 | 해당 태그 모든 요소 |
| 클래스 선택자 | `.이름` | 여러 요소에 적용, 한 요소에 **여러 클래스 지정 가능** |
| id 선택자 | `#이름` | 문서에서 **한 번만** |
| 그룹 선택자 | `선택자1, 선택자2` | 쉼표로 나열해 동일 스타일 적용 |

## 캐스캐이딩 (Cascading)
의미: ① 스타일 적용에 **우선순위**가 있다 ② 스타일이 **상속**된다

### 우선순위
> [!important] 인라인 > id > 클래스 > 태그 > 전체
> - 우선순위가 같으면 **나중에 명시된(정의된) 스타일이 덮어씀**
> - 여러 CSS 파일이면 나중에 링크한 파일이 우선
> - 여러 클래스를 적용할 때는 **태그에 쓴 순서가 아니라 스타일에 정의된 순서**가 중요

### 상속
- 자식에 별도 지정이 없으면 부모 스타일이 전달됨
- **모든 속성이 상속되는 것은 아님**: 글자 색(color), font는 상속되고, 배경색/border/margin은 기본적으로 상속 안 됨
- `inherit`: 부모의 계산된 값(computed value)을 강제로 상속 (예: `border: inherit`)

## 연결 선택자
요소 간 관계(DOM 구조의 부모/자식/형제)를 이용.

| 선택자 | 기호 | 의미 |
|---|---|---|
| 하위(후손) | `A B` | A 아래의 **모든** B (자식, 손자 등) — 가장 많이 사용 |
| 자식 | `A > B` | A **바로 아래** B만 |
| 인접 형제 | `A + B` | A 바로 다음 형제 B **하나** |
| 형제 | `A ~ B` | A 뒤의 **모든** 형제 B |

## 속성 선택자
- `a[href]`: 해당 속성을 가진 요소
- `a[target="_blank"]`: 속성값이 일치하는 요소
- `[type=submit]`, `[type=text]:focus` 처럼 조합 가능

## 가상 클래스 / 가상 요소
### 가상 클래스 (사용자 동작·상태)
| 표기 | 설명 |
|---|---|
| `:link` | 방문하지 않은 링크 |
| `:visited` | 방문한 링크 |
| `:active` | 활성화했을 때 |
| `:hover` | 마우스를 올렸을 때 |
| `:focus` | 초점이 맞춰졌을 때 |
| `:enabled` / `:disabled` | 사용 가능/불가능 |
| `:checked` | 라디오/체크박스 선택됨 |

### 구조 가상 클래스
- `:nth-child(n)`: 앞에서 n번째 자식 / `:nth-last-child(n)`: 뒤에서 n번째
- `an+b` 수식 사용 가능: `2n+1`(홀수), `2n`(짝수)
- `:first-child`, `:last-child`, `:only-child`
- `:first-of-type`, `:last-of-type`, `:nth-of-type(n)`, `:only-of-type`
- `:not`, `:target`

> [!warning] nth-child vs nth-of-type
> `div:nth-child(2)`는 "부모의 2번째 자식인데 그것이 div일 때"만 선택한다. 2번째 자식이 div가 아니면 적용되지 않는다. 같은 타입 중 n번째는 `:nth-of-type(n)`.

### 가상 요소
- `::before`: 요소 **앞**에 내용 추가 / `::after`: 요소 **뒤**에 내용 추가 (`content` 속성 필요)
- `::first-letter`: 첫 글자
- 콜론 하나(`:`)와 둘(`::`)은 같은 의미. 둘은 CSS3 표기이고 하나는 레거시

## 텍스트 꾸미기
| 속성 | 요점 |
|---|---|
| `font-family` | 쉼표로 여러 글꼴 지정(없을 때 대비). 상속됨. 웹 폰트는 사용자 시스템에 없어도 의도대로 표시 |
| `font-size` | 기본 medium. 절대(px, pt), 상대(em, rem, %, larger/smaller) |
| `font-weight` | normal(400), bold(700), bolder, lighter, 100~900 |
| `color` | 색 이름, `#16진수`, `rgb()`, `rgba()`(알파 0~1, 1이 불투명) |
| `text-align` | 수평 정렬 (left, center, right, justify) |
| `vertical-align` | 여러 요소 사이의 수직 줄맞춤 (한 요소 안 줄맞춤 아님) |
| `text-decoration` | none, underline, overline, line-through |
| `font-style` | normal, italic, oblique |
| `font-variant` | small-caps(소문자를 작은 대문자로) |
| `font` (단축) | style, variant, weight, size/line-height, family 순. **size와 family는 필수** |

### em vs rem
- **em**: **부모** 글자 크기 기준 배율 (깊이가 깊어질수록 계산 어려움)
- **rem**: **루트(html)** 글자 크기 기준
- html 기본 16px. 예) html=16px → body 0.5em=8px → div 0.5em=4px / rem이면 body 0.5rem=8px, div 0.5rem=8px
- 최근엔 반응형/모바일을 고려해 em, rem을 많이 사용

> [!tip] 한 줄 수직 가운데 정렬
> `line-height`를 `height`와 동일하게 + `text-align: center`. 또는 부모 `display: table`, 자식 `display: table-cell; vertical-align: middle`. 권장은 [[웹_06_Flexbox]] 또는 Grid.

## 연결
- 박스 모델/레이아웃: [[웹_05_레이아웃을_위한_스타일]]
- 변형/전환: [[웹_07_애니메이션_Transform_Transition]]
- 선택자 지식은 크롤링의 기본이 됨
