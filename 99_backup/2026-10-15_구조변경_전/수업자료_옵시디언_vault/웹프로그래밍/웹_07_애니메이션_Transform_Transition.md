---
title: 애니메이션 (Transform, Transition)
subject: 웹프로그래밍
order: 8
tags:
  - 웹프로그래밍
  - CSS
  - 애니메이션
aliases:
  - transform
  - transition
  - keyframes
source: 07_애니메이션_Transform_Transition.md
---

# 애니메이션 (Transform, Transition)

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_07_Javascript_기초]]

## Transform (변형)
- HTML 요소의 모양, 크기, 위치 등을 변경. 2D, 3D 모두 제공
- 동작: 이동, 회전, 크기 변경, 기울임 (원하는 동작을 한 번에 적용 가능)
- 2D 메서드: `translate()`, `rotate()`, `scale()`, `skew()`, `matrix()`
- Cross Browsing prefix: `-webkit-`(구글, 사파리), `-moz-`(파이어폭스), `-ms-`(익스플로러, 보통 생략), `-o-`(오페라)

| 메서드 | 설명 | 예 |
|---|---|---|
| `translate` | 현재 위치에서 x, y 거리만큼 이동 (position: relative와 유사) | `translateX(200px)` |
| `scale` | 지정 배율로 크기 조정 | `scaleX(2)`, `scale(0.5)` |
| `rotate` | 회전. 단위 deg, **음수는 반대 방향** | `rotateX(45deg)`, `rotateZ(45deg)` |

> [!note]
> `width`/`height`는 **실제 공간을 바꾸고**, `transform`은 **보이는 모습만** 바꾼다.

## Transition (전환)
이벤트가 발생했을 때 변화가 일정 시간에 걸쳐 일어나게 함.

| 속성 | 설명 |
|---|---|
| `transition-duration` | 효과 지속 시간 (단위 s) |
| `transition-delay` | 효과가 나타나기까지 지연 시간 |
| `transition-property` | 어떤 속성 변화에 반응할지 지정 |
| `transition-timing-function` | 시간당 속도 |
| `transition` | 위 속성들 단축 (여러 속성은 **콤마**로 구분) |

### timing-function 값
- `linear`: 일정한 속도
- `ease`: **기본값**. 천천히 시작 → 빨라짐 → 느려짐
- `ease-in`: 천천히 시작 / `ease-out`: 천천히 끝남 / `ease-in-out`: 천천히 시작, 천천히 끝남
- `cubic-bezier(n,n,n,n)`: 사용자 정의

> [!important] transition을 어디에 쓰는가
> - `.box:hover { transition-duration: 2s }`: hover **진입 시에만** 전환 효과 (돌아올 때는 즉시)
> - `.box { transition-duration: 2s }`: **진입과 복귀 모두** 부드럽게 → 일반적으로 이쪽이 자연스러움
> - `.box:hover`도 결국 hover 상태의 `.box`를 선택하는 것

```css
.box { transition: width 2s ease, background-color 4s ease-in-out; }
.box:hover { width: 600px; background-color: gold; }
```

## animation + @keyframes
- A → B → C → D처럼 여러 단계를 시간에 따라 자동 실행
- **animation**: 단축 속성 (name, duration, timing-function, delay, iteration-count 등)
- **@keyframes**: 진행 과정의 특정 시점 스타일. `0% ~ 100%`, **`from` = 0%, `to` = 100%**. 사이 값은 브라우저가 자동 계산

```css
@keyframes bounce {
  0%   { transform: translateY(0); }
  50%  { transform: translateY(150px); }
  100% { transform: translateY(0); }
}
.box { animation: bounce 2s infinite; }
```

## 실습 패턴
### 더 보기 버튼 (게이지 채우기)
- 부모 `.btn_wrap { position: relative }`, `.gage { position: absolute; width: 0; transition-duration: 1s }`
- `.btn_wrap:hover .gage { width: 100% }`
- gage가 공간을 차지하지 않게 `absolute`

### 밑줄 애니메이션
- 간단한 방법: `border-bottom` 색상을 transition으로 변경 (`transition-property: border-color`)
- `::after`로 새 요소를 만들어 `position: absolute; top: 100%; width: 0` → `:hover:after { width: 100% }`
- 가운데에서 펼치기: `left: 50%; width: 0` → hover 시 `width: 100%; left: 0`

### 사진 확대
- `.container:hover img { transform: scale(1.1) }` + img에 `transition-duration`
- 넘치는 부분은 부모(`.item-img`)에 `overflow: hidden`

## 연결
- 가상 요소/클래스: [[웹_04_CSS기초]]
- position: [[웹_05_레이아웃을_위한_스타일]]
