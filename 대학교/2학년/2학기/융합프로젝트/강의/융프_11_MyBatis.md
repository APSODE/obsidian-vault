---
title: MyBatis
subject: 융합프로젝트
order: 11
tags: [융합프로젝트, MyBatis, SQLMapper, 영속성프레임워크]
aliases: [마이바티스, SQL Mapper]
source: 5MyBatis.pptx
---

# MyBatis

상위: [[융합프로젝트 MOC]] | 이전: [[융프_10_트랜잭션_관리와_DB_설계_기초]] | 다음: [[융프_12_멀티쓰레드]]

## 한눈에 보기
- **MyBatis**는 Java 기반의 **영속성 프레임워크(Persistence Framework)**이자 **SQL 매퍼(SQL Mapper)**로, 객체와 SQL 문·저장 프로시저를 XML 또는 어노테이션으로 연결함.
- `SqlSessionFactoryBuilder`가 설정 파일(XML)이나 설정 클래스를 읽어 `SqlSessionFactory`를 생성하고, 이를 통해 SQL 실행과 트랜잭션을 담당하는 `SqlSession`을 획득함.
- XML 기반 매퍼는 `<select>`, `<insert>`, `<update>`, `<delete>` 태그와 `resultType`/`resultMap`으로 쿼리와 결과를 매핑하며, 변경 작업 후 `session.commit()`이 필요함.
- XML 매퍼의 단점(장황함, 타입 안전성 부족, IDE 지원 한계)을 보완하기 위해 `@Select`, `@Results`, `@SelectKey`, `@Param`, `@SelectProvider` 등의 어노테이션을 활용한 **Mapper 인터페이스** 방식을 사용함.

## 영속성 프레임워크와 MyBatis 개요 (p.1~4)

### 주요 Java 영속성 프레임워크 비교
| 프레임워크 | 설명 |
|---|---|
| **Hibernate** | Java 프로그래밍 언어를 위한 **ORM(Object Relational Mapping)** 프레임워크 |
| **Spring Data JPA** | JPA 기반 리포지토리 구현에 사용되며, Spring 생태계의 일부로 JPA 기반 데이터 접근 계층을 강화 지원함 |
| **MyBatis** | XML 기술자(descriptor)나 어노테이션을 사용해 객체와 저장 프로시저 또는 SQL 문을 결합하는 Java 영속성 프레임워크 |
| **EclipseLink** | 관계형, XML, 데이터베이스 웹 서비스를 다루는 포괄적 오픈소스 Java 영속성 솔루션 |
| **Apache OpenJPA** | 독립 실행형 POJO 영속성 계층으로 사용하거나 Java EE 호환 컨테이너에 통합 가능 |
| **Apache Torque** | ORM을 사용해 관계형 데이터베이스의 데이터를 접근·조작하게 해주는 프레임워크 |

### MyBatis 특징 및 SQL 분리 구조
- 원래 Apache의 오픈소스 프로젝트인 **iBATIS**에서 시작하여, 2010년 Google Code로 이전하며 **MyBatis**로 개명됨.
- **SQL 매퍼 구조**: SQL 쿼리(Insert, Select, Update 등)를 별도 영역에 식별자(`insert`, `select`, `update`)와 함께 정의하고, 여러 Java 코드(코드 A, B, C)가 필요한 쿼리 식별자를 호출해 재사용하는 방식임.

> [!warning] 주의
> MySQL 연결 시 `Public Key Retrieval is not allowed` 에러가 발생하면 연결 URL에 `useSSL=false&allowPublicKeyRetrieval=true` 옵션을 추가해야 함.

## MyBatis 초기 설정 및 XML 기반 실행 (p.5~10)

### 의존성 추가 (Gradle)
- `mysql-connector-java` (예: `8.0.26`) 및 `org.mybatis:mybatis` (예: `3.5.19`) 라이브러리 추가 필요.

### 설정 파일 및 디렉터리 구조
- `resources/config/mybatis-config.xml`: `<typeAliases>`, `<environments>`(DB 연결 정보, `<transactionManager type="JDBC"/>`, `<dataSource type="POOLED">`), `<mappers>`(매퍼 XML 경로) 정의.
- `resources/sqlmapper/board.xml`: `<mapper namespace="mapper.BoardMapper">` 내부에 `<resultMap>`과 `<select id="selectAll" resultMap="result">` 등의 SQL 문 작성.

