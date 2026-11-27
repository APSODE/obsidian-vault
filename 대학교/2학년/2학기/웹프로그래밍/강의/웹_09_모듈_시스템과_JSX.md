---
title: 모듈 시스템과 JSX
subject: 웹프로그래밍
order: 9
tags: [웹프로그래밍, 모듈시스템, Vite, JSX]
aliases: [JavaScript 모듈과 JSX, React 기초 문법]
source: 2 모듈 시스템과 JSX.pptx
---

# 모듈 시스템과 JSX

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_07_애니메이션_Transform_Transition]] | 다음: [[웹_10_컴포넌트]]

## 한눈에 보기
- **JavaScript 모듈 시스템**은 전역 영역 오염을 막기 위해 발전했으며, React에서는 주로 **ES Modules(ESM)**의 **Named Export**와 **Default Export**를 사용함
- **Vite**는 느리고 복잡한 CRA(Webpack 기반)를 대체하는 최신 표준 빌드 도구로, ESBuild와 Rollup을 사용하며 JSX 파일에 `.jsx` 확장자를 권장함
- **JSX(JavaScript XML)**는 HTML과 JavaScript를 함께 쓰는 확장 문법으로, 브라우저 실행 전 JavaScript 코드로 변환(transpile)되며 중괄호 `{}`로 표현식을 바인딩함
- JSX 내부에서는 `if`, `for` 같은 구문(Statement)을 직접 쓸 수 없으므로, **삼항 연산자**, **단축 평가(`&&`)**, **객체 매핑** 등의 패턴으로 조건부 렌더링을 구현함

## JavaScript 모듈 시스템 (p.1~5)

### 초창기 JavaScript와 모듈화의 등장
- **초창기 방식**: 모듈 시스템이 없어 `<script>` 태그로 여러 JS 파일을 서버에 요청해 로드함
  - 로드된 코드들이 사실상 하나의 파일처럼 동작하여 **전역(global) 영역이 오염**됨
  - 서로 다른 파일의 변수나 함수가 같은 이름(예: `Script1`의 `var a`, `Script2`의 `var a`)을 가질 경우 충돌 발생 위험이 매우 높음
- **모듈화의 발전**: JS가 클라이언트뿐만 아니라 서버 사이드에서도 범용적으로 쓰이면서 핵심 과제로 부상함

| 모듈 방식 | 특징 |
|---|---|
| **CommonJS** | 한 파일을 하나의 독립적인 모듈로 보고 `require()`로 불러옴. Node.js에서 전통적으로 사용(현재는 ESM도 함께 지원) |
| **AMD(Asynchronous Module Definition)** | 브라우저 환경에서 비동기적으로 모듈을 불러오기 위한 방식 |
| **ES Modules(ESM, ECMAScript Modules)** | JavaScript 표준에 도입된 방식. `export`로 내보내고 `import`로 불러옴 |

### ES6(ES2015) 모듈 방식: Named Export vs Default Export
React에서 자주 사용하는 ES6 모듈 내보내기·불러오기 방식은 두 가지로 구분됨.

| 구분 | **Named Export(정해진 이름으로 내보내기)** | **Default Export(기본 내보내기)** |
|---|---|---|
| 내보내기 개수 | 한 파일에서 **여러 개** 가능 | 한 파일에서 **단 하나**만 가능 |
| `import` 문법 | `{}` 안에 **정확한 이름** 작성 (이름이 다르면 오류 발생) | `{}` 없이 **원하는 이름**으로 자유롭게 가져오기 가능 |
| `export` 형태 | `export 변수/함수/클래스 선언문;`<br>`export { 이름 };`<br>`export { 이름 as 다른이름 };` | `export default 선언문 또는 값;` (가장 많이 사용)<br>`export { 이름 as default };` |

> [!example] 예제
> ```javascript
> // [Named Export] math.js
> export const add = (a, b) => a + b;
> export const sub = (a, b) => a - b;
>
> // app.js
> import { add, sub } from './math.js';
> console.log(add(2, 3)); // 5
> console.log(sub(5, 2)); // 3
>
> // [Default Export] math.js
> export default function add(a, b) {
>   return a + b;
> }
>
> // app.js
> import plus from './math.js'; // 이름 자유롭게 지정 가능
> console.log(plus(2, 3)); // 5
> ```

## Vite (p.6~8)

