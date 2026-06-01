# 푸시 알림 발송 방식 도입 검토 보고서

> **프로젝트:** Cathori
> 
> **작성자:** 이정훈
> 
> **버전:** v1.1
> 
> **작성일:** 2026-06-02
> 
> **상태:** 🟢 검토 완료

---

## 1. 개요 (Background)

안드로이드 앱 출시를 앞두고, 서버가 새 공지를 사용자 기기로 보내는 **푸시 알림 발송 경로**를 어떤 방식으로 가져갈지 결정하기 위한 검토 문서다.

- **현황:** 백엔드 알림 파이프라인(`AlertScheduler → AlertService → FcmPort → FcmAdapter`)이 이미 **Firebase Admin SDK 직접 호출** 방식으로 구현·테스트 완료된 상태. 멀티캐스트 발송·재시도(최대 3회)·발송 이력 기록까지 동작함.
- **검토 계기:** 프론트엔드(RN) 푸시 토큰 발급 코드를 작성하는 시점에, Expo 공식 문서가 기본값으로 **Expo Push Service 경유** 방식을 안내하고 있어 경로 변경 필요 여부가 제기됨.
- **목표:** 안드로이드 단독 출시 시점에 **구현·운영 부담이 최소**이면서, 향후 iOS 확장 시 **전환 비용이 통제 가능한** 발송 방식 선정.

---

## 2. 후보군 (Candidates)

1. **Option A — FCM 직접 연동 (현행 유지):** 백엔드가 Firebase Admin SDK로 FCM에 직접 발송. 이미 구현 완료. RN은 네이티브 FCM 토큰(`getDevicePushTokenAsync`) 사용.
2. **Option B — Expo Push Service 경유:** 백엔드/RN이 Expo 엔드포인트(`exp.host/--/api/v2/push/send`)로 요청 → Expo가 FCM/APNs로 중계. RN은 `getExpoPushTokenAsync` 사용. iOS 확장에 유리.

> 단일 기기 직접 호출(레거시 FCM Server Key) 방식은 구글이 종료했고 멀티캐스트·인증 관리가 불가하여 후보에서 제외.

---

## 3. 상세 비교 (Comparison)

| 항목               | Option A — FCM 직접 (추천) | Option B — Expo Push 경유 |
| :--------------- | :--------------------- | :---------------------- |
| **백엔드 구현 복잡도**   | ⭐⭐⭐⭐⭐ (SDK 위임, 구현 완료)  | ⭐⭐ (REST 클라이언트 직접 구현)   |
| **현재 테스트 영향**    | 없음                     | 없음 (`FcmPort` 모킹)       |
| **안드로이드 단독 적합성** | ⭐⭐⭐⭐⭐                  | ⭐⭐⭐ (한 홉 더 경유)          |
| **iOS 확장 용이성**   | ⭐⭐⭐ (서버·앱 양쪽 변경)       | ⭐⭐⭐⭐⭐ (앱 변경 최소)         |
| **전환(되돌리기) 비용**  | 어댑터 1개 교체              | 어댑터 1개 교체               |
| **비용**           | 오픈소스 SDK (무료)          | 오픈소스 (무료)               |

### 🔍 주요 차이점

- **Option A**는 
	- Firebase Admin SDK가 **HTTP 통신·JSON 파싱·청크 분할(500개)·OAuth 토큰 갱신·응답 구조화**를 전부 흡수한다. 
	- `FcmAdapter` 구현이 `sendEachForMulticast()` 호출 + 카운트 추출 두 줄로 끝남.
- **Option B**는 
	- 공식 **Java SDK가 없어** `exp.host` REST API만 제공한다. 
	- 따라서 HTTP 클라이언트, 요청·응답 DTO, `status: ok/error` 파싱, **청크 분할(100개) 직접 구현**
	- `DeviceNotRegistered` 등 **에러 코드 문자열 직접 매핑**, (선택)영수증 2단계 검증을 모두 직접 짜고 검증해야 한다. → SDK가 해주던 잡일이 전부 구현 항목으로 내려옴.
