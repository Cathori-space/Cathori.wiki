<br>

# 📌 목차

1. [자바 코드가 DB에 쿼리를 보내려면]
2. [커넥션을 열고, SQL을 실행하고, 결과를 읽는다]
3. [Statement의 한계 (feat. PreparedStatement)]
4. [비즈니스 로직보다 긴 준비 코드]
5. [JDBC의 한계 — 그래서 JDBCTemplate으로]


<br>

# 1. 자바 코드가 DB에 쿼리를 보내려면

자바 코드가 데이터베이스한테 쿼리를 보내려면 뭐가 필요할까?

일단 **연결(Connection)**이 필요하다. 자바 프로세스와 데이터베이스 사이에 통신 채널을 열어야 한다. 그 채널 위에서 SQL을 실어 보내고, 결과를 받아오는 것. 이게 전부다.

그런데 데이터베이스는 `MySQL`, `Oracle`, `Postgres`  등 다양하다. 제품마다 통신방식이 다르다. 그렇다면 자바 코드가 이 데이터베이스 종류마다 다르게 짜여야한다. 하지만 자바는 그렇게하지 않는다.

자바는 이걸 **인터페이스**로 해결했다. `java.sql` 패키지에 `Connection`, `Statement`, `ResultSet` 같은 인터페이스를 정의해두고, 각 데이터베이스 회사가 "우리 제품용 구현체 만들어서 줄게" 하고 제공하는 방식이다. 그게 **드라이버**다.

```
자바 코드 → JDBC 인터페이스 → 드라이버(구현체) → 데이터베이스
```

`build.gradle`에 `mysql-connector-java` 추가하는 거, 그게 드라이버 가져오는 거다. Oracle 쓰면 Oracle 드라이버, PostgreSQL 쓰면 PostgreSQL 드라이버. 자바 코드는 그대로고 드라이버만 바꾸면 된다.

이 표준 규격 전체를 **JDBC(Java Database Connectivity)** 라고 부른다. 직역하면 "자바가 데이터베이스에 연결하기 위한 표준 인터페이스 규격"이다.

<br>

# 2. 커넥션을 열고, SQL을 실행하고, 결과를 읽는다

JDBC의 핵심 인터페이스는 세 개다. `Connection`, `Statement`, `ResultSet`. 이 세 개가 순서대로 연결되면서 쿼리 한 번이 완성된다.

아래 코드는 특정회원의 id, name, email을 조회하는 코드이다. 위에서 언급한 3개 인터페이스 중심으로 코드를 읽어보자.

```java
Connection conn = dataSource.getConnection(); //커넥션 수립

//비지니스 로직인 SQL문 작성
String sql = "SELECT id, name, email FROM users WHERE id = " + userId;

//SQL 실행 객체 생성 (아직 실행 안 됨)
Statement stmt = conn.createStatement();

//SQL 실행 → ResultSet 반환
ResultSet rs = stmt.executeQuery(sql);

//rs에서 데이터를 꺼내. 자바객체로 만듦
while (rs.next()) {
    Long id = rs.getLong("id");
    String name = rs.getString("name");
    String email = rs.getString("email");
    
    User user = new User(id, name, email);
}
```
<br>

## Connection

**Connection**은 자바 애플리케이션과 데이터베이스 사이의 통신 채널이다. `dataSource.getConnection()`을 호출하는 순간 네트워크 왕복이 발생하고, 데이터베이스로부터 연결을 할당받는다. 여기까지는 말 그대로 "연결"만 된 상태다. 아직 아무 쿼리도 실행되지 않았다.

<br>

## Statement

**Statement**는 그 연결 위에서 SQL을 실행하는 도구다.

여기서 한 가지 짚고 넘어가야 한다. `String sql = "SELECT ..."` 로 만든 문자열은 그냥 자바 메모리에 떠있는 텍스트일 뿐이다. 데이터베이스랑 아무 관계가 없다. 이 문자열을 실제로 데이터베이스에 날리려면 **실행 객체**가 필요하다. 그게 `Statement`다.

