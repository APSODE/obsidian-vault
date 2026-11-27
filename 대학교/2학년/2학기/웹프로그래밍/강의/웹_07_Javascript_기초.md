---
title: Javascript 기초
subject: 웹프로그래밍
order: 7
tags: [웹프로그래밍, JavaScript]
aliases: [JS 기초, 자바스크립트]
source: 07 JavaScript 기초 PPT (67장) — 07_Javascript_기초.md
---

# Javascript 기초

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_06_Flexbox]] | 다음: [[웹_09_모듈_시스템과_JSX]] | 같은 주차: [[웹_07_애니메이션_Transform_Transition]]

## 한눈에 보기
- JS = 웹 페이지를 **동적**으로 만드는 언어, 표준은 **ECMAScript**(ES6 = 2015), Java와 무관
- `<script>`는 **body 최하단** 또는 외부 파일 + `defer`(순서 보장) / `async`(순서 보장 X)
- `var`(재선언 O·재할당 O) / `let`(X·O) / `const`(X·X) → **const 우선**
- `+`는 문자열이 섞이면 연결, `*`는 숫자 연산 / `==`(값) vs `===`(값+타입) / 삼항 연산자 / 단축평가
- 객체(key: value), 내장 객체·DOM·BOM, Date(`getMonth()`는 **0부터**)
- 함수 = **일급 객체**, 선언식·표현식·익명·**IIFE**·**화살표 함수**, 기본값, **rest**, **클로저**
- 배열: push/pop, **spread**, **구조 분해**, `map`·`filter`·`find`
- 메모리: 원시 타입 **immutable**, 배열·객체는 **힙** 참조 → push해도 주소 불변 → `const` 가능

## 자바스크립트 (s.2)
- 웹 브라우저를 프로그래밍적으로 제어, 웹 페이지를 **동적으로 동작(interaction)**
- 1995년 **넷스케이프**에서 발명 → 브라우저마다 사용 → 표준화 필요 → **ECMA** 국제기구의 **ECMAScript Standard**
- **ES6(2015)** 널리 사용, JavaScript는 ECMAScript 규격에 맞춘 언어(**Java와 관련 없음**)

## `<script>` 위치 (s.3~6)
- 브라우저 동작: HTML 읽기 → **파싱** → **DOM 트리** → **CSSOM** 생성 → **Render 트리**(DOM + CSSOM) → 레이아웃 → **painting** → 합성
- 요청 흐름: URL·링크 → HTTP 요청 → 서버가 HTML(`Content-Type: text/html`) → 위에서부터 파싱 → 외부 리소스(`link`, `img`, `script`)를 만나면 별도 요청
- **`<script>`를 만나면 HTML 파싱 중단** → JS 다운로드·파싱 → 완료 후 HTML 파싱 계속
- 태그 사이에 두면 안 되는 이유: ① 함수 정의뿐이어도 로딩·파싱·평가 → **painting 지연** ② **DOM 생성 전에 DOM 조작 시도**
- 결론: **body 최하단**, 그러나 **파일 분리**가 바람직

| 속성 | 동작 | 실행 순서 |
|---|---|---|
| `async` | 스크립트 로드와 HTML 파싱 **동시**, 받자마자 실행 | **보장 X**(여러 파일이면 문제) |
| `defer` | 파싱 **끝난 뒤** 실행 | **정의한 순서대로** |

## 변수와 상수 (s.8~9)
| 종류 | 재선언 | 재할당 |
|---|---|---|
| `var` | O | O |
| `let` | X | O |
| `const`(ES6) | X | X |

- 큰 프로젝트에서 값을 자주 바꾸면 개발 속도·유지보수 악화 → **될 수 있으면 상수**: 우선 const, 변하는 게 자연스러우면 let

## 문자열과 타입 (s.10~11)
- 이스케이프: `\"`
- **문자열 템플릿**: 백틱 `` `It's ${price} won` `` (styled-components에서도 사용)
- 사용자 입력은 **항상 문자열** → 필요시 형 변환

| 식 | 결과 | 이유 |
|---|---|---|
| `3 + '20'` | `'320'`(문자열) | 덧셈 = 문자열 연결 |
| `2 * '20'` | `40`(숫자) | 곱셈 = 산술 |
| `typeof("40"*1)` | `"number"` | |
| `3 + 6 + "9"` | `"99"` | 왼→오: 9 + "9" |
| `3 + "6" + 9` | `"369"` | |
| `3 * "6" + 9` | `27` | |

