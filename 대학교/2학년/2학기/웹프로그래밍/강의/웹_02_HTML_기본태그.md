---
title: HTML 기본태그
subject: 웹프로그래밍
order: 2
tags: [웹프로그래밍, HTML]
aliases: [HTML 기초, HTML 기본 태그]
source: 02-1 HTML 기본태그 PPT (34장) — 02_HTML_기본태그.md
---

# HTML 기본태그

상위: [[웹프로그래밍 MOC]] | 다음: [[웹_03_HTML_form태그]]

## 한눈에 보기
- **HTML**(HyperText Markup Language): 링크로 연결된 텍스트 + 문서 구조 정의 언어
- 구조: `<!DOCTYPE html>` → `<head>`(정보·CSS/JS 링크) → `<body>`(보이는 내용)
- 텍스트: `h1~h6`, `p`, `br`, `hr`, `blockquote`/`q`, `strong`/`b`, `em`/`i`, `mark`, `span`/`div`
- 목록 `ol`·`ul`·`li`, 설명 목록 `dl`·`dt`·`dd` / 표 `table`·`tr`·`th`·`td`, `colspan`·`rowspan`
- `img`(닫는 태그 없음, `src`·`alt`), `a`(`href`·`target="_blank"`·`rel="noopener"`)

## HTML 이해하기 (s.2~4)
- **HyperText**: 링크로 연결된 텍스트 / **Markup**: 문서의 구조를 정의(md 파일처럼) / **Language**
- 기본 구조
  - 문서 형식 선언(HTML 문서임)
  - `<head>`: 문서 기본 정보, 필요한 파일(CSS, JS) 링크
    - `<title>`: 브라우저 **제목 표시줄**에 표시
    - `<meta charset="utf-8">`: 문자 인코딩, 키워드·요약 정보
  - `<body>`: 실제 브라우저에 보이는 내용
- 작성 규칙: **태그는 소문자**, 여닫는 태그 정확히(닫는 태그 없는 것도 있음), 적당히 들여쓰기, 속성과 함께 사용(`<img src="maltese.jpg" width="150" height="160">`), 인코딩 **utf-8**

## 텍스트 관련 태그 (s.6~11)
| 태그 | 의미 |
|---|---|
| `<h1>`~`<h6>` | 제목. **n이 작을수록 큼** |
| `<br>` | 줄 바꿈 (HTML은 Enter로 줄이 안 바뀜) |
| `<hr>` | 수평 줄(horizontal rule), 분위기 전환 |
| `<p>` | 단락(paragraph), 앞뒤 빈 줄 |
| `<blockquote>` | 인용문, **자동 들여쓰기**(블록) |
| `<q>` | **줄바꿈 없이** 한 줄 인용, 앞뒤 **따옴표** 자동 추가 |
| `<strong>` / `<b>` | 굵게: strong = **중요해서 강조**, b = 단순 굵게 |
| `<em>` / `<i>` | 기울임 |
| `<mark>` | 형광펜(노랑) |
| `<span>` | **줄 안(인라인)** 묶기 |
| `<div>` | **줄 바꿔(블록)** 단락으로 묶기 |

- `span`·`i`: 이미지 삽입, 특별한 스타일 적용에도 사용 (예: `<span style="color:blue;">`)
- 임의 텍스트: `lorem100` (단어 100개 생성, Emmet)

| 특수문자 | 코드 |
|---|---|
| 띄어쓰기 | `&nbsp;` |
| `<` | `&lt;` |
| `&` | `&amp;` |
| `"` | `&quot;` |

## 목록 (s.13~16)
- `<ol>` 순서 있는(ordered) / `<ul>` 순서 없는(unordered), 항목은 `<li>`
- `ul`·`li`는 **메뉴**·반복 항목에 많이 사용, 중첩 가능(메뉴 > 하위 메뉴)
- **`</li>` 생략 가능**: 다음 `<li>`를 만나면 자동으로 닫힌 것으로 인식
- 설명 목록(영어사전처럼): `<dl>`(목록 종류) + `<dt>`(terms) + `<dd>`(description), **dt 하나에 dd 여러 개** 가능