`conn.createStatement()`는 "이 커넥션 위에서 SQL을 실행할 수 있는 객체 하나 만들어줘"라는 의미다. 그 다음 `stmt.executeQuery(sql)`로 문자열을 넘기면서 실제로 데이터베이스에 날린다.

실행 메서드는 두 가지다. 읽기 작업이면 `executeQuery()` — 결과가 `ResultSet`으로 돌아온다. 쓰기 작업이면 `executeUpdate()` — 영향받은 행 수가 `int`로 돌아온다.

쓰기 코드는 이렇게 생겼다.

```java
String sql = "UPDATE users SET name = '김기백' WHERE id = " + userId;
Statement stmt = conn.createStatement();
int affectedRows = stmt.executeUpdate(sql);
```

읽기랑 구조는 완전히 같다. 메서드 이름이 `executeUpdate()`로 바뀌고, 반환값이 `ResultSet` 대신 영향받은 행 수 `int`로 바뀌는 것뿐이다.

<br>

## ResultSet

**ResultSet**은 `executeQuery()`가 돌려준 결과다. 즉 쿼리싱행의 결과를 담는 객체다. 데이터베이스가 돌려준 레코드를 자바에서 한 줄씩 읽는 커서라고 보면 된다.

처음엔 첫 번째 행 위에 커서가 위치해 있고, `rs.next()`를 호출할 때마다 한 칸씩 내려간다. 더 이상 행이 없으면 `false`를 반환하고 루프가 끝난다. 

여기서 오해하면 안되는 것은 테이블 풀스캔이아니라. 이미 완성된 데이터 표를 순차적으로 읽는다는 것이다.

JPA를 쓰면 이 과정이 전부 숨겨진다. `em.find(User.class, 1L)` 한 줄 뒤에서 Connection을 열고, Statement로 SQL을 실행하고, ResultSet을 읽어서 `User` 객체로 만들어주는 일을 JPA가 대신 하고 있는 거다.

<br>

# 3. Statement의 한계 (feat. PreparedStatement)


Statement로 같은 조회를 1000번 한다고 해보자.

```java
for (int i = 1; i <= 1000; i++) {
    String sql = "SELECT id, name, email FROM users WHERE id = " + i;
    Statement stmt = conn.createStatement();
    ResultSet rs = stmt.executeQuery(sql);
}
```

DB 입장에서 보면 매번 다른 문자열이 들어온다. `WHERE id = 1`, `WHERE id = 2`, `WHERE id = 3` ... DB는 SQL을 실행하기 전에 반드시 이 과정을 거친다.

```
SQL 문자열 수신 → 파싱 → 실행계획 수립 → 실행
```

문자열이 매번 다르니까 파싱과 실행계획 수립을 1000번 반복한다. 비즈니스 로직은 같은데 DB가 매번 새로 해석하는 셈이다. **Statement의 한계는 여기서 온다. SQL을 문자열로 직접 조립하는 구조상, 값이 바뀌면 DB 입장에선 완전히 다른 SQL이다. 캐싱이 불가능하다.**

PreparedStatement는 이걸 다르게 접근한다.

```java
String sql = "SELECT id, name, email FROM users WHERE id = ?";
PreparedStatement pstmt = conn.prepareStatement(sql); // 파싱 + 실행계획 수립 1번

for (int i = 1; i <= 1000; i++) {
    pstmt.setLong(1, (long) i); // 값만 바꿔서
    ResultSet rs = pstmt.executeQuery(); // 캐싱된 실행계획 재사용
}
```

`?`로 SQL 구조를 고정했다. DB는 구조를 키로 삼아 실행계획을 캐싱해둔다. 값이 바뀌어도 구조가 같으면 캐시를 그대로 쓴다. 1000번 루프에서 파싱과 실행계획 수립은 딱 1번이다.

