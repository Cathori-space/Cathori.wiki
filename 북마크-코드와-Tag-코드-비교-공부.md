### 1. 어노테이션

**TagController**

`@RestController` 는 해당 클래스가 REST API 컨트롤러임을 선언하는 어노테이션이다. `@Controller` + `@ResponseBody` 가 합쳐진 형태로, 메서드의 반환값을 JSON으로 직렬화해서 응답 바디에 담아준다.

`@RequestMapping("/api/tags")` 는 이 컨트롤러의 기본 URL 경로를 `/api/tags` 로 지정한다.

`@AuthenticationPrincipal` 은 현재 로그인한 사용자 정보를 파라미터로 주입받는 어노테이션이다. Spring Security가 인증된 사용자 객체를 `CustomUserDetails` 타입으로 바인딩해준다.

`@RequestBody` 는 HTTP 요청 바디의 JSON 데이터를 Java 객체로 역직렬화해서 파라미터에 바인딩한다.

`@Valid` 는 `@RequestBody` 로 받은 객체의 유효성 검사를 실행한다. `TagCreateRequest` 내부에 선언된 검증 어노테이션들이 이 시점에 동작한다.

`@PathVariable` 은 URL 경로의 `{tagId}` 부분을 파라미터로 바인딩한다.

**TagService**

`@Service` 는 해당 클래스가 비즈니스 로직을 담당하는 서비스 계층임을 선언한다. Spring이 이 클래스를 Bean으로 등록한다.

`@Transactional(readOnly = true)` 는 해당 메서드를 읽기 전용 트랜잭션으로 실행한다. 데이터 변경이 없는 조회 메서드에 적용하면 불필요한 dirty checking을 생략해 성능상 이점이 있다.

`@Transactional` 은 해당 메서드를 트랜잭션으로 묶는다. 메서드 실행 중 예외가 발생하면 전체 작업이 롤백된다.

**TagRepositoryImpl**

`@Repository` 는 해당 클래스가 데이터 접근 계층임을 선언한다. Spring이 Bean으로 등록하고, JPA 예외를 Spring의 `DataAccessException` 으로 변환해주는 역할도 한다.

---

### 2. HTTP 메서드와 경로 매핑

현재 TagController의 엔드포인트는 다음과 같다.

```java
@GetMapping                  // GET    /api/tags
@PostMapping                 // POST   /api/tags
@DeleteMapping("/{tagId}")   // DELETE /api/tags/{tagId}
```

GET과 POST가 `/api/tags` 로 경로가 동일함에도 충돌 없이 동작하는 이유는 HTTP 메서드가 다르기 때문이다. Spring은 URL 경로뿐만 아니라 HTTP 메서드까지 함께 보고 어떤 메서드를 실행할지 결정한다. 즉 같은 경로라도 GET 요청이면 `getTags()`, POST 요청이면 `createTag()` 가 호출된다.

---

### 3. 생성자 결합도

TagController와 TagService 모두 생성자를 직접 작성했다.

```java
// TagController
public TagController(TagService tagService) {
    this.tagService = tagService;
}

// TagService
public TagService(TagRepository tagRepository, UserRepository userRepository) {
    this.tagRepository = tagRepository;
    this.userRepository = userRepository;
}

// TagRepositoryImpl
public TagRepositoryImpl(TagJpaRepository jpaRepository) {
    this.jpaRepository = jpaRepository;
}
```

Spring이 생성자를 통해 의존성을 주입해주기 때문에 동작 자체는 문제없다. 다만 `TagRepositoryImpl` 코드를 보면 이미 `TagRepository` 인터페이스를 구현하고 `TagJpaRepository` 를 내부에 숨기는 구조로 잘 분리되어 있다. 즉 계층 분리 자체는 Bookmark 코드와 동일한 수준이다.

```
TagService
    ↓
TagRepository (도메인 인터페이스)
    ↓
TagRepositoryImpl (구현체)
    ↓
TagJpaRepository (JPA 인터페이스)
```

결합도 측면에서 실질적인 차이는 Bookmark 코드가 `@RequiredArgsConstructor` 를 사용해 생성자를 자동 생성한다는 점이다.

```java
// Bookmark - Lombok 사용
@RequiredArgsConstructor
public class BookmarkService {
    private final BookmarkRepository bookmarkRepository;
    private final NoticeRepository noticeRepository;
}
```

Tag 코드처럼 생성자를 직접 작성하면 필드가 늘어날 때마다 생성자도 함께 수정해야 한다. `@RequiredArgsConstructor` 를 사용하면 `final` 필드를 자동으로 인식해 생성자를 만들어주기 때문에 실수할 여지가 줄어들고 코드도 간결해진다.