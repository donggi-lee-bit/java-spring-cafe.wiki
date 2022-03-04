https://coding-nyan.tistory.com/71

# 처리 과정

- 매핑을 통해 `Controller`가 특정 `view`를 사용자에게 반환하도록 만든다.
- `Client` -> Request -> Dispatcher Servlet -> Handler Mapping -> Controller -> View -> Response -> `Client`

# @Controller

- `@Controller`를 적어주면 spring에서 알아서 작업해준다.
- `@RestController` 는 `view`가 아닌 `객체` 자체를 반환할 때 쓰인다.

```java
@Controller
public class HelloController {

    @GetMapping("hello")
    public String hello() {
        return "hello";
    }
}
```

- `@GetMapping("hello")` : localhost:8080/hello 요청이 들어오면 아래의 함수를 실행하라라고 해석
- `return "hello"` : 스프링이 자동으로 `resources`의 `templates`에 hello라는 이름의 `view`를 찾아서 반환한다.
    - `static`에 들어가는 `정적` contents는 따로 `controller`가 없어도 알아서 찾아준다. 스프링 컨테이너에 해당 이름을 사용하는 컨트롤러가 없다면 `static` 에서 찾아준다.