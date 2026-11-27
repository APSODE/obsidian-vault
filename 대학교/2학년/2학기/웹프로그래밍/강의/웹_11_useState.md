---
title: useState
subject: 웹프로그래밍
order: 11
tags: [웹프로그래밍, 리액트, useState, 이벤트]
aliases: [상태 관리, React State, 이벤트 전파]
source: 4 useState.pptx
---

# useState

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_10_컴포넌트]] | 다음: [[웹_12_이벤트처리와_useRef]]

## 한눈에 보기
- DOM 이벤트는 **캡처링(Capturing)** → **타깃(Target)** → **버블링(Bubbling)** 순서로 전파되며, 리액트는 버블링이 기본이고 `stopPropagation()`으로 흐름을 단절함.
- **상태(State)**는 컴포넌트 내부에서 관리되는 데이터 객체로, 일반 변수와 달리 값이 변경되면 화면을 재렌더링하며 함수형 컴포넌트에서는 **훅(Hook)**인 `useState`로 관리함.
- `useState`의 Setter는 **비동기(Asynchronous)** 및 **배치(Batch)**로 동작하므로, 연속 업데이트 시 이전 상태를 인자로 받는 콜백 함수를 전달해야 함.
- 객체·배열 State는 직접 변이 시 참조가 같아 리렌더링되지 않으므로, **확산 연산자(`...`)**나 `map()` 등으로 새로운 객체·배열을 생성해 갱신함.
- 자식 컴포넌트에서 부모 컴포넌트로 데이터를 전달할 때는 부모가 정의한 **콜백 함수(Callback Function)**를 `props`로 내려주고 자식이 이를 호출함.

## 이벤트 흐름과 리액트 이벤트 (p.1~9)

### 이벤트 전파 구조 (p.2~6)
- 특정 요소(예: `button`)를 클릭하면 상위 요소(`div`, `body`, `html`)도 함께 클릭된 것으로 간주되며, 다음 3단계 모델로 전파됨.
  1. **캡처링(Capturing)** 단계: 최상위(`document` → `html` → `body`)에서 하위 요소(부모 → 자식)로 이벤트를 탐색함.
  2. **타깃(Target)** 단계: 실제 이벤트가 발생한 요소에 도달함.
  3. **버블링(Bubbling)** 단계: 타깃에서 상위 요소(자식 → 부모)로 이벤트를 전파함(버블링 지원 이벤트에 한함).

| 구분 | 캡처링 (Capturing) | 버블링 (Bubbling) |
|---|---|---|
| 전파 방향 | 부모 → 자식 (이벤트 탐색) | 자식 → 부모 (이벤트 전파) |
| JS 등록 방법 | `addEventListener("click", fn, { capture: true })` | `addEventListener("click", fn)` (기본값) |
| 실행 순서 (`one` > `two` > `three` 클릭 시) | `one` → `two` → `three` | `three` → `two` → `one` |
| 리액트 이벤트 속성 | 이벤트명 뒤에 `Capture` 추가 (예: `onClickCapture`) | 기본 동작 (예: `onClick`) |

- `target`과 `currentTarget`의 차이
  - `target`: 최초에 이벤트를 감지한 요소(발생한 이벤트와 가장 밀접한 요소).
  - `currentTarget`: 현재 이벤트 처리가 적용되고 있는 요소.

### 리액트 이벤트 처리와 흐름 단절 (p.7~8)
- 리액트에서 부모에 `onClickCapture`, 자식에 `onClick`이 있으면 캡처링(부모) → 타깃(자식) → 버블링(자식) 순으로 실행됨.
- **흐름 단절**: `e.stopPropagation()`을 호출해 버블링이나 캡처링으로 다른 요소의 이벤트까지 트리거되는 것을 방지함.

> [!example] 예제: stopPropagation() 사용 (p.8)
> ```jsx
> <div onClick={() => console.log("부모 div 클릭")}>
>   <button onClick={(e) => {
>     e.stopPropagation();
>     console.log("button 클릭");
>   }}>클릭</button>
> </div>
> // 버튼 클릭 시 "button 클릭"만 출력됨
> ```

### 주요 이벤트 종류 참고 (p.9)

