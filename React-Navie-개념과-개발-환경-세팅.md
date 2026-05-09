> 작성자: 이정훈
> 
> 작성일: 2025-05-10

---

## 1. React Native란?

React Native는 **React.js 기반으로 iOS·Android 네이티브 앱을 만드는 프레임워크**

### 핵심 개념: React.js vs React Native

<img width="900" alt="image" src="https://github.com/user-attachments/assets/35518760-98b0-4219-b351-f73e4e26d95a" />


|항목|React.js + react-dom|React Native|
|---|---|---|
|타겟 플랫폼|웹 브라우저|iOS / Android|
|역할|DOM 렌더링|네이티브 UI 렌더링|
|포지션|react-dom이 브라우저에 표시|React Native가 네이티브로 컴파일|

> 📖 **React Native와 React?**
> 
> - React.js 자체는 플랫폼에 구애받지 않는다(platform-agnostic) 
> - react-dom이 웹을 담당하듯이React Native는 모바일을 담당하는 대안 **렌더러**

<br>

## 2. 내부 동작 원리

### UI 컴포넌트 → 네이티브로 컴파일

<img width="900" alt="image" src="https://github.com/user-attachments/assets/d6e39fc7-94fd-4155-b72c-4078ae4f24a7" />

RN의 JSX 컴포넌트는 각 플랫폼의 **네이티브 UI 요소로 컴파일**된다.

**변환 요소 예시**

| React Native  | Android             | iOS           |
| ------------- | ------------------- | ------------- |
| `<View>`      | `android.view.View` | `UIView`      |
| `<Text>`      | `TextView`          | `UILabel`     |
| `<TextInput>` | `EditText`          | `UITextField` |
| `<Image>`     | `ImageView`         | `UIImageView` |

### JavaScript 로직은 컴파일 ❌ → JS 스레드에서 실행

<img width="900" alt="image" src="https://github.com/user-attachments/assets/c41925ba-19bf-42ca-be4c-178ac88edb9f" />

- JSX 컴포넌트(UI)만 네이티브로 컴파일됨
- `if`문, 상태관리, 함수 등 **JS 로직은 그대로** 앱 내 JS 스레드에서 실행
- React Native가 JS ↔ 네이티브 플랫폼 사이의 **브릿지 역할**을 담당

> RN의 본질은 "UI는 네이티브로 변환되고, 로직은 어플에서 JS가 직접 돌아간다!" 

