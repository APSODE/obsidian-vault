# ROWNUM

> [[4장 - SQL 고급|← SQL 고급으로 돌아가기]]

---

## 정의

오라클이 내부적으로 자동 생성하는 **가상 컬럼**.  
SQL 조회 결과의 순번(1, 2, 3…)을 나타낸다.

> [!tip] 한 줄 요약
> 내장 함수는 아니지만 자주 쓰이는 키워드.  
> 결과 행에 자동으로 번호를 붙여준다.

---

## 특징

- 오라클이 자동으로 부여하며 별도 선언 불필요
- `WHERE` 절에서 조건으로 사용하면 **결과 행 수를 제한** 가능
- 순번은 정렬 **이전**에 먼저 매겨짐 → 정렬 후 상위 N개 추출 시 서브쿼리 필요

---

## 사용 예시

### 단순 행 수 제한

```sql
-- 고객 목록에서 앞의 2명만 조회
SELECT ROWNUM "순번", custid, name, phone
FROM Customer
WHERE ROWNUM <= 2;
```

### 정렬 후 상위 N개 — 서브쿼리 활용

```sql
-- 가격 순 정렬 후 상위 5개 추출
SELECT *
FROM (SELECT * FROM Book ORDER BY price) b
WHERE ROWNUM <= 5;
```

---

## ⚠️ 자주 나오는 함정

> [!warning] ORDER BY + ROWNUM 순서 주의
> 아래처럼 작성하면 **정렬 전에 5개를 먼저 뽑고**, 그 5개를 정렬하므로 원하는 결과가 나오지 않는다.
> ```sql
> -- ❌ 잘못된 방법
> SELECT * FROM Book
> WHERE ROWNUM <= 5
> ORDER BY price;
> 
> -- ✅ 올바른 방법 (서브쿼리로 먼저 정렬)
> SELECT *
> FROM (SELECT * FROM Book ORDER BY price) b
> WHERE ROWNUM <= 5;
> ```

---

## 관련 문서
- [[4장 - SQL 고급|SQL 고급 — 인덱스]]
