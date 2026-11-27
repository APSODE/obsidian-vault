---
title: TodoList만들기
subject: 웹프로그래밍
order: 14
tags: [웹프로그래밍, React, TodoList, 컴포넌트실습]
aliases: [Todo 앱 만들기, 리액트 TodoList, 일정 관리 앱]
source: 7 TodoList만들기.pptx
---

# TodoList만들기

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_13_유용한_Hook]] | 다음: [[웹_15_비동기처리]]

## 한눈에 보기
- Vite로 리액트 프로젝트를 생성하고 `styled-components`와 `react-icons`를 활용해 일정 관리(Todo) 앱의 UI를 구성함.
- 앱 구조를 `TodoTemplate`, `TodoInsert`, `TodoList`, `TodoListItem` 컴포넌트로 분리하고 `children`과 `props`로 데이터와 함수를 전달함.
- `useState`로 `todos` 배열 상태를 관리하며, `map` 렌더링 시 고유한 `key`를 부여하고 `concat`·`map`·`filter`로 불변성을 유지하며 CRUD 기능을 구현함.
- `useRef`로 새 항목의 `id`를 관리하고, `onSubmit`의 `e.preventDefault()`와 삭제 버튼의 `e.stopPropagation()`으로 브라우저 기본 동작 및 이벤트 버블링을 제어함.

## 프로젝트 준비 및 레이아웃 구성 (p.1~4)
- **프로젝트 생성 및 패키지 설치**
  - Vite 기반 리액트 프로젝트 생성: `npm create vite@latest todo -- --template react`
  - **Styled Components** 설치: `npm install styled-components`
  - `App.css`를 제거하고 `index.css`의 `body`에 `margin: 0; padding: 0; box-sizing: border-box; background: #e9ecef;` 설정 후 `App` 컴포넌트를 초기화함.
- **`TodoTemplate` 컴포넌트 (`src/components/TodoTemplate.jsx`)**
  - 화면 중앙 정렬(`width: 512px; margin-left: auto; margin-right: auto; margin-top: 6rem; border-radius: 4px; overflow: hidden;`) 컨테이너(`AppContainer`)와 상단 타이틀(`Title`, 배경 `#22b8cf`)을 구성함.
  - **`children` prop**: 컴포넌트 태그 사이에 들어가는 내부 JSX 내용을 그대로 렌더링하는 데 사용함 (`<TodoTemplate>...</TodoTemplate>`).

## UI 컴포넌트 구현: TodoInsert·TodoList·TodoListItem (p.5~11)
- **`react-icons` 활용**
  - 리액트에서 아이콘을 빠르게 사용하기 위한 라이브러리 (`npm install react-icons`).
  - Material Design 아이콘(`react-icons/md`)에서 `MdAdd`, `MdCheckBoxOutlineBlank`, `MdCheckBox`, `MdRemoveCircleOutline` 등을 `import`하여 컴포넌트처럼 사용함.
- **`TodoInsert` 컴포넌트 (`src/components/TodoInsert.jsx`)**
  - `styled.form`으로 `input`과 `button(type="submit")`을 `display: flex; justify-content: space-between;`으로 배치함.
  - `cursor: pointer;`로 마우스가 올라갔을 때 포인터 모양을 설정하고, `&:placeholder`, `&:hover`, `transition`으로 스타일을 지정함.
- **`border`와 `outline`의 차이**

| 속성 | 특징 | 레이아웃 영역 영향 |
|---|---|---|
| **`border`** | 가장 많이 사용하는 테두리 속성, 브라우저 간 동일 적용, 두께만큼 박스 전체 크기가 늘어남 | 있음 |
| **`outline`** | 외곽선 속성, 박스 크기를 늘리지 않고 레이아웃 완성 후 테두리만 표시함 | 없음 |

- **`TodoListItem` 및 `TodoList` 컴포넌트**
  - `TodoListItem.jsx`: `TodoListItemDiv` 내부에 `CheckBoxDiv`(`flex: 1`로 차지할 수 있는 영역 모두 차지)와 `RemoveDiv`를 배치함.
  - 가상 선택자 활용: `&:nth-child(even)`(짝수 항목 배경 `#f8f9fa`), `&:not(:first-child)`(첫 번째 외 항목 상단 `border-top` 적용).
  - `TodoList.jsx`: 여러 개의 `TodoListItem`을 감싸 렌더링하며, `App.js`의 `TodoTemplate` 내부에 `TodoInsert`와 함께 배치함.

## 상태 관리와 리스트 렌더링 (p.12~16)
- **`App`에서 `todos` 상태 관리**
  - `initData` 배열(각 객체는 `id`, `text`, `checked` 속성 보유)을 `useState(initData)`로 관리하고 `<TodoList todos="{todos}"/>`로 전달함.
- **`map()`을 이용한 리스트 렌더링과 `key` prop**
  - `TodoList`에서 `todos.map((todo) => <TodoListItem key="{todo.id}" todo="{todo}"/>)` 형태로 배열을 컴포넌트 리스트로 변환함.
  - **`key` prop 부여 이유**: React가 어떤 항목을 변경·추가·삭제할지 고유하게 식별하도록 도움. `key`가 없으면 DOM 비교 시 리스트를 처음부터 하나씩 확인해야 함.
  - **고유값 선택 기준**: DB 기본키처럼 고유한 `data.id` 사용을 권장함. 고유값이 없을 때 `index`를 쓸 수 있으나, **순서가 바뀔 수 있는 경우 `index` 사용은 권장하지 않음**.
