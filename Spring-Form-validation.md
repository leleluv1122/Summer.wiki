# 1) 배경지식
## 1) Spring Form validation
 입력 폼에 입력된 내용의 오류를 spring이 자동으로 검사해 주는 기능이다.

 - 입력 폼 submit 과정
   1. 사용자가 웹브라우저에서 입력 폼에 데이터를 입력하고, submit 버튼을 누른다.
```jsp
<form method="post">
   <input type="text" name="studentNumber" />
   <input type="text" name="name" />
   <button type="submit">저장</button>
</form>
```

   2. 서버의 URL이 요청된다. (http request) 입력 폼에 입력된 데이터도 이 요청에 같이 담겨 전송된다. (request parameter)
```sql
studentNumber: "201132055"
name:          "홍길동"
```

   3. spring web mvc 엔진이 그 요청을 받아서, 요청된 URL과 일치하는 액션 메소드를 찾는다.
```java
@RequestMapping(value="studentEdit", method=RequestMethod.POST)
public String studnetEdit(@Valid Student student, Model model, BindingResult bindingResult) {
    . . .
}
```
 spring form validation 기능을 구현하기 위해 @Valid 어노테이션과 BindingResult bindingResult 객체가 추가되었다.

   4. 위 액션 메소드의 파라미터가 객체이기 때문에, spring web mvc 엔진이 아래의 일들이 자동으로 처리한다. 


    1) Student 객체를 생성한다.

```java
Student student = new Student();
```


    2) 생성된 객체에 request parameter 데이터를 채운다

```java
student.setStudentNumber("201132055");
student.setName("홍길동");
```


    3) 생성된 객체를 모델 객체에 등록한다.

```java
model.addAttribute("student", student);
```

   5. Student 객체에 채워진 데이터에 문제가 없는지 검사한다 데이터를 검사할 규칙이, Student 클래스에 등록되어 있어야 한다.

```java
public class Student {
  @NotEmpty
  @Size(min=9, max=12)
  String studentNumber;

  @NotEmpty
  @Size(min=2)
  String name;
}
```

 + spring form validation 기능을 구현하기 위해, @NotEmpty, @Size 어노테이션이 추가되었다.
 @NotEmpty 어노테이션은, 이 멤버 변수 값이 주어져야 한다는 뜻이다. @Size 어노테이션은, 문자열의 최소 길이와 최대 길이를 지정한다.

Student 객체에 채워진 데이터가, 이 어노테이션의 규칙에 부합하는지를 spring web mvc 엔진이 검사한다. 검사 결과가 BindingResult 객체에 등록된다.

   6. 액션 메소드가 호출된다.
```java
studentEdit(student, model, bindingResult0
```

## 2) 모델(model) 클래스
 - request parameter 데이터를 채우기 위한 객체

  앞에서 설명한 입력 폼 submit 과정에서 사용된 Student클래스처럼 request parameter 데이터를 채우기 위한 클래스를 모델 클래스라고 부른다.
```java
@RequestMapping(value="studentEdit", method=RequestMethod.POST)
public String studnetEdit(Student student, Model model) {
   . . .
}
```

 - model 객체에 채워져 뷰에 전달되기 위한 객체
```java
@RequestMapping(value="studentEdit", method=RequestMethod.GET)
public String studnetEdit(Model model) {
  Student student = new Student();
  model.addAttribute("student", student);
  return "studentEdit";
}
```
 코드에서 student 객체는 model 객체에 채워져서 studentEdit.jsp 뷰에 전달된다. 이런 용도로 사용되는 클래스를 모델 클래스라고 부른다

 spring form validation 규칙을 설정하기 위한 어노테이션은 모델 클래스에 추가해야 한다. (@NotEmpty, @Size 등)
```java
public class Student {
  @NotEmpty
  @Size(min=9, max=12)
  String studentNumber;

  @NotEmpty
  @Size(min=2)
  String name;
```

## 3) 엔터티 클래스
JPA 프로그래밍에서 구현하게 되는, @Entity 어노테이션이 붙은 클래스를 엔터티 클래스라고 부른다.
```java
@Entity
public class Student {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    int id;

    @ManyToOne
    @JoinColumn(name = "departmentId")
    Department department;
```
 엔터티 객체는 JPA Repository의 조회 결과 데이터를 리턴할 때 사용되는 객체이다.
