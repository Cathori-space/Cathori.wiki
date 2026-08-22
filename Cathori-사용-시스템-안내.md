
 
## 시스템별 접근 권한
 
| 시스템 | 기백 | 정훈 | 인성 |
|---|---|---|---|
| GitHub | Owner | Owner | 초대X |
| Expo (EAS) | Developer | Owner | Developer |
| Apple Developer Portal | Owner | 권한 없음 | 권한 없음 |
| App Store Connect | Account Holder | Admin | Admin |
| Google Play Console | Admin | Owner | 초대X |
| Cloudflare | Admin | Admin | Admin |
| FCM | 확인 필요 | 확인 필요 | 확인 필요 |
| AWS | Admin | Admin | Admin |
 
> "권한 없음"은 이 시스템 구조상 초대 자체가 불가능한 경우(Apple Developer Portal의 Individual 계정)를 뜻한다.
> "초대X"는 아직 초대되지 않은 상태, "확인 필요"는 실제 권한 여부가 아직 확인 안 된 항목이다.
 
---
 
## GitHub
 
### 목적
코드베이스 관리. 버전 관리, 코드 협업(브랜치/PR), 이슈 트래킹, 그리고 GitHub Actions를 통한 배포 자동화까지 포함한다.
 
### 관리 주체
organization 계정으로 이관 완료. 기백, 정훈 모두 Owner 권한 (팀원별 권한은 상단 표 참고).
 
### 참고사항
- **Q. develop이 아니라 main에 바로 push하면 무슨 일이 생기나?**
  A. `deploy.yml`(GitHub Actions)이 main 브랜치 push를 트리거로 백엔드 서버 자동 배포를 수행한다. 즉 main push = 즉시 운영 서버 반영이므로, 검증 안 된 코드를 main에 올리면 바로 운영 환경에 나간다.

---
 
## Expo (EAS)
 
### 목적
클라우드 빌드/배포 인프라. React Native/Expo로 작성된 코드를 iOS(IPA)와 Android(APK/AAB) 실행 파일로 컴파일해준다.
 
### 관리 주체
조직: `tomass22s-cathori-oraqnization`. 정훈이 Owner, 기백·인성은 Developer 권한 (팀원별 권한은 상단 표 참고).
 
### 참고사항
- **Q. 로컬에 Xcode나 Android Studio 없이도 iOS/Android 빌드가 가능한 이유는?**
  A. 코드를 클라우드로 올리면 EAS 서버가 대신 컴파일해주기 때문이다. iOS 빌드에 필수인 Mac 환경도 이 덕분에 팀원 각자 갖출 필요가 없다.
- **Q. `eas build`를 실행했는데 프로젝트를 못 찾는다고 나오면?**
  A. Expo 조직 멤버로 초대되지 않은 상태일 가능성이 높다. 조직 멤버십이 없으면 이 프로젝트로는 빌드 명령어 자체가 동작하지 않는다.

 
## 애플 디밸로퍼 포털 (Apple Developer Portal)
 
### 목적
iOS 빌드가 실행 가능한 서명된 형태로 만들어지도록 하는 레이어. 인증서(Certificates), 기기 UDID(Devices), 앱 식별자(App ID), Provisioning Profile을 관리한다.
 
### 관리 주체
Individual 계정, 기백 단독 소유 (Team ID: `BQ6LLH3J8P`). Individual 계정 구조상 다른 사람을 초대하는 개념 자체가 없어, 기백을 제외한 모든 팀원은 이 시스템에 대한 권한이 원천적으로 없다 (상단 표 참고).
 
### 참고사항
- **Q. App Store Connect에서 Admin인데 왜 내 기기에 preview 빌드가 설치가 안 되나?**
  A. App Store Connect 권한과 이 시스템의 기기 등록 권한은 완전히 별개다. 이 기기의 UDID가 여기 등록돼 있어야만 설치가 가능하며, 등록은 항상 기백을 거쳐야 한다.
---
 
## 애플 스토어 커넥트 (App Store Connect)
 
