---

### 0. 현재 인증 구조의 핵심 문제

현재 인증 기능은 **JWT 발급 자체는 구현되어 있지만, 토큰을 안전하게 구분하고 갱신하고 폐기하는 흐름이 충분히 설계되어 있지 않다.** 크게 보면 다음 세 영역에서 문제가 있다.

- **토큰 검증**
    - Access Token과 Refresh Token을 명확히 구분하지 못함
    - 토큰 검증이 부실함.
- **세션 관리**
    - 로그아웃 기능 없음
    - 동시에 Refresh 요청이 들어올 경우 경쟁 상태가 발생할 수 있음
- **프론트엔드 토큰 관리**
    - 토큰을 평문 저장
    - Refresh Token을 이용한 자동 재발급 기능이 없음
    - 향후 재발급 구현 시 동시 요청 제어가 필요함

---

## 백엔드

### 1. Access 와 Refresh를 구분할 수 없음

**현재 상태**

Access Token과 Refresh Token에 들어가는 Claim이 사실상 동일하다.

```
sub : 유저 ID
iat : 발급 시각
exp : 만료 시각
```

둘의 차이는 사실상 **만료 시간뿐이다.**

#### 파생되는 문제

`JwtFilter`는 JWT의 **서명과 만료 여부**를 기준으로 토큰을 검증한다.

따라서 유효한 Refresh Token을 일반 API 요청의 Authorization 헤더에 넣더라도, 토큰 자체만 보면 Access Token과 구분하기 어렵다. 즉, 두 토큰의 **용도를 서버가 명확하게 판별할 수 없는 구조**다.

### 개선 방향

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/c4fb6e51-5671-49e7-9f4e-7928313ab55c" />


```
sub  : 유저 ID
type : ACCESS | REFRESH
iat  : 발급 시각
exp  : 만료 시각
```

그리고 각각의 위치에서 허용할 토큰 타입을 제한한다.

```
일반 API 요청
→ ACCESS 토큰만 허용

/api/auth/reissue
→ REFRESH 토큰만 허용
```

---

## 2. 로그아웃 API가 없음

### 현재 상태

`AuthController`에 로그아웃 엔드포인트가 존재하지 않는다.

Refresh Token을 삭제하는 로직은 현재 회원탈퇴 과정에서만 사용된다.

```java
refreshTokenRepository.deleteByUserId(...)
```

### 문제

사용자가 앱에서 로그아웃하면서 로컬 토큰을 삭제하더라도 서버의 Refresh Token은 그대로 남는다.

```
클라이언트
Access Token 삭제
Refresh Token 삭제

        ↓

서버 DB
Refresh Token은 여전히 존재
```

따라서 해당 Refresh Token을 이미 탈취한 사람이 있다면 만료되기 전까지 계속 사용할 수 있다.

### 개선 방향

별도의 로그아웃 API를 제공한다.

```
POST /api/auth/logout
```

로그아웃 요청 시 현재 사용 중인 Refresh Token을 서버에서도 폐기한다.

```
로그아웃
   ↓
클라이언트 토큰 삭제
+
서버 Refresh Token 삭제
```

---

## 3. Refresh Token 재발급 요청의 동시성 제어가 없음

### 현재 상태

현재 재발급 과정은 대략 다음 순서다.

```
1. Refresh Token 조회
2. 기존 Refresh Token 삭제
3. 새로운 Access Token 생성
4. 새로운 Refresh Token 생성
5. 새로운 Refresh Token 저장
```

코드상 `@Transactional`이 적용되어 있지만, 서로 다른 두 요청이 동시에 실행되는 것 자체를 막아주지는 않는다.

기본적인 `READ_COMMITTED` 환경에서 일반 `SELECT`는 해당 row를 독점 잠금하지 않는다.

### 문제

동일한 Refresh Token으로 거의 동시에 두 요청이 들어올 수 있다.

예:

```
Request A ──┐
            ├─ 같은 Refresh Token으로 /reissue
Request B ──┘
```

두 트랜잭션이 기존 토큰을 모두 조회하는 데 성공하면 각각 새로운 Refresh Token을 만들 수 있다.

```
기존 Token R

        ↓

Request A → Token R-A 생성
Request B → Token R-B 생성
```

현재 DB의 `userId`에도 이를 막아주는 유니크 제약이 없기 때문에 토큰 상태가 예상과 다르게 꼬일 가능성이 있다.

이 문제는 특히 프론트엔드에서 여러 API가 동시에 401을 받은 경우 쉽게 발생할 수 있다.

### 개선 방향

Refresh Token Rotation을 사용할 경우 **하나의 Refresh Token이 한 번만 사용될 수 있도록** 서버에서 동시성 제어가 필요하다.

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/20516bf1-b5a7-4909-b8de-9df3861e44b5" />


구현 방법은 별도 설계가 필요하지만 대표적으로 다음을 고려할 수 있다.

