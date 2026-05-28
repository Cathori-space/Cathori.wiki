# Spring 컨테이너란


`@Service`, `@Repository` — 스프링 프로젝트 하면서 습관처럼 붙여왔다. 근데 왜 붙이는지 정확히 설명할 수 있는가?

처음엔 "이 클래스가 어떤 역할을 하는지 표시하는 것"이라고 생각했다. 틀린 말은 아니다. 근데 그게 목적이라면 주석으로 써도 된다. 굳이 어노테이션으로 붙이는 이유가 있다.

**Spring이 읽기 위해서다.**

Spring은 애플리케이션이 시작될 때 `@Service`, `@Repository`, `@Component`가 붙은 클래스들을 스캔한다. 그리고 그 클래스들을 **객체로 만들어서 보관한다.** 이 보관소가 **Spring 컨테이너**다. 컨테이너에 등록된 객체를 **빈(Bean)** 이라고 부른다.

```
애플리케이션 시작
    ↓
@Service, @Repository, @Component 붙은 클래스 스캔
    ↓
객체 생성
    ↓
컨테이너에 등록 (= 빈 등록)
    ↓
필요한 곳에 주입
```

컨테이너가 없으면 어떻게 됐을까. 개발자가 직접 `new`로 객체를 만들어야 한다.

```java
// 컨테이너 없이 직접 만드는 방식
OrderRepository repo = new OrderRepository();
OrderService service = new OrderService(repo);
```

클래스가 몇 개 없을 때는 괜찮다. 근데 서비스 규모가 커지면 문제가 생긴다. `OrderService`가 `OrderRepository`를 직접 만들면, `OrderRepository`를 바꾸고 싶을 때 `OrderService` 코드를 열어서 수정해야 한다. 둘이 강하게 묶인 거다.

```java
// OrderService가 OrderRepository를 직접 만드는 구조
@Service
public class OrderService {
    private OrderRepository repo = new OrderRepository(); // 강하게 묶임
}
```

반면 컨테이너가 만들어서 주입해주면 달라진다.

```java
// 컨테이너가 주입해주는 구조
@Service
public class OrderService {
    private final OrderRepository repo;

    public OrderService(OrderRepository repo) { // 컨테이너가 넣어줌
        this.repo = repo;
    }
}
```

`OrderService`는 `OrderRepository`가 어떻게 만들어졌는지 모른다. 그냥 받아서 쓸 뿐이다. 만드는 책임이 `OrderService` 밖으로 나간 것이다.

이것이 **IoC(Inversion of Control) — 제어의 역전**이다. 객체를 만드는 제어권이 개발자(`new`)에서 컨테이너로 넘어간 것. Spring 컨테이너는 단순한 보관소가 아니라, **객체의 생성과 의존관계를 관리하는 주체**다.

# 2. IoC- 제어의 역전


스프링을 하면 IoC를 한번쯤은 들어봤다. Inversion of Control의 약자이며, 직역하면 **"제어의 역전"**이다."제어의 역전"이라는 가장 먼저 다음과 같은 의문이 든다. 

#### **1. 무엇에 대한 제어인가?**

여기서 제어는 **객체 생성에 대한 제어권**이다. 바닐라 자바에서는 개발자가 직접 `new`로 객체를 만든다.

```java
OrderRepository repo = new OrderRepository();
OrderService service = new OrderService(repo);
```

객체를 언제, 어떻게 만들지 — 전부 개발자가 결정한다. 개발자가 제어권을 갖는 구조다.

Spring에서는 다르다. `@Service`, `@Repository` 같은 어노테이션을 붙이면 Spring이 애플리케이션 시작 시점에 그 객체를 대신 만들어서 컨테이너에 등록한다. 개발자가 `new`로 만들지 않아도 된다. **객체 생성 제어권이 개발자에서 Spring 컨테이너로 넘어간 것.** 이게 IoC다.

물론 IoC 자체는 스프링에 국한된 개념은 아니다. 범용적인 의미로는 프로그램의 흐름에 대한 제어권이 프레임워크에 있다는 의미다. 그럼 여기서 `User user = new user`같은 것도 객체 생성인데,이건 잘되지않나? 라는 의문이 든다.

#### 2. 모든 객체의 제어권이 넘어가는 건가


아니다. **빈으로 등록된 객체(스프링 컨테이너에 존재하는)에 한해서만** Spring이 생성권한을 가져간다.

`User`, `Order` 같은 도메인 객체는 Spring이 관리하지 않는다. 개발자가 여전히 `new`로 직접 만든다.

```java
// Spring이 관리하는 빈 — 개발자가 new로 안 만듦
@Service
public class OrderService { ... }

// Spring이 관리하지 않는 도메인 객체 — 개발자가 직접 만듦
User user = new User("김기백", "test@email.com");
```

`@Component` 계열 어노테이션(`@Service`, `@Repository`, `@Controller` 등)이 붙은 클래스들 — 즉 컨테이너에 등록될 클래스들에 한해서만 Spring이 제어권을 가져간다.

