## 1) JPQL
  JPQL 문법은 SQL문법과 유사하다.
 
 ex)
```sql
SELECT s
FROM Student s
WHERE s.department.id = 1
```
 -> Student 엔터티 클래스에는 departmentId 멤버 변수가 없고, department 멤버 변수가 있다.

```sql
SELECT s
FROM Student s
WHERE s.department.id IN (1, 2)
ORDER BY name DESC
```
```sql
SELECT s
FROM Student s
WHERE s.name LIKE '김%'
```

## 2) 조인 방법 - single valued association
 - SQL
  학생 목록을 조회할 때, 조회 결과에 학과명을 포함하려면 Student 테이블과 Department 테이블을 조인해야 한다. 예를들어, 학번, 이름, 학과명 목록을 조회하는 SQL은
```sql
SELECT s.studentNo, s.name, d.name
FROM Student s LEFT JOIN Department d ON s.departmentId = d.id
```

 - JPQL
  Student 엔터티 클래스에는 department 멤버 변수가 포함되어 있다.
```java
Department department;
```
그래서 JPQL 언어로 구현할 때는 Department와 조인을 구현할 필요가 없다.
```sql
SELECT s.studentNo, s.name, s.department.name
FROM Student s
```

## 3) 조인 방법 - collection valued association
 - SQL
  
  '200032010' 학번 학생이 수강(registration)하고 있는 강좌(course) 이름을 조회하는 SQL 명령
```sql
SELECT c.name
FROM Student s 
  JOIN Registration r ON s.id = r.studentId
  JOIN Course c ON r.courseId = c.id
WHERE s.studentNo = '200032010'
```

 - JPQL

Student 엔터티 클래스에는 registrations 멤버 변수가 포함되어 있다.
```java
List<Registration> registrations;
```
Registration 엔터티 클래스에는 course 멤버 변수가 포함되어 있다
```java
Course course;
```

'200032010' 학번 학생이 수강(registration)하고 있는 강좌(course) 이름을 조회하는 JPQL 명령은 다음과 같다.
```sql
SELECT r.course.name
FROM Student s JOIN s.registrations r
WHERE s.studentNo = '200032010'

SELECT r.course.name
FROM Registration r
WHERE r.student.studentNo = '200032010'
```

## 4) JPQL 예제
```sql
SELECT s
FROM Department d JOIN d.students s
WHERE d.id = 1

SELECT s.studentNo, s.name, d.name
FROM Department d JOIN d.students s
WHERE d.id = 1

SELECT r.course.name
FROM Student s JOIN s.registrations r
WHERE s.id = 1

SELECT s
FROM Student s
WHERE SIZE(s.registrations) > 5  //수강 강좌의 수가 5를 초괴하는 학생목록

SELECT s
FROM Student s
WHERE SIZE(s.registrations) = 0  //s.registrations IS EMPTY

SELECT s
FROM Student s
WHERE EXISTS (SELECT r.course
              FROM s.registrations r
              WHERE r.course.professor.name = '김국어') //'김국어' 교수의 과목을 하나라도 수강하는 학생
```

## 5) Group by
```sql
학과별 학생 수
SELECT s.department, COUNT(s)
FROM Student s
GROUP BY s.department

강좌별 학생 수
SELECT r.course.name, COUNT(r.student)
FROM Registration r
GROUP BY r.course
```

## 6) JPQL 함수
  JPQL 명령에서 사용할 수 있는 함수
