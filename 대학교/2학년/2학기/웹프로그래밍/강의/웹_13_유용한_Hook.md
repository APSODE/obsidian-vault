---
title: 유용한 Hook
subject: 웹프로그래밍
order: 13
tags: [웹프로그래밍, React, Hook, Styled-Components]
aliases: [유용한 Hook, useEffect와 최적화 Hook, Styled Components]
source: 6 유용한 Hook.pptx
---

# 유용한 Hook

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_12_이벤트처리와_useRef]] | 다음: [[웹_14_TodoList만들기]]

## 한눈에 보기
- **useEffect**를 이용해 컴포넌트 렌더링 이후 데이터 조회, 타이머 설정, 정리(cleanup) 등의 부수 효과를 제어함.
- **메모이제이션(Memoization)** 기반의 **useMemo**(연산 결과 재사용)와 **useCallback**(함수 참조 재사용)으로 불필요한 재계산과 리렌더링을 방지함.
- **Styled Components**를 사용해 CSS-in-JS 방식으로 컴포넌트를 스타일링하며, `props` 확장, 상속, `as` 속성, 애니메이션, `&` 가상 선택자, 공통 컴포넌트 관리를 구현함.

## useEffect (p.1~6)
### 개념 및 실행 시기
- 컴포넌트 렌더링 이후 Effect 함수를 실행하는 Hook임.
- 데이터 조회, 타이머 설정, 이벤트 리스너 등록 등에 활용함.
- DOM이 변할 때 실행되며, **의존성 배열(Dependency Array)** 설정에 따라 재실행 여부가 결정됨.

| 실행 시점 | 동작 내용 |
|---|---|
| **마운트(Mount)** | 컴포넌트가 처음 화면에 나타난 후 실행 |
| **업데이트(Update)** | 의존성 배열에 지정된 값이 변경되면 다시 실행 |
| **언마운트(Unmount)** | Effect 함수가 반환(`return`)한 **정리 함수(Cleanup)** 실행 |

### 파라미터와 의존성 배열 동작
- 첫 번째 파라미터: 실행할 작업을 정의하는 Effect 함수.
- 두 번째 파라미터: Effect의 재실행 조건을 지정하는 의존성 배열.

| 의존성 배열 형태 | 실행 시점 |
|---|---|
| `[]` (빈 배열) | 처음 렌더링(마운트) 후 한 번만 실행 |
| `[state]` (특정 값 지정) | 최초 실행 + 지정한 값이 이전과 달라질 때마다 실행 |
| 생략 | 모든 렌더링마다 실행 |

### 의존성 배열 비교 원리와 주의사항
- Effect 내부에서 사용하는 반응형 값(`state`, `props`, 컴포넌트 내부 선언 변수·함수 등)을 지정함.
- React는 리렌더링 시 이전 의존성 값과 현재 값을 `Object.is()`로 비교하여 달라진 경우에만 Effect를 재실행함.
- 리렌더링이 발생하는 대표적인 상황: `state` 변경, 부모 컴포넌트 리렌더링, `props` 변경.

> [!warning] 주의
> - 의존성 배열의 값이 바뀐다고 무조건 Effect가 실행되는 것이 아니라, 컴포넌트가 리렌더링된 후 비교를 거쳐 실행됨.
> - 일반 변수나 함수의 변경 자체는 React의 리렌더링을 발생시키지 않음.
> - 객체나 함수는 참조(reference)가 변경되면 다른 값으로 판단하므로 주의가 필요함.

> [!example] 예제: 타이머를 이용한 비동기 데이터 조회 및 정리 함수 (p.6)
> ```jsx
> useEffect(() => {
>   console.log("서버 데이터 요청");
>   const timer = setTimeout(handleTimer, 2000);
>   return () => clearTimeout(timer); // 언마운트 시 타이머 정리
> }, []);
> ```
>

## useMemo와 useCallback (p.7~13)
### 렌더링 발생 시점과 최적화 필요성
- React가 화면에 컴포넌트를 다시 그리는 대표적인 시점:
  - `State`가 변경되었을 때
  - `Props`가 변경되었을 때
  - 부모 컴포넌트가 변경되었을 때
  - 컴포넌트의 `key`가 변경되었을 때
- 함수형 컴포넌트의 렌더링은 함수가 다시 실행됨을 의미하므로, 변경이 불필요한 요소까지 재계산되거나 재렌더링되어 성능이 저하될 수 있음.

### useMemo (p.9~11)
- **메모이제이션(Memoization)**: 기존에 수행한 연산 결과를 저장했다가 동일한 입력이 들어오면 재활용하는 성능 최적화 기법임.
- 문법: `const calculation = useMemo(() => expensiveCalculation(count), [count]);`
  - 첫 번째 인자: 비용이 큰 연산을 수행하는 함수
  - 두 번째 인자: 변경 감지 대상(의존성 배열). 값이 같으면 이전 결과를 재사용함.

| 의존성 배열 | `useMemo` 동작 |
|---|---|
| 생략 | 렌더링할 때마다 재계산 |
| `[]` | 최초 렌더링에서 계산하고 이후 결과 계속 재사용 |
| `[num]` | `num`이 변경되면 재계산 |
| `[num, text]` | `num` 또는 `text`가 변경되면 재계산 |

> [!warning] 주의
> 의존성 배열을 `[]`로 비워두면 최초 렌더링 시점의 값(예: `num = 0`)으로 계산된 결과가 고정되어, 이후 `num`이 변경되어도 결과가 갱신되지 않음.