- **테스트 무수정의 의미:** 
	- 두 방식 모두 `AlertServiceTest` 등이 `FcmPort`를 `@MockitoBean`으로 모킹하므로 구현체 교체와 무관하게 통과한다. 
	- 이는 "전환이 쉽다"는 뜻인 동시에 **"지금 안 바꿔도 나중에 똑같이 쉽다"**는 뜻

### RN 클라이언트 라이브러리 선택 — `expo-notifications` vs `@react-native-firebase/messaging`

백엔드 경로(Option A/B)와 별개로, **RN 앱 쪽에서 FCM 토큰을 발급받는 클라이언트 라이브러리**도 두 가지가 존재한다.

| 항목                   | `expo-notifications`                               | `@react-native-firebase/messaging`                          |
| :------------------- | :------------------------------------------------- | :---------------------------------------------------------- |
| **토큰 발급**            | `getDevicePushTokenAsync()` → FCM 토큰               | `messaging().getToken()` → FCM 토큰                           |
| **Expo Push 전환**     | **같은 라이브러리** 안에서 `getExpoPushTokenAsync()`로 한 줄 교체 | 라이브러리 자체를 들어내고 expo-notifications로 교체 필요                    |
| **Foreground 알림 표시** | `setNotificationHandler`로 자체 처리됨                   | 자체 불가 → `notifee` 등 별도 라이브러리 필요                             |
| **Firebase 고급 기능**   | 제한적                                                | `onTokenRefresh`, `setBackgroundMessageHandler`, 토픽 구독 등 풍부 |
| **Expo Go 테스트**      | 가능                                                 | 불가 (네이티브 모듈 → EAS 빌드 필수)                                    |
```
expo-notifications
  에뮬레이터    → 로컬 알림만 가능, PUSH 불가
  실기기 Expo Go → PUSH 수신 테스트 가능 (EAS 빌드 불필요)
  실기기 EAS 빌드 → 모두 가능

@react-native-firebase/messaging
  에뮬레이터    → EAS dev build 올려야 실행 자체 가능
  실기기 Expo Go → 아예 실행 안 됨
  실기기 EAS 빌드 → 모두 가능
```

**선정: `expo-notifications`**

Cathori의 목표가 "지금 FCM 직접, **나중에 Expo Push 전환 가능성 열어두기**"이므로, **전환 시 같은 라이브러리 안에서 함수 한 줄만 바꾸면 되는** `expo-notifications`가 적합하다. 

`@react-native-firebase/messaging`을 택하면 전환 시 라이브러리 자체를 갈아끼워야 해 추상화 이점이 사라진다.

Cathori 앱의 알림 요구사항은 "수신 → 탭 → 상세 화면 이동"이 전부이고, Foreground 표시도 `setNotificationHandler`로 해결되므로 Firebase 고급 클라이언트 기능(토픽 구독, 백그라운드 데이터 메시지 핸들러 등)이 현재 필요하지 않다.

> **재검토 조건:** 토픽 기반 발송, 백그라운드 데이터 메시지, 세밀한 토큰 갱신 제어 등 **Firebase 클라이언트 고급 기능이 구체적으로 필요해지는 시점**에 `@react-native-firebase/messaging` 전환을 재검토한다.

### 🔔 FCM 발송 전략 — 토큰 기반 vs 토픽 기반

FCM은 알림 수신 대상을 지정하는 방식으로 **토큰 기반**과 **토픽 기반** 두 가지를 제공한다.

**토큰 기반 (현재 Cathori 방식)**

```
서버가 매칭 대상 사용자 토큰을 DB에서 조회 → sendEachForMulticast(tokens)
```

서버가 수신자 목록을 직접 관리하고, 토큰 배열을 지정해 발송한다.

**토픽 기반**

```
앱이 messaging().subscribeToTopic("장학금") → 서버가 sendToTopic("장학금")
```

