---
title: STL
subject: C++프로그래밍
order: 13
tags: [C++프로그래밍, STL, 컨테이너, 반복자]
aliases: [제19장 STL, 표준 템플릿 라이브러리]
source: 13주차.STL.pdf
---

# STL

상위: [[C++프로그래밍 MOC]] | 이전: [[C++_12_예외처리]]

## 한눈에 보기
- **STL(Standard Template Library)**은 **컨테이너**, **반복자**, **알고리즘**, **함수와 함수 객체**의 4가지 핵심 요소로 구성됨
- **반복자(Iterator)**는 포인터를 추상화해 컨테이너와 알고리즘을 연결하며, 기능에 따라 입력·출력·전방·양방향·임의 접근 5단계 계층을 이룸
- 데이터를 저장하는 컨테이너는 **시퀀스 컨테이너**(`vector`, `deque`, `list`), **컨테이너 어댑터**(`stack`, `queue`, `priority_queue`), **연관 컨테이너**(`set`, `map`)로 분류됨
- **함수 포인터**와 **함수 객체(Functor)**를 통해 알고리즘에 사용자 정의 연산을 전달하며, STL 알고리즘은 정렬·비변경·변경 알고리즘으로 나뉨

## STL 개요 및 구성 요소 (p.1~2)
- **컨테이너(Container)**: 객체를 저장하는 자료구조. 시퀀스 컨테이너(Sequence Container), 컨테이너 어댑터(Container Adapter), 연관 컨테이너(Associate Container), 의사 컨테이너(Pseudo Container)로 구분됨
- **반복자(Iterator)**: 컨테이너에 담긴 요소에 접근하고, 컨테이너와 알고리즘을 연결하는 역할
- **알고리즘(Algorithm)**: 컨테이너 요소에 적용할 연산. 비변경(Non-mutating), 변경(Mutating), 정렬(Sorting), 수치(Numeric) 알고리즘으로 분류됨
- **함수와 함수 객체(Function & Functor)**: 필요한 경우 사용자 정의 알고리즘이나 연산을 정의해 알고리즘에 전달하는 데 사용됨

## 반복자 (p.3~5)
### 내부 반복자와 외부 반복자
- 포인터를 추상화한 객체로, 데이터 멤버로 포인터를 가지며 이를 활용하는 멤버 함수를 제공함
- 컨테이너의 내부 구조를 사용자에게 숨기고 인터페이스만 사용하게 만듦
- **내부 반복자**: 컨테이너 내부에 존재하며 사용자가 직접 조작 불가. 외부 반복자를 처리할 때 사용됨 (첫 요소와 마지막 다음의 가상 객체를 가리킴)
- **외부 반복자**: 애플리케이션(사용자)이 컨테이너 내부 요소에 접근하기 위해 사용하는 반복자

### 반복자의 종류와 계층
- 계층 구조(포함 관계): **입력 / 출력** $\subset$ **전방** $\subset$ **양방향** $\subset$ **임의 접근**

| 반복자 (약자) | 읽기 | 쓰기 | `*` | `++` | `--` | `==`, `!=` | `<, <=, >, >=` | `+, -` | 설명 |
|---|---|---|---|---|---|---|---|---|---|
| **입력 반복자(InIter)** | O | - | O | O | - | O | - | - | 요소 읽기만 가능 (데이터 소스 역할) |
| **출력 반복자(OutIter)** | - | O | O | O | - | - | - | - | 요소 쓰기만 가능 |
| **전방 반복자(FwdIter)** | O | O | O | O | - | O | - | - | 입력 + 출력 결합 (읽기/쓰기 가능) |
| **양방향 반복자(BidIter)** | O | O | O | O | O | O | - | - | `++`, `--`로 전방·후방 이동 가능 |
| **임의 접근 반복자(RandIter)** | O | O | O | O | O | O | O | O | 모든 비교 및 `+`, `-` 임의 이동 지원 |

### 기본 반복자와 역 반복자 이동 방향
- **기본 반복자(`iterator`)**: 컨테이너의 앞(`begin()`)에서 시작. `++`, `+`는 뒤쪽(오른쪽)으로, `--`, `-`는 앞쪽(왼쪽)으로 이동함
- **역 반복자(`reverse_iterator`)**: 컨테이너의 끝(`rbegin()`)에서 시작. `++`, `+`는 앞쪽(왼쪽)으로, `--`, `-`는 뒤쪽(오른쪽)으로 이동함

