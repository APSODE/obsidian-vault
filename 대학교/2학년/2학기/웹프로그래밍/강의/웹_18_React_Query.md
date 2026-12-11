---
title: React Query
subject: 웹프로그래밍
order: 18
tags: [웹프로그래밍, ReactQuery, TanStackQuery, 서버상태관리]
aliases: [TanStack Query, 리액트 쿼리]
source: 11 React Query.pptx
---

# React Query

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_17_라우팅]] | 다음: [[웹_19_로그인처리]]

## 한눈에 보기
- **TanStack Query(React Query)**는 서버가 원본을 관리하는 **서버 상태(Server State)**의 조회, 캐싱, 동기화, 갱신을 체계적으로 관리하는 라이브러리임.
- Axios가 HTTP 통신을 담당한다면, TanStack Query는 통신으로 얻은 서버 데이터와 요청 상태를 관리하며 기존 `useEffect` + `useState` 방식의 복잡성을 줄임.
- 데이터 조회에는 `useQuery`, 데이터 생성·수정·삭제에는 `useMutation`, 캐시 직접 제어에는 `useQueryClient`를 사용함.
- 전역 로딩 상태는 `useIsFetching`, `useIsMutating`으로 자동 구독하며, Custom Hook(`usePosts`)으로 API 및 쿼리 로직을 분리해 컴포넌트의 관심사를 분리함.

## TanStack Query 개요 및 설치 (p.2~3)
- **서버 상태(Server State)**: 클라이언트가 직접 소유·관리하는 데이터가 아니라 서버가 원본을 관리하는 데이터
- 기존 React Query에서 **TanStack Query**로 명칭이 변경·확장되었으며, React 외에 Vue, Solid, Svelte 등 다양한 프레임워크를 지원함
- 서버 데이터의 조회, **캐싱(Caching)**, **동기화(Synchronization)** 및 갱신을 체계적으로 관리함
- 역할 분담: Axios는 HTTP 통신 담당, TanStack Query는 서버 데이터와 요청 상태 관리 담당

### 설치 명령어
```bash
npm install @tanstack/react-query@5
npm install @tanstack/react-query-devtools@5
```

### 주요 기능
| 주요 기능 | 설명 |
|---|---|
| `QueryClient` | Query 및 캐시를 관리하는 객체 |
| `QueryClientProvider` | 하위 컴포넌트에서 `QueryClient`를 사용할 수 있도록 제공 |
| `useQuery` | 서버 데이터 조회 및 상태 관리 |
| `useMutation` | 서버 데이터 추가, 수정, 삭제 등의 변경 작업 관리 |
| `useQueryClient` | `QueryClient`에 접근하여 캐시를 직접 관리 |

## 환경 설정 (p.4~5)
### `QueryClient` 설정 (`src/query/queryClient.js`)
- TanStack Query의 서버 데이터 및 캐시를 관리하는 핵심 객체로, 공통 설정 관리 및 여러 컴포넌트 간 서버 데이터 공유를 지원함

| 설정 옵션 | 의미 |
|---|---|
| `staleTime` | 데이터를 신선한(`fresh`) 상태로 간주하는 시간(밀리초, ms) |
| `gcTime` | 사용되지 않는 캐시를 메모리에 유지하는 시간 |
| `retry` | 조회 요청 실패 시 자동 재시도 여부 및 횟수 |
| `refetchOnWindowFocus` | 브라우저 화면에 다시 포커스가 왔을 때 오래된 데이터의 자동 재조회 여부 |

### `QueryClientProvider` 적용 (`src/main.jsx`)
- 애플리케이션 전체에 `QueryClient`를 제공하여 하위 컴포넌트에서 `useQuery`, `useMutation` 등을 사용하고 동일한 캐시를 공유하도록 함
- `<ReactQueryDevtools initialIsOpen="{false}"/>`를 함께 배치해 개발자 도구를 사용할 수 있음

