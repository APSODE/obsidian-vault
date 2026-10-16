---
title: JavaScript 기초
subject: 웹프로그래밍
order: 7
tags:
  - 웹프로그래밍
  - JavaScript
aliases:
  - JS 기초
  - 자바스크립트
source: 07_Javascript_기초.md
---

# JavaScript 기초

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_06_Flexbox]] | 다음: [[웹_07_애니메이션_Transform_Transition]]

## 자바스크립트란
- 웹 브라우저를 프로그래밍적으로 제어, 웹 페이지를 **동적으로** 동작시키는 언어
- 1995년 넷스케이프 브라우저에서 발명 → 표준화로 **ECMAScript** (ECMA 국제기구). ES6은 2015년
- JavaScript는 ECMAScript 규격에 맞춰 개발된 언어이며 **자바와는 관련 없음**

## `<script>` 태그 위치
### 브라우저 동작 순서
HTML 읽기 → 파싱 → **DOM 트리** 생성 → (CSS의 **CSSOM**과 결합) **Render 트리** → layout → painting

- 파싱 중 `<script>`를 만나면 **파싱을 중단**하고 JS를 다운로드·파싱한 뒤 HTML 파싱을 재개 → painting 지연, DOM 생성 전에 DOM 조작을 시도할 위험
- 결론: **`<body>` 최하단**이 가장 좋음. 다만 파일 분리가 바람직

| 속성 | 동작 |
|---|---|
| `async` | 스크립트 로드와 HTML 파싱이 함께 진행. fetching 직후 곧바로 실행 → **실행 순서 보장 안 됨** |
| `defer` | HTML 파싱이 끝난 뒤 실행. 정의한 **순서대로** 실행 |

## 변수와 상수
| 종류 | 재선언 | 재할당 |
|---|---|---|
| `var` | O | O |
| `let` | X | O |
| `const` | X | X |

- 되도록 **const를 먼저** 생각하고, 값이 변하는 것이 자연스러울 때 let으로 변경

