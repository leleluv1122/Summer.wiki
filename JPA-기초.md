1) Domain Model
  데이터베이스를 설계할 때, 다이어그램으로 데이터베이스에 저장할 정보를 설계한다. 이런 설계 작업의 결과물을 모델이라고 부른다. 즉 데이터베이스 설계 작업에서 작성된 ER 다이어그램도 모델이다. 도메인 모델은 ER 다이어그램과 매우 유사하다. 그렇지만 보통 도메인 모델은 UML 다이어그램으로 작성된다.
도메인 모델에서 도메인 단어의 뜻은, '업무', '분야','영역' 이라고 이해하면 된다. 예를 들어 대학교 학사정보 시스템의 도메인은, 대학교 학사 업무 영역이다. 대학교 학사 업무 영역에는 다음과 같은 개념이 포함된다. 과목, 강좌, 분반, 학기, 수강, 학점, 담당교수, 휴학, 재수강 등 대학교 학사정보 시스템을 개발하려면 먼저 대학교 학사 업무에 대한 깊이있는 이해가 필요하다. 대학교 학사 업무를 정확하게 이해하기 위해서, 이 업무 분야에 포함된 개념들을 정리하고, 그 개념들 사이의 관계를 정리해야 한다. 보통 UML 다이어그램을 그리면서 개념과 관계를 정리한다. 이렇게 만들어진 UML 다이어그램이 대학교 학사 업무에 대한 도메인 모델이다. 도메인 모델의 내용은, 데이터베이스 설계할 때 만들어지는 ER 다이어그램의 내용과 매우 유사하다. 다이어그램 표기법만 다른 것이라고 봐도 좋다. 도메인 모델 UML 다이어그램이 작성되면, 이것으로부터 데이터베이스 스키마가 만들어진다. 그리고, 도메인 모델의 객체와 그들간의 관계가 그대로 JPA Entity 클래스로 구현된다. JPA Entity 클래스에서 Entity 의 의미는, ER 다이어그램의 Entity 와 같은 의미이다.


2) JPA Repository 기본 Method (Spring JPA가 자동구현 메소드)
 - findAll() : 테이블에서 레코드 전체 목록을 조회한다.
 - findById(id) : 기본키 필드값이 id인 레코드를 조회한다.
   ex) Employee employee = employeeRepository.findById(id).get();
 - save(employee) : Employee객체를 저장한다.
 - saveAll(employeeList) : Employee객체 목록을 저장한다.
 - delete(employee) : Employee객체의 id(기본키)값과 일치하는 레코드 삭제
 - deleteAll(employeeList) : Employee객체목록을 테이블에서 삭제
 - count() : 테이블 전체 레코드 수를 리턴한다.
 - exists(id) : id에 해당하는 레코드가 있는지 T/F로 리턴한다.
 - flush() : 데이터 변경작업들이 디스크에 모두 기록되도록 한다.


3) REST API
 안드로이드 앱을 위한 서버를 개발하거나 웹브라우저에서 실행되는 javascript로 개발한 앱을 위한 서버를 개발할 때, REST API 서비스를 제공하는 서버를 구현한다.
 클라이언트의 URL 요청에 대해서 JSON형태의 데이터를 출력하는 서버의 메소드


4) JSON(Javascript Object Notation)
 서버와 클라이언트 사이에 데이터를 주고 받을 때 흔히 사용되는 포멧
JSON 포맷은 Javascript언어의 객체나 배열의 문법과 동일하다.
 ex)
 - 객체
  { id: 1, name: "홍길동", age:18 }
 - int 배열
  [1, 2, 3, 4]
 - 객체배열
  [{ id:1, name:"홍길동", age:18 }, { id:2, name:"전우치", age:19}]


5) RestController
Spinrg MVC 프레임웍에서 REST API 서비스를 구현할 때, 컨트롤러에 @RestController 어노테이션을 붙인다. RestController의 액션 메소드가 리턴하는 Java 객체는 자동으로 JSON 포멧으로 변환되어 클라이언트에 전송된다. RestController의 액션 메소드는, 데이터를 클라이언트에 전송하기 때문에, 뷰(view)가 필요 없다.


6) @ResponseBody
컨트롤러의 액션 메소드 앞에 @ResponseBody 어노테이션을 붙이면, 이 액션 메소드가 리턴하는 Java 객체는 자동으로 JSON 포멧으로 변환되어 클라이언트에 전송된다.
 ex)
@Controller 
public class StudentController {
   public @ResponseBody List<Student> students() {
      List<Student> list = ...;
      return list;
   }

그런데 컨트롤러 앞에 @RestController 어노테이션을 붙이면 그 컨트롤러의 액션 메소드 앞에 @ResponseBody 어노테이션을 붙이지 않고 생략해도 된다.
 ex)
@RestController
public class StudentController {
   public List<Student> students() {
      List<Student> list = ...;
      return list;
   }
}


7) @RequestBody
 RestController의 액션 메소드가 액션 메소드를 호출할 때 전송하는 request parameter 데이터도 JSON 포멧으로 전송하는 것이 일관적이어서 좋다. 이렇게 JSON 포멧으로 전송된 request parameter 데이터를 받을 액션 메소드의 파라미터 변수에는 @RequestBody 어노테이션을 붙여주어야 한다
 ex)
public String update(@RequestBody Student student) {
      ...
   }


8) Request Method
 클라이언트가 서버에 요청(request)을 전달하는 방식(method)을 request method라고 한다. 지금까지 우리가 사용한 request method는 GET, POST들 뿐이다. 그런데 GET, POST 뿐만 아니라 DELETE, PUT도 있다.
REST API서비스를 구현할 때, request method들을 전부 잘 활용하는 것이 바람직하다. 
 - GET: 서버에 데이터를 요청할 때
 - POST: 서버에 저장할 새로운 데이터를 전송할때
 - PUT : 서버의 기존 데이터를 수정하기 위해 전송할 때
 - DELETE: 서버의 데이터 삭제를 요청할 때


9) REST API URL 패턴
 - query string 사용하지 않기
 안좋은 예:
   http://localhost:8080/studentServer/api/student?id=3
 좋은 예:
   http://localhost:8080/studentServer/api/student/3
   Request Method = GET

 - 동사 사용하지 않기
 안좋은 예:
   http://:8080/studentServer/studentDelete?id=3
 좋은 예:
   http://localhost:8080/studentServer/api/student/3
   Request Method = DELETE


10) @PathVriable
 요청된 URL이 http://localhost:8080/api/student/3 이라면, 구현은 
   @RequestMapping("api/student/{id}")
   public Student student(@PathVariable("id") int id)
이렇게 해야된다.


11) 액션 메소드 URL
 컨트롤러 클래스에도 @RequestMapping("URL1") 어노테이션 붙어있고 액션 메소드에도 @RequestMapping("URL2") 어노테이션이 붙어있다면, 그 액션 메소드를 호출하기 위한 URL은 "URL1/URL2" 이다.
 ex) student/list
@Controller
@RequestMapping("studnet")
public class StudentController {
   @RequestMapping("list")
   public String list(...) { 
      ...
   }
}
