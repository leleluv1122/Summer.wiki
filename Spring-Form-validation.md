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