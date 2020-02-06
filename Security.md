## 1. 기초지식
### 1) authentication authorization
 - authentication 이란?
   사용자의 신원을 식별하는 기능. (로그인 기능)

   로그인 아이디와 비밀번호를 사용하여 사용자 신원을 확인하는 방법이 가장 널리 사용된다. 홍채 인식이나 얼굴인식 방법이 앞으로는 많이 사용될 것이다.

 - authorization
   쉽게 말해서, 권한 관리 기능

   현재 사용자가 어떤 권한을 가지고 있는지, 이 기능을 실행할 수 있는 권한은 무엇인지의 정보를 바탕으로 권한 관리 및 통제를 수행한다.

 - role
   authorization에서 권한을 역할(role)이라고 부르기도 한다.

   spring security 에서 권한(역할)은 다음과 같이 표현하는 것이 관례이다.

    ex) ROLE_ADMIN, ROLE_PROFESSOR, ROLE_STUDENT

### 2) Spring Security
 authentication 기능. authorization 기능, 보안 공격에 대한 보호기능 등이 잘 구현된 프레임워크이다. 보안문제가 점점 더 중요해지고 있기 때문에, spring security를 이용해서 로그인 기능과 권한관리 기능을 구현하는 것이 바람직하다.

### 3) Spring Security 확장 태그
```jsp
<%@ taglib uri="http://www.springframework.org/security/tags" prefix="sec" %>
```
  Spring Security 확장 태그를 사용하기 위한 선언이다. JSP 파일의 선두에 이 선언이 있어야 한다.
```jsp
<sec:authorize access="authenticated">
   ...
</sec:authorize>
```
  Spring Security 확장 태그이다. 현재 사용자가 로그인한 사용자인 경우에만 이 태그 사이의 내용이 출력된다.

```jsp
<sec:authorize access="not authenticated">
   ...
</sec:authorize>
```
  현재 사용자가 아직 로그인하지 않은 경우에 이 태그 사이의 내용이 출력된다.

```jsp
<sec:authentication property="user.loginId" />
```
  현재 로그인된 사용자 객체의 loginId 속성값을 출력한다. 즉 User 객체의 getLoginId() 메소드 리턴값이 출력된다.

```jsp
<sec:authentication property="user.name" />
```
  현재 로그인된 사용자 객체의 name 속성값을 출력한다. 즉 User 객체의 getName() 메소드 리턴값이 출력된다.

```jsp
<sec:authentication property="user.email" />
```
  현재 로그인된 사용자 객체의 email 속성값을 출력한다. 즉 User 객체의 getEmail() 메소드 리턴값이 출력된다.

### 4) Spring Security 권한 검사
 - @Secured("ROLE_ADMINISTRATOR")
   이 어노테이션은 액션 메소드에 붙이면, 그 액션 메소드는 "ROLE_ADMINISTRATOR" 권한을 가진 사용자만 실행할 수 있다. 이 권한이 없는 사용자가 실행하면 에러가 발생한다. 

   이 어노테이션을 컨트롤러 클래스에 붙이면, 그 컨트롤러 클래스의 모든 액션 메소드는 "ROLE_ADMINISTRATOR" 권한을 가진 사용자만 실행할 수 있게 된다

```java
@Secured("ROLE_관리자")
@RequestMapping("/user/list")
public String list(Model model, Pagination pagination) {
   return "user/list";
}
```

 - request.IsUserInRole(String role)
   Java 코드에서 현재 사용자 권한을 검사할 때, 이 메소드를 사용한다.
```java
@RequestMapping("/user/index.do")
public String index(Model model, HttpServletRequest request) {
    if (request.isUserInRole("ROLE_PROFESSOR"))
        return "redirect:professor";
    if (request.isUserInRole("ROLE_ADMINISTRATOR"))
        return "redirect:adminostrator";
    return "redirect:student";
}
```
   위 코드는 현재 사용자가 ROLE_PROFESSOR 권한이면, user/professor URL로 리다이렉트하고, 현재 사용자가 ROLE_ADMINISTRATOR 권한이면, user/administrator URL로 리다이렉트하고, 그렇지 않으면 user/student URL로 리다이렉트한다.

 - 뷰에서 사용자 권한을 검사할 때
