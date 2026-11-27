---
title: 이벤트처리와 useRef
subject: 웹프로그래밍
order: 12
tags: [웹프로그래밍, 리액트, 이벤트처리, useRef]
aliases: [이벤트 핸들링, useRef 훅]
source: 5 이벤트처리와 useRef.pptx
---

# 이벤트처리와 useRef

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_11_useState]] | 다음: [[웹_13_유용한_Hook]]

## 한눈에 보기
- React에서 `onChange`, `onClick`, `onKeyDown` 이벤트를 처리하고, `input`의 `value`를 `state`와 연결해 화면 렌더링 및 초기화를 제어함
- 여러 개의 입력을 하나의 객체 `state`와 `name` 속성, **계산된 속성 이름(Computed Property Name)** 문법으로 단일 핸들러에서 통합 관리함
- **useRef**는 리렌더링을 발생시키지 않으면서 값을 유지하거나 DOM 요소(포커스 이동, 다수 입력 값 조회 등)에 직접 접근할 때 사용함
- 정적 이미지 배치 시 `public` 폴더(URL 접근)와 `src` 폴더(모듈 `import`)의 빌드 방식 차이를 구분하고, 배열 `useRef`를 활용한 회원가입 유효성 검증을 구현함

## 이벤트 핸들링 (p.1~13)

### 기본 이벤트 처리 (p.2~7)
- `input` 입력값 관리 조건
  - 확인 버튼 클릭 시 두 개의 `input` 값 조회 및 내용 삭제 필요
  - 값이 변경될 때마다 변경된 값을 계속 저장해야 함
  - 일반 변수가 아닌 `state`로 관리해야 빈 문자열(`""`) 할당 시 화면에 반영(렌더링)됨
- **onChange 이벤트**: `e.target.value`로 입력값을 읽어 `setState` 호출
- **onClick 이벤트**: `alert`로 입력 내용을 표시하고 각 `state`를 `""`로 초기화
- **value 바인딩**: `state`만 초기화하면 화면의 `input` 값이 지워지지 않으므로 `value={username || ""}` 형태로 `input`의 `value` 속성을 `state`와 연결해야 함
- **onKeyDown 이벤트**: 두 번째 `input`에서 Enter 키 입력 시 클릭 함수 실행

```jsx
const onKeyDown = (e) => {
  if (e.key === "Enter") {
    onClick();
  }
};
```

### 여러 입력을 하나의 핸들러로 관리하기 (p.8~13)
- 입력마다 별도 `onChange` 함수를 만드는 대신, 하나의 핸들러로 리팩토링하기 위한 조건
  - `username`, `message` 등 독립된 `state`를 하나의 객체 `state`(`form`)로 묶음
  - 동일한 핸들러에서 어떤 `input`이 변경되었는지 구분하기 위해 `input`의 `name` 속성(`e.target.name`)을 식별자로 활용함
  - 객체 `state`에서 해당 `key`의 값만 수정하여 갱신함
- **계산된 속성 이름(Computed Property Name)** 문법: 대괄호(`[]`) 안에 변수나 표현식을 넣어 객체의 키 이름을 동적으로 지정함

| 일반 속성 이름 | 계산된 속성 이름 |
|---|---|
| `const key = "age";`<br>`const obj = { key: 25 };` | `const key = "age";`<br>`const obj = { [key]: 25 };` |
| 결과: `{ key: 25 }` | 결과: `{ age: 25 }` |

- 전개 연산자(`...form`)로 기존 값을 복사한 뒤 `[e.target.name]: e.target.value`로 원하는 속성만 덮어씌움

```jsx
const [form, setForm] = useState({ username: "", message: "" });

const onChange = (e) => {
  const nextForm = {
    ...form, // 기존의 form 내용을 복사
    [e.target.name]: e.target.value, // 원하는 값을 덮어 씌움
  };
  setForm(nextForm);
};
```

## useRef (p.14~20)

### useRef의 필요성과 특징 (p.15~16)
- **DOM 직접 접근이 필요한 경우**
  - 로그인 폼·설문조사처럼 `input`이 많을 때 모든 입력을 `state`로 관리하면 잦은 렌더링으로 입력이 느려져 사용자 만족도가 감소함
  - 버튼 클릭 시 다른 `input` 요소에 마우스 포커스를 이동시키는 등 이벤트 발생 대상과 무관한 DOM 요소를 조작해야 할 때 사용함