앱이 토픽을 구독해두면, 서버는 토큰 없이 토픽 이름만으로 발송하고 FCM이 구독자 전원에게 배달한다. 수신자 관리를 FCM이 대행하는 구조다.

**Cathori가 토픽 기반이 필요 없는 이유:**

Cathori의 알림 발송 조건은 "새 공지의 **제목이 사용자의 등록 태그와 매칭되는지**"다. 이 매칭은 공지가 올라온 뒤 **서버가 공지 제목 × 사용자 태그를 비교해서 계산**해야 하는 동적 판단이다. 

토픽 기반은 "장학금 토픽 구독자 전원"처럼 사전에 고정된 채널로 뿌리는 방식이라, **공지 내용에 따라 수신 대상이 달라지는** Cathori의 매칭 로직과 맞지 않는다. 어차피 서버가 매칭을 계산하는 이상, 그 결과로 나온 토큰 목록에 직접 쏘는 게 자연스럽다.


> [!note] 토픽 기반은 "공지 카테고리 전체 구독"처럼 정적 채널이 있는 서비스에 적합하다. Cathori의 키워드 × 공지 제목 동적 매칭과는 구조적으로 맞지 않으므로 채택하지 않는다.

---

## 4. 최종 결정 및 근거 (Decision & Rationale)

### 🏆 선정 결과: **Option A — FCM 직접 연동 유지** + **RN 클라이언트: `expo-notifications`**

선정된 핵심 이유는 다음과 같다:

1. **생산성:** 백엔드 발송 로직·재시도·이력·테스트가 이미 완성되어 추가 구현이 거의 없다.
2. **운영 안정성:** Firebase Admin SDK가 멀티캐스트·청크·인증을 검증된 코드로 처리하므로, REST를 직접 짜며 생길 버그 여지가 없다.
3. **현 출시 범위 부합:** 지금은 안드로이드 단독 출시이므로 Expo의 "크로스플랫폼 통합" 이점이 현재는 없다.
4. **전환 안전망 확보:** 백엔드의 `FcmPort` 추상화 덕분에 되돌리기 비용이 어댑터 1개 수준으로 낮아, 미래 전환을 미뤄도 손해가 없다.
5. **RN 라이브러리 통일:** `expo-notifications`를 사용하면 전환 시 같은 라이브러리 안에서 `getDevicePushTokenAsync` → `getExpoPushTokenAsync` 한 줄만 바꾸면 된다. `@react-native-firebase/messaging`은 전환 시 라이브러리 자체를 교체해야 하므로 추상화 이점이 사라진다.

> **Trade-off:** iOS 확장 시 앱·서버 양쪽 변경이 필요한 단점은, **RN 토큰 발급을 `notification.ts` 단일 함수로 캡슐화**하고 **백엔드를 `FcmPort` 인터페이스 뒤로 격리**해 전환 지점을 각각 한 곳으로 좁히는 방식으로 보완한다.

### 🧩 전환 비용을 낮추는 양쪽 추상화 설계

이 결정의 안전망은 **백엔드·프론트엔드 모두 교체 지점을 한 곳으로 좁혀둔 것**이다. 덕분에 미래 전환을 미뤄도 손해가 없다.

**백엔드 — `FcmPort` 인터페이스로 격리**

`AlertService`는 구현체가 아닌 `FcmPort` 인터페이스만 의존한다. 전환 시 `FcmAdapter` → `ExpoPushAdapter` 구현체 하나만 교체하면 되고, `AlertService`·테스트(`@MockitoBean FcmPort`)는 무수정이다.

```
AlertService → FcmPort (인터페이스, 고정) -> 이름만 PushPort로 바꾸면 됨 
                 └─ FcmAdapter  ⇄  ExpoPushAdapter   ← 전환 시 여기만 교체하면 됨
```

**프론트엔드 — 토큰 발급 함수 단일 캡슐화**