## 서버 데이터 조회: `useQuery` (p.6~12)
- 기존 `useEffect` + `useState` + `AbortController`로 직접 관리하던 로딩·오류·데이터 상태를 `useQuery` 하나로 간결하게 대체함

### 주요 설정값 및 반환값
| 구분 | 이름 | 의미 |
|---|---|---|
| **설정값** | `queryKey` | 조회 데이터와 캐시를 식별하는 고유 키 (배열 형태) |
| **설정값** | `queryFn` | 실제 서버 데이터를 조회하는 함수 |
| **설정값** | `staleTime` | 데이터를 최신 상태로 간주하는 시간 |
| **설정값** | `gcTime` | 사용되지 않는 캐시를 보관하는 시간 |
| **반환값** | `data` | 조회한 서버 데이터 |
| **반환값** | `isPending` | 아직 성공적으로 조회한 데이터가 없는 상태 |
| **반환값** | `isFetching` | 현재 서버에 데이터를 요청하고 있는 상태 |
| **반환값** | `isError` | 조회 결과가 오류 상태인지 여부 |
| **반환값** | `error` | 발생한 오류 객체 |
| **반환값** | `refetch` | 데이터를 수동으로 다시 조회하는 함수 |

### `queryKey`가 배열인 이유
- 배열에 요소를 추가하여 조회 대상과 조건(단건, 검색, 페이징 등)을 구체적으로 표현하고 서로 다른 Query와 캐시를 구분하기 위함
- 예시:
  - `["posts"]`: 전체 게시글 목록
  - `["posts", 1]`: 1번 게시글 상세
  - `["posts", "list", { page: 1 }]`: 게시글 목록 1페이지
  - `["posts", "list", { keyword: "react" }]`: 검색 결과

### `isPending`과 `isFetching`의 차이
| 상황 | `isPending` | `isFetching` |
|---|---|---|
| 최초 조회 진행 중 | `true` | `true` |
| 최초 조회 성공 | `false` | `false` |
| 기존 데이터가 있는 상태에서 재조회 | `false` | `true` |
| 재조회 성공 | `false` | `false` |

### 요청 취소 (`signal`)
- TanStack Query는 `queryFn` 호출 시 `QueryFunctionContext` 객체를 인자로 전달함
- 구조 분해 할당으로 `signal`을 추출해 `postApi.getAll({ signal })`처럼 Axios 요청 `config`로 전달하면, Query 취소 시 Axios HTTP 요청도 함께 취소됨 (기존 `AbortController` 대체)

### `useQuery`와 `useQueryClient`의 관계
- `useQuery()`가 서버 데이터를 조회하면 애플리케이션 전체에서 공유되는 `QueryClient` 객체의 **Query Cache**에 `queryKey`별로 저장됨 (예: `["posts"]`, `["posts", 1]`)
- 컴포넌트는 `useQueryClient()`로 `QueryClient`에 접근하여 캐시 조회, 무효화, 수정 등을 직접 수행함

## 서버 데이터 조작: `useMutation`과 캐시 관리 (p.13~16)
### `useMutation` 설정 및 반환값
- 주요 설정: `mutationFn`(생성·수정·삭제 비동기 함수), `onSuccess`(성공 콜백), `onError`(실패 콜백)
- 반환 객체 주요 속성:
  - `mutate()`: 서버 데이터 변경 요청 실행 함수
  - `mutateAsync()`: `Promise`를 반환하는 변경 요청 실행 함수 (`async/await`로 결과를 기다린 후 페이지 이동 등 후속 작업 수행 시 사용)
  - 상태값: `data`, `isIdle`(실행 전), `isPending`(진행 중), `isSuccess`(성공), `isError`(실패), `error`
  - `reset()`: Mutation의 결과 및 오류 상태 초기화