# 3. DI - 의존성 주입


스프링을 하면 DI도 한번쯤은 들어봤다. Dependency Injection의 약자이며, 직역하면 "의존성 주입"이다. "의존성 주입"이라는 말을 처음 들으면 가장 먼저 다음과 같은 의문이 든다.

- 의존성이 뭔가
- 어디에 주입하냐
- 누가 주입하냐

#### 1. 의존성이 뭔가

`OrderService`가 주문을 처리하려면 `OrderRepository`가 필요하다. `OrderRepository` 없이는 `OrderService`가 동작할 수 없다. 이런 관계를 **의존한다**고 한다. `OrderService`가 `OrderRepository`에 의존하는 것이다.

```java
// OrderService는 OrderRepository 없이 동작 못함 → 의존관계
OrderService → OrderRepository
```

#### 2. 어디에 주입하나

바닐라에서는 의존하는 객체를 **직접 만들었다.**

```java
public class OrderService {
    private OrderRepository repo = new OrderRepository(); // 직접 생성
}
```

`OrderService` 안에 `OrderRepository`가 박혀있는 구조다. 구현체가 고정된다. 테스트할 때 `FakeOrderRepository`로 바꾸고 싶어도 `OrderService` 코드를 열어서 직접 고쳐야 한다.

DI는 이걸 뒤집는다. 직접 만들지 않고 **외부에서 받는다.**

```java
public class OrderService {
    private final OrderRepository repo;

    public OrderService(OrderRepository repo) { // 외부에서 받음
        this.repo = repo;
    }
}
```

의존 객체를 내부에서 만드는 게 아니라, **생성자 파라미터로 주입**받는 것 — 이게 "어디에 주입하냐"의 답이다.

#### 3. 누가 주입하나

**Spring 컨테이너가 주입한다.** 컨테이너가 `OrderService` 빈을 만들 때, 생성자 파라미터를 보고 `OrderRepository`가 필요하다는 걸 파악한다. 컨테이너에 등록된 `OrderRepository` 빈을 찾아서 넣어준다.

```java
컨테이너가 OrderService 생성
    ↓
생성자 파라미터에 OrderRepository가 필요하다는 걸 파악
    ↓
컨테이너에 등록된 OrderRepository 빈을 찾아서 주입
```

`OrderService`는 `OrderRepository`가 어떻게 만들어졌는지 모른다. 그냥 받아서 쓸 뿐이다.

#### IoC와 DI의 관계

```
IoC  → 객체 생성 제어권이 개발자에서 컨테이너로 넘어간 것
DI   → 그 컨테이너가 의존 객체를 찾아서 주입해주는 구체적인 방법
```

IoC가 원칙이라면 DI는 그걸 실현하는 수단이다.

# 4. 빈 등록 흐름


Spring 컨테이너가 빈을 관리한다는 건 알겠다. 그러면 빈은 어떻게 등록하는 걸까. 

빈 등록 방법은 크게 두 가지다.

#### @Component 계열 — 내가 만든 클래스에 붙이는 방식

`@Component` 계열 어노테이션을 클래스에 붙이면 Spring이 애플리케이션 시작 시점에 해당 클래스를 스캔해서 자동으로 빈으로 등록한다.

```java
@Service
public class OrderService { ... }

@Repository
public class OrderRepository { ... }
```

`@Service`, `@Repository`, `@Controller`는 전부 내부적으로 `@Component`를 달고 있다. Spring이 `@Component` 계열 어노테이션을 찾아서 빈으로 등록하는 과정을 **컴포넌트 스캔**이라고 한다.

#### @Bean — 외부 라이브러리를 등록하는 방식

내가 만든 클래스가 아니면 소스코드를 열어서 `@Component`를 붙일 수 없다. 예를 들어 `BCryptPasswordEncoder`는 Spring Security 라이브러리 클래스다. 이런 경우에 `@Bean`을 쓴다.

```java
@Configuration
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

`@Bean`은 반드시 `@Configuration`이 붙은 클래스 안에서 써야 한다.

#### @Configuration이 필요한 이유

`@Bean` 메서드끼리 서로를 호출하는 경우가 있다.

```java
@Configuration
public class AppConfig {

    @Bean
    public OrderService orderService() {
        return new OrderService(orderRepository()); // orderRepository() 호출
    }

    @Bean
    public OrderRepository orderRepository() {
        return new OrderRepository();
    }
}
```

자바 코드 관점에서는 `orderRepository()`가 2번 호출되니까 `new OrderRepository()`도 2번 실행될 것 같다. 그러면 `OrderRepository` 객체가 2개 생긴다. 컨테이너가 같은 빈을 2개 들고 있는 셈이다.

Spring은 이 문제를 `@Configuration`으로 해결한다. `@Configuration`이 붙은 클래스는 Spring이 프록시로 감싸서 컨테이너에 등록한다. 

그 프록시가 `@Bean` 메서드 호출을 가로채서 — 이미 등록된 빈이 있으면 새로 만들지 않고 기존 빈을 반환한다.

```java
orderService() 안에서 orderRepository() 호출
    ↓