### 목적
완성된 iOS 빌드를 유통·심사·운영하는 레이어. 앱 메타데이터(설명, 스크린샷, 가격), TestFlight 베타 배포, 심사 제출, 출시 후 운영(리뷰 응답, 통계)을 관리한다.
 
### 관리 주체
Account Holder는 기백. 전체 팀원 Admin 권한으로 초대된 상태 (상단 표 참고).
 
### 참고사항
- **Q. 내 기기 UDID를 등록 안 했는데도 빌드를 받아볼 수 있는 방법이 있나?**
  A. TestFlight(Internal Testing)를 이용하면 Apple Developer Portal의 UDID 등록 없이도, Admin으로 초대된 사람이면 바로 빌드를 받아볼 수 있다.
---
 
## 구글 플레이 콘솔 (Google Play Console)
 
### 목적
Android 앱의 배포/유통 관리. Production 빌드(AAB) 업로드, 비공개 테스트 관리, 스토어 등록 정보를 다룬다.
 
### 관리 주체
계정 소유자는 정훈. 기백은 Admin으로 초대된 상태, 인성은 아직 미초대 (상단 표 참고).
 
### 참고사항
- **Q. production 빌드(AAB)를 왜 폰에 직접 설치 못 하나?**
  A. AAB는 Play Store 업로드 전용 포맷이라 sideload가 불가능하다. 실기기에서 직접 확인하려면 preview 프로필로 APK를 따로 빌드해야 한다.
- **Q. 비공개 테스트가 왜 바로 안 끝나고 시간이 걸리나?**
  A. 최소 12명 테스터가 14일간 지속 참여해야 하는 요건이 있어서, 테스터를 모으고 그 기간을 채워야 정식 출시로 넘어갈 수 있다.
---
 
## 클라우드플레어 (Cloudflare)
 
### 목적
DNS 관리와 리버스 프록시. 도메인(`cathori.site`, `api.cathori.site`)의 이름 해석을 처리하고, 실제 서버 앞단에서 트래픽을 중계한다.
 
### 관리 주체
전체 팀원 Admin 권한 공유 (상단 표 참고).
 
### 참고사항
- **Q. 서버 nginx 설정에 왜 낯선 IP 대역(`real_ip_from`)이 잔뜩 있나?**
  A. Cloudflare를 거친 요청은 원래 클라이언트 IP 대신 Cloudflare의 IP로 찍히는데, 그 목록이 그거다. 이걸로 실제 접속자 IP를 복원한다. 즉 모든 트래픽이 Cloudflare를 경유하는 구조를 전제로 서버가 설정돼 있다.
---
 
## FCM (Firebase Cloud Messaging)
 
### 목적
앱 푸시 알림 발송 인프라. 서버가 사용자 기기로 직접 알림을 보낼 수 없는 구조라, 서버 → Firebase → 사용자 기기 경로로 알림을 중계해주는 역할을 한다.
 
### 관리 주체
확인 필요 (상단 표 참고).
 
### 참고사항
- **Q. 로컬에서 빌드했는데 알림이 안 온다면?**
  A. iOS는 `GoogleService-Info.plist`, Android는 `google-services.json` 설정 파일이 빌드에 포함돼야 FCM에 연결된다. 이 파일이 빠지면 알림 수신 자체가 안 된다.
- **Q. 알림이 발송 실패하면 바로 재시도하나?**
  A. 아니다, 20분 간격으로 최대 3회까지만 재시도하고 그 이후는 실패 이력으로 남는다.
---
 
## AWS
 
### 목적
운영 서버 인프라. Lightsail 인스턴스(`cathori-prod`)에서 백엔드(Spring Boot), DB(PostgreSQL), nginx를 Docker Compose로 띄워 운영한다.
 
### 관리 주체
전체 팀원 Admin 권한 공유 (상단 표 참고).
 
### 참고사항
- **Q. 서버에 직접 배포하려면 뭘 해야 하나?**
  A. 보통은 GitHub Actions(`deploy.yml`)가 main push 시 자동으로 배포하므로 수동 개입이 필요 없다. 수동 배포가 필요한 예외 상황에서만 Lightsail 인스턴스(서울 리전, `13.124.205.27`)에 SSH로 직접 접근한다.