### `onSuccess` 콜백과 캐시 관리 메서드
- `onSuccess(data, variables)` 파라미터: 첫 번째는 서버 응답 결과, 두 번째는 `mutate()` 호출 시 전달한 인자(보통 식별자 `id` 등)

| 메서드 | 역할 및 특징 |
|---|---|
| `queryClient.setQueryData(queryKey, updater)` | `updater` 함수로 기존 캐시 데이터를 받아 새로운 캐시 데이터로 직접 갱신 |
| `queryClient.removeQueries({ queryKey, exact: true })` | 조건에 해당하는 Query를 캐시에서 즉시 제거 (예: 삭제된 단건 게시글 상세 캐시 제거) |
| `queryClient.invalidateQueries({ queryKey })` | 해당 캐시가 더 이상 최신이 아님을 표시하여, 필요 시 서버에서 재조회하도록 무효화 |

## 실전 적용 및 전역 로딩 처리 (p.17~21)
- `apiClient`: TanStack Query가 요청 상태를 관리하므로 Axios 인터셉터를 이용한 `globalLoading` 제어가 불필요함 (인증/인가, 로깅 등 필요 시에만 인터셉터 사용)
- `PostList` / `PostDetail`:
  - `PostList`: `useQuery`로 목록 조회, `useMutation`으로 생성 후 `setQueryData`로 목록(`["posts"]`)과 상세(`["posts", String(created.id)]`) 캐시 동시 갱신
  - `PostDetail`: `useParams`로 받은 `id`를 `queryKey: ["posts", String(id)]`로 지정해 단건 조회
- `GlobalLoading`:
  - 별도의 `loadingStore`에 의존하지 않음
  - `useIsFetching()`과 `useIsMutating()`은 TanStack Query의 전역 요청 상태를 자동 구독하고, 상태 변경 시 컴포넌트를 리렌더링함

## 관심사 분리: Custom Hook (p.22~23)
- `src/hooks/usePosts.js`에 게시글 API 전용 Custom Hook을 모아 데이터 조회·변경·캐시 갱신 로직을 컴포넌트에서 분리함
  - `usePosts()`: 게시글 목록 조회
  - `usePost(id)`: 게시글 상세 조회 (`enabled: id != null` 옵션으로 `id`가 있을 때만 조회 실행)
  - `useCreatePost()`, `useUpdatePost()`, `useDeletePost()`: 생성·수정·삭제 Mutation 및 캐시 갱신 처리
- `PostList.jsx`는 Custom Hook을 호출해 UI 렌더링과 이벤트 처리(`handleCreate`, `handleUpdate`, `handleDelete`)에만 집중하도록 단순화됨

## 시험 포인트
> [!tip] 시험
> - **Axios vs TanStack Query**: Axios는 HTTP 통신, TanStack Query는 서버 상태(캐싱·동기화·요청 상태) 관리
> - **`isPending` vs `isFetching`**: 기존 캐시 데이터가 있는 상태에서 재조회할 때 `isPending`은 `false`, `isFetching`은 `true`임
> - **`staleTime` vs `gcTime`**: `staleTime`은 신선한(`fresh`) 상태 유지 시간, `gcTime`은 미사용 캐시의 메모리 보관 시간
> - **캐시 갱신 방식 비교**: `setQueryData`(직접 수정), `removeQueries`(캐시 삭제), `invalidateQueries`(무효화 후 재조회 유도)

> [!warning] 주의
> - `mutate()`는 결과를 반환하지 않지만, `mutateAsync()`는 `Promise`를 반환하므로 `await`를 사용한 후속 작업(예: 등록 후 상세 페이지 이동)에 적합함
> - `useQuery`의 `queryFn`에서 `({ signal })`을 받아 Axios `config`에 넘기면 `AbortController`를 직접 만들지 않아도 요청 취소가 연동됨

## 관련 노트
- [[웹_16_Axios]]
- [[웹_17_라우팅]]
- [[웹_15_비동기처리]]
- [[웹_13_유용한_Hook]]
