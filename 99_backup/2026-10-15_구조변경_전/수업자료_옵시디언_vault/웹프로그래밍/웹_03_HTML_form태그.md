---
title: HTML form태그
subject: 웹프로그래밍
order: 3
tags:
  - 웹프로그래밍
  - HTML
  - form
aliases:
  - form 태그
source: 03_HTML_form태그.md
---

# HTML form태그

상위: [[웹프로그래밍 MOC]] | 이전: [[웹_02_HTML_기본태그]] | 다음: [[웹_04_CSS기초]]

## HTTP 구조
- 요청(request)·응답(response) 메시지는 **Header + Body**
  - Header: 메타데이터(데이터 형식, 길이, 인코딩, 캐시 정책, 인증 정보 등)
  - Body: 실제 전송할 콘텐츠(payload: HTML, JSON, 파일 등)

## form 태그
- `<form>`과 `</form>` 사이에 폼 요소를 넣음
- `action`: 폼 데이터를 전송할 URL. **비워두면 현재 페이지 URL로 전송(self-submit)**
- `method`: 전송에 쓸 HTTP 메서드 (GET, POST)

### GET vs POST
| 구분 | GET | POST |
|---|---|---|
| 입력 내용 | **URL에 나타남** (쿼리스트링) | URL에 안 나타남 (HTTP Body에 포함) |
| 주 용도 | 데이터 요청(검색) | 데이터 생성·처리·제출 |

> [!warning] 참고
> GET 요청에 body를 넣을 수는 있지만 표준적으로 권장되지 않고 대부분 서버가 무시한다.

### 서버로 데이터를 전달하는 방식
- URL 기반: 쿼리 스트링, URL 경로(Path Parameter)
- HTTP Body 기반: `method="POST"` 폼 데이터, JSON/XML 등 구조화된 데이터
- `method="GET"` → 쿼리스트링, `method="POST"` → body

## 영역 구분
- `<label>`: 요소에 이름 붙이기. 3가지 방법
  1. `<label>이름</label><input>` (연결 없음)
  2. `<label for="id">` + `<input id="id">` (라벨 클릭 시 input으로 이동)
  3. `<label>이름<input></label>` (감싸기, 라벨 클릭 시 이동)
- `<fieldset>`: 폼 요소를 하나의 영역으로 묶기
- `<legend>`: fieldset 구역의 제목

## input 태그
- 사용자 입력은 대부분 `<input>`으로 처리, **`type` 속성에 따라 종류 결정**
- `id`: 고유 식별자 (input 전용 아님)
- **`name`: 가장 중요한 속성.** name에 지정한 키 이름으로 서버에 전달되며, 서버는 name 기준으로 입력을 구분
- input은 form 안에서만 쓸 수 있는 것은 아님

### type 종류
| type | 설명 |
|---|---|
| `hidden` | 화면에 안 보이지만 서버로 함께 전송 |
| `text` | 한 줄 텍스트 |
| `password` | 비밀번호 (`*`, `•`로 표시). value 속성 없음 |
| `search` | 검색 필드 (x 표시, 크로스브라우징 안 됨) |
| `url` | 웹 주소 |
| `email` | 메일 주소 (형식 자동 체크) |
| `tel` | 전화번호 (**입력 체크 안 함**) |
| `radio` | 여러 개 중 **단일** 선택 |
| `checkbox` | 여러 개 중 **다중** 선택 |
| `submit` | 서버로 전송 |
| `reset` | 입력 전부 삭제 |
| `image` | 이미지 버튼 (최근엔 잘 안 씀) |
| `date`, `time` | 날짜, 시간 |

- `<textarea>`: **input 태그가 아님.** 여러 줄 입력. `name`, `cols`(한 줄 최대 문자 수), `rows`(표시 줄 수, 넘으면 스크롤)
- 버튼 표시 내용은 `value`로 지정

> [!important] radio / checkbox의 name
> - **radio는 name을 같게** 설정해야 단일 선택 그룹이 됨
> - checkbox는 name이 같거나 달라도 됨

### input 추가 속성
| 속성 | 설명 |
|---|---|
| `autofocus` | 페이지 로딩 즉시 해당 요소에 커서 |
| `placeholder` | 입력란 힌트. 클릭하면 사라짐 |
| `readonly` | 보기만 가능, 입력 불가 (값 없이 `readonly`만 써도 됨) |
| `required` | submit 시 필수 필드 체크. 오류 메시지는 브라우저마다 다름 |

## 기타 폼 요소
- `<select>` + `<option>`: 드롭다운. `selected`로 최초 선택 항목 지정
- `<optgroup label="">`: select 안 항목 그룹화
- `datalist`(타이핑 가능한 select), `progress`, `meter`

## 연결
- 폼 꾸미기: [[웹_04_CSS기초]] (`input:focus`, `[type=submit]` 속성 선택자)
- 서버 전송 개념: [[컴퓨터네트워크 MOC]]의 [[네트_04_Chapter2_Application_Layer]] (HTTP)