| 분류 | 이벤트 | 설명 |
|---|---|---|
| 마우스 | `onmouseover` / `onmouseout` | 요소에 커서가 올라감 / 벗어남 |
| 마우스 | `onmousemove` | 요소 영역에서 커서가 움직임 |
| 마우스 | `onclick` / `ondbclick` | 요소를 클릭 / 더블클릭 |
| 키보드 | `onkeypress` | 키가 눌림 (SHIFT, ALT, CTRL, 방향키 등 기능 키 및 한글 제외) |
| 키보드 | `onkeydown` / `onkeyup` | 모든 키를 누름 / 눌렀다 뗌 |
| 기타 | `onfucus` / `onblur` | 포커스를 얻음 / 잃음 |
| 기타 | `onload` / `onunload` | 하위 요소 모두 로딩 완료 / 문서 닫기 또는 이동 |
| 기타 | `onsubmit` / `onreset` | 폼 전송 버튼 클릭 / 취소 버튼 클릭 |
| 기타 | `onresize` | 지정된 요소의 크기가 변경됨 |

## State와 useState 기본 (p.10~19)

### Component State와 Hook (p.11~12)
- **컴포넌트 상태(Component State)**: 컴포넌트 안에서 관리되는 데이터를 유지하기 위한 JS 오브젝트.
  - State 값이 변경되면 해당 State를 담고 있는 HTML을 **재렌더링(Re-rendering)**함.
  - 일반 변수는 값이 변하더라도 화면 재렌더링이 발생하지 않음.
  - 데이터를 관리한다는 점에서 Props와 유사하지만 용도가 다름.
- **훅(Hook)**: 함수형 컴포넌트에서 상태 관리 및 여러 기능을 사용할 수 있도록 리액트 16.8 버전부터 추가됨.

| 구분 | Hook 종류 |
|---|---|
| Basic Hooks | `useState()`, `useEffect()`, `useContext()` |
| Additional Hooks | `useReducer()`, `useMemo()`, `useCallback()`, `useImperativeHandle()`, `useDebugValue()`, `useRef()`, `useLayoutEffect()` |

### useState 문법과 초기값 (p.15~17)
- `react` 라이브러리에서 가져와 **구조분해 할당(Destructuring Assignment)**으로 `[상태 변수, Setter 함수]`를 받음.
  ```jsx
  import { useState } from "react";
  const [post, setPost] = useState(data);
  ```
- **초기값 설정의 중요성**
  - 초기값을 생략(`useState()`)하면 `undefined`가 되어 렌더링 시점에 바로 접근할 경우 오류 발생.
  - 명시적 초기값(`[]`, `{}`, `''`, `0`)을 지정하면 타입 확신, 렌더링 중 즉시 사용 가능, 협업 시 의도 명확화 장점이 있음.
  - 값의 형태가 아직 불확정할 때는 `useState(null)`로 초기화 후 API 응답으로 설정함.

### State 변경 원칙 (p.18~19)
- 반드시 **Setter 함수**를 통해서만 변경해야 함.
- Setter는 **값 직접 전달**(`setCount(10)`) 또는 **함수 전달**(`setCount(prevCount => prevCount + 1)`) 방식을 모두 지원함.

> [!warning] 주의: 객체 직접 변이 금지 (p.19)
> - `const newPost = post; newPost.likes += 1; setPost(newPost);`처럼 같은 객체 참조를 직접 수정하면 리액트가 `prev === next`로 판단해 리렌더링하지 않음.
> - `map`, `filter`, `{}`, `[]` 등을 이용해 **새로운 객체·배열**을 생성해 전달해야 함.

## State의 비동기 동작과 배치 처리 (p.20~22)
- `useState` 훅은 **비동기(Asynchronous)**로 동작하여, Setter를 호출해도 그 즉시 값이 변경되지 않음.
- **배치(Batch) 처리**: 모든 `setState`마다 즉각 재렌더링하면 성능 이슈가 발생하므로, 리액트는 여러 `setState` 호출을 하나로 모아 한꺼번에 처리함.
- 동일한 state에 여러 번 `setState`를 값으로 호출하면 한 배치 단위에서 **가장 마지막 `setState`만 최종 반영**됨.
  - 동기화 처리가 별도로 필요한 경우 `react-thunk`, `react-saga` 등을 이용함.
- **연속 호출 해결 방법**: 이전 state를 받아 새 state를 계산하는 **콜백 함수**를 Setter 인자로 전달하면 리액트가 이전 상태를 안전하게 전달해 모든 호출이 반영됨.