```
DB row lock
유니크 제약
세션 단위 상태 관리
Refresh Token rotation/reuse detection
```

---

# 프론트엔드

## 1. Access Token과 Refresh Token을 평문으로 저장함

### 현재 상태

`useAuthStore.ts`에서 Zustand의 `persist`와 `AsyncStorage`를 이용해 토큰을 저장한다.

저장 대상에는 다음이 포함된다.

```
accessToken
refreshToken
```

### 문제

`AsyncStorage`는 암호화된 보안 저장소가 아니다.

따라서 기기가 탈옥·루팅되거나 파일 시스템에 접근할 수 있는 상황에서는 저장된 토큰이 노출될 수 있다.

특히 Refresh Token은 Access Token보다 유효기간이 훨씬 길기 때문에 탈취되었을 때 위험이 더 크다.

### 개선 방향

민감한 인증 정보는 OS에서 제공하는 보안 저장소를 사용한다. React Native / Expo 환경이라면 예를 들어

```
expo-secure-store

iOS     → Keychain
Android → Keystore 기반 저장
```

과 같은 방식을 사용할 수 있다.

---

## 2. Refresh Token을 이용한 자동 재발급이 구현되어 있지 않음

### 현재 상태

백엔드에는

```
POST /api/auth/reissue
```

가 구현되어 있다.

하지만 프론트엔드의 `services/auth.ts`에는 해당 API를 호출하는 기능이 없다.

현재 `api.ts`에서 401 응답을 받으면

```
401 발생
   ↓
clearAuth()
   ↓
로그인 화면 이동
```

으로 처리한다.

코드에도 다음과 같이 명시되어 있다.

```
1차 MVP: refreshToken 갱신 미구현
```

### 문제

Access Token의 유효기간이 1시간이라면 로그인 후 약 1시간 뒤에는 Refresh Token이 아직 유효하더라도 사용자는 다시 로그인해야 한다.

```
Access Token
1시간 후 만료

Refresh Token
아직 29일 이상 남음

        ↓

현재 FE
Refresh Token을 사용하지 않음

        ↓

로그인 화면 이동
```

따라서 현재 상태에서는 백엔드의 Refresh Token 기능이 실질적으로 사용되지 않는다.

### 개선 방향

401 발생 시 바로 로그아웃하지 않고 다음 흐름을 구현한다.

<img width="1000" height="700" alt="image" src="https://github.com/user-attachments/assets/d00946ec-d251-4c5e-a1c5-435321d34a14" />


Refresh Token 자체도 유효하지 않은 경우에만 최종적으로 로그아웃 처리한다.

---

## 3. Refresh 구현 시 동시에 여러 재발급 요청이 발생하지 않도록 해야 함

### 현재 상태

현재는 Refresh 기능 자체가 없기 때문에 아직 발생하지 않는 문제다. 하지만 7번을 단순하게 구현하면 새로운 문제가 발생할 수 있다.

### 문제

한 화면에서 여러 API를 병렬 호출하고 있다고 가정한다.

```
API A ─→ 401
API B ─→ 401
API C ─→ 401
```

각 요청의 인터셉터가 독립적으로 `/reissue`를 호출한다면

```
/reissue
/reissue
/reissue
```

가 거의 동시에 실행될 수 있다. 이는 백엔드 5번의 **Refresh Token 동시성 문제**와 직접 연결된다. 대표적으로, 

**“인증 만료 후 공지피드화면에서 새로고침을 했을때다. 이경우, 태그목록조회 & 공지목록 조회 각각에서 401 발생후 reissue를 호출하게 된다”**

### 개선 방향

프론트엔드에서는 Refresh 요청을 하나만 실행하도록 만들어야 한다.

```
API A → 401 ─┐
API B → 401 ─┼─→ 하나의 reissue 요청
API C → 401 ─┘
                  ↓
             토큰 갱신 완료
                  ↓
        A / B / C 기존 요청 재시도
```

즉 **여러 요청이 하나의 Refresh 작업을 공유하도록 직렬화**하는 구조가 필요하다.

---

# 전체 구조 정리

현재 인증 시스템의 문제를 한 흐름으로 정리하면 다음과 같다.

```
로그인
 ↓
Access Token + Refresh Token 발급
 ↓
[문제 1] 두 토큰의 타입 구분 부족
 ↓
클라이언트 저장
 ↓
[문제 6] AsyncStorage 평문 저장
 ↓
Access Token 만료
 ↓
[문제 7] Refresh를 사용하지 않고 바로 로그아웃
 ↓
Refresh 구현 시
 ↓
[문제 5, 8] 동시 재발급 경쟁 상태 가능
```

결국 현재 인증 구조에서 보완해야 할 핵심은 **“발급된 토큰을 어떤 용도로 신뢰하고, 어디에 저장하고, 언제 갱신하며, 언제 폐기할 것인가”를 명확하게 정의하는 것**이다.