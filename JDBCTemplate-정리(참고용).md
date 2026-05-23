
## 1. 반복되는 코드, 누가 없애주는가

JDBC 글에서 봤던 순수 JDBC 코드, 기억할 것이다.

```java
Connection conn = null;
PreparedStatement pstmt = null;
ResultSet rs = null;

try {
    conn = dataSource.getConnection();
    String sql = "SELECT id, name, email FROM users WHERE id = ?";
    pstmt = conn.prepareStatement(sql);
    pstmt.setLong(1, userId);
    rs = pstmt.executeQuery();
    if (rs.next()) {
        return new User(rs.getLong("id"), rs.getString("name"), rs.getString("email"));
    }
} catch (SQLException e) {
    throw new RuntimeException(e);
} finally {
    if (rs != null) rs.close();
    if (pstmt != null) pstmt.close();
    if (conn != null) conn.close();
}
```

하지만 비즈니스 로직은 아래가 전부다.

```java
String sql = "SELECT id, name, email FROM users WHERE id = ?";
pstmt.setLong(1, userId);
```

나머지 — 커넥션 획득, 예외 처리, 자원 반납 — 는 SQL과 무관하다. 조회 메서드를 하나 더 만들어도, 삽입 메서드를 만들어도 이 코드가 그대로 따라붙는다. SQL만 다르고 나머지는 전부 똑같다.

이걸 뒤집어 생각하면 구조가 보인다. 쿼리마다 **항상 고정인 것**과 **달라지는 것**이 있다.

- **고정**: 커넥션 획득, 예외 처리, 자원 반납
- **달라짐**: SQL, ResultSet을 어떤 객체로 바꿀 것인가

그렇다면 **고정된 코드는 어딘가에 한 번만 써두고, 달라지는 부분만 외부에서 받으면 된다**. JDBCTemplate은 정확히 그 구조로 만들어졌다.

```java
jdbcTemplate.query(sql, rowMapper);
```

`query()` 메서드 내부에는 커넥션 획득, 예외 처리, 자원 반납이 이미 고정으로 짜여있다. 개발자는 SQL과 결과 매핑 로직만 파라미터로 넘기면 된다. 나머지는 JDBCTemplate이 처리한다.

```
query() 내부
  ├── 커넥션 획득      ← JDBCTemplate이 처리 (고정)
  ├── SQL 실행         ← 개발자가 넘김 (달라짐)
  ├── ResultSet → 객체 ← 개발자가 넘김 (달라짐)
  └── 자원 반납        ← JDBCTemplate이 처리 (고정)
```

---

## 2. JDBCTemplate 세팅

JDBCTemplate을 쓰려면 객체가 먼저 있어야 한다. Spring 환경에서는 이렇게 주입받는다.

```java
@Repository
public class UserRepository {

    private final JdbcTemplate jdbcTemplate;

    public UserRepository(JdbcTemplate jdbcTemplate) {
        this.jdbcTemplate = jdbcTemplate;
    }
}
```

`JdbcTemplate`은 Spring이 자동으로 빈으로 등록해준다. `application.properties`에 DB 연결 정보가 있으면 Spring이 DataSource를 만들고, 그 DataSource로 JdbcTemplate을 만들어서 컨테이너에 올려둔다. 개발자는 생성자 주입으로 받아서 쓰면 된다.

```
application.properties의 DB 정보
  → Spring이 DataSource 생성
  → DataSource로 JdbcTemplate 생성
  → 컨테이너에 빈으로 등록
  → @Repository 생성자에 주입
```

---

## 3. SQL 실행 — 읽기와 쓰기

챕터 2까지 JDBCTemplate이 반복 코드를 내부로 숨긴다는 걸 알았다. 그러면 자연스럽게 이 의문이 생긴다.

**"그러면 내 SQL은 누가 어떻게 실행해주는데?"**

JDBCTemplate이 실행해준다. 개발자는 SQL을 작성해서 JDBCTemplate 메서드에 넘기면 된다. JDBCTemplate이 내부에서 SQL 실행 객체를 만들고, `executeQuery()` 또는 `executeUpdate()`를 호출해서 DB에 날린다.

메서드는 **읽기**와 **쓰기**로 나뉜다.

```
읽기 → query()          여러 행 조회
     → queryForObject() 단일 행/값 조회

쓰기 → update()         삽입, 수정, 삭제
```