### SqlSessionFactory 생성 및 DAO 실행 흐름
1. **`MyBatisConnectionFactory`** (`persistence` 패키지): `static` 블록에서 `Resources.getResourceAsReader("config/mybatis-config.xml")`로 설정을 읽고 `SqlSessionFactoryBuilder().build(reader, "development")`로 싱글턴 형태의 `SqlSessionFactory`를 초기화함.
2. **`MyBoardDAO`**: 생성자로 `SqlSessionFactory`를 주입받아 `openSession()`으로 `SqlSession`을 열고, `session.selectList("mapper.BoardMapper.selectAll")` 실행 후 `finally` 블록에서 `session.close()` 호출함.
3. **`Main`**: `MyBatisConnectionFactory.getSqlSessionFactory()`를 DAO에 전달해 메서드를 호출하고 결과 리스트를 출력함.

> [!note] 보충
> **스태틱 블록(static block)**: 클래스가 로딩되고 클래스 변수가 준비된 후 자동으로 실행되는 블록임. 한 클래스에 여러 개 삽입 가능하며 주로 클래스 변수 초기화 용도로 사용함.

## Configuration 및 SqlSessionFactory 구조 (p.11~14)

### 객체 생성 흐름 및 역할
- **생성 흐름**: `XML configuration file` 또는 `Configuration class` → **`SqlSessionFactoryBuilder`** → **`SqlSessionFactory`** → 다수의 **`SqlSession`** 생성.
- **`SqlSession`**: SQL 명령 실행에 필요한 모든 메서드를 포함하며, `commit`과 `rollback` 같은 세션(트랜잭션) 관리를 담당함.
- **`SqlSessionFactory`**: `SqlSession` 인스턴스를 제공하는 팩토리 객체임.

### 주요 Configuration 요소
| 요소 | 역할 및 특징 |
|---|---|
| `<typeAliases>` | 전체 패키지 경로가 포함된 클래스명(fully qualified classname)의 반복 입력을 줄이기 위해 짧은 별칭(alias)을 지정함 (예: `BoardDTO`) |
| `<environments>` | 테스트/운영 환경, 마이크로서비스 아키텍처(MSA) 등 환경별 DB 설정 관리. `dataSource`의 `type="POOLED"`는 MyBatis가 제공하는 커넥션 풀(Connection Pool)을 사용함을 의미함 |
| `<mappers>` | 매핑된 SQL 문이 위치한 매퍼 XML 파일 경로를 MyBatis에 알림 |

## Mapper XML 파일과 SQL 실행 (p.15~19)

### `<select>` 주요 속성
- `id`: 네임스페이스 내에서 구문을 식별하는 고유 이름.
- `parameterType`: 전달받을 파라미터의 Java 타입.
- `resultType` / `resultMap`: 조회 결과를 매핑할 타입 또는 명시적 매핑 규칙.
- `flushCache` / `useCache`: 캐시 초기화 및 사용 여부.
- `timeout`: 응답 대기 시간(초 단위).
- `fetchSize`: 쿼리 실행 시 한 번에 가져올 행 수(기본값 10).
- `statementType`: `STATEMENT`, `PREPARED`(기본), `CALLABLE` 중 선택.
- `resultSetType`: `FORWARD_ONLY`, `SCROLL_SENSITIVE`, `SCROLL_INSENSITIVE`, `DEFAULT` 중 선택.

### `resultType` vs `resultMap`
| 구분 | `resultType` | `resultMap` |
|---|---|---|
| 매핑 방식 | 쿼리 결과를 지정된 Java 객체 타입으로 자동 매핑 | 결과 컬럼과 객체 프로퍼티 간의 매핑을 명시적으로 정의 (`<id>`, `<result>`) |
| 사용 시점 | DB 컬럼명과 DTO 필드명이 일치할 때 | DB 컬럼명과 DTO 필드명이 다를 때 (예: `board_id` ↔ `id`) |
| 제약 사항 | 둘 중 **하나만** 사용해야 하며, 동시에 사용할 수 없음 | 둘 중 **하나만** 사용해야 하며, 동시에 사용할 수 없음 |

### `<insert>`, `<update>`, `<delete>` 속성 및 실행
- 공통 주요 속성: `id`, `parameterType`, `flushCache`(true 설정 시 호출마다 2차 캐시 및 로컬 캐시 초기화), `statementType`, `timeout`.
- `<insert>` / `<update>` 전용 속성: `keyColumn`(생성된 키가 있는 테이블 컬럼명), `keyProperty`, `useGeneratedKeys`.
- **실행 방식**: DAO에서 `session.insert("namespace.statementId", dto)` 형태로 호출하며, DB 반영을 위해 반드시 **`session.commit()`**을 호출한 뒤 `finally`에서 `session.close()`를 수행함.