| 방식 | 코드 예시 | 연속 2회 호출 결과 |
|---|---|---|
| 값 직접 전달 | `setPageNum(pageNum + 1);`<br>`setPageNum(pageNum + 1);` | 마지막 호출만 반영 (`+1`) |
| 함수형 업데이트 | `setPageNum(prev => prev + 1);`<br>`setPageNum(prev => prev + 1);` | 이전 상태 누적 반영 (`+2`) |

## 객체 및 배열 State 관리 (p.23~28)

### 객체 State 업데이트 (p.23~25)
- 객체 State는 특정 프로퍼티만 수정하는 것이 아니라 **새로운 객체로 갈아끼워야 함**.
- `setInfo({ nFollow: info.nFollow + 1 })`처럼 일부 속성만 전달하면 기존 객체의 다른 속성(`nPosts`, `nFollower`)이 모두 유실됨.
- **확산 연산자(Spread Operator, `...`)**로 기존 객체의 속성을 복사한 뒤 변경할 속성만 재정의함.
  ```jsx
  setInfo({ ...info, nFollow: info.nFollow + 1 });
  ```
- 중괄호 `{}`는 함수 본문 정의와 객체 리터럴 정의에 모두 사용되므로 화살표 함수에서 객체를 반환할 때 괄호 `({ ... })` 작성에 주의해야 함.

### 객체 배열 State 업데이트 (p.26~28)
- 여러 게시글 객체가 담긴 배열(`posts`)을 하나의 `useState`로 관리할 때, 특정 요소만 수정하려면 `map()`으로 새 배열을 반환하며 대상 요소만 확산 연산자로 새 객체를 생성함.

> [!example] 예제: 객체 배열 내 특정 항목 좋아요 증가 (p.28)
> ```jsx
> const onClickLike = (id) => {
>   setPosts((prev) =>
>     prev.map((p) => (p.postId === id ? { ...p, likes: p.likes + 1 } : p))
>   );
> };
> ```

## 자식에서 부모로 데이터 전달 (p.29~31)
- 부모 → 자식은 `props`로 데이터를 내려주지만, 자식 → 부모는 직접 전달할 수 없음.
- **전달 절차**:
  1. 부모 컴포넌트에서 state를 갱신하는 **콜백 함수**(예: `handleMessage`)를 정의함.
  2. 해당 콜백 함수를 자식 컴포넌트의 `props`(예: `onSend={handleMessage}`)로 전달함.
  3. 자식 컴포넌트에서 이벤트 발생 시 전달받은 콜백 함수를 호출하며 데이터를 인자로 넘김(`onSend("안녕하세요, 부모님!")`).
- 부모의 `setter` 함수를 직접 전달할 수도 있으나, 의미 있는 콜백 함수를 감싸 전달하면 **컴포넌트 간 결합도가 낮아지고 확장성이 좋아짐**.

## 시험 포인트
> [!tip] 시험
> - **이벤트 전파 순서**: 캡처링(부모→자식) → 타깃 → 버블링(자식→부모). 리액트 기본은 버블링이며, 캡처링은 `onClickCapture`, 전파 차단은 `e.stopPropagation()` 사용.
> - **`target` vs `currentTarget`**: 최초 이벤트 감지 요소(`target`)와 현재 핸들러가 실행 중인 요소(`currentTarget`) 구분.
> - **일반 변수 vs State**: 일반 변수는 값이 바뀌어도 재렌더링되지 않으며, State는 반드시 Setter로 변경해야 재렌더링됨.
> - **비동기·배치 처리**: `setPageNum(pageNum + 1)`을 연속 호출하면 1만 증가하지만, `setPageNum(prev => prev + 1)` 콜백 형태는 모두 누적 반영됨.
> - **불변성 유지**: 객체·배열 State 직접 변이 시 `prev === next`로 리렌더링이 무시됨. 반드시 확산 연산자(`...`)나 `map()`으로 새 참조를 생성해야 함.
> - **자식 → 부모 데이터 전달**: 부모가 콜백 함수를 `props`로 내려주고 자식이 인자와 함께 호출하는 패턴 및 `setter` 직접 전달 대비 장점(낮은 결합도, 높은 확장성).

## 관련 노트
- [[웹프로그래밍 MOC]]
- [[웹_07_Javascript_기초]] — 이벤트 리스너, 화살표 함수, 객체·배열 문법
- [[웹_08_리액트_기초]] — 리액트 개요 및 렌더링 개념
- [[웹_09_모듈_시스템과_JSX]] — `import`/`export` 및 JSX 문법
- [[웹_10_컴포넌트]] — 함수형 컴포넌트 및 `props` 전달 구조
