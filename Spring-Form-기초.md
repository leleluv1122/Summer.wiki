# 1) 기초
 - 웹브라우저의 입력 폼에 입력된 데이터 -> 서버의 액션 메소드
   * 사용자가 입력 폼에 데이털ㄹ 입력하고 submit 버튼을 누르면, 입력된 데이터가 서버에 전송된다.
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
