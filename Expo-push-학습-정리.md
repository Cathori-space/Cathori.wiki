## Expo push 학습 정리

> [PromleeBlog — Expo 푸시 알림 A to Z](https://www.promleeblog.com/blog/post/234-expo-notification) · [velog @gs0428 — expo + FCM 푸시 알람](https://velog.io/@gs0428/expo-FCM%EC%9C%BC%EB%A1%9C-%ED%91%B8%EC%8B%9C-%EC%95%8C%EB%9E%8C-%EB%B3%B4%EB%82%B4%EA%B8%B0) · [Expo 공식 문서](https://docs.expo.dev/push-notifications/overview/) 기반으로 정리 했습니다.

---

## 📌 목차

1. [[#1. 개요 — 왜 이 기술인가?]]
2. [[#2. 핵심 개념 이해하기]]
3. [[#3. 기본 사용법]]
4. [[#4. 심화 기능 — 배포 준비(안드로[이드 FCM)]]
5. [[#5. 타 기술과 비교]]
6. [[#6. Q&A]]
7. [[#7. 참고 자료]]

---

## 1. 개요 — 왜 이 기술인가?

> 📎 [Expo — Notifications Overview](https://docs.expo.dev/push-notifications/overview/)

`expo-notifications`는 RN(Expo) 앱에서 **로컬 알림**과 **PUSH 알림**을 한 패키지로 다루는 라이브러리다. 그런데 이 둘을 한 패키지가 다루더라도, 내부 동작은 전혀 다르다. 그 차이를 먼저 잡아야 뒤의 모든 선택이 이해된다.

### 알림이 두 종류로 갈리는 이유

알림이라는 결과(상단 배너·소리·배지)는 같아 보여도, **누가 그 알림을 발생시키느냐**가 다르다.

- **로컬 알림**은 알림을 띄울 기기가 스스로 예약하고 스스로 띄운다. 외부와 통신할 필요가 없다. 알람 시계가 내가 맞춘 시각에 스스로 울리는 것과 같다.
- **PUSH 알림**은 알림을 만드는 주체(서버·다른 기기)와 받는 주체(내 기기)가 다르다. 친구가 보낸 채팅이 내 폰에 뜨려면, 그 사건이 **네트워크를 타고 내 기기까지** 전달돼야 한다.

|구분|로컬 알림|PUSH 알림|
|---|---|---|
|트리거 주체|기기 자신|서버 / 다른 기기|
|외부 서버|불필요|필수 (FCM/APNs)|
|대표 사례|알람, 할 일, 리마인더|공지 알림, 채팅, 마케팅|

### Cathori에 대입하면

Cathori의 본질은 "대학 공지가 올라오면 → 키워드 매칭된 사용자에게 알림"이다. 알림을 만드는 사건(공지 등록)이 **서버에서** 일어나고 받는 쪽이 **사용자 폰**이다. 즉 우리에게 중요한 건 **서버 기점의 PUSH 알림**이고, 로컬 알림은 보조 개념이다.

> 그렇다면 자연스러운 다음 질문으로 **서버에서 발생한 사건이 어떻게 사용자 폰까지 도달하는가?**가 도출된다.

---

## 2. 핵심 개념 이해하기

> 📎 [PromleeBlog](https://www.promleeblog.com/blog/post/234-expo-notification)

### 앱·서버는 다른 기기로 직접 못 쏜다

만약 아무 서버나 임의의 기기로 알림을 직접 보낼 수 있다면 스팸이 폭주할 것이다. 그래서 보안 정책적인 측면에서 **Apple·Google은 자사 푸시 서버를 반드시 거치도록 강제**한다. 안드로이드는 **FCM**, iOS는 **APNs**다. 모든 푸시는 예외 없이 이 길을 탄다.

```
이벤트 발생 → (중계 계층) → FCM / APNs → 사용자 기기
```

이때 "토큰"이 핵심이다. 토큰은 **기기별 고유 주소**다. 택배(알림)를 보내려면 받는 집 주소(토큰)를 알아야 하고, 그래서 토큰을 **서버에 저장**해두는 게 모든 푸시의 전제다.

|요소|역할|비유|
|---|---|---|
|Push Token|기기별 고유 알림 수신 주소|집 주소|
|FCM|구글의 안드로이드 푸시 서버|안드로이드 배송기사|
|APNs|애플의 iOS 푸시 서버 (추후)|iOS 배송기사|
|Expo Push Service|(선택) FCM/APNs로 중계하는 Expo 서버|택배 집하장|

### 중계 계층 — 거칠 수도, 안 거칠 수도 있다

여기서 중요한 갈림길이 나온다. FCM 앞단에 **Expo Push Service**라는 중계 서버를 둘 수도 있고, 안 둘 수도 있다. 이 선택이 곧 뒤의 라이브러리 선택과 직결된다. 세 가지 조합이 가능하다.

**1. Expo Push Service 경유** (`getExpoPushTokenAsync`)

```
서버/앱 → exp.host(Expo Push) → FCM/APNs → 기기
```

앱이 `ExpoPushToken`을 발급받고, 서버는 Expo 엔드포인트로만 쏘면 Expo가 FCM·APNs로 갈라 보낸다. iOS·안드로이드를 한 경로로 처리하는 게 장점.

**2. expo-notifications + FCM 직접** (`getDevicePushTokenAsync`) ← **Cathori 채택**

```
서버 → FCM → 기기   (Expo Push Service 안 거침)
```

`expo-notifications`로도 **네이티브 FCM 토큰**을 받을 수 있다. 그러면 서버는 Firebase Admin SDK로 FCM에 직접 쏜다. Expo 서버를 거치지 않는다.

**3. react-native-firebase + FCM 직접** (`messaging().getToken()`)

```
서버 → FCM → 기기   (Expo Push Service 안 거침)
```

Firebase 전용 클라이언트 SDK로 FCM 토큰을 받고, 마찬가지로 Admin SDK로 직접 발송한다.

> ! **핵심**: "Expo Push Service를 거치는가"는 `expo-notifications`냐 아니냐의 문제가 **아니다.**
> - 이는 푸시 알람 로직을 편하게 구성하기 위해서 존재하고 추가로 expo push server도 제공해주는 것이다.
> - 따라서 `getExpoPushTokenAsync`(1)를 쓰면 거치고, `getDevicePushTokenAsync`(2)·react-native-firebase(3)를 쓰면 안 거친다. 
> - **Cathori는 2**다 — 백엔드가 이미 Firebase Admin SDK를 들고 FCM에 직접 쏘기 때문이다.

### Cathori 발송 워크플로우 (서버 기점 · FCM 직접)

```mermaid
flowchart LR
    EV[공지 크롤링 / 키워드 매칭] --> BE[백엔드 Spring Boot<br/>Firebase Admin SDK]
    BE -->|저장된 FCM 토큰| FCM[FCM]
    FCM --> PH[사용자 기기]
    FCM -.추후.-> APNS[APNs · iOS 비고]
```

1. 크롤러가 새 공지를 발견 → 서버가 공지 제목 × 사용자 태그를 매칭해 대상자를 계산
2. 대상자들의 저장된 FCM 토큰을 조회
3. Firebase Admin SDK로 FCM에 직접 발송 → FCM이 기기에 배달

> 경로는 정해졌다. 그렇다면 **앱(RN) 쪽에서 토큰을 받고 알림을 처리하는 코드**는 어떻게 짜는지를 알아야 된다.

---

## 3. 기본 사용법

> 📎 [Notifications API](https://docs.expo.dev/versions/latest/sdk/notifications/)

### 3.1 설치 — 세 패키지를 함께

```bash
npx expo install expo-notifications expo-device expo-constants
```

|패키지|왜 필요한가|
|---|---|
|`expo-notifications`|알림 기능 본체|
|`expo-device`|실기기 여부 판별 — 푸시는 에뮬레이터/시뮬레이터 제약이 있어 분기 필요|
|`expo-constants`|`projectId` 추출 — ExpoPushToken 경로(1) 사용 시 필요|

> ! Expo 패키지는 SDK 호환 버전을 맞춰주는 `expo install`로 설치한다. `npm install` 최신 버전은 네이티브 호환이 깨질 수 있다.

### 3.2 Foreground 핸들러 — 왜 따로 필요한가

직관과 달리, **앱이 화면에 떠 있을 때(Foreground)는 알림이 도착해도 시스템 배너가 기본으로 안 뜬다.** OS가 "지금 사용자가 앱을 보고 있으니 방해 안 한다"고 판단하기 때문이다. 띄우려면 앱 진입점에서 표시 규칙을 미리 등록한다.

```ts
import * as Notifications from 'expo-notifications';

// App 컴포넌트 "바깥" — 앱 가동 시 1회만 실행되면 충분
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,   // 배너 표시
    shouldPlaySound: false,
    shouldSetBadge: false,
  }),
});
```

이 핸들러는 리렌더마다 다시 등록할 필요가 없으므로 컴포넌트 함수 밖, 루트 진입 파일에 둔다.

> ! **SDK 버전 주의**: 최신 SDK는 `shouldShowAlert`를 `shouldShowBanner` + `shouldShowList`로 분리했다. SDK 54 기준 정확한 키는 [공식 문서](https://docs.expo.dev/versions/latest/sdk/notifications/#setnotificationhandlerhandler)에서 확인.

### 3.3 권한 + 토큰 발급 — 출발점

푸시의 시작은 "권한 받고 → 토큰 발급 → 서버 저장"이다. Cathori는 FCM 직접(2) 경로이므로 `getDevicePushTokenAsync`로 **네이티브 FCM 토큰**을 받는다.

```ts
import { Platform } from 'react-native';
import * as Device from 'expo-device';
import * as Notifications from 'expo-notifications';

async function registerForPush() {
  // 1) 안드로이드 알림 채널 (Android 8.0+ 필수, 없으면 알림이 안 뜰 수 있음)
  if (Platform.OS === 'android') {
    await Notifications.setNotificationChannelAsync('default', {
      name: 'default',
      importance: Notifications.AndroidImportance.MAX,
      vibrationPattern: [0, 250, 250, 250],
      lightColor: '#FABE00',
    });
  }

  // 2) 실기기 여부 — 푸시는 시뮬레이터에서 제약이 있음 (4.2 매트릭스 참고)
  if (!Device.isDevice) return;

  // 3) 권한: 현재 상태 조회 → 없을 때만 요청 (매번 팝업 띄우지 않기 위해)
  const { status: existing } = await Notifications.getPermissionsAsync();
  let final = existing;
  if (existing !== 'granted') {
    final = (await Notifications.requestPermissionsAsync()).status;
  }
  if (final !== 'granted') return;

  // 4) FCM 직접 연동 → 네이티브 FCM 토큰
  const token = (await Notifications.getDevicePushTokenAsync()).data;
  return token; // → 백엔드에 사용자별로 저장
}
```

**왜 `get` 먼저 보고 `request`를 나중에 부르나?** 이미 허용한 사용자에게 또 팝업을 띄우면 안 되니까, 현재 상태를 먼저 조회하고 필요할 때만 요청한다.

> ! **토큰은 변한다.** 재설치·기기변경·OS 재설정 시 바뀌므로, 앱 실행마다 확인하고 변경 시 서버에 갱신해야 한다. "한 번 저장하고 끝"이 아니다.

> 📎 [getDevicePushTokenAsync](https://docs.expo.dev/versions/latest/sdk/notifications/#getdevicepushtokenasync) · [getPermissionsAsync](https://docs.expo.dev/versions/latest/sdk/notifications/#getpermissionsasync)

### 3.4 수신 / 탭 리스너 — 두 사건을 나눈다

알림에는 "도착했다"와 "사용자가 눌렀다"는 두 사건이 있고, 목적이 달라 리스너가 분리돼 있다.

```ts
import { useEffect } from 'react';

useEffect(() => {
  // (1) 도착 — 탭 안 해도 호출 (배지/카운트 갱신 등)
  const r = Notifications.addNotificationReceivedListener(n => {
    const data = n.request.content.data;
  });
  // (2) 탭 — 사용자가 눌렀을 때 (딥링크)
  const t = Notifications.addNotificationResponseReceivedListener(res => {
    const data = res.notification.request.content.data;
    // 예: data.noticeId로 공지 상세 이동
  });
  // (3) 정리 — 메모리 누수 방지
  return () => { r.remove(); t.remove(); };
}, []);
```

`res`는 `notification`을 한 겹 감싼 구조라(`response.notification...`) 탭 리스너의 데이터 경로가 한 단계 더 깊다. "어떤 액션으로 응답했는가" 메타데이터가 추가로 붙기 때문이다.

**숨은 데이터 활용**: 서버가 `data: { noticeId }`를 실어 보내면, 탭 시 그 `noticeId`로 곧장 공지 상세로 보낼 수 있다.

> 📎 [수신 리스너](https://docs.expo.dev/versions/latest/sdk/notifications/#addnotificationreceivedlistenerlistener) · [응답 리스너](https://docs.expo.dev/versions/latest/sdk/notifications/#addnotificationresponsereceivedlistenerlistener)

### 3.5 앱 상태별 동작

|앱 상태|시스템 배너|작동하는 것|
|---|:-:|---|
|Foreground|기본 안 뜸 → 핸들러로 제어|`addNotificationReceivedListener`|
|Background|OS 자동 표시|탭 시 `...ResponseReceivedListener`|
|Killed|OS 자동 표시|탭 시 `...ResponseReceivedListener`|

### 3.6 로컬 알림 예약 (보조)

```ts
Notifications.scheduleNotificationAsync({
  content: { title: '제목', body: '본문', data: { key: 'value' } },
  trigger: { seconds: 5 },
});
```

> 여기까지는 Expo Go에서도 대부분 확인된다. 그러나 **스토어 배포용 앱에서 푸시가 실제로 오게 하려면 안드로이드는 FCM 네이티브 설정이 필수**다. 4장에서 설명한다.

> 📎 [scheduleNotificationAsync](https://docs.expo.dev/versions/latest/sdk/notifications/#schedulenotificationasyncrequest)

---

## 4. 심화 기능 — 배포 준비(안드로이드 FCM)

> 📎 [Using FCM](https://docs.expo.dev/push-notifications/using-fcm/)

> ! **배포의 진짜 관문.** 
> 
> 지금까지는 개발 단계 기준이다. 그리고 **SDK 53부터 Expo Go에서 푸시가 완전히 제거**됐다 — Cathori는 **SDK 54**이므로 **Expo Go로는 푸시 테스트가 불가능하고, development build를 만들어야 한다.** 
> 
> 또한 스토어 배포용 독립 빌드는 **우리 앱 고유의 FCM 자격 증명**이 필요하다. 이게 없으면 배포 앱에서 푸시가 하나도 안 온다.

### 4.1 왜 안드로이드는 FCM이 강제인가

안드로이드의 모든 푸시는 FCM을 통과한다. Expo가 우리 앱의 알림을 FCM에 넣으려면, **Cathori가 자기 FCM 프로젝트를 갖고 그 자격 증명을 빌드에 포함**해야 한다.

```
1. Firebase 프로젝트 생성 → Android 앱 추가 (패키지명 정확히 일치)
2. google-services.json 다운로드
3. eas credentials → Android → Google Service Account → FCM V1 등록
4. app.json에 경로 지정
```

```jsonc
{ "expo": { "android": {
  "package": "kr.ac.catholic.cathori",
  "googleServicesFile": "./google-services.json"
}}}
```

> ! 과거 레거시 Server Key 방식은 구글이 종료했다. 반드시 **FCM V1(Service Account Key)** 로 설정한다.

> 📎 [Using FCM (Android)](https://docs.expo.dev/push-notifications/using-fcm/) · [EAS Credentials](https://docs.expo.dev/eas/credentials/)

### 4.2 테스트 환경 매트릭스 (공식 문서 기준 )

> 공식 문서 원문: _"Push notifications work on physical devices, Android emulators with Google Play services, and iOS simulators on Xcode 14 or later."_ + _"A development build is required to use push notifications. Local notifications remain available in Expo Go."_

|환경|로컬 알림|원격 푸시|
|---|:-:|:-:|
|**Expo Go (SDK 53+)**|✅|❌ — dev build 필요|
|Dev build — 안드로이드 에뮬레이터 (**Google Play services 포함**)|✅|✅|
|Dev build — iOS 시뮬레이터 (Xcode 14+ / iOS 16+)|✅|✅|
|실기기 (dev / 프로덕션)|✅|✅|

> ! 오해 두 가지를 정정 
> 1. "에뮬레이터에선 푸시가 안 된다" → **Google Play 서비스가 있는 안드로이드 에뮬레이터는 된다.** 
> 2. "Expo Go로 푸시 테스트하면 된다" → **SDK 53부터 불가**, Cathori(SDK 54)는 dev build 필수. 로컬 알림만 Expo Go에서 된다.

> 📎 [Push notifications setup](https://docs.expo.dev/push-notifications/push-notifications-setup/) · [Notifications API](https://docs.expo.dev/versions/latest/sdk/notifications/)

### 4.3 발송 전략 — 토큰 기반 vs 토픽 기반

**토큰 기반 (Cathori)**: 서버가 키워드 매칭으로 대상자를 계산 → 그 토큰 목록에 발송. **토픽 기반**: 앱이 토픽을 구독(`subscribeToTopic`) → 서버가 토픽 이름으로 발송 → FCM이 구독자에게 배달.

Cathori는 "새 공지 제목 × 사용자 등록 태그"의 **동적 매칭**이라 서버가 어차피 대상자를 계산해야 한다. 토픽 기반은 사전 고정 채널 방식이라 이 매칭과 안 맞는다. 그래서 토큰 기반을 쓴다. (단, react-native-firebase로 가야 토픽 API를 제대로 쓸 수 있는데, 그건 5장에서 다룬다.)

### 4.4 〔비고〕 iOS APNs (추후 확장)

- 유료 Apple Developer 계정
- `ios.bundleIdentifier` 등록 + APNs 키(.p8) 생성 → `eas credentials` 업로드
- `aps-environment` 빌드 환경별 설정(보통 EAS가 관리)

> 📎 [Using APNs (iOS)](https://docs.expo.dev/push-notifications/using-apns/)

---

## 5. 타 기술과 비교

> 📎 [velog @gs0428](https://velog.io/@gs0428/expo-FCM%EC%9C%BC%EB%A1%9C-%ED%91%B8%EC%8B%9C-%EC%95%8C%EB%9E%8C-%EB%B3%B4%EB%82%B4%EA%B8%B0)

2장에서 "Expo Push를 거치냐 마냐"는 라이브러리·토큰 선택의 문제라고 했다. 그 선택을 여기서 정리한다.

### 5.1 클라이언트 라이브러리 — `expo-notifications` vs `@react-native-firebase/messaging`

|항목|`expo-notifications` (채택)|`@react-native-firebase/messaging`|
|---|:-:|:-:|
|토큰 발급|`getDevicePushTokenAsync()` → FCM 토큰|`messaging().getToken()` → FCM 토큰|
|Expo Push 전환|같은 라이브러리 안에서 `getExpoPushTokenAsync()` 한 줄 교체|라이브러리 자체를 들어내고 교체|
|Foreground 표시|`setNotificationHandler` 자체 처리|자체 불가 → notifee 등 별도 필요|
|Firebase 고급기능|제한적|`onTokenRefresh`, 백그라운드 핸들러, **토픽 구독** 등 풍부|
|Expo Go|로컬만 (SDK 53+ 푸시 제거)|네이티브 모듈 → dev build 필수|

**왜 학습하려고 읽은 velog 글은 react-native-firebase를 썼나?** 

그 글쓴이는 Firebase 클라이언트 기능을 풀로 쓰는 게 목표였다. 반면 **Cathori 목표는 "FCM 직접 + 미래 Expo Push 여지"** 이고, 이 목표엔 전환 시 같은 라이브러리에서 한 줄만 바꾸면 되는 `expo-notifications`가 맞다고 판단된다. react-native-firebase였다면 전환 시 라이브러리를 통째로 갈아끼워야 해 추상화 이점이 사라진다.

> **트레이드오프**: 대신 토픽 구독·백그라운드 데이터 메시지 같은 Firebase 고급 기능이 필요해지면 그때 react-native-firebase 전환을 재검토한다. Cathori 현재 요구("수신 → 탭 → 상세 이동")엔 `expo-notifications`로 충분하다.

### 5.2 발송 경로 — FCM 직접 vs Expo Push 경유

||FCM 직접 (채택)|Expo Push 경유|
|---|:-:|:-:|
|경로|서버 → FCM|서버/앱 → Expo Push → FCM|
|서버 구현|Firebase Admin SDK (멀티캐스트·청크·인증 자동)|공식 Java SDK 없음 → REST 직접|
|iOS 통합|APNs 별도|단일 엔드포인트|
|Cathori 적합성|✅ (안드로이드 단독 + Admin SDK 보유)|iOS 확장 시 유리|

백엔드가 이미 Firebase Admin SDK로 멀티캐스트·재시도·이력까지 구현했고 안드로이드 단독 출시이므로 **FCM 직접**이 정석이다. `FcmPort` 인터페이스로 추상화돼 있어 나중에 `ExpoPushAdapter`로 교체하는 비용도 낮다.

---

## 6. Q&A

**Q) Expo Go에서 푸시 테스트 되나요?** 

A) 
- SDK 53부터 제거됐다. Cathori(SDK 54)는 **development build 필수**. 
- 로컬 알림만 Expo Go에서 된다.

**Q) 에뮬레이터에서 푸시 되나요?** 

A) 
- **Google Play 서비스가 있는 안드로이드 에뮬레이터**면 (dev build 기준) 된다. 
- iOS는 시뮬레이터 Xcode 14+/iOS 16+.

**Q) `getDevicePushTokenAsync` vs `getExpoPushTokenAsync` 차이는?** 

A) 
- 전자는 네이티브 FCM 토큰 → 서버가 Admin SDK로 **직접** 발송(Expo Push 안 거침). 
- 후자는 ExpoPushToken → **Expo Push Service 경유**.

**Q) react-native-firebase는 Expo Push Service 안 거치나요?** 

A) 
- 맞다. react-native-firebase와 expo-notifications의 `getDevicePushTokenAsync` 둘 다 FCM에 직접 간다. 
- `getExpoPushTokenAsync`만 Expo Push Service를 거친다.

**Q) Expo Go는 됐는데 배포하니 안 와요.** 

A) 
- FCM 네이티브 설정 누락. `google-services.json` + Service Account Key를 EAS에 등록해야 한다.

**Q) 토큰은 한 번만 저장하면 되나요?** 

A) 
- 아니다. 재설치·기기변경 시 바뀐다. 
- 앱 실행마다 확인·갱신하고, 발송 응답에 `DeviceNotRegistered`가 오면 DB에서 제거한다.

---

## 7. 참고 자료

- [PromleeBlog — Expo 푸시 알림 A to Z](https://www.promleeblog.com/blog/post/234-expo-notification)
- [velog @gs0428 — expo + FCM 푸시](https://velog.io/@gs0428/expo-FCM%EC%9C%BC%EB%A1%9C-%ED%91%B8%EC%8B%9C-%EC%95%8C%EB%9E%8C-%EB%B3%B4%EB%82%B4%EA%B8%B0)
- [Expo — Push Notifications Overview](https://docs.expo.dev/push-notifications/overview/)
- [Expo — Push notifications setup](https://docs.expo.dev/push-notifications/push-notifications-setup/)
- [Expo — Using FCM (Android)](https://docs.expo.dev/push-notifications/using-fcm/)
- [Expo — Using APNs (iOS)](https://docs.expo.dev/push-notifications/using-apns/)
- [Expo — Notifications API Reference](https://docs.expo.dev/versions/latest/sdk/notifications/)
- [React Native Firebase — Messaging](https://rnfirebase.io/messaging/usage)