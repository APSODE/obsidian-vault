---
title: JDBC 프로그래밍과 MVC 모델
subject: 융합프로젝트
order: 9
tags: [융합프로젝트, JDBC, MVC, DAO·DTO]
aliases: [JDBC 프로그래밍, MVC 모델]
source: JDBC 프로그래밍과 MVC모델.pptx
---

# JDBC 프로그래밍과 MVC 모델

상위: [[융합프로젝트 MOC]] | 이전: [[융프_08_소켓_옵션]] | 다음: [[융프_10_트랜잭션_관리와_DB_설계_기초]]

## 한눈에 보기
- **JDBC(Java Database Connectivity)**를 이용해 MySQL DB에 연결하고 `Statement`·`PreparedStatement`로 SQL을 실행하며 `ResultSet`으로 결과를 수신하는 전반적 절차를 다룸.
- Java 7+ `try-with-resources`를 통한 안전한 자원 해제와 `ResultSet`의 **커서(Cursor)** 및 속성(Type, Concurrency, Holdability)을 정리함.
- **MVC 모델**의 계층 구조(Presentation, Service, Persistence)와 각 계층을 구성하는 **DAO(Data Access Object)**, **DTO(Data Transfer Object)**, Service, View의 역할 및 **싱글톤 패턴(Singleton Pattern)**의 개념을 학습함.

## JDBC 프로그래밍 기초 (p.1~11)

### JDBC 프로그래밍 절차 (p.2)
1. **JDBC 드라이버 로드**: MySQL용 드라이버를 프로그램에 로드함.
2. **DB 연결**: DB 경로, 아이디, 패스워드를 인자로 입력해 접속함(`java.sql` 패키지 사용).
3. **Statement 생성**: SQL문을 DB에 전송하기 위한 객체 생성함.
4. **SQL문 전송**: `Statement` 객체의 `executeQuery()` 또는 `executeUpdate()` 메서드로 쿼리 실행함.
5. **쿼리 결과 수신**: 실행 결과를 수신함.
6. **DB 연결 끊기**: 연결 및 자원을 종료함.

### 드라이버 로딩과 DB 연결 (p.3~5, 9~10)
- `Class.forName("com.mysql.cj.jdbc.Driver")` 호출 시 드라이버 클래스를 JVM 메모리에 초기화하며, 이후 `DriverManager.getConnection(url, user, password)`에서 이를 사용함.
- 기존 `"com.mysql.jdbc.Driver"`는 deprecated 되어 `"com.mysql.cj.jdbc.Driver"`로 변경됨.
- JDBC 4.0(Java 7) 이후에는 드라이버가 자동 초기화되므로 `Class.forName()` 호출 생략 가능함.

| 문제 상황 | URL 설정 옵션 | 비고 |
|---|---|---|
| 한글 입력·조회 시 깨짐 | `characterEncoding=utf8` | UTF-8 인코딩 지정 |
| KST 타임존 미인식 (connector 5.1 이후) | `serverTimezone=UTC` | XML 등에서 에러 발생 시 `&` 대신 `&` 사용 |
| SSL 관련 에러 | `useSSL=false` | SSL 비활성화 |


### 자원 해제와 `try-with-resources` (p.6~8)
- JDBC 자원은 생성·사용 순서(`Connection` → `Statement` → `ResultSet`)의 **역순**으로 단계적 해제함(`rs.close()` → `stmt.close()` → `conn.close()`).
- Java 7 이후 현업에서는 `try-with-resources` 구문 사용을 권장하며, `finally` 블록 없이도 `try (...)`에 선언한 순서의 역순으로 자원이 자동 해제됨.

### 쿼리 결과 수신 (`ResultSet`) (p.11)
- `SELECT` 문으로 조회한 레코드를 담는 객체임.
- `while (rs.next())`로 읽어올 레코드가 있는 동안(`true`) 반복 조회함.
- `getString()`, `getInt()`, `getTimestamp()` 등 타입별 getter 메서드를 제공하며, 인자로 `int`(column index) 또는 `String`(column name)을 전달함.

## Statement와 PreparedStatement (p.12~18, 26)

### `Statement`의 약점과 `StringBuilder` (p.12, 18)
- `Statement`로 동적 쿼리를 작성할 때 문자열 `+` 연산을 사용하면 가독성이 떨어지고 에러 발생 확률이 높아짐.
- 자바에서 `String`의 `+` 연산은 매번 새로운 `String` 객체를 생성해 메모리를 낭비하므로 지양해야 하며, 문자열 조합이 필요할 때는 `StringBuilder`의 `append()`를 활용함.