`?`가 핵심이다. 구조를 고정해야 DB가 "이 구조 전에 본 적 있다"고 캐시를 찾을 수 있다. `?` 없이 문자열을 직접 붙이면 값이 바뀔 때마다 다른 SQL로 인식해서 캐시를 쓸 수 없다.

그리고 `?` 바인딩에서 SQL Injection 방어도 따라온다. `conn.prepareStatement(sql)`를 호출하는 순간 DB는 SQL 구조를 먼저 확정한다. 이후 `setLong()`으로 값을 넣으면 DB는 그 값을 SQL 문법으로 해석하지 않고 데이터로만 취급한다. 구조가 이미 확정됐으니까 값이 아무리 이상해도 SQL을 건드릴 수 없다.

같은 `?`에서 두 가지가 동시에 나온다.

```
? 로 구조 고정 → DB가 실행계획 캐싱 → 성능
? 로 값 바인딩 → DB가 값을 데이터로만 취급 → SQL Injection 방어
```

<br>

# 4. 비즈니스 로직보다 긴 준비 코드


PreparedStatement로 SQL Injection도 막고 성능도 챙겼다. 근데 이걸 실제로 쓰려면 이렇게 된다.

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

하지만 비즈니스 로직은 이게 전부다.

```java
String sql = "SELECT id, name, email FROM users WHERE id = ?";
pstmt.setLong(1, userId);
```

나머지 — 커넥션 얻고, 예외 잡고, 자원 닫고 — 는 비즈니스 로직과 무관하다. 근데 조회 메서드를 하나 더 만들면? 삽입 메서드를 만들면? 이 코드가 그대로 반복된다. SQL만 다르고 나머지는 전부 똑같다.

이런 코드를 **횡단 관심사(Cross-cutting Concern)** 라고 부른다. 비즈니스 로직과 무관하게 여러 곳에 걸쳐 반복적으로 나타나는 코드다. 순수 JDBC에서는 이걸 개발자가 매번 직접 써야 한다.

<br>

# 5. JDBC의 한계 — 그래서 JDBCTemplate으로

순수 JDBC로 개발하면 한 가지 문제가 남는다.

**반복 코드다.** 커넥션 획득, 예외 처리, 자원 반납 — 쿼리 하나마다 이 코드가 그대로 따라붙는다. SQL만 다르고 나머지는 전부 똑같다.

이 한계를 해결하려고 나온 게 **JDBCTemplate**이다. Spring이 순수 JDBC 위에서 반복 코드를 내부로 숨기고, 개발자는 SQL과 결과 매핑만 작성하면 되도록 만든 거다. 준비 코드는 JDBCTemplate 클래스 안에 고정해두고, 쿼리마다 달라지는 부분(SQL, 결과 변환 로직)만 외부에서 받는 구조다.

자바에서 DB에 접근하는 방법은 추상화 수준에 따라 이렇게 나뉜다.

![image.png](attachment:f294c7b6-f2f3-4d9b-a00e-d45a7ccf4e6a:image.png)

**JDBCTemplate과 JPA는 둘 다 순수 JDBC 위에 나란히 서있는 독립적인 기술이다**. JPA가 JDBCTemplate을 거쳐가는 구조가 아니다. 해결하려는 문제 자체가 다르다.

- JDBCTemplate은 반복 코드를 줄이는 것
- JPA는 SQL 대신 객체로 DB를 다루는 것.

여기서 오해하면 안 되는 게 있다. JPA를 쓰면 반복 코드가 사라진 것처럼 보이지만, 내부에서는 똑같이 일어나고 있다. 커넥션 획득, 예외 처리, 자원 반납 — JPA가 대신 써주는 것뿐이지 없어진 게 아니다. JPA가 반복 코드 문제를 해결한 게 아니라, 그냥 눈에 안 보이게 된 것뿐이다.

<br>

# 6. 참고자료

- https://docs.spring.io/spring-data/relational/reference/jdbc.html