- 간단 캐스팅: `+x` → Number / `'' + x` → String / `!!x` → Boolean
- 여러 줄 문자열: 줄 끝 `\`

## 연산자 (s.12, 22)
- `==` 동등(**값**만) / `===` 일치(**값과 타입**) / `!=`
- **삼항 연산자** `condition ? val1 : val2` — React **JSX에선 if·switch 불가** → 삼항으로 대체
- **단축평가**: 결과가 결정되면 그 지점의 값 반환

| 식 | 결과 |
|---|---|
| `"apple" \|\| "banana" \|\| "mango"` | `"apple"` |
| `"apple" && "banana" \|\| "mango"` | `"banana"` |
| `"apple" && "banana" && "mango"` | `"mango"` |

- `"use strict";`: 엄격 모드 — 선언 안 된 변수 할당(`x = 3.14`) 시 **에러**

## 객체 (s.14~20)
- **key: value pair** 모음, JS에서 가장 많이 쓰는 자료형, **JSON과 유사**
- key는 문자열(따옴표 생략 가능, 공백·특수문자는 `"the color"`처럼 필요), value는 아무 타입
- 생성: `new Object()`(constructor) / `{}`(literal)

| 동작 | 코드 |
|---|---|
| 접근 | `user.age` / `user["age"]` |
| 존재 확인 | `"age" in user` |
| 설정·추가 | `car.color = "yellow"`, `car["color"] = "red"`, `car.model = 'Fiesta'` |
| 삭제 | `delete car.brand` / `delete car['brand']` |

| 객체 분류 | 예 |
|---|---|
| **내장 객체** | String, RegExp, **Date**, **Array**, Math |
| **DOM**(문서 객체 모델) | HTML 요소를 객체로 선택해 속성·CSS 변경 |
| **BOM**(브라우저 객체 모델) | window, screen, location, history, navigation |

### Date
- `new Date()` 현재 / `new Date('December 9, 1991')` / `new Date(1991, 11, 9)` → **12월 9일**(월은 0부터)

| 메서드 | 범위 |
|---|---|
| `getFullYear()` | yyyy |
| `getMonth()` | **0~11** |
| `getDate()` | **1~31** |
| `getHours()` / `getMinutes()` / `getSeconds()` | 0~23 / 0~59 / 0~59 |
| `getMilliseconds()` | 0~999 |
| `getDay()` | **요일 0~6** |
| `getTime()` | 1970-01-01 00:00:00 UTC부터 **밀리초** |

## 함수 (s.23~35)
- React 컴포넌트 → 요즘 **함수형 컴포넌트** → 함수 이해 필요
- **일급 함수**: 함수도 객체 → **변수에 할당**, **인자로 전달**, **반환값으로 사용**, 객체 프로퍼티·배열 요소로 할당 가능
- `f()`는 호출, `f`는 함수 자체

| 정의 방식 | 형태 |
|---|---|
| 함수 선언식 | `function 이름() { }` |
| 함수 표현식 | `var 이름 = function () { };` |
| 익명 함수 | 이름 없음, 주로 **콜백** |
| **IIFE**(즉시 실행) | `(function (y) { return y*y; })(3);` — 괄호로 묶고 바로 호출 |

- `var g = function f(y){…}` → 외부에서 `f(3)`은 **에러**, `g`로 호출
- **기본값**: `function showMessage(from, text = "no text given")`
- **화살표 함수**(콜백에 자주): `(a, b) => a + b` — 한 줄이면 **중괄호·return 생략**, 여러 문장이면 `{ …; return …; }`
  - 매개변수 1개면 괄호 선택, **0개면 `()` 필수**
- **Rest parameter** `...input`: 가변 인자를 **배열로 묶음** (`fun(a, b, ...c)` → c = 나머지 배열)
- **클로저**: 생성될 당시 환경(변수)을 **기억하는 함수** — 외부 함수 종료 후에도 내부 함수가 외부 스코프(`name`, `outVar`)에 접근. 이런 값을 **state**라 하며 React `useState`와 연관

> [!example] 클로저 (s.34)
> ```js
> function outFunc(name) {
>   var outVar = 'my name is '
>   function innerFunc() { return outVar + name }
>   return innerFunc
> }
> var result = outFunc('bono')
> console.log('result: ' + result())   // result: my name is bono
> ```

## 배열 (s.36~48)
- React에서 가장 많이 쓰는 구조 = **객체를 원소로 하는 배열**
- 객체는 속성 순서 없음, 배열은 **순서 있는 collection**
- `new Array()` / `[]`, 인덱스 접근·수정·추가, `length`, `pop()`(마지막 제거·반환), `push()`(끝에 추가)
- **Spread** `...`: 묶인 값을 **개별로 나열** — `['head', ...parts, 'and', 'toes']`, 복사 `[...arr]`(slice와 유사), 병합 `[...arr1, ...arr2]`(concat 대체), 함수 인자 `addNumbers(...numbers)`, 객체 복사·갱신 `{ ...myProfile, age:"20", major:"se" }`
- **Rest vs Spread**: Rest = 값들을 **하나로 묶음**(함수 매개변수, 구조 분해 나머지) / Spread = 묶인 값을 **펼침**
- **구조 분해 할당**
  - 배열: `let [apple, orange, plum] = fruits;` (React hook에서 많이 사용)
  - 객체: `let {title, width, height} = options;` (props, 서버 응답 일부 꺼내기)
  - 중첩: `const { data: { user } } = await axios.get("/api/user");`
  - 나머지: `const { firstName, lastName, ...otherInfo } = obj;`
- 반복: `for`, `forEach`, `for…in`, `for…of`

| 메서드 | 반환 |
|---|---|
| `map(f)` | 함수 결과로 **새 배열** (JSX는 for 불가 → map) |
| `filter(f)` | 조건 만족 요소들의 **새 배열** |
| `find(f)` | 조건 만족 **첫 요소** |

> [!example] 예제
> `[1,4,9,16].map(x => x*2)` → `[2,8,18,32]` / `[1,2,3,4].filter(x => x%2==0)` → `[2,4]` / `inventory.find(item => item.quantity >= 1)` → `{name:"apples", quantity:2}`

> [!example] 실습 풀이 (s.49~52, 보충 — 슬라이드는 빈칸)
> ```js
> // 1) 삼항 + 템플릿
> const msg = login ? `${userId} ${welcomeMsg[lang]}` : logInMsg[lang]
> // 2) id 2번 like +1
> posts.map(post => post.id === selectedId ? { ...post, like: post.like + 1 } : post)
> // 3) id 3번 삭제
> posts.filter(post => post.id !== deleteId)
> // 4) gold → platinum (중첩 객체)
> complexPosts.map(p => p.writer.grade === targetGrade
>   ? { ...p, writer: { ...p.writer, grade: "platinum" } } : p)
> ```

## 메모리 모델 (s.53~67)
- **원시 타입**: 식별자 → 메모리 주소 → 값. `let newVar = myNumber`는 **같은 주소**를 가리킴
- `myNumber = myNumber + 1` → 23이 24로 바뀌는 게 아니라 **새 공간에 24** → 원시 타입은 **immutable**
- `'abc' + 'd'` → 새 원시값 `'abcd'` 할당
- **참조 타입**(배열·객체): 동적으로 생성·성장·축소, 식별자(콜 스택)에는 **힙 주소**가 저장, 실제 값은 **힙**
- `push`/`pop`은 힙의 내용만 변경, **변수의 메모리 주소는 안 변함** → `const myArray = []` 가능
- "변경"은 **메모리 주소가 변하느냐** 관점: `const importantID = 489; importantID = 100` → TypeError / `myArray = 3` → 에러
- React state가 배열일 때 push·pop은 배열(주소) 변경이 아님

> [!example] 물음 (s.54)
> `let number1 = 1; let number2 = number1; number1 = number1 + 1; console.log(number2)` → **1**
> `myArray = []`는 → **const** (push해도 주소 불변)

## 시험 포인트
> [!tip] 시험
> - ECMAScript·ES6(2015), JS ≠ Java
> - script 위치 결론, async vs defer
> - var/let/const 재선언·재할당 표
> - 문자열·숫자 혼합 연산 결과, `==` vs `===`, 단축평가 결과
> - 객체 접근·in·delete, 내장/DOM/BOM 구분
> - getMonth 0부터, getDay 요일, getTime 기준
> - 일급 함수 3가지, IIFE, 화살표 함수 생략 규칙, rest vs spread
> - 클로저 정의, map/filter/find 반환 차이
> - 원시 immutable, 배열 const 이유

> [!warning] 주의
> - 슬라이드 s.10 `3 + '20'`의 결과 "'330'"은 오기 — 실제 **`'320'`**
> - `new Date(1991, 11, 9)` = **12월** (11월 아님)
> - `filter`는 **배열**, `find`는 **요소 하나**
> - const 배열도 **push 가능**, 재할당만 불가
> - 화살표 함수에서 중괄호를 쓰면 **return 필수**

## 관련 노트
- 브라우저·HTTP 요청 흐름: [[네트_04_Chapter2_Application_Layer]]
- 선택자(DOM 선택): [[웹_04_CSS기초]]
- 애니메이션·transform: [[웹_07_애니메이션_Transform_Transition]]
- 스택·힙 메모리 구조: [[운영_03_프로세스_및_스레드]]
