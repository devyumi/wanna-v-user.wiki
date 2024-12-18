## Trouble Shooting: MySQL 서브쿼리 연산자 내 LIMIT 사용 불가와 ONLY_FULL_GROUP_BY
마이페이지에 필요한 데이터를 추출하는 과정에서 발생한 MySQL 쿼리 오류에 대해 정리합니다.

<br>

## 문제 발생 ①: 서브쿼리 내 LIMIT 사용 불가
마이페이지에 필요한 데이터(`닉네임`, `프로필사진`, `포인트`, `회원등급`, `리뷰 개수`, `쿠폰 개수`)를 조회하기 위해 다음과 같이 쿼리를 작성했다.

이때 `회원등급`의 경우, `UserGradeLog` 테이블에서 생성일 기준 가장 최신의 row 1개만을 추출해야 하기 때문에 `WHERE` 절 서브쿼리에 `LIMIT` 문법을 사용하였다.

그 결과, 1235 오류가 발생하였다.

```
-- Query
SELECT u.username, u.profile, u.point, ugl.grade, COUNT(r.id), COUNT(uc.id)
FROM User u
JOIN UserGradeLog ugl ON ugl.user_id = u.id
LEFT JOIN Review r ON r.user_id = u.id
LEFT JOIN UserCoupon uc ON uc.user_id = u.id
WHERE u.id = 1
  AND u.id IN (
      SELECT ugl2.user_id
      FROM UserGradeLog ugl2
      WHERE ugl2.user_id = u.id
      ORDER BY ugl2.created_at DESC
      LIMIT 1
  );
```
```
Error Code: 1235. This version of MySQL doesn't yet support 'LIMIT & IN/ALL/ANY/SOME subquery'
```

<br>

## 원인
결론적으로 **서브쿼리에 의해 반환되는 값의 개수보다 LIMIT에 의해 반환되는 값의 개수가 더 크면** 오류가 발생한다. (서브쿼리 반환 개수 < LIMIT 반환 개수 ==> 오류)

예를 들어, 위에서 작성한 서브쿼리의 `ORDER BY ugl2.created_at DESC`까지의 반환 개수가 1개인 상태에서 LIMIT 2를 하게 되면 오류가 발생하는 것이다.

반대로 서브쿼리 반환 개수가 2개인 상태에서 LIMIT 1을 하게 되면 정상적으로 값이 추출될 것이다.

이처럼 서브쿼리로 인해 반환되는 row 개수를 예측할 수 없기 때문에 서브쿼리 내부에서 LIMIT을 사용할 수 없도록 한 것이다.

**MySQL 공식 문서에서도 서브쿼리 내 LIMIT을 사용할 수 없다고 명시하고 있다.**

<img src="https://github.com/user-attachments/assets/cdb6e62f-b343-4a1e-8909-d5c9efbb6533" width="900">
<img src="https://github.com/user-attachments/assets/bd4c5bcc-d50e-4bbf-8cab-4ae0f4ab1bc2" width="900">

<br><br>

## 해결
IN 연산자를 사용하지 않고, MAX 집계 함수를 사용하여 1개의 row가 반환되도록 쿼리를 수정하였다.
```
SELECT u.username, u.profile, u.point, ugl.grade, COUNT(r.id), COUNT(uc.id)
FROM User u
JOIN UserGradeLog ugl ON ugl.user_id = u.id
LEFT JOIN Review r ON r.user_id = u.id
LEFT JOIN UserCoupon uc ON uc.user_id = u.id
WHERE u.id = 1
  AND ugl.created_at = (
	SELECT MAX(ugl2.created_at)
	FROM UserGradeLog ugl2
	WHERE ugl.user_id = u.id
  );
```

<br>

## 문제 발생 ②: ONLY_FULL_GROUP_BY란?
서브쿼리 문제를 해결하자 다른 오류가 발생하였다.
```
Error Code: 1140. In aggregated query without GROUP BY, expression #4 of SELECT list contains nonaggregated column 'wanna_v.ugl.grade'; this is incompatible with sql_mode=only_full_group_by
```

<br>

## 원인
MySQL 공식 문서에서는 `ONLY_FULL_GROUP_BY`를 다음과 같이 정의하였다.
```
(한국어로 의역함)
ONLY_FULL_GROUP_BY란 SELECT, HABING, ORDER BY절에 포함된 컬럼이 GROUP BY절에 없거나 기능적으로 종속되지 않은 비집계 열을 참조하는 쿼리를 거부하는 것을 뜻한다.
```
<br>
이 의미를 이해하기 위해 다음 예시를 준비했다.

[Employees]
|id|department|name|
|:--:|:--:|:--:|
|1|영업|김나나|
|2|영업|박나나|
|3|개발|이나나|


```
-- Query
SELECT department, name
FROM Employees
GROUP BY department;
```

[결과값]
|department|name|
|:--:|:--:|
|영업|?|
|개발|이나나|

<br>

이처럼 `ONLY_FULL_GROUP_BY` 모드가 활성화된 상태에서 SQL문을 실행하면 영업 부서의 이름에 `김나나`와 `박나나` 중 어떤 값을 반환해야 하는지 MySQL을 알 수 없게 된다.

따라서 `GROUP BY`를 사용할 경우 `SELECT` 할 수 있는 컬럼은 `GROUP BY`에 속한 컬럼과 집계 함수로 한정된다는 것을 알 수 있다.

<img src="https://github.com/user-attachments/assets/1c7584ff-44f8-4d6e-8ffe-900785fa9537" width="900">
<img src="https://github.com/user-attachments/assets/1b9d4516-c298-4fab-ab58-d58ecebb99d1" width="900">

<br><br>
## 해결
`GROUP BY`절에 집계 함수를 제외한 컬럼들을 추가하였다.
```
SELECT u.username, u.profile, u.point, ugl.grade, COUNT(r.id), COUNT(uc.id)
FROM User u
JOIN UserGradeLog ugl ON ugl.user_id = u.id
LEFT JOIN Review r ON r.user_id = u.id
LEFT JOIN UserCoupon uc ON uc.user_id = u.id
WHERE u.id = 1
  AND ugl.created_at = (
	SELECT MAX(ugl2.created_at)
	FROM UserGradeLog ugl2
	WHERE ugl.user_id = u.id
  )
GROUP BY u.username, u.profile, u.point, ugl.grade;
```

[결과]

<img src="https://github.com/user-attachments/assets/96eefce3-0956-4b46-8675-8b1fc7221b21" width="600">

<br><br>

## 결론
```
1. MySQL에서는 서브쿼리로 인해 반환되는 row 개수를 예측할 수 없기 때문에 서브쿼리 내부에서 LIMIT을 사용할 수 없다.
2. MySQL은 ONLY_FULL_GROUP_BY 모드가 활성화된 상태에서 GROUP BY절에 포함되지 않은 컬럼을 SELECT 절에 포함하면 어떤 값을 반환해야 하는지 판단할 수 없다.
```

<br>

### 참고문헌
- https://dev.mysql.com/doc/refman/8.4/en/subquery-errors.html
- https://dev.mysql.com/doc/refman/8.4/en/subquery-restrictions.html
- https://dev.mysql.com/doc/refman/8.0/en/group-by-handling.html
- https://dev.mysql.com/doc/refman/8.0/en/sql-mode.html#sqlmode_only_full_group_by