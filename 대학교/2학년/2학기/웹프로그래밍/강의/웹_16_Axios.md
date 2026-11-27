---
title: Axios
subject: 웹프로그래밍
order: 16
tags: [웹프로그래밍, Axios, HTTP통신, 인터셉터]
aliases: [Axios 라이브러리, 공통 HTTP 클라이언트, Axios Interceptor]
source: 9 Axios.pptx
---

# Axios

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_15_비동기처리]] | 다음: [[웹_17_라우팅]]

## 한눈에 보기
- **Axios**는 클라이언트에서 서버로 HTTP 요청을 보낼 때 가장 많이 사용하는 라이브러리로, `GET`·`POST`·`PUT`·`PATCH`·`DELETE` 요청을 간편하게 처리함.
- 서버 응답 구조(상태코드만 반환, 단일 객체 반환, 전체 목록 반환)에 맞춰 React 상태를 일관되게 갱신해야 함.
- `axios.create()`로 공통 HTTP 클라이언트(`apiClient`)를 분리하고, `AbortController`와 **조기 반환(Early Return)** 패턴으로 안전하게 데이터를 조회함.
- **인터셉터(Interceptor)**와 `useSyncExternalStore`·`WeakSet`을 결합해 요청 전후의 공통 작업(전역 로딩 스피너 등)을 일괄 관리함.

## Axios 개요 및 기본 요청 (p.2~6)
- **Axios**: 클라이언트 코드에서 서버에 HTTP 요청을 보낼 때 주로 사용하는 라이브러리 (`npm install axios`로 설치).
- **JSON Placeholder** (`[https://jsonplaceholder.typicode.com/](https://jsonplaceholder.typicode.com/)`): 서버가 준비되지 않은 환경에서 Axios 학습용으로 활용하는 테스트 API.

### HTTP Method의 일반적인 용도
| Method | 일반적인 용도 |
|---|---|
| `GET` | 데이터 조회 |
| `POST` | 데이터 생성 |
| `PUT` | 데이터 수정 (전체) |
| `DELETE` | 데이터 삭제 |

### GET / POST 요청 기본 형태
- **GET 요청**: `await axios.get(url)` 호출 후 `res.data`로 응답 데이터 추출.
- **POST 요청**: GET과 달리 두 번째 인자로 전송할 데이터(`requestData`)를 함께 전달함. `fetch()`와 달리 `JSON.stringify()`나 `Content-Type` 헤더 수동 지정 없이 객체 전달 가능.
  - POST 요청도 데이터 생성 성공 여부 및 생성된 데이터 확인을 위해 서버로부터 응답을 받을 수 있음.

```javascript
// GET 요청 예시
const res = await axios.get("https://jsonplaceholder.typicode.com/posts");
console.log(res.data);

// POST 요청 예시
const { data } = await axios.post("https://jsonplaceholder.typicode.com/posts", requestData);
console.log(data);
```

## 응답 처리와 React 상태 관리 (p.7~8)
- 클라이언트(React)가 요청한 변경 사항은 **1) 서버 반영**과 **2) 화면 반영**이 모두 이루어져야 함.

### 응답 구조별 특징 및 React 상태 관리 유의사항
| 응답 구조 | 예시 (PATCH `/posts/2`) | React 상태 관리 유의사항 |
|---|---|---|
| ① 상태코드만 반환 | `204 No Content` | 서버 변경 결과를 알 수 없으므로 클라이언트에서 직접 상태 갱신 또는 재조회 필요 |
| ② 수정된 단일 객체 반환 (권장) | `200 OK` + `{ "id": 2, "title": "Axios 심화" }` | 응답으로 해당 객체 갱신 가능. 단, 목록의 정렬·필터·페이지네이션에 영향을 주면 재조회 필요 |
| ③ 전체 리소스 목록 반환 | `200 OK` + 전체 배열 | 기존 목록을 응답 데이터로 교체 가능. 단, 현재 화면의 검색·정렬·페이지네이션 조건과 일치 여부 확인 필요 |

- **비동기 요청 처리 주의**: 응답 도착 순서가 요청 순서와 다를 수 있으므로 오래된 응답이 최신 상태를 덮어쓰지 않도록 주의함.
- **데이터 일관성**: 서버 응답을 기준으로 상태를 갱신하고, 다른 데이터에도 영향을 미치는 변경이라면 관련 데이터를 재조회함.