## 시퀀스 컨테이너 (p.6~14)
- 요소를 저장하고 찾는 순서를 제어할 수 있는 컬렉션으로 `vector`, `deque`, `list` 3가지를 제공함
- 구현 방식: `vector`와 `deque`는 **동적 배열**, `list`는 **이중 링크드 리스트(Doubly Linked List)**로 구현됨

### 시퀀스 컨테이너 공용 인터페이스 비교 (V: vector, D: deque, L: list)

| 분류 | 주요 멤버 함수 / 연산자 | V | D | L |
|---|---|---|---|---|
| **생성·할당·소멸** | 기본/채우기/범위/복사 생성자, `operator=`, 소멸자 | O | O | O |
| **크기와 용적** | `size()`, `max_size()`, `resize()`, `empty()` | O | O | O |
| | `capacity()`, `reserve(n)` | O | - | - |
| **요소 접근** | `front()`, `back()` | O | O | O |
| | `operator[](index)`, `at(index)` | O | O | - |
| **반복자** | `begin()`, `end()`, `rbegin()`, `rend()` | O | O | O |
| **삽입** | `push_back()`, `insert()` (단일/다중/범위) | O | O | O |
| | `push_front()` | - | O | O |
| **삭제** | `pop_back()`, `erase()` (단일/범위), `clear()` | O | O | O |
| | `pop_front()` | - | O | O |
| | `remove()`, `remove_if()`, `unique()` | - | - | O |
| **접합·결합·정렬** | `splice()`, `merge()`, `sort()` | - | - | O |
| **스왑·전역 연산** | `swap()`, 비교 연산자(`<, <=, >, >=, ==, !=`) | O | O | O |

### 각 시퀀스 컨테이너 특징
- **`vector`**: 뒤쪽 삽입/삭제(`push_back`, `pop_back`)와 임의 접근 반복자(`+=`, `-=`)를 지원함. `begin()`은 첫 요소, `end()`는 마지막 요소 다음(존재하지 않는 요소)을 가리킴
- **`deque`**: 앞(`front`)과 뒤(`back`) 양쪽이 열려 있어 양단 삽입/삭제(`push_front`, `pop_front`, `push_back`, `pop_back`)가 모두 가능함. 회전(시계/반시계 방향) 구현에 활용됨
- **`list`**: 이중 링크드 리스트 구조로 **양방향 반복자만 지원**함(`operator[]`, `at()`, `+=` 불가). 자릿수 제한 없는 큰 수 덧셈(`BigInteger`) 등에서 `rbegin()`/`rend()`와 `push_front()`를 활용해 구현 가능함

## 컨테이너 어댑터 (p.15~17)
- `stack`, `queue`, `priority_queue` 3가지를 제공함
- `begin()`, `end()`처럼 반복자를 반환하는 멤버 함수를 제공하지 않으므로 **STL 알고리즘을 적용할 수 없음**

| 분류 | 주요 멤버 함수 | stack (S) | queue (Q) | priority_queue (P) |
|---|---|---|---|---|
| **생성·크기** | 생성자, `size()`, `empty()` | O | O | O |
| **요소 접근** | `front()`, `back()` | - | O | - |
| | `top()` | O | - | O |
| **삽입·삭제** | `push(elem)`, `pop()` | O | O | O |

> [!example] 예제
> **`stack`을 이용한 10진수 → 16진수 변환** (p.17)
> 1. 10진수 `decimal`을 16으로 나눈 나머지에 해당하는 문자를 `stk.push()`로 스택에 삽입하고 `decimal /= 16` 반복
> 2. 스택이 빌 때까지(`!stk.empty()`) `stk.top()`으로 꺼내 결과 문자열에 붙이고 `stk.pop()` 호출 (LIFO 특성 활용)