### useCallback (p.12~13)
- 부모 컴포넌트가 리렌더링되면 내부에 정의된 함수도 새로 생성됨 → 자식 컴포넌트에 해당 함수를 `props`로 전달할 경우, 자식의 `props`가 바뀐 것으로 인식되어 불필요한 자식 리렌더링이 발생함.
- 주로 부모에서 자식으로 함수를 `props`로 넘길 때 `React.memo`와 함께 사용하여 불필요한 리렌더링을 방지함.
  - **`useCallback`**: 의존성이 변경되지 않으면 이전 함수 참조를 재사용함.
  - **`React.memo`**: 전달받은 `props`가 이전과 동일하면 자식 컴포넌트의 리렌더링을 생략함.
- 함수 재정의 자체는 큰 오버헤드가 아니므로, `useCallback` 사용이 항상 최적화를 보장하는 것은 아님.

> [!example] 예제: useCallback + React.memo 조합 (p.13)
> ```jsx
> const handleClick = useCallback(() => {
>   console.log("clicked");
> }, []);
>
> const Child = React.memo(function Child({ onClick }) {
>   console.log("Child 렌더링");
>   return <button onClick={onClick}>자식 버튼</button>;
> });
> ```
>

## Styled Components (p.14~22)
### 설치 및 기본 문법 (p.15)
- 설치 명령어: `npm i styled-components`
- 문법: `import styled from "styled-components";` 후 `styled.tagName`에 백틱(`` ` ``)으로 CSS 작성.
  ```jsx
  const BoxOne = styled.div`
    background-color: #cf6a87;
    width: 100px;
    height: 100px;
  `;
  ```


### 확장하기: props, 상속, as 속성 (p.16~17)
- **props 전달**: 컴포넌트마다 다른 스타일 속성을 동적으로 적용함. `${(props) => props.bgColor}` 형태로 평가(evaluate) 후 CSS 문자열로 치환함.
  - 기본값 설정: `background-color: ${(props) => props.bgColor || "black"};`
- **상속**: 기존 스타일드 컴포넌트를 확장해 유사한 컴포넌트를 정의할 때 `styled(기존컴포넌트)` 사용.
  ```jsx
  const Circle = styled(Box)`
    border-radius: 50%;
  `;
  ```
- **`as` 속성**: 스타일은 유지한 채 다른 HTML 태그나 컴포넌트로 교체해 렌더링함.
  - 예: `<Button as="a" href="[https://example.com](https://example.com)">링크 버튼</Button>` → 실제 DOM에 `<a>` 태그로 렌더링됨.

### 애니메이션: keyframes와 transition (p.18~19)
- **`keyframes`**: `import { keyframes } from "styled-components";`로 불러와 단계별 애니메이션을 정의하고 `animation` 속성에 삽입함.
  ```jsx
  const CircleAnimation = keyframes`
    0% { background-color: red; }
    33% { background-color: green; }
    66% { background-color: blue; }
    100% { background-color: red; }
  `;
  const Circle = styled(Box)`
    animation: ${CircleAnimation} 3s linear infinite;
  `;
  ```
- **`transition`**: `hover`, `focus`, `active`, `props` 상태 변화 등 단순 전환 효과는 `transition` 속성만으로 구현 가능함.

### 가상 선택자와 `&` (p.20~21)
- 컴포넌트 내부의 하위 태그를 중첩하여 선택 가능함 (예: `Box` 내부의 `span { ... }`).
- **`&` 선택자**: "현재 스타일 블록이 적용되는 선택자 자신"을 가리킴.

| 작성 예시 | 해석되는 CSS 선택자 | 설명 |
|---|---|---|
| `span { &:hover { color: red; } }` | `span:hover` | `span` 자체에 마우스를 올렸을 때 |
| `&:hover span { color: blue; }` | `Box:hover span` | `Box`에 마우스를 올렸을 때 내부 `span` |
| `&.active { background: green; }` | `Button.active` | `className="active"`가 붙은 `Button` |

### 공통 컴포넌트 관리 (p.22)
- `src/styles/Common.jsx` 같은 별도 파일에 `Button`, `Container`, `Title` 등의 공통 스타일드 컴포넌트를 `export const`로 정의해 두고, 다른 컴포넌트에서 `import`하여 재사용함.

## 시험 포인트
> [!tip] 시험
> - `useEffect`의 의존성 배열 3가지 경우(`[]`, `[state]`, 생략)별 실행 시점과 언마운트 시 `return` 정리 함수(cleanup)의 역할 구분.
> - `useEffect`가 의존성 값을 비교하는 방식(`Object.is()`)과 객체/함수의 참조 변경 문제.
> - `useMemo`(연산 결과 값 메모이제이션)와 `useCallback`(함수 참조 메모이제이션)의 차이점 및 `React.memo`와 함께 쓰는 이유.
> - React 컴포넌트 리렌더링 발생 조건 4가지(`state`, `props`, 부모 변경, `key` 변경).
> - Styled Components에서 `props` 기본값 처리(`||`), 상속(`styled(Box)`), 태그 교체(`as="a"`), `&` 가상 선택자(`&:hover span` vs `span { &:hover }`)의 차이.

## 관련 노트
- [[웹_10_컴포넌트]]
- [[웹_11_useState]]
- [[웹_12_이벤트처리와_useRef]]
- [[웹_04_CSS기초]]
- [[웹_07_애니메이션_Transform_Transition]]
- [[웹프로그래밍 MOC]]