### API별 권장 응답 및 React 처리
| API | 권장 응답 | React 처리 |
|---|---|---|
| `GET /posts` | `200` + 목록 | 목록 표시 |
| `GET /posts/:id` | `200` + 단일 객체 | 상세 표시 |
| `POST /posts` | `201` + 생성 객체 | 신규 ID 확보 및 화면 갱신 |
| `PUT /posts/:id` | `200` + 수정 객체 | 상세 갱신 및 필요 시 목록 재조회 |
| `PATCH /posts/:id` | `200` + 수정 객체 | 상세 갱신 및 필요 시 목록 재조회 |
| `DELETE /posts/:id` | `204` + 본문 없음 | 항목 제거 및 필요 시 목록 재조회 |

## 공통 HTTP 클라이언트와 AbortController (p.9~17)
### 공통 HTTP 클라이언트 (`apiClient` / `postApi`)
- **필요성**: `baseURL` 중복 제거 및 관심사 분리(컴포넌트와 특정 서버 통신 기능의 강한 결합 해소).
- **`axios.create()`**: 공통 설정(`baseURL`, `timeout` 등)을 가진 Axios 인스턴스 생성.
- **API 모듈화 (`postApi.js`)**: `getAll`, `getById`, `create`, `update`, `patch`, `delete` 메서드를 모아 `config = {}` 인자를 받을 수 있게 구성함.

```javascript
// src/api/apiClient.js
const apiClient = axios.create({
  baseURL: "https://jsonplaceholder.typicode.com",
  timeout: 10000, // 요청 제한 시간 10초
});
```

### `AbortController`와 `useEffect` 데이터 조회
- **`AbortController`**: 진행 중인 비동기 작업에 취소 신호를 전달하는 JavaScript 내장 API (Axios, `fetch()` 모두 지원).
  - 요청 옵션에 `{ signal: controller.signal }` 전달 후, 컴포넌트 언마운트 시 cleanup 함수에서 `controller.abort()` 호출.
  - `controller.signal.aborted`: 취소 여부 확인 (`true`/`false`). 취소된 요청의 에러·로딩 상태 갱신을 막는 데 사용.
  - `abort()`는 요청 취소 신호를 보낼 뿐, 서버가 이미 수신한 요청의 처리까지 취소하는 것은 아님.

> [!warning] 주의
> `useEffect`의 콜백 함수는 `async`로 직접 선언할 수 없음. `async` 함수는 항상 `Promise`를 반환하지만, `useEffect` 콜백은 `undefined` 또는 cleanup 함수만 반환해야 하기 때문임. 내부에 `async` 함수를 따로 정의해 호출해야 함.

### 화면 분기 및 중복 요청 방지
- **조기 반환(Early Return) 패턴**: 로딩(`loading`), 오류(`error`), 권한 확인 등 화면 전체를 분기할 때 `if (loading) return ...;` 형태로 먼저 반환하는 패턴을 권장함.
- **중복 요청 방지 (`submitting` state)**: 서버에 생성·수정·삭제 요청을 보내는 동안 `submitting` 상태를 `true`로 두어 중복 요청을 차단하고 버튼 상태를 관리함.

## Axios Interceptor와 전역 로딩 처리 (p.18~30)
### 메서드 축약 표현 (Method Shorthand Syntax)
- JavaScript 객체 내부에 함수를 정의할 때 `function` 키워드나 화살표(`=>`)를 생략하고 `start() { ... }` 형태로 작성 가능.

### 인터셉터 (Interceptor)
- **개념**: HTTP 요청이 서버로 전송되기 전이나 서버의 응답을 받은 후에 공통 작업을 수행하도록 가로채는 기능.
- **실행 흐름**:
  1. `postApi.getAll()` 호출 → `apiClient.get("/posts", config)` 실행
  2. **요청 인터셉터(Request Interceptor)** 실행 (인증 토큰 추가, 로딩 시작 등)
  3. 실제 HTTP 요청 전송 및 서버 응답 수신
  4. **응답 인터셉터(Response Interceptor)** 실행 (응답 데이터 처리, 오류 처리, 로딩 종료 등)
  5. `await apiClient.get()` 결과 반환