읽기 메서드는 **조회 결과를 자바 객체로 변환해서 돌려준다**. 쓰기 메서드는 영향받은 행 수를 `int`로 돌려준다. 순수 JDBC에서 `executeQuery()`와 `executeUpdate()`로 나뉘었던 것과 같은 맥락이다.

---

## 4. query() — 여러 행 조회

`query()`는 여러 행을 조회할 때 쓴다. 결과가 `List`로 돌아온다.

```java
List<User> users = jdbcTemplate.query(sql, rowMapper);
```

두 번째 파라미터 `rowMapper`가 낯설 것이다.

### ResultSet을 객체로 바꾸는 문제

`query()`는 내부에서 SQL을 실행하고 ResultSet을 받아온다. 근데 JDBCTemplate 입장에서는 ResultSet을 어떤 객체로 바꿔야 할지 알 수가 없다. `User`로 바꿔야 할 수도 있고, `Order`로 바꿔야 할 수도 있다. 쿼리마다 다르다.

그래서 "ResultSet 한 행을 어떤 객체로 바꿀 것인가"라는 로직을 외부에서 받는다. 그게 `rowMapper`다.

```java
RowMapper<User> rowMapper = (rs, rowNum) -> {
    Long id = rs.getLong("id");
    String name = rs.getString("name");
    String email = rs.getString("email");
    return new User(id, name, email);
};
```

`rs`는 ResultSet, `rowNum`은 현재 행 번호다. 한 행에서 컬럼 값을 꺼내서 객체를 만들어 반환하면 된다. JDBCTemplate은 이 로직을 행마다 반복 호출해서 `List`로 모아 돌려준다.

### 전체 코드

```java
public List<User> findAll() {
    String sql = "SELECT id, name, email FROM users";

    RowMapper<User> rowMapper = (rs, rowNum) ->
        new User(rs.getLong("id"), rs.getString("name"), rs.getString("email"));

    return jdbcTemplate.query(sql, rowMapper);
}
```

### 파라미터가 있는 경우

조건이 있는 조회는 `?` 뒤에 값을 순서대로 넘긴다.

```java
public List<User> findByName(String name) {
    String sql = "SELECT id, name, email FROM users WHERE name = ?";

    RowMapper<User> rowMapper = (rs, rowNum) ->
        new User(rs.getLong("id"), rs.getString("name"), rs.getString("email"));

    return jdbcTemplate.query(sql, rowMapper, name);
}
```

`?`가 여러 개면 순서대로 뒤에 나열하면 된다.

```java
jdbcTemplate.query(sql, rowMapper, param1, param2, param3);
```

---

## 5. queryForObject() — 단일 행 조회

`queryForObject()`는 결과가 정확히 1개인 조회에 쓴다.

```java
User user = jdbcTemplate.queryForObject(sql, rowMapper);
```

`query()`와 사용법은 같다. SQL과 rowMapper를 넘기면 된다. 차이는 반환값이 `List`가 아니라 단일 객체라는 것이다.

### 결과 개수를 강제한다

`queryForObject()`는 결과 개수에 엄격하다.

- 결과가 없으면 → `EmptyResultDataAccessException`
- 결과가 2개 이상이면 → `IncorrectResultSizeDataAccessException`

이게 `query()`와 결정적으로 다른 점이다. `query()`는 결과가 0개든 100개든 그냥 `List`로 돌려준다. `queryForObject()`는 1개가 아니면 예외를 던진다.

그래서 `queryForObject()`를 쓴다는 건 **"이 쿼리는 반드시 결과가 1개여야 한다"는 의도를 코드에 명시**하는 것이다. PK로 단건 조회할 때가 가장 적합하다.

```java
public User findById(Long id) {
    String sql = "SELECT id, name, email FROM users WHERE id = ?";

    RowMapper<User> rowMapper = (rs, rowNum) ->
        new User(rs.getLong("id"), rs.getString("name"), rs.getString("email"));

    return jdbcTemplate.queryForObject(sql, rowMapper, id);
}
```

반대로 `name`으로 조회하면 동명이인이 있을 수 있다. 결과가 2개 이상이 될 수 있는 상황에서는 `queryForObject()`가 부적합하다. 그 경우엔 `query()`로 받아야 한다.

### 단순 값 조회

객체가 아니라 단순 값 하나를 조회할 때도 쓴다. rowMapper 대신 타입 클래스를 넘기면 된다.

```java
public int countUsers() {
    String sql = "SELECT COUNT(*) FROM users";
    return jdbcTemplate.queryForObject(sql, Integer.class);
}
```

---

## 6. update() — 삽입, 수정, 삭제