## 연관 컨테이너 (p.18~23)
- **키(Key)**를 기반으로 **값(Value)**을 저장하고 접근하며, 일반적으로 **이진 탐색 트리(Binary Search Tree)**로 구현됨
- **`set<K>`**: 키와 값이 동일한 연관 컨테이너 (중복 허용 안 함, 자동 정렬)
- **`map<K, T>`**: 키(`K`)와 값(`T`)이 쌍(`pair`)으로 이루어진 연관 컨테이너

### 연관 컨테이너 공용 인터페이스 비교 (S: set, M: map)

| 분류 | 주요 멤버 함수 / 연산자 | set (S) | map (M) |
|---|---|---|---|
| **생성·크기·반복자** | 생성자/복사/대입/소멸자, `size()`, `max_size()`, `empty()`, `begin()`, `end()`, `rbegin()`, `rend()` | O | O |
| **접근** | `operator[](const K& k)` | - | O |
| **탐색** | `count(k)`, `find(k)`, `lower_bound(k)`, `upper_bound(k)`, `equal_range(k)` | O | O |
| **삽입** | `insert(const K& k)` → `pair<iterator, bool>` 반환 | O | - |
| | `insert(const pair<const K, T>& p)` → `pair<iterator, bool>` 반환 | - | O |
| | `insert(hintpos, elem)`, `insert(first, last)` | O | O |
| **제거·스왑·비교** | `erase(k)`, `erase(pos)`, `erase(first, last)`, `clear()`, `swap()`, 비교 연산자 | O | O |

### `set`과 `map` 활용
- **`set`**: 중복 값을 삽입해도 하나만 저장되며 오름차순 정렬됨(`begin()`~`end()` 오름차순, `rbegin()`~`rend()` 내림차순). `find()`로 위치 탐색 후 `++`/`--`로 인접 요소 접근 가능
- **사용자 정의 클래스를 `set`에 저장**: 정렬 기준이 필요하므로 클래스에 `friend bool operator<(const T& left, const T& right)`를 오버로딩해야 함 (예: `Student` 클래스)
- **`map`**: `scores["John"] = 52;` 형태로 첨자 연산자 `[]`를 통해 삽입·수정 가능. 반복자 순회 시 키는 `iter->first`, 값은 `iter->second`로 접근하며, `++freq[word]`로 단어 빈도수 집계에 유용함

## 함수와 함수 객체 (p.24~27)
### 함수에 대한 포인터
- 함수의 정의도 메모리에 저장되므로 주소를 가짐
- 함수 포인터 매개변수(예: `void (*f)(int)`)를 통해 함수를 다른 함수나 `for_each(vec.begin(), vec.end(), print)` 같은 STL 알고리즘에 전달할 수 있음

### 함수 객체(Functor)
- **함수 호출 연산자(`operator()`)**를 오버로딩하여 함수처럼 호출할 수 있는 객체
- 일반 함수는 호출이 끝나면 상태가 사라지지만, **함수 객체는 멤버 변수를 통해 상태를 계속 유지**할 수 있음
- 예: `Smallest` 클래스는 멤버 변수 `current`에 최솟값을 유지하며, `smallest(5)`, `smallest(9)`, `smallest(4)` 호출 시마다 지금까지의 최솟값을 반환함

### STL 내장 함수 객체 (`<functional>`)
- STL이 내부적으로 정의한 함수 객체는 크게 **단항(Unary)**과 **이항(Binary)**으로 구분됨

| 종류 | 단항 (Unary) | 이항 (Binary) |
|---|---|---|
| **수학** | `negate<T>` (`-`) | `plus<T>` (`+`), `minus<T>` (`-`), `multiplies<T>` (`*`), `divides<T>` (`/`), `modulus<T>` (`%`) |
| **관계** | - | `equal_to<T>` (`==`), `not_equal_to<T>` (`!=`), `greater<T>` (`>`), `greater_equal<T>` (`>=`), `less<T>` (`<`), `less_equal<T>` (`<=`) |
| **논리** | `logical_not<T>` (`!`) | `logical_and<T>` (`&&`), `logical_or<T>` (`\|\|`) |

## 알고리즘 (p.28~30)
- 컨테이너 내부에 연산을 따로 정의하지 않고, 반복자를 사용해 모든 컨테이너에 적용할 수 있는 전역 함수 (`#include <algorithm>`)