- **등록 방법**:
  - 요청: `axios.interceptors.request.use((config) => { ... return config; });`
  - 응답: `axios.interceptors.response.use((response) => { ... return response; }, (error) => { ... return Promise.reject(error); });`
  - 응답 인터셉터는 안전한 상태 관리를 위해 성공(첫 번째 함수)과 실패(두 번째 함수) 처리를 모두 포함함.

### 전역 로딩 구조 (`loadingStore` + `useSyncExternalStore`)
- **전체 흐름**:
  1. `GlobalLoading` 컴포넌트가 `loadingStore`를 **구독(Subscription)**함.
  2. 여러 컴포넌트(`PostList`, `UserList` 등)에서 API 호출 시 Axios 인터셉터가 `loadingStore`의 진행 중 작업 수(`pendingCount`)를 증감(`start()`, `finish()`)시킴.
  3. 작업 수 변경 시 `notify()`로 구독자에게 알림을 보내고, `GlobalLoading`이 리렌더링되어 전역 스피너를 표시·제거함.
- **`useSyncExternalStore(subscribe, getSnapshot)`**: 외부 상태(`loadingStore`)의 조회와 구독을 React 컴포넌트에 연결하는 Hook.
  - `subscribe`: 상태 변경 알림을 받기 위한 구독 등록 함수 (구독 해제 함수 반환).
  - `getSnapshot`: 외부 상태의 현재 값(`pendingCount`)을 반환하는 함수. 값 변경 시 React가 이전 값과 비교해 리렌더링 수행.

### `WeakSet`을 이용한 로딩 추적 (`trackedRequests`)
- `apiClient.js`에서 `config.showLoading === true`인 요청만 전역 로딩 대상으로 선별해 `trackedRequests`에 등록함.
- 요청별 선택 적용: 최초 목록 조회는 로컬 로딩, 목록 다시 조회(`handleRefresh`)는 전역 스피너처럼 구분 가능.
- `trackedRequests`에 `Set` 대신 **`WeakSet`**을 사용하여 중복 등록 방지 및 메모리 누수 예방.

| 구분 | `Set` | `WeakSet` |
|---|---|---|
| 객체 저장 | 가능 | 가능 |
| 원시값 저장 | 가능 | 일반적으로 불가 |
| `add`, `has`, `delete` | 지원 | 지원 |
| 객체 참조 | 강한 참조 | 약한 참조 |
| 가비지 컬렉션 | `Set`에 남아 있으면 객체 회수 방해 | 다른 곳에서 참조하지 않으면 객체 회수 가능 |

## 시험 포인트
> [!tip] 시험
> - **`useEffect`에 `async` 콜백을 직접 쓰면 안 되는 이유**: `async` 함수는 항상 `Promise`를 반환하지만, `useEffect`는 `undefined`나 cleanup 함수만 반환값으로 허용함.
> - **응답 구조 3가지와 권장 방식**: 상태코드만(`204`), 수정된 단일 객체(`200`, 권장), 전체 목록(`200`)의 장단점과 React 상태 갱신 시 재조회가 필요한 경우(정렬·필터·페이지네이션 영향) 구분.
> - **`AbortController`의 한계**: `abort()`는 클라이언트 측 취소 신호일 뿐, 서버가 이미 받은 요청의 처리까지 취소하는 것은 아님.
> - **Axios Interceptor 실행 순서 및 응답 인터셉터 구조**: 요청 전(Request) → 서버 → 응답 후(Response) 흐름과, 응답 인터셉터에서 성공·실패(`Promise.reject(error)`) 두 콜백을 모두 등록하는 이유.
> - **`Set` vs `WeakSet` 비교**: 약한 참조(Weak Reference)와 가비지 컬렉션(GC) 동작 차이, 원시값 저장 불가 여부.
> - **`useSyncExternalStore`의 두 인자**: `subscribe`(구독 등록)와 `getSnapshot`(현재 상태 스냅샷 반환)의 역할.

## 관련 노트
- [[웹_15_비동기처리]] — `Promise`, `async/await` 기반 비동기 처리 개념 연결
- [[웹_13_유용한_Hook]] — `useEffect` 및 cleanup 함수 동작 원리
- [[웹_11_useState]] — `loading`, `error`, `submitting` 등 React 상태 관리
- [[네트_04_Chapter2_Application_Layer]] — HTTP 프로토콜 및 메서드·상태코드 기초
- [[웹프로그래밍 MOC]]