```jsp
<sec:authorize access="hasRole('ROLE_ADMINISTRATOR')">
   . . .
</sec:authorize>
```
   현재 사용자가 ROLE_ADMINISTRATOR 권한일 경우에만, 이 태그와 그 사이 내용을 출력한다.

### 5) Spring 설정 방법
 - XML 설정 파일
   과거 spring 프로젝트에는 이것 저것 설정할 내용이 아주 많았다. XML 설정 파일에 설정할 사항들을 입력해야 했다. spring프로젝트에 설정할 내용이 아주 많았기 때문에, XML 설정 파일도 많이 만들어야 했다.

 - @어노테이션 설정
   spring이 버전업 되면서 @어노테이션 설정을 자바 소스코드에 입력하는 기능이 추가되었다.

   예) @Controller, @Autowired

   XML 설정 파일에 장황하게 입력하는 것을, 간단한 @어노테이션으로 대신할 수 있기 때문에 XML 설정파일의 내용을 많이 줄일 수 있었다. 그렇지만 @어노테이션만으로 모든 설정을 다 지정할 수는 없었고 여전히 XML 설정파일은 필요했다.

 - Java Config
   XML 설정파일을 대신할 수 있는 방법으로, Java Config 기능이 추가되었다. 설정 사항을 XML 파일에 입력하는 대신, Java Config 클래스에 구현하는 방법이다.

   Java 소스코드에 설정사항을 입력하는 것이라서 오타가 있으면 컴파일 에러가 발생하기 때문에, 실수를 막을 수 있어서 좋다.

 - Spring 3 과 Spring 4
   신규 프로젝트를 시작할 때에는 보통 Spring 4 버전을 사용한다. Spring 4 버전은 Java Config와 @어노테이션 설정을 사용한다. 이미 구축된 프로젝트는 대부분 Spring 3 버전에서 개발되었다.
Spring 3 버전은 XML 설정 파일과 @어노테이션 설정을 사용한다.

 - Spring 설정과 Spring Boot
   Spring 4 버전은 Spring Boot 기능을 사용한다. Spring Boot 기능은, Spring 설정의 디폴트 값을 제공해 주기 위한 기능이다. 많은 경우에 Spring Boot 가 제공하는 디폴트 설정 값이 충분하기 때문에, 따로 설정할 내용이 많이 줄어든다.

### 6) RequestMapping
 액션 메소드에 여러 URL을 설정할 수 있다.

```java
@RequestMapping({"/", "guest/index"})
public String index() {
    return "guest/index";
}
```
 이 액션 메소드에는, "/" URL과 "guest/index" URL 이 설정되어 있다.

  http://localhost:8080/security1/  URL이 요청되었을 때에도
  http://localhost:8080/security1/guest/index  URL이 요청되었을 때도 
  이 액션 메소드가 실행되게 된다.

## 2. Security1 프로젝트
### 1) student1 데이터베이스 + JPA Entity 클래스 구현
 - user 테이블
   * userId : 로그인 아이디
   * password : 비밀번호 / MD5암호화 알고리즘으로 암호화 되어있다. 예제의 password값은 test123이다.
   * userType : 사용자 유형 (관리자, 교수, 학생)

### 2) Repository 클래스 구현
```java
 User findOneByLoginId(String loginId);
```
 User 테이블에서 loginId 필드로 레코드를 조회하는 메소드 / loginId로 조회한 레코드가 2개 이상이면 에러가 발생한다. 오류발생을 막으려면 loginId 필드에 unique index를 생성하면 된다.

### 3) Utility 클래스
 어느 한 프로젝트에서만 사용되는 기능이 아니고, 여러 프로젝트에서 공통으로 사용될 수 있는 범용 기능을 구현한 클래스를 유틸리티 클래스라고 한다.

 비밀번호 암호화, 주민등록번호 암호화, 검사 토큰 암호화 등 여러 분야에서 암호화/복호화 기능이 필요하다. 이 기능을 유틸리티 클래스에 모아서 구현하는 것이 바람직하다.

### 4) Service 클래스
 컨트롤러 클래스에 구체적인 작업 내용을 구현하는 것은 바람직하지 않다. 컨트롤러 클래스는 이름 그대로, 지휘 통제에 해당하는 코드만 들어있어야 한다. 구체적인 작업 내용은 서비스 클래스에 구현되어야 한다.