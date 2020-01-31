# 1) 기초
 - 웹브라우저의 입력 폼에 입력된 데이터 -> 서버의 액션 메소드
   * 사용자가 입력 폼에 데이터를 입력하고 submit 버튼을 누르면, 입력된 데이터가 서버에 전송된다.
   * 서버에 전송된 데이터는, 서버의 액션 메소드의 파라미터 변수에 채워져 전달된다.
   * @RequestParam("이름") 어노테이션을 사용하여 request parameter 데이터 받기
```java
public String edit1(Model model, @RequestParam("title") String title,
                                 @RequestParam("color") int color) { ~~ }

```
 저 이름의 request parameter가 없으면 400 Bad Request 에러가 발생한다. @RequestParam(value="title", required = false, defaultValue = "디폴트 제목") 이렇게 구현하게 되면, 이 이름의 request parameter가 없어도 에러가 발생하지 않는다.

 - 서버의 액션 메소드에서 서버의 뷰로 전달되는 데이터
   * 액션 메소드의 파라미터 변수에 Model 클래스 객체가 선언되어 있다.

    ex) 
```java
public String edit(Model model {
```

   * 이 model 객체에 데이터를 채운다
```java
model.addAttribute("title", title);
model.addAttribute("color", color);
```

 - 뷰에서 데이터 출력하기
```html
<input type="text" name="title" value="${ title }" class="form-control"/>

<select name="color"  class="form-control">
     <option value="1" ${color == 1 ? "selected" : ""}>빨강</option>
     <option value="2" ${color == 2 ? "selected" : ""}>노랑</option>
     <option value="3" ${color == 3 ? "selected" : ""}>파랑</option>
</select>
```
 출력된 데이터와 태그들이 웹브라우저로 전송된다.

## 1) Edit1
 - Controller
```java
@Controller
public class Form1Controller {

    // 첫 페이지
    @RequestMapping("/")
    public String index(Model model) {
        return "index";
    }

    // edit1
    @RequestMapping(value="/form1/edit1", method=RequestMethod.GET)
    public String edit1(Model model) {
        return "edit1";
    }

    @RequestMapping(value="/form1/edit1", method=RequestMethod.POST)
    public String edit1(Model model, @RequestParam("title") String title,
                                     @RequestParam("color") int color) {
        model.addAttribute("title", title);
        model.addAttribute("color", color);
        System.out.printf("제목: %s. 색: %d\n", title, color);
        return "edit1";
    }
}

```
 - view
```jsp
<body>
	<div class="container">
		<h1>edit1</h1>
		<hr />
		<form method="post">
			<div class="form-group">
				<label>제목:</label> <input type="text" name="title"
					value="${ title }" class="form-control" />
			</div>
			<div class="form-group">
				<label>색:</label> <select name="color" class="form-control">
					<option value="1" ${color == 1 ? "selected" : ""}>빨강</option>
					<option value="2" ${color == 2 ? "selected" : ""}>노랑</option>
					<option value="3" ${color == 3 ? "selected" : ""}>파랑</option>
				</select>
			</div>
			<hr />
			<button type="submit" class="btn btn-primary">Submit</button>
		</form>

	</div>
</body>
```

## 2) Edit2

### 1) 개요
 - 웹브라우저의 입력 폼에 입력된 데이터 -> 서버의 액션 메소드
   * 사용자가 입력 폼에 데이터를 입력하고 submit 버튼을 누르면, 입력된 데이터가 서버에 전송된다.
   * 서버에 전송된 데이터는, 서버의 액션 메소드의 파라미터 변수에 채워져 전달된다.
   * 액션 메소드의 파라미터 객체를 사용하여 request parameter 데이터 받기
```java
@RequestMapping(value="/form1/edit2", method=RequestMethod.POST)
    public String edit2(Model model, Data data) { ~~~ }
```
   * 액션 파라미터 변수가 객체인 경우에, 이 객체의 속성에 데이터가 채워진다.
   * 객체의 속성이란, get 메소드와 set 메소드로 정의된다( ex. getTitle, setTitle)
Data 객체의 속성명과 일치하는 request parameter가 없어도 에러가 발생하지 않는다. 값이 채워지지 않는 멤버 변수에는 객체를 생성할 때 자동으로 채워진 디폴트 값이 그대로 남아있다.(null, 0 등등)

 - 서버의 액션 메소드에서 서버의 뷰로 전달되는 데이터
   * 뷰에 데이터 전달하기
 액션 메소드의 파라미터가 객체이면, 이 객체는 자동으로 model에 추가된다. 추가되는 모델 데이터의 이름은, 그 객체의 클래스 이름에서 첫문자만 소문자로 바꾼 문자열이다.
```java
model.addAttribute("data", data);
```
 위 문장이 spring에 의해서 자동으로 실행되기 때문에, edit2 액션 메소드에 위 문장을 구현할 필요가 없다.

 - 뷰에서 데이터 출력하기