## 표 (s.17~22)
- 예전엔 레이아웃, 지금은 **게시판**에 많이 사용
- `<table>` 전체 / `<tr>` 행(table row) / `<td>` 셀(table data) / `<th>` 제목 셀(table header)
- `colspan="3"`: 열 3개를 셀 1개로 / `rowspan="2"`: 행 2개를 셀 1개로
- 구조: `<thead>` 제목 / `<tbody>` 본문 / `<tfoot>` 요약 → **가독성↑**, 화면 판독기로 구조 이해
- `<caption>`: 표 제목, **위쪽 중앙**
- `<figure>` + `<figcaption>`: `figcaption`이 앞이면 위, 뒤면 아래에 제목

> [!example] 실습 1 (s.22, 33): 교육과정 편성표
> `<th rowspan="2">학년</th>`, `<th colspan="4">1학기</th>`, `<th colspan="4">2학기</th>` → 두 번째 행에 구분·과목코드·과목명·학점 × 2 / 학년 `1`은 `rowspan="3"`, "계"는 `colspan="3"`, 마지막 안내 줄은 `colspan="9"` + `&nbsp;`로 3칸 띄우기

## 이미지 (s.24~27)
- `<img src="경로" [속성="값"]>` — **닫는 태그 없음**
- 형식: GIF, JPG/JPEG, **PNG**(경계 뚜렷한 이미지, **무손실 + 투명 배경**), **WebP/AVIF**(PNG/JPEG보다 용량 효율 좋은 경우 많음)
- `src`: **HTML 파일 위치 기준** 경로, 웹 이미지 주소도 가능
- `alt`: 이미지 표시 불가 시 **대체 텍스트**
- `width`·`height`: 생략 시 원본 크기, `auto`는 비율 유지
- 캡션: `<figure>` 사용

## 링크 (s.29~31)
- `<a href="주소" [속성]>텍스트</a>`, 이미지 감싸면 **이미지 링크**(배너)
- 단일 문서 내, 내부 문서, 외부 페이지 연결 가능
- `target`: 어디에 열지. `_blank` = 새 탭/창, 생략 = 현재 화면
- `rel="noopener"`: 새 창 페이지가 **원래 페이지에 접근 못 하게** 하는 보안 속성

> [!example] 실습 2 (s.31, 34)
> ```html
> <figure>
>   <a href="https://www.hsd.co.kr/menu/menu_list" target="_blank">
>     <img src="img/main.jpg" width="400px" height="auto" alt="main image"/></a>
> </figure>
> <figcaption><h3>가격 이상의 <span style="color: blue">가치</span>가 …</h3></figcaption>
> ```

## 시험 포인트
> [!tip] 시험
> - head에 들어가는 것(title, meta, CSS/JS 링크) vs body
> - strong vs b, blockquote vs q, span vs div
> - 특수문자 4개 코드
> - colspan/rowspan 의미와 표 행·열 수 계산
> - thead/tbody/tfoot 장점
> - img 필수 속성과 alt 역할, PNG 특징
> - target="_blank", rel="noopener"

> [!warning] 주의
> - `<h1>`이 가장 큼(숫자 클수록 작음)
> - `<br>`, `<hr>`, `<img>`는 닫는 태그 없음
> - `</li>`는 생략 가능하지만 `</ul>`은 아님
> - `colspan` = **열** 합치기(가로), `rowspan` = **행** 합치기(세로)

## 관련 노트
- 폼 태그: [[웹_03_HTML_form태그]]
- 스타일 적용: [[웹_04_CSS기초]]
- 블록·인라인 레이아웃: [[웹_05_레이아웃을_위한_스타일]]
- 마크업 = 표현 계층 개념 비교: [[네트_01_네트워크_모델]]