- **동작 원리 및 특징**
  - `useRef(초기값)`는 `current` 속성을 가진 객체를 반환하며, 전달한 파라미터가 `current`에 할당됨
  - 컴포넌트가 다시 렌더링되어도 `current` 속성의 값이 유실되지 않음
  - `state`와 달리 `ref` 값이 변경되어도 리렌더링이 발생하지 않음
- **주요 용도**: 1) 특정 DOM 대상을 지칭할 때, 2) `state`처럼 상태를 지속적으로 유지하되 렌더링 대상에는 포함하지 않을 때

| 구분 | `useState` | `useRef` |
|---|---|---|
| 값 변경 시 리렌더링 | 발생함 | 발생하지 않음 |
| 리렌더링 시 값 유지 | 유지됨 | 유지됨 (`current` 속성) |
| 주요 용도 | 화면에 반영되어야 하는 상태 관리 | DOM 직접 접근, 렌더링 불필요한 값 유지 |

### 단일 useRef 사용 (p.17~19)
- `useRef(null)`로 ref 객체 생성 후 대상 태그의 `ref` 속성에 연결함
- `titleInput.current.value`로 값 조회/초기화, `titleInput.current.focus()`로 포커스 이동 처리함

```jsx
const titleInput = useRef(null);
const writerInput = useRef(null);

const onClick = () => {
  console.log(titleInput.current.value);
  console.log(writerInput.current.value);
  titleInput.current.value = "";
  writerInput.current.value = "";
  titleInput.current.focus();
};

// JSX
<input ref={titleInput} name="searchTitle" placeholder="글제목" onChange={onChange} />
<input ref={writerInput} name="searchWriter" placeholder="글쓴이" onChange={onChange} />
<button onClick={onClick}>찾기</button>
```

### 여러 개의 useRef를 배열로 관리 (p.20)
- `const inputRef = useRef([]);`처럼 빈 배열을 초기값으로 두고, 콜백 형태로 각 요소를 인덱스에 할당함

```jsx
<input
  ref={(el) => { inputRef.current[0] = el; }}
  name="searchTitle"
  placeholder="글제목"
  onChange={onChange}
/>
<input
  ref={(el) => { inputRef.current[1] = el; }}
  name="searchWriter"
  placeholder="글쓴이"
  onChange={onChange}
/>
```

> [!warning] 주의
> 배열 `useRef`에 접근할 때는 `inputRef[0].current`가 아니라 `inputRef.current[0].value`처럼 `.current` 뒤에 인덱스를 붙여야 함.

## 이미지의 위치: public 폴더 vs src 폴더 (p.21)

| 구분 | `public` 폴더 | `src` 폴더 |
|---|---|---|
| 자원 성격 | **정적 자원(Static Asset)** | 모듈로 `import`되는 자원 |
| 빌드 처리 | Webpack/Vite이 건드리지 않고 그대로 `dist`/`build` 폴더로 복사 | 빌드 타임에 경로 분석 후 해시 이름으로 변환 (예: `logo.abc123.png`) |
| JS `import` | 불가능 | 가능 |
| 사용 예시 | `<img src="/images/logo.png" alt="로고" />` | `import logo from "./assets/logo.png";`<br>`<img src={logo} alt="로고" />` |

## 실습: 회원가입 폼 유효성 검증 (p.22~24)
- **요구사항**
  - 버튼을 제외한 각 입력(아이디, 비밀번호, 비밀번호확인, 이메일)에 배열 `useRef` 연결
  - `이메일인증` 버튼 클릭 시 순차적으로TAGS: 이벤트핸들링, useRef, 리액트
ALIASES: 이벤트 처리와 useRef, React 이벤트 핸들링, useRef
KEYWORDS: onChange, onClick, onKeyDown, 계산된 속성 이름, useRef, DOM 직접 접근, 콜백 ref, public vs src 폴더
=====본문=====
## 한눈에 보기
- React에서 `onChange`, `onClick`, `onKeyDown` 이벤트를 통해 사용자 입력을 **상태(state)** 로 관리하고 화면에 반영하는 방법을 다룸
- 여러 `input` 요소를 하나의 객체 state와 단일 이벤트 핸들러로 통합 관리하기 위해 `name` 속성과 **계산된 속성 이름(Computed Property Name)** 문법을 활용함
- **useRef**를 사용해 불필요한 리렌더링 없이 DOM 요소에 직접 접근(포커스 제어, 값 읽기/초기화)하거나 렌더링과 무관한 값을 유지하는 방법을 학습함
- 정적 자원을 다루는 `public` 폴더와 모듈로 `import`하는 `src` 폴더의 빌드 및 접근 방식 차이를 비교함