### 정렬 및 집합 알고리즘 (p.28)
- `sort(RndIter first, RndIter last [, Compare comp])`: 범위 정렬 (임의 접근 반복자 필요)
- `binary_search(FwIter first, FwIter last, value)`: 이진 탐색 수행 여부(`bool`) 반환
- `min_element(first, last)` / `max_element(first, last)`: 최솟값/최댓값 위치 반복자 반환
- 집합 연산: `set_difference`(차집합), `set_intersection`(교집합), `set_union`(합집합), `set_symmetric_difference`(대칭 차집합)

### 비변경 알고리즘 (p.29)
- 컨테이너의 **순서를 변경하지 않음** (요소 값 자체는 변경할 수도, 하지 않을 수도 있음)
- `count(first, last, value)`: `value`와 동일한 요소 개수 반환
- `count_if(first, last, pred)`: 불(bool) 값을 반환하는 조건자(`Predicate`) `pred`가 `true`인 요소 개수 반환
- `find(first, last, value)`: `value`의 위치 반복자 탐색
- `for_each(first, last, func)`: 범위 내 모든 요소에 `func` 적용

### 변경 알고리즘 (p.30)
- 컨테이너의 **구조(순서나 내용)를 변경**함
- `generate(first, last, gen)`: `gen`을 호출해 시퀀스 생성
- `reverse(first, last)`: 컨테이너 요소 순서 반전
- `rotate(first, middle, last)`: 첫 번째 요소를 마지막으로 옮기는 방식으로 컨테이너 회전
- `random_shuffle(first, last)`: 임의의 순서로 요소 섞기
- `transform(first, second, start, oper)`: `first`~`second` 요소에 `oper`를 적용한 결과를 `start` 위치부터 저장하고 마지막 변경 요소 다음 위치를 반환

## 시험 포인트
> [!tip] 시험
> - **반복자 계층과 컨테이너별 지원 여부**: `vector`·`deque`는 임의 접근 반복자(`+`, `-`, `[]` 가능)를 지원하지만, `list`·`set`·`map`은 양방향 반복자만 지원함. `sort()`는 임의 접근 반복자가 필요하므로 `list`는 멤버 함수 `list::sort()`를 사용해야 함
> - **컨테이너 어댑터의 제약**: `stack`, `queue`, `priority_queue`는 반복자(`begin`, `end`)가 없어 STL 알고리즘 적용 불가. `queue`만 `front()`/`back()`을 쓰고 `stack`·`priority_queue`는 `top()`을 사용함
> - **시퀀스 컨테이너 인터페이스 차이**: `capacity()`·`reserve()`는 `vector` 전용, `push_front()`·`pop_front()`는 `deque`·`list`만 지원(`vector` 불가), `remove()`·`splice()`·`merge()`·`sort()`는 `list` 전용
> - **사용자 정의 클래스와 `set`**: `set<Student>`처럼 사용자 정의 타입을 저장하려면 반드시 `<` 연산자(`operator<`)를 오버로딩해야 함
> - **일반 함수 vs 함수 객체(Functor)**: 함수 객체는 `operator()`를 오버로딩하며, 일반 함수와 달리 **객체 내부에 상태(멤버 변수)를 유지**할 수 있다는 점이 핵심 차이임

> [!warning] 주의
> - **역 반복자(`reverse_iterator`) 연산 방향**: `rbegin()`에서 `++` 또는 `+`를 수행하면 컨테이너의 **앞쪽(인덱스 감소 방향)**으로 이동함 (`--`, `-`는 뒤쪽 이동)

## 관련 노트
- [[C++_11_템플릿]] — STL 컨테이너와 알고리즘의 기반이 되는 클래스/함수 템플릿 문법
- [[C++_04_연산자_오버로딩]] — 함수 객체의 `operator()` 및 `set` 정렬 기준을 위한 `operator<` 오버로딩
- [[C++_05_스트링·포인터와_동적배열]] — 반복자의 기반 개념인 포인터와 `vector`/`deque`의 내부 구현인 동적 배열
- [[자료구조 MOC]] — 리스트, 스택, 큐, 우선순위 큐, 이진 탐색 트리(BST)의 자료구조 이론