```java 
Student student = studentRepository.findByStudentNumber("201132055");
```

 JPA Repository의 save 메소드를 호출하여 데이터를 저장할 때도 엔터티 객체를 사용한다.
```java
studentRepository.save(student); 
```

## 4) 모델 클래스와 엔터티 클래스
 코드를 간결하게 하기 위해서, 모델 클래스를 따로 구현하지 않고, 엔터티 클래스를 모델 클래스 용도로 사용하기도 한다. 그런데 객체지향적으로 좋은 구조를 엄격하게 추구하는 경우에는 모델 클래스, 엔터티 클래스를 따로 구현하기도 한다.

예를 들어 학생 테이블의 경우에 아래의 클래스들을 따로 구현한다.
```
  모델 클래스:   StudentModel
  엔터티 클래스: Student
```

spring form validation 기능을 구현하기 위해서는 엔터티 클래스와 모델 클래스를 구별해서 따로 구현해야 한다. spring form validation 가능을 구현하려면, `@NotEmpty`, `@Size` 어노테이션을 Student 멤버 변수에 붙여야 주어야 하는데, 이 어노테이션들을 엔터티 클래스에 붙이는 것은 바람직하지 않기 때문이다.

spring form validation 어노테이션을 붙여야할 모델 클래스와 (StudentModel 클래스)
JPA 어노테이션을 붙어야할 엔터티 클래스를 (Student 클래스)
따로 구현하는 것이 좋다.

## 5) 컨트롤러 클래스와 서비스 클래스
 컨트롤러 클래스의 역할은 지휘 통제만 하는 것이다. 컨트롤러 클래스에 구체적인 작업을 구현하는 것은 바람직하지 않다.

 컨트롤러 클래스는 서비스 클래스만 참조하고 서비스 클래스의 메소드를 호출해야 한다. 구체적인 작업은 서비스 클래스에 구현되어야 한다. 

 User 테이블에 대해 직접 SELECT/INSERT/UPDATE/DELETE 해야할 작업은, UserDAO 클래스에서 구현해야 한다. UserDAO 클래스 내부에서 UserMapper나 UserRepository를 사용해야 한다.

 User 테이블에 대한 작업을 제외하고, User 클래스 객체에 대해서 무엇을 검사하거나 계산하거나 변경하는 작업은, UserService 클래스에서 구현해야 한다.

컨트롤러 클래스는 가장 높은 위치에서 지휘만 하는 역할을 담당해야 한다. 구체적인 작업 코드를 컨트롤러 클래스에 구현하는 것은 바람직하지 않다.

 강의노트에서는 예제 코드를 간결하게 구현하기 위해서, 컨트롤러 클래스의 코드에서 직접 리포지토리 클래스의 메소드를 호출하였다. 이 구조는 별로 바람직하지 않다.

<u> 컨트롤러 클래스의 코드에서는 서비스 클래스의 메소드만 호출해야 하고, 서비스 클래스의 코드에서 DAO 클래스의 메소드를 호출해야 하고 DAO 클래스의 메소드에서 mybatis mapper 메소드나, JPA repository 메소드를 호출해야 한다. </u>

## 6) 객체지향 설계
 객체지향적으로 바람직한 구조를 만들기 위한 설계 원칙 중 하나는, 클래스들의 역할을 분명히 구분하는 것이다.

 - 컨트롤러의 역할

 컨트롤러의 역할은, 이름 그대로 지휘 통제하는 것이다. 지휘 통제 역할만 해야 한다. 구체적인 작업까지 하는 것은 바람직하지 않다. 지휘 통제만 잘 하기도 어렵기 때문이다.

 - DAO(Data Access Object) 클래스의 역할

 DAO의 역할은, 데이터베이스 테이블에 직업 SELECT/INSERT/UPDATE/DELETE 하는 작업을 하는 것이다. SELECT/INSERT/UPDATE/DELETE 작업을 간단히 CRUD 작업이라고 부른다. (Create, Retrieve, Update, Delete)

 - 서비스 클래스의 역할

 DAO 작업을 제외한 나머지 작업들은 서비스 클래스에 구현되어야 한다. 컨트롤러는 서비스 클래스에게 작업을 지시하기만 해야 한다. 서비스 클래스의 메소드에 작업이 구현되어야 한다.
 
```
컨트롤러 클래스 -> 서비스 클래스 -> DAO 클래스
```

# 2) validation message
## 1) Properties Editor 설치
 메뉴: Help - Install New Software - http://propedit.sourceforge.jp/eclipse/updates 설치