### CRA의 문제점과 Vite의 등장
- **CRA의 문제점**
  - **느림**: 실행·빌드 시 Webpack 기반이라 매우 느림
  - **복잡함**: 내부 설정이 숨겨져 있어 커스터마이징이 어려움
  - **오래된 구조**: 최신 브라우저나 모듈 시스템과 잘 맞지 않음
- **Vite의 등장**: React를 새로 시작할 때의 표준 도구로, **ESBuild + Rollup** 같은 최신 기술이 기존 Babel과 Webpack 역할을 수행함

### Vite 프로젝트 개발 시 유의사항
- **파일 확장자**: JSX를 포함하는 파일은 `.jsx`(또는 `.tsx`) 확장자 사용을 권장함
  - Vite에서 기본 지원하며, 빌드 도구가 해당 파일에 JSX 문법이 포함되었음을 명확히 인식할 수 있음
  - React 컴포넌트 파일의 가독성과 관례 측면에서도 유리함
- **CRA vs Vite 기본 폴더 구조 비교**

| CRA 방식 | Vite 방식 |
|---|---|
| `src/App.js` | `src/App.jsx` |
| `src/index.js` | `src/main.jsx` |
| `src/components/Header.js` | `src/components/Header.jsx` |

- **`npm start` 실행 설정**: `package.json`의 `scripts`에 `"start": "vite"`를 추가하여 실행 가능함
  ```json
  "scripts": {
    "dev": "vite",
    "start": "vite",
    "build": "vite build",
    "lint": "eslint ."
  }
  ```

## JSX 개요 및 기본 문법 (p.9~15)

### JSX(JavaScript XML)란?
- **정의**: JavaScript에 XML을 추가한 확장 문법(Syntactic sugar)으로, HTML과 JavaScript를 함께 사용하고 싶을 때 사용함
- **동작 방식**: 브라우저가 직접 이해하는 표준 JS 문법이 아니므로, 실행 전에 JavaScript 코드로 **변환(transpile)**됨
- **장점 (데이터 바인딩 간편화)**
  - HTML(골격)과 JavaScript(변화할 데이터 부분)를 혼합하여 HTML 안에 JS 표현식을 바로 삽입 가능함
  - 서버 사이드 렌더링(SSR)의 JSP, Thymeleaf 같은 템플릿 엔진과 유사한 역할 수행
- **데이터 바인딩(Data Binding)**: HTML에 JavaScript **표현식(Expression)**을 끼워 넣는 것
  - **표현식**: 그 자체로 하나의 값이 될 수 있는 것 (변수 `{name}`, 연산 `{10 + 20}`, 함수 실행문 `{user.getName()}`, 삼항 연산 `{isLogin ? "Logout" : "Login"}`)
  - **구문(Statement)**: `if`, `for` 등은 값이 아니므로 JSX 내부에서 사용 불가

### JSX 기본 규칙 및 함수형 컴포넌트
- **태그는 반드시 닫기**
- **JS 표현식은 중괄호 `{}`로 감싸기**: 변수뿐만 아니라 함수의 실행 결과(`{formatName(user)}`)도 결국 하나의 값이므로 바인딩 가능함
- **함수형 컴포넌트**: 반드시 `return`을 통해 JSX를 전달하며, `return` 문이 한 줄일 경우 `()` 생략 가능함
- **인라인 스타일과 CSS 클래스**
  - 인라인 스타일: JavaScript **객체 형태**로 작성하며 속성명은 카멜 표기법 사용 (예: `style={{ color: "red", fontSize: "20px", backgroundColor: "yellow" }}`)
  - CSS 클래스: `class` 대신 `className` 속성으로 지정
- **주석**: `{/* 주석 내용 */}` 형태로 작성

### 단일 부모 요소 반환 규칙
- **이유**: **Virtual DOM**을 통해 변경 감지를 효율적으로 수행하기 위해, 컴포넌트가 반환하는 두 개 이상의 태그는 반드시 **하나의 부모 요소**로 감싸야 함 (위반 시 `JSX 식에는 부모 요소가 하나 있어야 합니다. ts(2657)` 오류 발생)