## Java API와 Mapper 인터페이스 (p.20~29)

### XML 기반 Mapper의 단점과 Mapper 인터페이스
- **XML Mapper 단점**: 코드가 장황함(verbose), 타입 안전성(type safe)이 없음, IDE의 자동 완성이나 단위 테스트 기능을 지원하지 못함.
- **Mapper 인터페이스**: `SqlSession` 메서드와 매칭되는 메서드 정의를 가진 Java 인터페이스로, `sqlSessionFactory.getConfiguration().addMapper(BoardMapper.class)`로 등록 후 `session.getMapper(BoardMapper.class)`로 획득해 사용함.

### 트랜잭션 제어 메서드
- 기본적으로 `commit()`과 `rollback()`은 MyBatis가 현재 `SqlSession`에서 변경(`insert`, `update`, `delete`)을 감지했을 때만 실행됨.
- **`commit(true)` / `rollback(true)`**: MyBatis의 내부 변경 추적 여부와 관계없이 강제로 커밋/롤백을 실행함(`force=true`).
- **커밋 전파 흐름**: `SqlSession.commit()` → `MyBatis Transaction.commit()` → `JDBC Connection.commit()` → `DB commit`.

### 주요 어노테이션 정리
| 어노테이션 | 역할 및 특징 |
|---|---|
| `@Select`, `@Insert`, `@Update`, `@Delete` | 인터페이스 메서드에 직접 SQL 문을 지정함 |
| `@Result`, `@Results` | 컬럼과 프로퍼티 간 단일/다중 결과 매핑 정의 (**Setter 기반 매핑**) |
| `@ConstructorArgs`, `@Arg` | 결과 객체의 생성자에 전달할 결과 그룹 정의 (**생성자 기반 매핑**) |
| `@ResultMap` | 기존에 정의된 `@Results`의 `id`를 재사용해 코드 중복 방지. 함께 지정된 `@Results`나 `@ConstructorArgs`를 덮어씀 |
| `@Param` | 선택적 어노테이션. 파라미터에 지정된 이름을 부여해 SQL 내에서 참조할 수 있게 하며 네이밍 컨벤션 차이 해결 |
| `@SelectKey` | `insert` 전(`before=true`) 또는 후(`before=false`)에 값을 조회해 재사용함 (`statement`, `keyProperty`, `resultType`, `before` 속성) |
| `@SelectProvider` 등 (`*Provider`) | **동적 SQL(Dynamic SQL)** 생성을 위한 SQL 문자열 생성기 클래스(`type`)와 메서드(`method`) 지정 (`new SQL().SELECT()...`) |

### `@SelectKey` 사용 시점
- Auto Increment(AI) 제약이 없는 테이블에서 다음에 삽입할 PK를 미리 계산할 때 (`before=true`).
- AI 제약이 있는 테이블에 레코드를 삽입한 뒤 새로 생성된 PK를 가져와 사용할 때 (`before=false`).
- 시퀀스 번호(sequence number)를 관리할 때.

## 시험 포인트
> [!tip] 시험
> - **`resultType`과 `resultMap`의 차이**: 자동 매핑 vs 명시적 매핑이며, 하나의 `<select>`에 둘을 동시에 사용할 수 없음.
> - **트랜잭션 제어**: `insert`/`update`/`delete` 후 `session.commit()` 호출 필수. `commit(true)`/`rollback(true)`는 변경 감지 여부와 무관하게 강제 실행함.
> - **XML Mapper의 단점 3가지**: 장황함(verbose), 타입 안전성(type safe) 부족, IDE 자동완성·단위테스트 미지원.
> - **어노테이션 매핑 방식 구분**: `@Results`는 Setter 기반, `@ConstructorArgs`는 생성자 기반 매핑이며, `@ResultMap`은 기존 `@Results`를 재사용함.
> - **`@SelectKey`의 `before` 속성**과 **동적 SQL을 위한 `@SelectProvider`**의 역할 및 `SQL` 빌더 클래스 사용법.

## 관련 노트
- [[융합프로젝트 MOC]]
- [[데이터베이스 MOC]]