### `PreparedStatement` (p.12~14, 26)
- `Statement`를 상속받아 보완한 인터페이스로, 런타임에 값이 결정되는 동적 쿼리나 인수가 많은 복잡한 SQL 처리에 적합함(코드 안정성·가독성 우수).
- SQL문 내 값이 들어갈 자리에 `?`(**placeholder**)를 사용하며, 위치 인덱스는 **1부터 시작**함.
- `setString()`, `setInt()`, `setTimestamp()` 등 값 타입에 맞는 setter로 바인딩 후 실행함.

> [!example] 예제
> ```java
> String preQuery = "INSERT INTO board(title,writer,contents,regdate,hit) VALUES (?,?,?,?,?)";
> PreparedStatement pstmt = con.prepareStatement(preQuery);
> pstmt.setString(1, "preparedStatement");
> pstmt.setString(2, "lee");
> pstmt.setString(3, "preparedStatement test");
> pstmt.setTimestamp(4, Timestamp.valueOf(LocalDateTime.now()));
> pstmt.setInt(5, 0);
> pstmt.executeUpdate();
> ```
>

### SQL 실행 메서드 비교 (p.16)

| 메서드 | 반환 타입 | 대상 SQL 구문 | 특징 |
|---|---|---|---|
| `execute()` | `boolean` | 모든 SQL 구문 | 결과가 `ResultSet`이면 `true`, 아니면(update count 또는 결과 없음) `false` |
| `executeQuery()` | `ResultSet` | `SELECT` | 조회 결과 집합 반환 |
| `executeUpdate()` | `int` | `INSERT`, `UPDATE`, `DELETE` | SQL이 적용된 행(row)의 개수 반환 |


### 인터페이스 상속 관계 (p.17)
- `Statement` (쿼리 실행 메서드 제공) ← `PreparedStatement` (동적으로 더 빠름 + 바이너리 데이터 저장) ← `CallableStatement` (동적으로 더 빠름 + 바이너리 데이터 저장 + 추가 기능).

## ResultSet 자세히 알기 (p.19~25)

### 커서(Cursor) (p.20~21)
- **커서(Cursor)**: `ResultSet`의 특정 행을 가리키는 포인터 역할임.
- 최초 위치는 **BOF(Begin Of File)**이며, `next()` 호출 시 **EOF(End Of File)**에 도달할 때까지 한 행씩 이동하며 행 유무를 `boolean`으로 반환함.
- 첫 번째 레코드만 조회하더라도 값을 읽기 전에 반드시 `next()`를 1회 선행 실행해야 함.

| 메서드 | 기능 |
|---|---|
| `first()` / `last()` | 커서를 첫 번째 행 / 마지막 행으로 이동 |
| `absolute(int rowIndex)` | 지정한 행 위치로 커서 이동 |
| `previous()` | 커서를 이전 행으로 이동 |
| `beforeFirst()` | 커서를 BOF 영역으로 이동 |
| `insertRow()` | 커서 위치에 새로운 행 삽입 |


### `ResultSet` 옵션 (p.22~25)
- 기본 `ResultSet`은 전방(`next()`)으로만 이동 가능하므로, 세밀한 제어를 위해 생성 시 3가지 범주의 속성을 지정할 수 있음.

| 범주 | 상수 옵션 | 설명 |
|---|---|---|
| **Type** (이동 방향·변경 반영) | `TYPE_FORWARD_ONLY` (Default) | 전방으로만 탐색 |
| | `TYPE_SCROLL_INSENSITIVE` | 전·후방 탐색 가능, 다른 트랜잭션의 수정 내용 미반영 |
| | `TYPE_SCROLL_SENSITIVE` | 전·후방 탐색 가능, 다른 트랜잭션의 수정 내용 반영 |
| **Concurrency** (수정 가능 여부) | `CONCUR_READ_ONLY` | 읽기 전용 |
| | `CONCUR_UPDATABLE` | 업데이트 가능 (DB에 직접 update하는 것은 아님, 모든 DB/드라이버가 지원하지는 않음) |
| **Holdability** (커밋 후 유지) | `CLOSE_CURSORS_OVER_COMMIT` | `connection.commit()` 호출 시 모든 `ResultSet` 닫힘 |
| | `HOLD_CURSORS_OVER_COMMIT` | `connection.commit()` 호출 후에도 `ResultSet` 열림 상태 유지 |


## MVC 모델과 계층 구조 (p.27~39)

