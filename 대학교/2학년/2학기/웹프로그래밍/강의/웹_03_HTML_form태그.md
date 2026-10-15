---
title: HTML form태그
subject: 웹프로그래밍
order: 3
tags: [웹프로그래밍, HTML, form]
aliases: [form 태그, 폼, input]
source: 03 HTML form태그 PPT (24장) — 03_HTML_form태그.md
---

# HTML form태그

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_02_HTML_기본태그]] | 다음: [[웹_04_CSS기초]]

## 한눈에 보기
- HTTP 메시지 = **Header**(메타데이터) + **Body**(payload)
- `<form action="URL" method="get|post">` — action 비우면 **현재 URL(self-submit)**
- **GET** = 쿼리스트링(URL에 보임, 조회) / **POST** = Body(안 보임, 생성·제출)
- `label`(for ↔ id), `fieldset` + `legend`로 구역
- `input`의 **`name`이 가장 중요**(서버가 name으로 구분), `type`으로 종류 결정
- radio는 **name 같게**, `textarea`·`select`는 input 아님

## HTTP 구조 (s.2)
| 부분 | 내용 |
|---|---|
| **Header** | 메타데이터: 데이터 형식, 길이, 인코딩, 캐시 정책, 인증 정보 |
| **Body** | 실제 콘텐츠(payload): HTML, JSON, 파일, 이미지, 동영상 |

## form 태그 (s.3~7)
- 폼 = 사용자가 **서버로 정보를 보내는** 요소 묶음, DB 연동 작업에 사용
- `action`: 전송할 URL. **비워두면 현재 페이지 URL로 전송(self-submit)**
- `method`: HTTP 메서드, 주로 **GET / POST**

```html
<form action="search.jsp" method="post">
  <input type="text" title="검색">
  <input type="submit" value="검색">
</form>
```

| 구분 | GET | POST |
|---|---|---|
| 입력 내용 | **URL에 나타남**(`?name1=value1`) | URL에 안 나타남(**HTTP Body**) |
| 주 용도 | 데이터 **요청(검색)** | 데이터 **생성·처리·제출** |
| body | 넣을 순 있지만 비권장, 대부분 서버가 무시 | 사용 |

- 서버로 데이터 전달 방식
  - **URL 기반**: 쿼리 스트링, URL 경로(Path Parameter / Path variable)
  - **HTTP Body 기반**: form POST, JSON·XML 등 구조화 데이터
  - form `GET` → 쿼리스트링 / form `POST` → body

## 영역 구분 (s.8~9)
- `<label>`: 요소에 이름 붙이기

| 방법 | 코드 | 라벨 클릭 시 input 이동 |
|---|---|---|
| 1 | `<label>아이디</label><input type="text">` | ✗ |
| 2 | `<label for="user-id">아이디</label><input id="user-id">` | ✓ |
| 3 | `<label>비밀번호<input type="password"></label>` | ✓ |

- `<fieldset>`: 한 폼 안에서 구역 나누기(예: 주문서의 사용자 정보 / 상품 정보)
- `<legend>`: fieldset 구역의 **제목**

## input 태그 (s.10~17)
- 사용자 입력 대부분을 처리, **`type`에 따라 종류·사용 가능 속성 결정**
- **form 안에서만 쓸 수 있는 건 아님**
- `id`: 고유 식별자(input 전용 아님)
- **`name`: 가장 중요** — name 키 이름으로 서버에 전달, 서버는 **name 기준으로 입력 구분**

| type | 설명 |
|---|---|
| `hidden` | 화면에 **안 보이지만 서버로 전송** |
| `text` | 한 줄 텍스트(아이디·이름·주소) |
| `password` | `*`·`•`로 표시, **value 속성 없음** |
| `search` | 검색 필드, x로 삭제 쉬움, **크로스브라우징 안 됨** |
| `url` | 웹 주소(`http://`) |
| `email` | 메일 주소, **형식 자동 체크** |
| `tel` | 전화번호, **입력 체크 안 함** |
| `radio` | 여러 개 중 **단일** 선택 |
| `checkbox` | 여러 개 중 **다중** 선택 |
| `submit` | 서버로 전송(유사: `button`) |
| `reset` | 입력 **전부 삭제** |
| `image` | 이미지 버튼(최근 잘 안 씀) |
| `date`, `time` | 날짜, 시간 |

- **radio는 name을 같게** 해야 한 그룹(단일 선택) / checkbox는 같거나 달라도 됨
- 버튼 글자는 `value`로 지정 (`<input type="submit" value="제출">`)
- **`<textarea>`(input 아님!)**: 여러 줄 입력, `name`, `cols`(한 줄 최대 문자 수), `rows`(표시 줄 수, 넘치면 스크롤)

### 추가 속성 (s.18~19)
| 속성 | 설명 |
|---|---|
| `autofocus` | 페이지 로드 즉시 커서 표시 |
| `placeholder` | 힌트, 클릭하면 사라짐 |
| `readonly` | 보기만, 입력 불가. 값 없이 `readonly`만(또는 `="readonly"`, `="true"`) |
| `required` | submit 시 필수 체크, 값 없이 `required`만. **오류 메시지는 브라우저마다 다름** |

## 기타 폼 요소 (s.20~22)
- `<select>` + `<option value="">`: 드롭다운, `selected` = **최초 선택 항목**
- `<optgroup label="공과대학">`: select 항목 그룹화
- `datalist`(**타이핑 가능한 select**), `progress`, `meter`

> [!example] 실습 (s.23~24): 기업현황·가입내용 폼
> - `fieldset`/`legend` 2개(기업현황, 가입내용), label 글자는 `<strong>`
> - 대표자 성별 radio `name="gender"`, 기업형태 radio `name="size"`, 연회비 radio `name="grade"`
> - 사업자 번호 `placeholder="NNN-NN-NNNN"`, 날짜 `type="date"`, 전화 `type="tel"`, 홈페이지 `type="url"`, 근무시간 `type="time"` ~ `type="time"`
> - 학과 `select` + `selected`, 구분선 `<hr>`, 협력 분야 checkbox `name="collabo_type"`
> - 맨 아래 `submit`("제출하기") + `reset`("다시입력")

## 시험 포인트
> [!tip] 시험
> - action 비우면 self-submit
> - GET vs POST 표 (URL 노출, 용도)
> - label 연결 3방법 중 클릭 이동되는 것(for/id, 감싸기)
> - name 속성 역할
> - type별 특징(hidden, password value 없음, email 자동 체크, tel 체크 안 함)
> - radio name 규칙, textarea는 input 아님
> - autofocus·placeholder·readonly·required

> [!warning] 주의
> - `search` type은 크로스브라우징 **안 됨**
> - `required` 오류 메시지는 표준 문구가 아니라 **브라우저마다 다름**
> - `readonly`·`required`는 **값 없이** 써도 됨(불리언 속성)
> - POST도 보안 암호화가 아님 — URL에 안 보일 뿐(Body에 있음)

## 관련 노트
- 기본 태그: [[웹_02_HTML_기본태그]]
- 폼 스타일링(속성 선택자, `:focus`): [[웹_04_CSS기초]]
- HTTP·응용 계층, Header+Body 구조: [[네트_04_Chapter2_Application_Layer]]
