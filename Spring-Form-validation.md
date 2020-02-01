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


