> **프로젝트** · Cathori  
> **작성자** · 이기백  
> **버전** · v1.0.2  
> **작성일** · 2026-11-05  
> **상태** · 🟡 검토 중

---

## 1. 개요 (Background)

- **현황** · 사용자가 앱 안에서 리뷰를 남길 수 있는 경로와, 설정을 열지 않는 사용자에게 리뷰를 안내할 방법이 필요하다. 처음에는 앱을 나갈 때 팝업을 띄우는 방식을 검토했다. 같은 이용 흐름에서 요청이 반복되면 공지 확인과 앱 종료를 방해할 수 있다.
- **목표** · 두 OS에서 설정을 통한 리뷰 진입 경로를 제공하고, 앱 사용 중 적절한 시점에 리뷰를 안내하면서 자동 요청의 빈도를 제한한다.

## 2. 후보군 (Candidates)

1. **Option A — OS별 혼합 방식.** 설정에 스토어 링크를 공통 제공한다. 안드로이드는 Cathori 팝업에서 Google Play로 연결하고, iOS는 Apple 기본 인앱 리뷰를 요청한다.
2. **Option B — 양쪽 모두 기본 인앱 리뷰.** 설정 링크는 공통 제공하고, 자동 요청에는 Google Play와 Apple의 기본 UI를 사용한다.
3. **Option C — 설정의 스토어 링크만 제공.** 사용자가 설정에서 `리뷰 남기기`를 눌렀을 때 해당 스토어를 연다.

---

## 3. 상세 비교 (Comparison)

| 항목 | Option A · OS별 혼합 방식 | Option B · 양쪽 기본 팝업 | Option C · 설정 링크 |
| :--- | :--- | :--- | :--- |
| **리뷰 진입** | 안드로이드는 팝업에서 Google Play로 이동. iOS는 앱 안에서 평가 가능 | 두 OS 모두 앱 안에서 평가 가능 | 두 OS 모두 설정에서 스토어로 이동 |
| **팝업 제어** | 안드로이드는 문구·노출·버튼 동작 제어 가능. iOS는 요청 조건 제어 가능 | 앱은 요청 조건을 정하고 각 플랫폼이 표시 여부와 UI를 결정 | 사용자 클릭으로 스토어 이동 |
| **자동 요청 중단 기준** | 안드로이드는 클릭과 닫기 횟수. iOS는 요청 시도 횟수 | 두 OS 모두 요청 시도 이력 | 해당 없음 |
| **실제 리뷰 제출 확인** | Cathori 사용자별로 확인 불가 | Cathori 사용자별로 확인 불가 | Cathori 사용자별로 확인 불가 |
| **구현·검증 부담** | OS별 분기와 안드로이드 팝업 상태 검증이 필요 | 공통 요청 흐름과 플랫폼별 표시 동작 검증이 필요 | 스토어 연결 검증이 주된 작업 |

### 🔍 주요 차이점

- **스토어 리뷰 작성자와 Cathori 사용자를 연결하기 어렵다.** App Store Connect는 리뷰 작성자 닉네임을, Google Play Developer API는 리뷰 ID와 작성자 이름을 제공한다. 이 응답에는 Cathori 계정과 신뢰성 있게 연결할 수 있는 식별자가 없다. 스토어로 이동한 클릭은 확인할 수 있지만 실제 제출을 확인하는 근거로 사용할 수 없다. [1][2]
- **iOS 기본 팝업은 Cathori가 수정할 수 없다.** StoreKit은 리뷰 팝업을 요청하는 API를 제공한다. 실제 표시 여부, 문구와 버튼은 iOS가 관리하며, 앱은 `Not Now` 선택이나 리뷰 제출 결과를 받지 못한다. Apple 앱 심사 지침 5.6.1은 자체 리뷰 요청 팝업을 허용하지 않는다. 따라서 양쪽 OS에 Cathori 팝업을 적용하는 안은 후보에서 제외했다. [3][4]
- **Google Play 기본 팝업으로도 안드로이드의 거절 정책을 구현하기 어렵다.** Google Play의 기본 리뷰 UI는 디자인을 수정할 수 없고, API 완료 시 팝업이 실제로 보였는지 또는 리뷰를 남겼는지 알려주지 않는다. Cathori 자체 팝업에서는 클릭과 닫기를 직접 기록할 수 있다. [5][6]

---

## 4. 최종 결정 및 근거 (Decision & Rationale)

### 🏆 선정 결과 — Option A · OS별 혼합 방식