## 이벤트 시스템과 개별 핸들링 (p.1~7)
- **이벤트 핸들링(Event Handling)** 기본 요구사항
  - 확인 버튼 클릭 시 두 `input`의 `value`를 조회하고 내용을 삭제해야 함
  - `input` 값이 바뀔 때마다 변경된 값을 지속적으로 저장해야 함
  - 일반 변수가 아닌 **state**로 관리해야 빈 문자열(`""`) 할당 시 화면에 즉시 반영(렌더링)됨
- 주요 이벤트 처리 방식
  - `onChange`: 입력값이 변경될 때마다 `e.target.value`를 state에 저장함
  - `onClick`: 버튼 클릭 시 현재 state 값을 `alert`로 출력하고 state를 `""`로 초기화함
  - `onKeyDown`: 특정 키 입력 감지(`e.key === "Enter"`일 때 `onClick()` 실행)

> [!warning] 주의
> `onClick`에서 state를 `""`로 초기화하더라도 `<input>`에 `value={username || ""}`처럼 **value 속성을 state와 바인딩**하지 않으면 화면의 입력창 내용이 지워지지 않음.

## 여러 입력을 하나의 핸들러로 관리 (p.8~13)
- 개별 `input`마다 state와 `onChange` 함수를 따로 만드는 대신, 하나의 객체 state(`form`)와 단일 핸들러로 리팩토링함
- 통합 관리 핵심 조건
  - 독립된 state 변수(`username`, `message`)를 하나의 객체(`{ username: "", message: "" }`)로 묶음
  - 각 `input`의 `name` 속성을 식별자(`e.target.name`)로 사용하여 어떤 입력창이 변경되었는지 구분함
  - 객체 state에서 기존 값을 유지하면서 특정 key의 값만 수정해야 함
- **계산된 속성 이름(Computed Property Name)** 문법
  - 객체 리터럴에서 키를 대괄호(`[]`)로 감싸 변수나 표현식의 값을 속성 이름으로 동적 지정함

| 일반 속성 표기 | 계산된 속성 이름 표기 |
|---|---|
| `const key = "age";`<br>`const obj = { key: 25 };`<br>결과: `{ key: 25 }` | `const key = "age";`<br>`const obj = { [key]: 25 };`<br>결과: `{ age: 25 }` |

- 전개 연산자(`...`)와 계산된 속성 이름을 조합한 단일 `onChange` 핸들러 예시
```jsx
const [form, setForm] = useState({ username: "", message: "" });

const onChange = (e) => {
  const nextForm = {
    ...form, // 기존 form 내용 복사
    [e.target.name]: e.target.value, // 변경된 input의 값만 덮어쓰기
  };
  setForm(nextForm);
};
```

## useRef (p.14~20)
- **useRef**가 필요한 상황
  - 로그인 폼, 설문조사 등 `input`이 많을 때 모든 값을 state로 관리하면 입력마다 잦은 렌더링이 발생해 성능과 사용자 만족도가 저하됨
  - 버튼 클릭 시 다른 `input` 요소에 포커스를 주는 등 불가피하게 DOM에 직접 접근해야 할 때 사용함
- `useRef`의 동작 특징 및 용도
  - `current` 속성을 가진 객체를 반환하며, `useRef(초기값)`의 인자가 `current`에 할당됨
  - 컴포넌트가 재렌더링되어도 `current` 속성의 값이 유실되지 않음
  - **state와의 차이**: `ref`의 값이 변경되어도 리렌더링이 발생하지 않음
  - **주요 용도 2가지**: ① 특정 DOM 대상을 지칭할 때, ② state처럼 값을 지속적으로 유지하되 렌더링 대상에는 포함되지 않게 하고 싶을 때