### MVC 아키텍처와 데이터 흐름 (p.28~29)
- **Presentation Layer**: `Client`, `Controller`, `Viewer`(FX, Swing, HTML, Console)로 구성됨.
- **Service Layer**: 비즈니스 로직을 처리하는 `Service` 객체로 구성됨.
- **Persistence Layer**: DB에 접근하는 `DAO`와 `DB`로 구성됨.
- **처리 흐름**:
  1. Client가 Controller로 요청(request) 전송함.
  2. Controller가 Service 호출함.
  3. Service ↔ DAO ↔ DB 간 `DTO`(Entity)를 주고받으며 데이터 처리함.
  4. Service가 View data update 및 Controller로 결과 반환함.
  5. Controller가 `DTO`(Entity)를 Viewer로 전달해 화면 출력함.

### DTO와 Lombok (p.29~31)
- **DTO(Data Transfer Object)**: 여러 데이터를 하나로 묶어 getter/setter로 조작하는 JavaBean 형태의 클래스임. 테이블의 모든 컬럼을 포함할 필요는 없음.
- **Lombok**: `@Getter`, `@Setter`, `@ToString` 등 어노테이션 하나로 보일러플레이트 코드를 자동 생성하는 라이브러리임.
- IntelliJ 설정: `Lombok` 플러그인 설치 및 `Settings > Build, Execution, Deployment > Compiler > Annotation Processors`에서 `Enable annotation processing` 체크 필요함.

### DAO와 싱글톤 패턴 (p.29, 32~36)
- **DAO(Data Access Object)**: DB 연결, CRUD(`SELECT`, `INSERT`, `UPDATE`, `DELETE`) 수행 및 연결 해제를 담당하며, 쿼리 결과를 setter나 생성자를 통해 직접 DTO에 담아 반환함.
- 다양한 파라미터 처리를 위해 **오버로딩(Overloading)**을 사용하거나 기능별 메서드(`selectAll`, `selectByID` 등)를 분리해 작성함.
- **싱글톤 패턴(Singleton Pattern)**: 애플리케이션 내에서 인스턴스가 단 하나만 존재하도록 강제해 전역 공유하는 패턴임.
  - 구현 핵심: 기본 생성자 `private` 지정 + 자신과 같은 타입의 `static` 필드 정의 + `getInstance()` 메서드로 객체 반환함.
  - 다수 요청 시 매번 DAO를 생성(`new`)하는 비효율을 줄이기 위해 적용할 수 있으나, **싱글톤은 안티패턴**이므로 본 수업에서는 적용하지 않고 `main` 클래스에서 1회 생성 후 공유하는 차선책을 사용함.

### Service 계층과 View 계층 (p.37~39)
- **Service 계층 (`BoardService`)**: 관련 `BoardDAO`를 필드로 가지며, 생성자를 통한 **의존성 주입(Dependency Injection)**으로 DAO를 전달받아 비즈니스 로직을 수행함.
- **View 계층 (`BoardView`)**: 전달받은 `List<BoardDTO>` 등의 데이터를 화면(콘솔 등)에 출력함.
- **`main` 클래스**: `BoardDAO`, `BoardView`, `BoardService(boardDAO)`를 생성해 연결함. 예제에서는 단순화를 위해 생략했으나, 실제 구조에서는 사용자 요청 종류를 분별해 적절한 서비스 로직을 제어하는 **Controller**가 필요함.

## 시험 포인트
> [!tip] 시험
> - **자원 해제 순서**: `Connection` → `Statement` → `ResultSet` 순으로 생성하고, 해제(`close()`)는 반드시 역순(`ResultSet` → `Statement` → `Connection`)으로 수행함. `try-with-resources`도 선언 역순으로 닫힘.
> - **SQL 실행 메서드 구분**: `executeQuery()`(`SELECT`, `ResultSet` 반환) vs `executeUpdate()`(`INSERT`/`UPDATE`/`DELETE`, `int` 반환) vs `execute()`(모두 가능, `boolean` 반환).
> - **`PreparedStatement` placeholder**: `?`의 인덱스는 0이 아니라 **1부터 시작**함.
> - **`ResultSet` 커서**: 첫 번째 행을 읽을 때도 초기 위치가 BOF이므로 반드시 `rs.next()`를 먼저 호출해야 함.
> - **`ResultSet` 옵션**: `TYPE_SCROLL_SENSITIVE`(다른 트랜잭션 변경 반영) vs `INSENSITIVE`(미반영), `CLOSE_CURSORS_OVER_COMMIT` vs `HOLD_CURSORS_OVER_COMMIT`.
> - **싱글톤 패턴 구현 3요소**: `private` 생성자, `static` 인스턴스 필드, `getInstance()` 메서드.

## 관련 노트
- [[융프_11_MyBatis]]
- [[융합프로젝트 MOC]]
- [[데이터베이스 MOC]]