📖 공식 문서: [React Native 소개](https://reactnative.dev/docs/getting-started)

<br>

## 3. 프로젝트 생성: Expo CLI vs React Native CLI

### 비교표

<img width="900" alt="image" src="https://github.com/user-attachments/assets/a3308c6a-728a-4fe3-a180-1e5217d6ecd7" />

|항목|Expo CLI|React Native CLI|
|---|---|---|
|난이도|✅ 쉬움|🔧 설정 많음|
|네이티브 기능 접근|Expo SDK로 간편하게|직접 설정 필요|
|네이티브 코드 통합|제한적 (Eject 가능)|자유롭게 가능|
|추천 대상|초보자, 빠른 시작|네이티브 코드 통합 필요 시|
|공식 추천|✅ 현재 공식 기본값|-|

> **더 편하게 시작하는 방식**
> - Expo로 시작하고 나중에 필요하면 언제든 Eject해서 React Native CLI 워크플로로 전환 가능
> - 따라서 처음엔 Expo로 접근하는게 합리적

### 프로젝트 생성 명령어

기본 명령어
```
npx create-expo-app@lasted
```

옵션 추가 보전
```bash
npx create-expo-app --template blank RNcourse
```

- `--template blank`: TypeScript 없는 기본 템플릿. 생략하면 TypeScript 기본 세팅으로 생성됨 
- `RNcourse` 자리에 원하는 프로젝트명 입력

📖 공식 문서: [환경 설정 및 프로젝트 생성](https://reactnative.dev/docs/environment-setup)  
📖 Expo 공식: [expo.dev](https://expo.dev/)

<br>

## 4. 생성된 프로젝트 구조

```
프로젝트 폴더/
├── assets/         ← 앱 아이콘, 이미지 등 정적 파일
├── node_modules/   ← 서드파티 패키지 (건드리지 않음)
├── App.js          ← 실제 코드 작성 시작점
├── app.json        ← 앱 이름, 아이콘, 색상 등 Expo 설정 (중요)
├── babel.config.js ← 코드 변환 설정 (건드리지 않아도 됨)
└── package.json    ← 의존성 목록 및 npm 스크립트
```

> **`app.json`의 용도**
>  - `app.json`은 나중에 앱스토어 배포 시 자주 건드리게 됨
>  - 앱 이름, 버전, 아이콘 등 설정 가능

<br>

## 5. 앱 실행 및 미리보기

### 개발 서버 시작

```bash
npm start
```

> ⚠️ **작업 과정 중 유의사항**
> 
> **반드시 코드 작업 중 이 프로세스를 유지해야 함!** 종료하면 실시간 반영 안 됨

### 미리보기 방법 3가지

#### A. 실제 기기 (제일 간단)

1. 기기에 **Expo Go** 앱 설치 (앱스토어 / 플레이스토어)
2. `npm start` 후 터미널에 표시된 QR코드 스캔
    - Android: Expo Go 앱 내 스캐너
    - iOS: 기본 카메라 앱으로 스캔 → 링크 클릭 → Expo Go 실행

#### B. Android 에뮬레이터

1. **Android Studio** 설치 → [developer.android.com/studio](https://developer.android.com/studio)
2. Virtual Device Manager → 에뮬레이터 생성
    - ⚠️ 에뮬레이터 템플릿 선택 시 반드시 **Play Store 지원 템플릿**을 선택한다. 없으면 Expo Go 설치가 안 된다.
3. `npm start` 후 터미널에서 **`a`** 키 입력 → 자동 실행

#### C. iOS 시뮬레이터 (macOS 전용)

1. **Xcode** 앱스토어에서 설치
2. Xcode → Preferences → Locations → Command Line Tools 버전 선택 (⚠️ 기본값이 없을 수 있음, 반드시 확인)
3. Simulator.app 실행: `Xcode 우클릭 → Show Package Contents → Contents/Developer/Applications`
4. `npm start` 후 터미널에서 **`i`** 키 입력

> **AND/IOS 동시 실행 가능 여부**
> 
> Android와 iOS 동시에 미리보기 가능. `a`랑 `i` 둘 다 눌러도 됨

> **⚠️각 환경에서 개발 시, 주의점**
> - iOS 시뮬레이터는 macOS에서만 가능
> - Windows/Linux 사용자는 Android 에뮬레이터만 이용 가능

### 유용한 터미널 단축키

|키|동작|
|---|---|
|`a`|Android 에뮬레이터로 열기|
|`i`|iOS 시뮬레이터로 열기|
|`r`|앱 수동 새로고침|
|`Ctrl + C`|개발 서버 종료|

<br>

### 코드 수정 → 실시간 반영

파일 저장하는 순간 **자동으로** 기기/에뮬레이터에 반영된다. 따라서 새로고침 안 해도 된다.

<br>

## 6. 요약

- React Native = React.js로 iOS/Android 네이티브 앱 제작
- Expo = RN 개발을 더 쉽게 만들어주는 도구 생태계
- Expo Go = 실제 기기에서 앱을 즉시 미리보기하는 앱


<br>

## 7. 📌 주요 링크 모음

|항목|링크|
|---|---|
|React Native 공식|https://reactnative.dev|
|환경 설정 (공식)|https://reactnative.dev/docs/environment-setup|
|Expo 공식|https://expo.dev|
|Expo 문서|https://docs.expo.dev|
|Android Studio|https://developer.android.com/studio|
|Node.js LTS|https://nodejs.org|