RN은 토큰 발급 로직을 `notification.ts` 한 파일에 모아두면, 전환 시 **함수 한 줄만** 바꾸면 된다. 알림 수신·탭 리스너(`addNotificationReceivedListener` 등)는 두 방식에서 동일하게 동작하므로 손댈 필요가 없다.

```ts
// src/services/notification.ts
import * as Notifications from 'expo-notifications';

// 현재: FCM 직접 방식 — 네이티브 FCM 토큰
export const getPushToken = async () => {
  const { data } = await Notifications.getDevicePushTokenAsync();
  return data; // 순수 FCM 토큰 문자열
};

// Expo Push 전환 시 — 위 본문을 아래로 교체 (이정도만 추가하면 됨)
// import Constants from 'expo-constants';
// const projectId =
//   Constants?.expoConfig?.extra?.eas?.projectId ?? Constants?.easConfig?.projectId;
// const { data } = await Notifications.getExpoPushTokenAsync({ projectId });
// return data; // ExponentPushToken[...]
```

```
notification.ts        ← 토큰 발급 추상화 (전환 시 여기만)
    ↓
useAuth / 앱 진입점     ← getPushToken() 호출 → 서버로 전송
    ↓
수신·탭 리스너들        ← 방식 무관, 그대로 유지
```

> 즉 전환이 필요해지는 시점에도 **백엔드는 어댑터 1개, RN은 함수 1개**만 손대면 된다. 양쪽 다 추상화 경계가 잡혀 있어 부담 없이 미룰 수 있다.

---

## 5. 도입 계획 (Action Plan)

- [ ] 백엔드 FCM 직접 연동 구현 및 통합 테스트 (완료)
- [ ] RN `src/services/notification.ts` — `getDevicePushToken()` 단일 함수로 토큰 발급 캡슐화
- [ ] 토큰 서버 등록 API 연동 (앱 실행 시 발급 → 변경 시 갱신)
- [ ] EAS Build에 FCM 자격 증명(`google-services.json` + Service Account Key) 등록
- [ ] 실기기 발송 E2E 검증 (Expo Push Tool로 수신 처리 우선 확인 → 서버 발송 확인)

### 🔁 미래 전환 트리거 (Option B 재검토 조건)

|트리거|전환 작업|
|:--|:--|
|**iOS 앱 출시** 결정|백엔드: `ExpoPushAdapter` 신규 + `FcmAdapter`/`FirebaseConfig` 제거 · RN: `notification.ts` 1줄 교체 · 토큰 마이그레이션(FCM → ExpoPushToken)|
|Firebase Admin SDK 비용/정책 이슈|동일|
|**토픽 구독·백그라운드 데이터 메시지 등 Firebase 고급 클라이언트 기능 필요**|RN: `expo-notifications` → `@react-native-firebase/messaging` 전환 (이 경우 Expo Push 전환 경로는 포기)|

---

## 6. 참고 자료 (References)

- [Firebase Admin SDK — 여러 기기로 메시지 전송 (Java)](https://firebase.google.com/docs/cloud-messaging/send-message#send-messages-to-multiple-devices)
- [Expo — Sending Notifications (Push API)](https://docs.expo.dev/push-notifications/sending-notifications/)
- [Expo — Using FCM for Push Notifications (Android)](https://docs.expo.dev/push-notifications/using-fcm/)
- [Expo — Notifications API Reference](https://docs.expo.dev/versions/latest/sdk/notifications/)
- [velog @gs0428 — expo + FCM으로 푸시 알람 보내기](https://velog.io/@gs0428/expo-FCM%EC%9C%BC%EB%A1%9C-%ED%91%B8%EC%8B%9C-%EC%95%8C%EB%9E%8C-%EB%B3%B4%EB%82%B4%EA%B8%B0) — `@react-native-firebase/messaging` 기반 FCM 직접 연동 사례
- [React Native Firebase — Messaging](https://rnfirebase.io/messaging/usage)