| 구분 | state (`useState`) | ref (`useRef`) |
|---|---|---|
| 값 변경 시 렌더링 | 발생함 | 발생하지 않음 |
| 재렌더링 시 값 유지 | 유지됨 | 유지됨 (`current` 속성) |
| 주 용도 | 화면에 즉시 반영되어야 하는 데이터 | DOM 직접 제어, 렌더링과 무관한 값 저장 |

- 단일 요소 제어 (`Search` 예제)
  - `const titleInput = useRef(null);` 선언 후 `<input ref={titleInput} />`로 연결함
  - 이벤트 핸들러에서 `titleInput.current.value` 조회/초기화 및 `titleInput.current.focus()` 호출 가능함
- 여러 개의 `useRef`를 하나의 배열로 관리
  - `const inputRefs = useRef([]);`로 배열 초기화 후, **콜백 ref** 형태로 각 DOM 요소를 인덱스에 저장함
  - 예: `ref={(el) => (inputRefs.current[0] = el)}`

> [!note] 보충
> 배열로 `useRef`를 관리할 때 실제 요소 접근은 `inputRef.current[0].value`처럼 `current` 배열의 인덱스를 통해 접근해야 함(p.20 슬라이드 하단 코드의 `inputRef[0].current.value`는 오타이며, p.24 실습 해답의 `inputRefs.current[0].value`가 올바른 표기임).

## 이미지의 위치: public 폴더 vs src 폴더 (p.21)
- 프로젝트 내 이미지 등 자원을 두는 위치에 따라 빌드 도구(Webpack/Vite)의 처리 방식과 참조 방법이 달라짐

| 구분 | `public` 폴더 | `src` 폴더 |
|---|---|---|
| 자원 성격 | **정적 자원(Static Asset)** | 모듈로 `import`되는 자원 |
| 빌드 처리 | Webpack/Vite이 건드리지 않고 그대로 `dist`/`build` 폴더로 복사 | 빌드 타임에 경로 분석 후 해시 이름으로 변환 (`logo.abc123.png`) |
| JS `import` | 불가능 | 가능 (`import logo from "./assets/logo.png";`) |
| 사용 예시 | `<img src="/images/logo.png" alt="로고" />` (URL 접근) | `<img src={logo} alt="로고" />` |

## 실습: 회원가입 폼 유효성 검증 (p.22~24)
- **요구사항**
  - 버튼을 제외한 각 입력(아이디, 비밀번호, 비밀번호확인, 이메일)에 배열 `ref` 연결
  - `이메일인증` 버튼 클릭 시 순차적으로 유효성 검증 수행
    1. 아이디가 4자리 이상인지 확인 (`inputRefs.current[0].value.length < 4`)
    2. 비밀번호가 5자리 이상인지 확인 (`inputRefs.current[1].value.length < 5`)
    3. 비밀번호와 비밀번호확인이 일치하는지 확인 (`inputRefs.current[1].value !== inputRefs.current[2].value`)
    4. 이메일이 비어있지 않은지 확인
  - 모든 검증 통과 시 `isValidated` state를 `true`로 변경하여 이메일코드 입력 영역을 조건부 렌더링하고, 실패 시 `alert` 메시지 출력

## 시험 포인트
> [!tip] 시험
> - **state vs useRef 비교**: 둘 다 재렌더링 시 값이 유지되지만, 값 변경 시 **리렌더링 발생 여부**(state는 발생, ref는 미발생)가 핵심 차이점임
> - **다중 입력 단일 핸들러**: `...form`으로 기존 객체를 복사하고 `[e.target.name]: e.target.value`(계산된 속성 이름)로 특정 키만 갱신하는 패턴 숙지
> - **Controlled Input 초기화**: state를 `""`로 바꿔도 `<input value={state} />` 바인딩이 없으면 화면 입력값이 초기화되지 않음
> - **public vs src 폴더**: 빌드 시 해시 이름 변환 여부와 `import` 가능 여부 구분

## 관련 노트
- [[웹_11_useState]] — `useState`의 기본 동작과 상태 업데이트 원리
- [[웹_03_HTML_form태그]] — HTML `<input>`, `<label>`, `<button>` 태그 기본 구조
- [[웹_09_모듈_시스템과_JSX]] — ES 모듈 `import`/`export` 및 JSX 문법
- [[웹_10_컴포넌트]] — React 함수형 컴포넌트 구조와 렌더링
- [[웹프로그래밍 MOC]]