## 2) ValidationMessages.properties 생성
 src/main/resources/ValidationMessages.properties 파일 생성
```java
javax.validation.constraints.Size.message=크기가 {min} 이상 {max} 이하이어야 합니다.
javax.validation.constraints.Email.message=이메일 주소가 바르지 않습니다.
javax.validation.constraints.NotEmpty.message=필수 입력항목입니다. 
```

위 파일의 내용 중에서
javax.validation.constraints.Size 부분은 @Size 어노테이션 클래스의 경로명
javax.validation.constraints.Email 부분은 @Email 어노테이션 클래스의 경로명
javax.validation.constraints.NotEmpty 부분은 @NotEmpty 어노테이션 클래스의 경로명

어노테이션 클래스의 전체 경로명은
UserRegistrationModel.java 파일에서 import 문장에서 확인할 수 있다.
```java
import javax.validation.constraints.Size;
import javax.validation.constraints.Email;
import javax.validation.constraints.NotEmpty;
```
 
위 파일의 내용 중에서 {min} {max} 부분은 @Size(min=3, max=12) 어노테이션에서 min 값과 max 값에 해당한다.

ex)

```java
@Max(10) 
int amount;
```

```java
javax.validation.constraints.Max.message={value} 이하이어야 합니다.
```

# 3) 개별 항목에 대한 에러 메시지 등록
## 1) message 애트리뷰트
 어떤 항목의 @NotEmpty 에러 메시지를 다른 것으로 바꾸려면, 이 어노테이션에 message 애트리뷰트 값으로 에러 메시지를 등록하면 된다

ex)
```java
@NotEmpty
@Size(min=6, max=12)
@Min(1)
```
위 어노테이션들에 message 애트리뷰트 값을 추가하면 다음과 같다.
```java
@NotEmpty(message="학번을 입력하세요")
@Size(min=6, max=12, message="6 자리 이상 12 자리 이하이어야 합니다.")
@Min(value=1, message="양의 정수를 입력하세요")
```


@Min(1)
위와 같이 값이 한 개인 어노테이션에서 그 값 한 개인 애트리뷰트 이름은 value 이다. 애트리뷰트 값이 한 개 뿐일 때, value 이름을 생략할 수 있기 때문에 @Min(1) 도 가능하고 @Min(value=1) 도 가능하다.

그런데 값이 여러 개일 때는 애트리뷰트 이름을 생략할 수 없기 때문에 @Min(value=1, message="양의 정수를 입력하세요") 이렇게 적어야 한다.

예를 들어 @RequestMapping("list") 도 가능하고 @RequestMapping(value="list") 도 가능하다. 그런데 @RequestMapping(value="save", method=RequestMethod.POST) 의 경우에 애트리뷰트 이름을 생략할 수 없다.

# 3) 로직 에러 처리하기
## 1) 개념
 - 로직 에러 처리하기 절차
```
(1) spring form validation 에러가 있다면, 회원 가입 뷰 이름을 리턴한다. 
    회원 가입 뷰 이름이 리턴되면, 웹브라우저 창에 회원 가입 화면이 다시 출력된다.
(2) 입력된 두 비밀번호가 일치하는지 검사한다.
(3) 일치하지 않으면 비밀번호 불일치 에러이다.
  (3-1) bindingResult 객체에 비밀번호 불일치 에러 메시지를 등록한다.
  (3-2) 회원 가입 뷰 이름을 리턴한다.
(4) 입력된 사용자 아이디로 DB 의 사용자 테이블에서 조회한다.
(5) 조회 결과가 null 이 아니면, 사용자 아이디 중복 에러이다.
  (5-1) bindingResult 객체에 사용자 아이디 중복 에러 메시지를 등록한다.
  (5-2) 회원 가입 뷰 이름을 리턴한다.
```

 - BindingResult 객체에 에러 메시지 등록하기
```java
bindingResult.rejectValue("passwd2", null, "비밀번호가 일치하지 않습니다.");
```

 rejectValue 메소드를 호출하여 에러 메시지를 등록한다.

     - 첫째 파라미터: 에러가 발생한 멤버 변수 이름이다.
     - 셋째 파라미터: 에러 메시지이다.

 bindingResult 에 위 에러 메시지가 등록되면, 아래 태그에 그 에러 메시지가 출력된다.
   <form:errors path="passwd2" class="error" />