1. **공통 경로.** 설정의 `리뷰 남기기`로 iOS는 App Store, 안드로이드는 Google Play의 Cathori 페이지를 연다. 자동 요청이 중단된 사용자도 이 경로를 이용할 수 있다. [7]
2. **요청 시점.** 두 OS 모두 이번 세션에서 앱이 화면에 활성 상태로 표시된 시간이 **3분 이상**이고 메인 피드가 표시 중일 때 요청한다. 3분에 도달했을 때 다른 화면에 있으면 메인 피드로 돌아올 때 조건을 확인한다. 앱을 연 경로와 관계없이 리뷰를 안내하고, 공지를 읽는 도중의 방해를 줄이기 위한 결정이다.
3. **안드로이드.** 메인 피드에서 더 돌아갈 화면이 없는 상태로 시스템 뒤로가기를 눌러 앱을 나가려 할 때도 요청한다. 이 시점은 안드로이드에서 감지할 수 있다. [8] 두 요청 시점에 같은 제한을 적용해 자체 팝업을 세션당 최대 한 번 표시하고, 다음 노출까지 마지막 표시 시점부터 **최소 24시간**을 둔다. `나중에`를 누르거나 닫으면 거절 1회로 세며, **누적 3회**면 자동 요청을 중단한다. `리뷰 남기기`를 누르면 Google Play를 열고, **버튼 클릭을 기록해** 이후 자동 요청을 중단한다.
4. **iOS.** 앱 사용 3분 경과와 메인 피드 조건을 충족하면 Apple 기본 인앱 리뷰를 **설치당 한 번만 요청**한다. 실제 표시 여부와 관계없이 요청 시도를 기록한다. 이용 일수 조건은 두지 않는다.

> **Trade-off** · 안드로이드에서 노출과 버튼을 제어하려면 별도 UI와 상태 관리가 필요하고, 사용자는 리뷰를 쓰기 위해 Google Play로 이동한다. iOS는 앱 안에서 평가할 수 있지만, 첫 요청이 실제로 표시되지 않아도 해당 설치의 자동 요청 기회를 사용한다.

---

## 5. 도입 계획 (Action Plan)

- [ ] 양쪽 OS 설정에 `리뷰 남기기` 버튼을 추가하고 Cathori 스토어 페이지 연결을 실기기에서 확인한다.
- [ ] 두 OS에서 백그라운드 시간은 사용 시간에 포함되지 않고, 다른 화면에서 3분에 도달하면 메인 피드로 돌아올 때 요청하는지 검증한다.
- [ ] 안드로이드에서 메인 피드의 시스템 뒤로가기와 3분 조건을 연결하고, 두 시점에 동일한 세션당 1회와 24시간 간격 제한이 적용되는지 검증한다. 거절 3회 및 리뷰 버튼 클릭 이후에는 자동 요청이 중단되는지 확인한다.
- [ ] iOS에서 앱 사용 3분 경과 후 메인 피드에 있을 때 StoreKit 요청을 연결한다. 개발 빌드에서 팝업 UI를 확인하고, 앱을 다시 실행해도 요청 시도가 설치당 한 번으로 유지되는지 검증한다. TestFlight에서는 리뷰 요청이 표시되지 않는다. [4]
- [ ] 홈 버튼이나 홈 제스처로 앱을 벗어날 때 리뷰 요청이 발생하지 않고, 자동 요청 중단 후에도 설정에서 스토어로 이동할 수 있는지 확인한다.

## 6. 참고 자료 (References)

- 기준 문서 · [Cathori 앱 리뷰 요청 PRD](https://chatgpt.com/library?file_id=libfile_647e49f566d08191b83dda8f6037bf09&account_id=personal)
- [1] Apple · [App Store Connect API의 리뷰 속성](https://developer.apple.com/documentation/appstoreconnectapi/customerreview/attributes-data.dictionary)
- [2] Google · [Google Play Developer API의 리뷰 리소스](https://developers.google.com/android-publisher/api-ref/rest/v3/reviews)
- [3] Apple · [앱 심사 지침 5.6.1](https://developer.apple.com/app-store/review/guidelines/#app-store-reviews)
- [4] Apple · [StoreKit RequestReviewAction](https://developer.apple.com/documentation/storekit/requestreviewaction)
- [5] Google · [Google Play In-App Reviews API](https://developer.android.com/guide/playcore/in-app-review)
- [6] Google · [인앱 리뷰 호출과 완료 결과](https://developer.android.com/guide/playcore/in-app-review/kotlin-java#launch-review-flow)
- [7] Expo · [StoreReview 및 스토어 이동](https://docs.expo.dev/versions/latest/sdk/storereview/#write-reviews)
- [8] React Native · [BackHandler](https://reactnative.dev/docs/backhandler)