```html
<input type="text" name="title" value="${ data.title }" class="form-control"/>

<select name="color"  class="form-control">
     <option value="1" ${data.color == 1 ? "selected" : ""}>빨강</option>
     <option value="2" ${data.color == 2 ? "selected" : ""}>노랑</option>
     <option value="3" ${data.color == 3 ? "selected" : ""}>파랑</option>
</select>
```
 출력된 데이터와 태그들이 웹브라우저에 전송된다.

### 2) Data.java
```java
public class Data {
    String title;
    int color;

    public String getTitle() {
        return title;
    }

    public void setTitle(String title) {
        this.title = title;
    }

    public int getColor() {
        return color;
    }

    public void setColor(int color) {
        this.color = color;
    }
}
```

### 3) Controller
```java
@RequestMapping(value="/form1/edit2", method=RequestMethod.GET)
public String edit2(Model model) {
    model.addAttribute("data", new Data()); 
    // 이 줄을 삭제해도 에러발생은 하지 않는다. 다만,, 아무것도 출력안됨
    return "edit2";
}

@RequestMapping(value="/form1/edit2", method=RequestMethod.POST)
public String edit1(Model model, Data data) {
    System.out.printf("제목: %s. 색: %d\n", data.getTitle(), data.getColor());
    return "edit2";
}
```

### 4) edit2.jsp
```jsp
<body>
<div class="container">
  <h1>edit2</h1>
  <hr />
  <form method="post">
    <div class="form-group">
      <label>제목:</label>
      <input type="text" name="title" value="${ data.title }" class="form-control"/>
    </div>
    <div class="form-group">
    <label>색:</label>
      <select name="color"  class="form-control">
        <option value="1" ${data.color == 1 ? "selected" : ""}>빨강</option>
        <option value="2" ${data.color == 2 ? "selected" : ""}>노랑</option>
        <option value="3" ${data.color == 3 ? "selected" : ""}>파랑</option>
      </select>
    </div>
    <hr />
    <button type="submit" class="btn btn-primary">Submit</button>
  </form>

</div>
</body>
```

## 4) Edit3
### 1) 개요
 - 뷰에서 데이터 출력하기
```jsp
<form:form method="post" modelAttribute="data">
  <form:input path="title" class="form-control"/>
  <form:select path="color"  class="form-control">
     <form:option value="1" label="빨강" />
     <form:option value="2" label="노랑" />
     <form:option value="3" label="파랑" />
  </form:select>
</form:form>
```
 spring form 확장 태그를 사용하면 input 태그에 value 애트리뷰트 값이 자동으로 출력되고, select 태그의 자식 option 태그에 select 애트리뷰트가 자동으로 출력된다.

### 2) Controller
```java
@RequestMapping(value="/form1/edit3", method=RequestMethod.GET)
public String edit3(Model model) {
    model.addAttribute("data", new Data());  // 이 줄을 생략하면 에러가 발생함.
    return "edit3";
}
@RequestMapping(value="/form1/edit3", method=RequestMethod.POST)
public String edit3(Model model, Data data) {
    System.out.printf("제목: %s. 색: %d\n", data.getTitle(), data.getColor());
    return "edit3";
}
```

### edit3.jsp
```jsp
<form:form method="post" modelAttribute="data">
    <div class="form-group">
      <label>제목:</label>
      <form:input path="title" class="form-control"/>
    </div>
    <div class="form-group">
    <label>색:</label>
      <form:select path="color"  class="form-control">
        <form:option value="1" label="빨강" />
        <form:option value="2" label="노랑" />
        <form:option value="3" label="파랑" />
      </form:select>
    </div>
    <hr />
    <button type="submit" class="btn btn-primary">Submit</button>
</form:form>
```

## 4) Edit4
### 1) ColorOption.java
```java
public class ColorOption {
    int id;
    String name;

    public ColorOption(int id, String name) {
        super();
        this.id = id;
        this.name = name;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}
```

### 2) Controller
```java
    static final ColorOption[] colorOptions = new ColorOption[] {
            new ColorOption(1, "빨강"), new ColorOption(2, "노랑"), new ColorOption(3, "파랑") };

    // edit3
    @RequestMapping(value="/form1/edit4", method=RequestMethod.GET)
    public String edit4(Model model) {
        model.addAttribute("data", new Data());
        model.addAttribute("colorOptions", colorOptions);
        return "edit3";
    }

    @RequestMapping(value="/form1/edit4", method=RequestMethod.POST)
    public String edit4(Model model, Data data) {
        model.addAttribute("colorOptions", colorOptions);
        System.out.printf("제목: %s. 색: %d\n", data.getTitle(), data.getColor());
        return "edit3";
    }
```

### 3) edit4.jsp
```jsp
<form:form method="post" modelAttribute="data">
    <div class="form-group">
      <label>제목:</label>
      <form:input path="title" class="form-control"/>
    </div>
    <div class="form-group">
    <label>색:</label>
      <form:select path="color" items="${colorOptions}" itemValue="id" itemLabel="name" />
    </div>
    <hr />
    <button type="submit" class="btn btn-primary">Submit</button>
  </form:form>
```