프록시가 가로챔
    ↓
"OrderRepository 빈 이미 있네" → 기존 빈 반환
    ↓
new OrderRepository() 실행 안 됨
```

`@Configuration` 없이 `@Bean`만 쓰면 프록시가 만들어지지 않는다. 메서드가 호출될 때마다 새 객체가 생겨서 같은 빈이 여러 개 만들어진다.

#### 정리

```
@Component 계열  → 내 클래스에 직접 붙여서 빈 등록 (컴포넌트 스캔)
@Bean            → 외부 라이브러리나 생성 과정을 직접 제어할 때
@Configuration   → @Bean 메서드들을 담는 그릇. 싱글톤 보장
```

# 5. 의존성 주입 방식

Spring이 의존성을 주입하는 방식은 세 가지다. 결과는 같지만 각각 구조적 차이가 있다.

- 필드 주입
- 생성자 주입
- Setter 주입

```java
// 1. 필드 주입
@Service
public class UserService {
    @Autowired
    private UserRepository userRepository;
}

// 2. 생성자 주입
@Service
public class UserService {
    private final UserRepository userRepository;

    public UserService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}

// 3. setter 주입
@Service
public class UserService {
    private UserRepository userRepository;

    @Autowired
    public void setUserRepository(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

셋 다 결과는 같다. `UserService` 안에 `UserRepository`가 들어온다. 그런데 왜 생성자 주입이 표준인가.

#### 필드 주입의 문제 — @Autowired는 언제 값을 넣는가

필드 주입을 보면 이상한 점이 있다. `userRepository`를 선언만 했지, 값을 할당하는 코드가 없다.

```java
@Autowired
private UserRepository userRepository; // 이 시점엔 null
```

선언 직후엔 `null`이다. `@Autowired`는 Spring한테 **"이 자리에 맞는 빈 찾아서 넣어줘"** 라는 표식이다. Spring은 `UserService` 객체를 먼저 생성한 뒤, `@Autowired`가 붙은 필드를 스캔해서 나중에 값을 집어넣는다.

```
객체 생성 (userRepository = null) → @Autowired 스캔 → 빈 주입
```

**생성과 주입이 두 단계로 분리된다**. 많은 글에서 이 지점을 "생성 직후 null 상태에서 호출되면 NPE"라고 단점으로 꼽는다. 근데 솔직히 말하면, Spring이 빈 초기화 순서를 관리하는 환경에서 그 사이 시점에 호출될 일은 거의 없다. 

개발자가 명시적으로 해당 빈을 직접 건드리지 않는 이상 실제로 문제가 되는 경우는 드물다. 단위테스트 할때 정도 있을것이다.

그렇다면 생성자 주입을 써야 하는 실질적인 이유는 따로 있다. ㅁ

#### final을 붙일 수 있다는 것의 의미

생성자 주입에서만 `final`을 붙일 수 있다.

```java
private final UserRepository userRepository; // 생성자 주입만 가능
private UserRepository userRepository;       // 필드 주입, setter 주입
```

`final`을 보고 의문이 생길 수 있다. "클래스 타입 필드에 `final`을 붙이는 게 무슨 의미가 있나. `int num = 10` 같은 상수 연산을 클래스에 할 일은 없기 때문이다.

`final`의 핵심은 **값을 못 바꾸는 것**이 아니라, **실수로 바꾸는 걸 컴파일 타임에 잡아주는 것**이다.

```java
// final 없음
private UserRepository userRepository;

public void someMethod() {
    userRepository = null; // 컴파일 통과. 런타임에 NPE
}

// final 있음
private final UserRepository userRepository;

public void someMethod() {
    userRepository = null; // 컴파일 오류. 즉시 잡힘
}
```

개발자가 의도적으로 `userRepository = null`을 쓸 일은 없다. 근데 실수는 다른 얘기다. 혼자 짜는 프로젝트면 몰라도, 팀 프로젝트에서는 내가 짠 코드를 다른 사람이 건드린다. `final`은 그 실수를 내가 없어도 컴파일 타임에 막아주는 장치다.

런타임 버그를 컴파일 타임으로 당기는 것 — 이게 `final`의 실질적인 가치다.

#### setter 주입은 언제 쓰는가

setter 주입도 `final`을 못 붙인다. 필드 주입과 같은 한계다. setter 주입이 존재하는 이유는 **선택적 의존성** 때문이다. 있어도 되고 없어도 되는 의존성에 쓴다. 실무에서는 거의 쓰지 않는다.

#### 정리

|  | final | 주입 시점 |
| --- | --- | --- |
| 필드 주입 | ❌ | 생성 후 |
| 생성자 주입 | ✅ | 생성과 동시에 |
| setter 주입 | ❌ | 생성 후 |