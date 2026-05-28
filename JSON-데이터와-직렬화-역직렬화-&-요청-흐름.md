## 1. JSON 데이터와 직렬화 / 역직렬화

클라이언트(Postman, 브라우저 등)는 서버에 데이터를 보낼 때 주로 JSON 형태를 사용한다. 하지만 Spring 서버는 JSON 문자열 자체를 바로 사용할 수 없기 때문에, JSON 데이터를 자바 객체로 변환하는 과정이 필요하다. 이를 역직렬화(Deserialization)라고 한다.

예를 들어 클라이언트가 다음과 같은 JSON 데이터를 전송했다고 가정한다.

```json id="jwb63n"
{
  "name": "김재민",
  "age": 24
}
```

Spring에서는 `@RequestBody`를 사용하여 이 JSON 데이터를 `MemberRequestDto` 객체로 자동 변환한다.

```java id="wbx01w"
@PostMapping
public void createMember(@RequestBody MemberRequestDto requestDto) {
}
```

이 과정에서 Spring 내부의 Jackson 라이브러리가 JSON 데이터를 분석하여 자바 객체로 변환한다. 즉,

```text id="z0yfjh"
JSON → Java Object
```

과정을 역직렬화(Deserialization)라고 한다.

반대로 서버가 클라이언트에게 데이터를 응답할 때는 자바 객체를 다시 JSON 형태로 변환해야 한다. 예를 들어 Controller에서 다음과 같이 객체를 반환하면,

```java id="fw6ovl"
return new MemberResponseDto(member);
```

Spring이 자동으로 자바 객체를 JSON으로 변환하여 클라이언트에게 응답한다.

```text id="9z5lgf"
Java Object → JSON
```

이 과정을 직렬화(Serialization)라고 한다.

즉, Spring에서는 클라이언트와 서버가 데이터를 주고받기 위해 JSON과 자바 객체 간의 변환 과정이 반드시 필요하다.

---

## 2. 클라이언트 요청이 서버에 도착하는 과정

클라이언트의 요청은 Controller로 바로 도착하는 것이 아니다. Spring에서는 요청을 처리하기 전에 여러 과정을 거친다.

전체 흐름은 다음과 같다.

```text id="s1tbhn"
클라이언트(Postman, 브라우저)
    ↓
HTTP 요청 발생
    ↓
Tomcat(Web Server)
    ↓
DispatcherServlet
    ↓
Controller
    ↓
Service
    ↓
Repository
    ↓
Database
```

먼저 클라이언트가 HTTP 요청을 보내면, 요청은 내장 웹 서버인 Tomcat이 받는다. Tomcat은 요청을 Spring의 `DispatcherServlet`에게 전달한다.

`DispatcherServlet`은 Spring MVC의 핵심 프론트 컨트롤러 역할을 수행한다. 모든 요청은 가장 먼저 DispatcherServlet을 거치며, DispatcherServlet은 요청 URL과 HTTP Method를 분석하여 어떤 Controller의 어떤 메서드를 실행할지 결정한다.

예를 들어 다음 요청이 들어오면,

```http id="d0jrz6"
POST /members
```

DispatcherServlet은 `@PostMapping("/members")`가 작성된 Controller 메서드를 찾아 실행한다.

```java id="5j5c0r"
@PostMapping
public MemberResponseDto createMember(
        @RequestBody MemberRequestDto requestDto
) {
    return memberService.createMember(requestDto);
}
```

이후 Controller는 Service 계층에 작업을 요청하고, Service는 Repository를 통해 데이터베이스와 통신한다. 최종 결과는 다시 Controller로 반환되며, Spring이 객체를 JSON으로 직렬화하여 클라이언트에게 응답한다.

즉, 클라이언트의 요청은 Controller로 바로 가는 것이 아니라, Tomcat과 DispatcherServlet을 거쳐 적절한 Controller로 전달되는 구조이다.
