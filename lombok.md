# lombok
 lombok은 getter, setter 메소드를 자동으로 생성해 주는 도구이다. equals, hashCode, toString 메소드도 자동으로 생성해준다. 클래스에 `@Data` 어노테이션을 붙여주면 된다.

 equals 메소드를 구현할 때, 객체의 내용에 해당하는 멤버 변수들의 값을 모두 비교해야한다. 
 hashCode 메소드를 구현할 때, 객체의 내용에 해당하는 멤버 변수들의 값을 사용하여 해시 값을 계산해야 한다.

 - @Data 어노테이션
  이 어노테이션을 클래스 앞에 붙이면 getter, setter, equals, hashCode, toString 메소드가 자동으로 구현된다.

```
@Data 
public class Student {
   int id;
   String name;
}
```


  equal, hashCode 메소드를 구현할 때, 객체의 내용에 해당하지 않는 멤버 변수의 값은 제외해야 한다. 이 예제는 temp라는 멤버 변수는 무시된다.

```
@Data 
@EqualsAndHashCode(exclude="temp")
@ToString(exclude="temp")
public class Student {
   int id;
   String name;
   int temp;
}
```
클래스에 `@Data` 어노테이션을 붙여주면, lombok에 의해 getter, setter 메소드가 자동으로 생성된다.


***
테이블 이름(register)과 엔터티 클래스이름(Registeration)이 다르면 `@Table` 어노테이션을 활용한다.

`Integer grade;` 
 DB의 grade필드는 nullable필드(null값 가능)인데 int 타입은 null값이 가능하지 않기 때문에, grade변수를 Integer클래스 타입으로 선언해야 한다.

```
@Data
@ToString(exclude={"student","course"})
@EqualsAndHashCode(exclude={"student","course"})
@Entity
@Table(name = "register")
public class Registration {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    int id;
    Integer grade;
    Date createDate;

    @ManyToOne
    @JoinColumn(name = "studentId")
    Student student;

    @ManyToOne
    @JoinColumn(name = "courseId")
    Course course;
}
```
