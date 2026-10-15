---
title: 애니메이션 (Transform, Transition)
subject: 웹프로그래밍
order: 7
tags: [웹프로그래밍, CSS, 애니메이션]
aliases: [transform, transition, keyframes]
source: 07 애니메이션 PPT (31장) — 07_애니메이션_Transform_Transition.md
---

# 애니메이션 (Transform, Transition)

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_06_Flexbox]] | 같은 주차: [[웹_07_Javascript_기초]]

## 한눈에 보기
- **transform**: 요소 모양·크기·위치 변경(2D/3D) — `translate()`, `rotate()`, `scale()`, `skew()`, `matrix()`
- **transition**: 속성 변화에 시간 효과 — `-duration`(s), `-delay`, `-property`, `-timing-function`, 단축 `transition`
- transition은 **`:hover`가 아니라 대상 요소(.box)에** 넣어야 돌아올 때도 자연스러움
- **animation + @keyframes**: 여러 단계(0%~100%, from/to) 자동 실행
- 실습: 게이지 버튼(width 0 → 100%), 밑줄(`::after` + absolute), 사진 확대(`scale(1.1)` + `overflow:hidden`)

## Transform (s.3~7)
- HTML 요소의 **모양·크기·위치** 변경, **2D·3D** 제공
- 동작: **움직임, 회전, 크기 변경, 기울임**, 여러 개 한 번에 적용 가능
- 2D 메서드: `translate()`, `rotate()`, `scale()`, `skew()`, `matrix()`

| 메서드 | 예 | 설명 |
|---|---|---|
| `translate` | `translateX(200px)`, `translateY(200px)`, 둘 다 나열 | **position relative처럼** 현재 위치에서 x·y만큼 이동 |
| `scale` | `scaleX(2)`, `scaleY(0.5)`, `scale(0.5)` | 배율만큼 크기 조정(width·height로도 가능) |
| `rotate` | `rotateX(45deg)`, `rotateY(…)`, `rotateZ(…)` | 회전, **음수 deg = 반대 방향** |

- 벤더 prefix(크로스 브라우징): `-webkit-`(구글·사파리), `-moz-`(파이어폭스), `-ms-`(익스플로러, 보통 생략), `-o-`(오페라)

## Transition (s.9~14)
| 속성 | 설명 |
|---|---|
| `transition-duration` | 효과 **지속 시간**, 단위 **s** |
| `transition-delay` | 효과 시작 전 **지연 시간** |
| `transition-property` | **어떤 속성 변화**에 반응할지 (`width`, `width, background-color`) |
| `transition-timing-function` | 시간당 속도 |
| `transition` | 단축: **property duration timing-function**, 여러 속성은 **콤마** |

| timing-function | 속도 |
|---|---|
| `linear` | 처음부터 끝까지 일정 |
| **`ease`**(기본값) | 천천히 시작 → 빨라짐 → 다시 느려짐 |
| `ease-in` | 천천히 **시작** |
| `ease-out` | 천천히 **끝남** |
| `ease-in-out` | 천천히 시작·천천히 끝 |
| `cubic-bezier(n,n,n,n)` | 사용자 정의 |

### transition을 어디에 넣나 (s.10~11)
| 위치 | 결과 |
|---|---|
| `.box:hover { transition-duration: 2s; }` | 마우스 올릴 때만 2초, **떠날 땐 즉시 복귀** |
| `.box { transition-duration: 2s; }` | 올릴 때·떠날 때 **모두** 자연스러움 → **일반적으로 이쪽** |

- 두 선택자 모두 `.box`를 선택(`:hover`는 hover 상태의 .box)

> [!example] 예제 (s.13~14)
> ```css
> .box { width:300px; background-color:salmon;
>        transition: width 2s ease, background-color 4s ease-in-out; }
> .box:hover { width:600px; background-color:gold; }
> ```
> `transition-property: width;`만 쓰면 배경색은 **즉시** 바뀌고 width만 애니메이션

- transform이 아닌 속성(width, color)을 바꿔도 애니메이션 적용됨
- **width는 실제 공간을 바꾸고, transform은 보이는 모습만** 바꿈

## animation + @keyframes (s.15~16)
- A → B → C → D처럼 **여러 단계를 시간에 따라 자동 실행** (transition은 상태 변화 시 한 번)
- `animation`: 단축 — name, duration, timing-function, delay, **iteration-count**, 방향 등
- `@keyframes 이름`: 특정 시점 스타일 정의, **0%~100%**, **from = 0%, to = 100%**, 사이 값은 브라우저가 자동 계산

```css
@keyframes bounce {
  0%   { transform: translateY(0); }
  50%  { transform: translateY(150px); }
  100% { transform: translateY(0); }
}
.box { border-radius: 50%; animation: bounce 2s infinite; }
```

## 실습
> [!example] 더 보기 버튼 (s.18~21): 왼쪽부터 1초 동안 색 채우기
> ```css
> .btn_wrap { width:400px; height:100px; border:3px solid salmon; position:relative; }
> .gage { height:100%; background-color:salmon; position:absolute; width:0; transition-duration:1s; }
> .btn_wrap h3 { width:100%; line-height:100px; text-align:center; position:absolute; }
> .btn_wrap:hover .gage { width:100%; }
> ```
> - `.gage`·`h3` 모두 absolute → **뒤에 정의된 h3가 위**에 보임(z축)
> - 내용 없는 div는 크기를 안 주면 공간을 차지하지 않음

> [!example] 밑줄 애니메이션 (s.22~27)
> - 간단: `.area_sc { border-bottom:6px solid #373737; transition-property:border-color; transition-duration:1s; }` + `:hover { border-color:salmon; }`
> - `::after` 방식:
> ```css
> .area_sc { position:relative; }
> .area_sc::after { content:""; display:block; height:6px; background:salmon;
>   position:absolute; top:100%; width:0; transition-duration:1s; }
> .area_sc:hover:after { width:100%; }
> ```
> - **가운데서 펼치기**: `::after`에 `left:50%`, hover 시 `width:100%; left:0;`

> [!example] 사진 강조 (s.28~31): 마우스 오버 시 확대
> ```css
> .item-img { overflow: hidden; }            /* 넘치는 부분 숨김 */
> .item-img > img { width:100%; transition-duration:1s; }
> .container:hover img { transform: scale(1.1); }
> ```

## 시험 포인트
> [!tip] 시험
> - transform 2D 메서드 5개, translate는 relative와 유사
> - rotate 음수 의미, scale 인자 1개 vs 2축
> - transition 속성 5개, timing-function 기본값 ease와 각 의미
> - transition을 `.box`에 넣는 이유
> - transition 단축 순서, 콤마로 여러 속성
> - animation vs transition 차이, @keyframes from/to
> - width 변경 vs transform 차이(공간)
> - 실습 3종 핵심 코드(width 0→100%, ::after+absolute, scale+overflow hidden)

> [!warning] 주의
> - `transition-property: width`면 **다른 속성은 애니메이션 안 됨**
> - `ease`가 기본값(`linear` 아님)
> - transform으로 커져도 **주변 레이아웃은 그대로**(공간 안 바뀜)
> - 슬라이드 s.7 `scaleX(50%)`는 주석 처리된 시도 예 — 표준 표기는 숫자 배율(`0.5`)

## 관련 노트
- position relative·absolute: [[웹_05_레이아웃을_위한_스타일]]
- 가상 요소 `::after`, `:hover`: [[웹_04_CSS기초]]
- JS로 클래스 토글한 애니메이션: [[웹_07_Javascript_기초]]