`update()`는 데이터를 변경하는 작업에 쓴다. 삽입, 수정, 삭제가 전부 이 메서드 하나로 처리된다.

반환값은 **영향받은 행 수** `int`다. 조회처럼 결과를 돌려주는 게 아니라, DB에서 실제로 변경된 행이 몇 개인지를 돌려준다.

### 삽입

```java
public void save(User user) {
    String sql = "INSERT INTO users (name, email) VALUES (?, ?)";
    jdbcTemplate.update(sql, user.getName(), user.getEmail());
}
```

### 수정

```java
public void updateName(Long id, String name) {
    String sql = "UPDATE users SET name = ? WHERE id = ?";
    jdbcTemplate.update(sql, name, id);
}
```

### 삭제

```java
public void delete(Long id) {
    String sql = "DELETE FROM users WHERE id = ?";
    jdbcTemplate.update(sql, id);
}
```

세 개 구조가 완전히 같다. SQL만 다르고, `?`에 값을 순서대로 넘기면 된다.

### 영향받은 행 수 활용

반환값 `int`를 활용하면 실제로 변경이 일어났는지 확인할 수 있다.

```java
public void delete(Long id) {
    String sql = "DELETE FROM users WHERE id = ?";
    int affected = jdbcTemplate.update(sql, id);

    if (affected == 0) {
        throw new RuntimeException("삭제할 대상이 없습니다. id: " + id);
    }
}
```

존재하지 않는 id로 삭제를 시도하면 `affected`가 0이다. 이걸 활용해서 예외를 던지거나 별도 처리를 할 수 있다.

---

## 7. JPA와 JDBCTemplate

솔직히 말하면, 실무에서 JDBCTemplate을 직접 쓰는 경우는 많지 않다. 단순 CRUD는 JPA로 처리되고, 복잡한 쿼리는 JPQL, `@Query`, QueryDSL로 대부분 해결된다.

그럼에도 JDBCTemplate이 유효한 상황이 있다. **영속성 컨텍스트의 추적이 불필요한 상황**이다.

JPA로 10만 건을 조회하면 이렇게 된다.

```
10만 건 SELECT
  → 10만 개 엔티티 객체 생성
  → 10만 개 전부 영속성 컨텍스트에 올라감 (1차 캐시)
  → 더티 체킹을 위해 스냅샷도 10만 개 복사
  → 트랜잭션 끝날 때까지 메모리에 살아있음
```

단순 읽기라면 JPA에서도 대응할 수 있다. DTO 직접 조회로 영속성 컨텍스트에 올리지 않거나, `@Transactional(readOnly = true)`로 스냅샷 생성 자체를 막는 방법이 있다.

하지만 영속성 컨텍스트의 추적 기능이 아예 필요 없고 순수 SQL로 처리하는 게 더 적합한 상황에서는 JDBCTemplate이 나은 선택이다. SQL 실행 → ResultSet → 객체 변환, 끝이다. 추적도 없고 스냅샷도 없다.

**그렇다면 왜 JDBCTemplate을 배웠는가.**

JPA를 쓰면서 흔히 생기는 오해가 있다. 커넥션 획득, 예외 처리, 자원 반납 — 이 반복 코드가 JPA에서는 아예 없어진 것처럼 느껴진다는 것이다. 없어진 게 아니다. `em.find(User.class, 1L)` 한 줄 뒤에서 JPA가 똑같이 하고 있다. JPA가 대신 써주는 것뿐이다.

결국 JDBCTemplate과 JPA는 내부적으로 둘 다 JDBC를 사용한다. 다만 방식이 다르다. JDBCTemplate은 JDBC 위에서 반복 코드를 숨긴 것이고, JPA(Hibernate)는 JDBC를 내부적으로 쓰면서 ORM을 제공한다. JPA가 JDBCTemplate을 거쳐가는 구조가 아니라, 둘 다 JDBC를 각자 직접 쓴다.

```
JDBC
  ├── JDBCTemplate  (반복 코드 숨기기)
  └── Hibernate     (JPA 구현체, ORM 제공)
        └── JPA     (표준 스펙)
```

JPA가 고유하게 제공하는 것이 있다. **ORM**이다. 객체와 관계형 DB 사이의 패러다임 불일치를 해결한다. SQL 한 줄 없이 객체를 다루듯 DB를 다룰 수 있다. 이건 JDBCTemplate이 할 수 없는 영역이다.

JDBCTemplate을 이해했다면, 이제 JPA 뒤에서 실제로 무슨 일이 일어나는지 보일 것이다.