- **조건부 렌더링 및 `styled-components` 동적 스타일링**
  - `TodoListItem`에서 `todo.checked` 값에 따라 `<MdCheckBox/>` 또는 `<MdCheckBoxOutlineBlank/>`를 삼항 연산자로 렌더링함.
  - `<CheckBoxDiv checked="{todo.checked}">`로 `props`를 넘기고, 스타일 내부에서 `text-decoration: ${(props) => (props.checked ? "line-through" : "none")};`로 완료 항목에 취소선을 적용함.

## 기능 구현: 체크·추가·삭제 (p.17~24)

### 체크 상태 토글 (p.17~18)
- `App` → `TodoList` → `TodoListItem` 순으로 `setTodos`를 `props`로 전달함.
- `TodoListItem`의 `onChecked` 함수에서 `prev.map()`을 사용해 클릭된 `todo.id`와 일치하는 항목만 `{ ...t, checked: !t.checked }`로 새 객체를 반환하여 상태를 갱신함.

### 항목 추가 기능 (p.19~23)
- **`TodoInsert` 입력 상태 관리**: `useState("")`로 `value`를 관리하고 `useCallback`으로 `onChange` 핸들러를 작성하여 `input`의 `value`와 `onChange`에 연결함.
- **React Developer Tools**: 브라우저 확장 프로그램을 통해 콘솔 출력(`console.log`) 없이 개발자 도구의 `Components` 탭에서 컴포넌트 트리, `props`, `hooks`(State, Callback 등)를 실시간 확인할 수 있음.
- **`App`의 `onInsert` 구현**
  - `const nextId = useRef(4);`로 렌더링과 무관하게 유지되는 고유 ID 값을 관리함.
  - 새 객체 생성 시 **객체 리터럴 단축 속성명(Object Property Shorthand)** (`{ id: nextId.current, text, checked: false }`)을 사용함.
  - `setTodos(todos.concat(todo))`로 배열에 새 항목을 추가하고 `nextId.current += 1;`로 증가시킴.
- **`onSubmit` 이벤트 처리 (`TodoInsert`)**
  - `form`의 `onSubmit`에 연결하면 버튼 클릭뿐 아니라 `input`에서 `Enter` 키 입력 시에도 동작하여 `onClick`보다 사용자 편의성이 높음.
  - `onInsert(value)` 호출 후 `setValue("")`로 입력창을 초기화하고, `e.preventDefault()`를 호출해 `submit` 시 발생하는 브라우저 새로고침을 방지함.
- **항목 추가 전체 흐름**
  1. `TodoInsert`: 사용자가 값을 입력함.
  2. `TodoInsert`: 추가 버튼 클릭(또는 Enter 입력)으로 `onSubmit` 발생.
  3. `TodoInsert`: `props`로 전달받은 `onInsert(value)` 호출.
  4. `App`: `onInsert` 실행 → `setTodos`로 `todos` 배열에 새 항목 추가.
  5. `App`: `todos` 상태가 변경되었으므로 이를 전달받는 `TodoList` 갱신.
  6. `TodoList`: `map`을 통해 `TodoListItem`을 생성하여 화면에 렌더링함.

### 항목 삭제 기능 (p.24)
- **배열 내장 함수 `filter`**: 특정 조건을 만족하는 요소만 추출해 새 배열을 반환함.
- **`onRemove` 구현 (`TodoListItem`)**
  ```jsx
  const onRemove = (e) => {
    setTodos((prev) => prev.filter((t) => t.id !== todo.id));
    e.stopPropagation();
  };
  ```
- **이벤트 버블링 제어**: React는 기본적으로 **버블링(Bubbling)** 단계에서만 이벤트를 처리하므로, 상위 요소로의 이벤트 전파를 막기 위해 `e.stopPropagation()`을 호출함.

## 시험 포인트
> [!tip] 시험
> - **`border` vs `outline`**: `border`는 두께만큼 박스 크기가 늘어나 레이아웃에 영향을 주지만, `outline`은 레이아웃 완성 후 외곽선만 표시해 크기에 영향을 주지 않음.
> - **`map`과 `key` prop**: `key`는 React가 변경·추가·삭제 항목을 효율적으로 식별하기 위해 필요하며, 순서가 바뀔 수 있는 리스트에는 `index` 대신 고유한 `id`를 사용해야 함.
> - **`onSubmit`과 `e.preventDefault()`**: `form`의 `onSubmit`은 Enter 입력도 지원해 `onClick`보다 편리하며, 기본 새로고침 동작을 막기 위해 `e.preventDefault()`가 필수임.
> - **배열 불변성 유지 메서드**: 추가는 `concat`, 수정(체크 토글)은 `map` + 스프레드(`...`), 삭제는 `filter`를 사용함.
> - **`e.stopPropagation()`**: React는 기본적으로 버블링 단계에서 이벤트를 처리하므로, 삭제 버튼 클릭 이벤트가 상위 요소로 전파되는 것을 막기 위해 사용함.

## 관련 노트
- [[웹프로그래밍 MOC]]
- [[웹_06_Flexbox]]
- [[웹_10_컴포넌트]]
- [[웹_11_useState]]
- [[웹_12_이벤트처리와_useRef]]
- [[웹_13_유용한_Hook]]