| 감싸는 방식 | 특징 |
|---|---|
| `<div>...</div>` | 가장 일반적이나, 불필요한 DOM 요소가 추가되어 다른 스타일에 의도치 않은 영향을 줄 수 있음 |
| `<Fragment>...</Fragment>` | `import { Fragment } from 'react'` 필요. DOM에 별도 엘리먼트로 추가되지 않아 **성능과 메모리 관점에서 이점** |
| `<>...</>` | `Fragment`의 단축 문법. 리액트에서만 동작하는 구문 |

## 조건부 렌더링 (p.16~20)

- **원칙**: `return`을 포함하는 `()` 안의 JSX 내부에서는 `if`, `for` 등의 제어문을 사용할 수 없음
- **기존 방식과의 차이**: 전통적인 CSS/JS에서는 DOM에 직접 접근해 `display: none` / `display: block` 등으로 제어했으나, React에서는 조건부 렌더링 패턴을 사용함
- **JSX 외부에서 `if`문 사용**: `return` 문 바깥(컴포넌트 함수 본문)에서는 일반 JS `if`문을 사용하여 조건에 따라 다른 JSX를 `return`할 수 있음

### JSX 내부에서 `if`를 대체하는 패턴

| 패턴 | 문법 / 특징 | 적합한 상황 |
|---|---|---|
| **삼항 연산자** | `조건 ? 참일 때 JSX : 거짓일 때 JSX`<br>중첩하여 다중 조건 구현 가능 | 참/거짓 두 경우 모두 각각 다른 요소를 렌더링할 때 |
| **단축 평가 (`&&`, `\|\|`)** | `조건 && <요소 />`<br>조건이 `false`를 반환하면 렌더링되지 않음 (`조건 ? 요소 : null` 대체) | 조건이 참일 때만 요소를 보여주고, 거짓이면 아무것도 렌더링하지 않을 때 |
| **객체 매핑** | 조건별 반환값(JSX 또는 텍스트)을 객체에 정의하고 `객체[키]`로 꺼내 씀 | `if - else if - else`처럼 분기가 많아 삼항 연산자 중첩 시 가독성이 떨어질 때 |

> [!example] 예제
> ```jsx
> // 1. 삼항 연산자 중첩 (p.18)
> return isMember ? (
>   lang === "KOR" ? (
>     <h1>안녕하세요, {formatName(user)}!</h1>
>   ) : (
>     <h1>Hello, {formatName(user)}!</h1>
>   )
> ) : (
>   <h1>Hello, Visitor.</h1>
> );
>
> // 2. 단축 평가 && (p.19)
> return isMember && <h1>hello, {formatName(user)}</h1>;
>
> // 3. 객체를 이용한 다중 분기 (p.20) - 태그 중복 제거 버전
> const tabUI = {
>   admin: "음식점 등록 관리",
>   company: "음식점 등록",
>   user: "음식점 조회",
> };
> function App() {
>   const memberType = "admin";
>   return <button>{tabUI[memberType]}</button>;
> }
> ```

## 시험 포인트
> [!tip] 시험
> - **Named Export vs Default Export**: 한 파일 내 내보내기 가능 개수(여러 개 vs 1개), `import` 시 `{}` 유무 및 이름 변경 가능 여부 구분
> - **JSX 내 표현식 vs 구문**: `{}` 안에 변수·연산·함수 호출·삼항 연산자는 가능하지만, `if`·`for` 구문은 불가
> - **단일 부모 요소 반환**: Virtual DOM 변경 감지를 위해 필수이며, `div` 대신 `Fragment`(`<>...</>`)를 쓰면 DOM에 추가되지 않아 스타일 간섭·메모리 낭비를 방지함
> - **조건부 렌더링 3가지 패턴**: 삼항 연산자, `&&` 단축 평가(`false` 반환 시 렌더링 안 됨), 객체 매핑(다중 분기 가독성 개선)

> [!warning] 주의
> - JSX에서 인라인 스타일은 문자열이 아니라 **중괄호 두 겹(`style={{ ... }}`)**의 JS 객체 형태로 작성하며, HTML의 `class` 대신 `className`을 사용함
> - Vite 프로젝트에서는 JSX 문법이 포함된 파일에 `.js`가 아닌 `.jsx` 확장자를 사용해야 빌드 도구가 명확히 인식함

## 관련 노트
- [[웹프로그래밍 MOC]]
- [[웹_07_Javascript_기초]]
- [[웹_02_HTML_기본태그]]
- [[웹_04_CSS기초]]
- [[웹_시험직전_핵심요약]]