## 문자열
- 이스케이프: `\"`
- 템플릿 리터럴: 백틱(`` ` ``)과 `${변수}`
- 사용자 입력은 항상 문자열로 들어오므로 형 변환 필요

> [!example] 타입 연산 (왼쪽에서 오른쪽으로 평가)
> - `3+6+"9"` → 문자열 `"99"`
> - `3+"6"+9` → 문자열 `"369"`
> - `3*"6"+9` → 숫자 `27`
> - `3 + '20'` → 문자열 `'320'`, `2 * '20'` → 숫자 `40`
> - 덧셈은 한쪽이 문자열이면 문자열 연결, 곱셈은 숫자 연산

- 간단 형 변환: `+x` Number, `'' + x` String, `!!x` Boolean

## 연산자
- 동등 `==`: 값만 비교 / **일치 `===`: 값과 타입 모두 같을 때 true** / `!=` 같지 않다
- 삼항 연산자: `condition ? val1 : val2` — React JSX에서는 if/switch를 못 써서 삼항이 대체
- **단축평가**: 논리연산은 왼쪽부터 평가하다 결과가 결정되면 거기서 값을 선택
  - `"apple" || "banana" || "mango"` → `"apple"`
  - `"apple" && "banana" || "mango"` → `"banana"`
  - `"apple" && "banana" && "mango"` → `"mango"`

## 객체 (Object)
- **key: value 쌍**의 모음. key는 문자열(따옴표 생략 가능, 공백/특수문자는 필요), value는 어떤 타입이든 가능. JSON과 유사
- 빈 객체: `new Object()` 또는 `{}` (literal)
- 속성 접근: `user.age`(dot) / `user["age"]`(대괄호, 문자열)
- `"age" in user`: 속성 존재 여부
- 값 설정/추가: `car.color = "red"`, `car.model = 'Fiesta'`
- 삭제: `delete car.brand`
- **내장 객체**(String, RegExp, Date, Array, Math), **DOM**(문서 객체 모델), **BOM**(window, screen, location, history, navigation)

### Date 객체
- `new Date()` 현재 시간 / `new Date(1991, 11, 9)` → 12월 9일 (**월은 0부터**)
- `getMonth()`: 0~11 / `getDate()`: 1~31 / `getDay()`: 요일 0~6 / `getTime()`: 1970-01-01 00:00:00 UTC부터 경과 밀리초

> [!note] strict mode
> `"use strict";` → 선언 안 한 변수(`x = 3.14`) 사용 시 오류

## 함수
- **일급 함수(first class function)**: 함수도 객체. 변수에 할당, 인자로 전달, 반환값으로 사용 가능, 객체 프로퍼티/배열 요소로 할당 가능
- 함수 이름 뒤 `()`를 붙이면 호출, 붙이지 않으면 함수 자체

### 정의 방법
```js
function 함수명() { }                 // 선언식
var 함수명 = function () { };         // 표현식 (익명 함수)
(function () { })();                  // 즉시 실행 함수(IIFE)
let f = (a, b) => a + b;              // 화살표 함수
```
- 익명 함수: 이름 없는 함수, 주로 콜백
- **IIFE**: 선언과 동시에 실행. 함수를 괄호 `()`로 묶음
- `var g = function f(y){...}` → 외부에서 `f(3)` 호출은 에러, `g`로 호출
- 기본값 매개변수: `function showMessage(from, text = "no text given")`

### 화살표 함수
- 중괄호와 return을 생략 가능 (한 줄 expression). 중괄호를 쓰면 **명시적 return 필요**
- 매개변수가 하나면 괄호 선택, **없으면 `()` 필요**
- callback 등록에 자주 사용

### Rest parameter vs Spread
> [!important] 둘 다 `...` 이지만 의미가 반대
> - **Rest**: 나열된 값들을 **하나로 묶음** (함수 인자 `function fun(...input)`, 구조 분해 `{a, b, ...rest}`)
> - **Spread**: 묶여 있는 값들을 **개별로 나열** (`[...arr1, ...arr2]`, `{...obj, age: 20}`)

### 클로저 (closure)
- 생성될 당시의 환경(변수)을 기억하는 함수
- 외부 함수가 종료돼도 내부 함수가 외부 함수의 스코프(변수)에 접근 가능
- React의 `useState`와 연관 (handleClick이 만들어진 렌더링 시점의 count를 기억)

## 배열
- 순서가 있는 collection. 객체는 속성에 순서가 없음
- 정의: `[]`, `new Array()`, `["Apple", "Orange"]`
- 접근: `fruits[0]` / 길이: `fruits.length`
- `push()`(끝에 추가), `pop()`(끝에서 제거)
- Spread로 복사/병합: `var arr2 = [...arr]`, `arr1 = [...arr1, ...arr2]`

### 구조 분해 할당 (Destructuring)
- 배열: `let [apple, orange, plum] = fruits;` (React hook에서 많이 사용)
- 객체: `let {title, width, height} = options;` (React props, 서버 응답 처리)
- 중첩 객체: `const { data: { user } } = await axios.get(...)`

### 반복문 / 배열 메서드
| 메서드 | 설명 |
|---|---|
| `for`, `forEach`, `for...in`, `for...of` | 반복 |
| `map` | 함수 호출 결과를 모아 **새 배열** 반환 (JSX에서 for 대신 자주 사용) |
| `filter` | 조건을 만족하는 요소만 모아 **새 배열** 반환 |
| `find` | 조건을 만족하는 **첫 번째 요소** 반환 (filter는 배열, find는 요소) |

> [!example] 실습 패턴
> - 좋아요 수정: `posts.map(p => p.id === selectedId ? {...p, like: p.like + 1} : p)`
> - 삭제: `posts.filter(p => p.id !== deleteId)`
> - 중첩 수정: `map(p => p.writer.grade === targetGrade ? {...p, writer: {...p.writer, grade: "platinum"}} : p)`

## 메모리 모델
- **원시 타입(primitive)**: 값이 **변하지 않음(immutable)**. `myNumber = myNumber + 1`은 새 값이 새 메모리에 할당되는 것. 문자열 `'abc' + 'd'`도 새 값 `'abcd'` 생성. 스택(Call Stack)에 저장
  - `let n1 = 1; let n2 = n1; n1 = n1 + 1;` → `n2`는 1
- **참조 타입**: 배열과 객체. 동적으로 생성/성장/축소. 값은 **힙**에 저장되고 변수는 힙 주소를 가짐

### let vs const (핵심)
> [!important] "변경"의 의미 = 메모리 주소가 바뀌느냐
> - `const myArray = []` 후 `push`/`pop`: **주소가 안 바뀌므로 const 가능**
> - `myArray = 3` 같은 **재할당**은 에러
> - `const importantID = 489; importantID = 100` → TypeError (원시 값은 새 메모리 할당 시도)
> - 따라서 배열은 let이 아니라 **const로 선언**
> - React state가 배열일 때 push/pop으로 원소를 바꿔도 배열 자체가 바뀐 것이 아님

## 연결
- DOM 조작은 HTML 구조 이해 필요: [[웹_02_HTML_기본태그]]
- 반응형 실습의 `window.onresize`: [[웹_06_Flexbox]]
