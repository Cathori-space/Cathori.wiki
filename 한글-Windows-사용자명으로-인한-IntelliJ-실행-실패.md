> 작성일: 2026-05-30
> 

---

## 1. 개요

학교에서 노트북으로 작업 환경을 이어받아 FCM 알림 발송 기능을 구현한 뒤 애플리케이션을 실행했을 때 다음 에러가 발생했다.

```
Exception in thread "main" java.lang.NoClassDefFoundError: org/springframework/boot/SpringApplication
    at org.cathori.backend.CathoriApplication.main(CathoriApplication.java:12)
Caused by: java.lang.ClassNotFoundException: org.springframework.boot.SpringApplication
    ...
Process finished with exit code 1
```

에러 메시지의 핵심은 **"JVM이 클래스패스에서 `SpringApplication` 클래스를 찾지 못했다"** 는 것이다. 즉 코드 자체의 문제가 아니라, 실행 시점에 의존성 JAR가 클래스패스에 포함되지 않은 환경 문제임을 먼저 의심했다.

---

## 2. 1차 시도 — 일반적인 IntelliJ 환경 초기화

에러 로그가 클래스패스 문제를 가리키고 있었으므로, IntelliJ가 빌드 캐시나 설정을 잘못 들고 있을 가능성을 먼저 확인했다.

시도한 항목:

- Gradle Reload
- `.gradle`, `build` 폴더 삭제 후 IntelliJ 캐시 전체 비우고 재시작
- `gradle.xml` 파일 확인
- `File → Settings → Build Tools`에서 **Build and run using**이 `Gradle`로 설정되어 있는지 확인

결과: 모든 항목 이상 없음. 오류 동일하게 재현.

---

## 3. 가설 분리 — "코드 문제"인가, "IDE 실행 환경 문제"인가

1차 시도가 전부 실패하자 문제를 다르게 접근했다.

> IntelliJ Run Configuration이 아닌 **Gradle로 직접 실행**하면 어떻게 될까?
Gradle이 성공하면 코드는 정상이고, 문제는 IDE가 실행 명령을 만드는 방식에 있다는 뜻이다.
> 

결과: **Gradle `bootRun`으로는 정상 실행됐다.**

이로써 두 가지가 확정됐다.

- 코드와 의존성 자체는 정상이다.
- 문제는 IntelliJ Run Configuration이 실행 명령을 생성하는 과정에 있다.

|  | 데스크톱 | 노트북 |
| --- | --- | --- |
| Run Configuration 실행 | ✅ | ❌ |
| Gradle 실행 (`bootRun`) | ✅ | ✅ |

---

## 4. 환경 비교 — 데스크톱과 노트북의 차이 추적

Gradle은 되고 IDE만 안 된다면, **두 기기의 IntelliJ 실행 환경 차이**를 찾아야 한다고 판단했다. 집으로 돌아가 데스크톱과 노트북을 나란히 두고 항목별로 비교했다.

<img width="1200" height="650" alt="image" src="https://github.com/user-attachments/assets/5a98b32c-4ea2-4f4e-87de-75b7fdadd849" />

| 항목 | 노트북 | 데스크톱 |
| --- | --- | --- |
| OS | Windows 10 | Windows 10 |
| JDK | Oracle OpenJDK 21.0.7 | Microsoft OpenJDK 21.0.8 |
| IntelliJ 버전 | 2023 | 2024 |
| gradle.xml | 동일 | 동일 |
| Build and run using | Gradle | Gradle |
| 모듈 구조 | backend > main, test | backend > main, test |

가장 큰 차이는 **IntelliJ 버전**이었다. 둘을 최신 버전(2026.1)으로 맞춘 뒤 재시도했다.

결과: 노트북 여전히 실패. IntelliJ 버전은 원인에서 제외.

---

## 5. Run Configuration 설정 비교 — 단서 발견

버전이 아니라면 Run Configuration 설정 자체를 비교해야 한다고 판단했다.
<table>
  <tr>
    <td><img width="312" alt="노트북" src="https://github.com/user-attachments/assets/002def2d-5ced-4706-9857-60dea0bac4d2" /></td>
    <td><img width="312" alt="데스크톱" src="https://github.com/user-attachments/assets/e6bd2ce7-e9b5-45de-8a30-573f6aa544fb" /></td>
  </tr>
  <tr>
    <td align="center">노트북</td>
    <td align="center">데스크톱</td>
  </tr>
</table>



눈에 띄는 차이: 노트북에만 **Shorten command line** 옵션이 존재했다.

해당 옵션을 `none`으로 변경하고 실행하자 이번엔 다른 에러가 발생했다.


```
Error running 'CathoriApplication': Command line is too long. Shorten the command line and rerun.
```

**새로운 단서**: 실행 명령어 자체가 비정상적으로 길어지고 있다.

그런데 `Shorten` 옵션을 다시 켜면 처음 `NoClassDefFoundError`로 돌아오는 무한루프에 빠졌다.

---

## 6. 근본 원인 추적 — 왜 명령어가 길어지는가

데스크톱도 Windows인데 왜 노트북에서만 명령어가 비정상적으로 길어지는지 의문이었다. 처음 에러 로그를 다시 살펴봤다.

```
@C:\Users\이기백\AppData\Local\Temp\idea_arg_file616741033
```

**Windows 사용자명이 한글(`이기백`)** 이었다. IntelliJ가 임시 파일 경로를 실행 명령에 포함시키는데, 한글 경로가 인코딩 처리되면서 명령어 길이가 비정상적으로 늘어난 것이다.

데스크톱 사용자명을 확인하니 `dlrlq`(영문)였다. 이것이 두 기기의 결정적 차이였다.

---

## 7. 해결 — JAR manifest로 명령어 단축

문제 원인이 명령어 길이 초과임을 확인했으므로, 명령어를 효과적으로 줄이는 방법이 필요했다. `Shorten command line` 옵션 중 **JAR manifest** 방식을 선택했다.

<img width="566" height="136" alt="image" src="https://github.com/user-attachments/assets/fa6a461f-ff36-41ff-962a-6d9f2a5c8bdc" />

JAR manifest 방식은 클래스패스 전체를 명령어에 직접 나열하는 대신, 별도 JAR 파일의 `MANIFEST.MF`에 기록하고 그 JAR만 참조하는 방식이다. 명령어 길이 문제를 근본적으로 우회할 수 있다.

<img width="1000" height="650" alt="image" src="https://github.com/user-attachments/assets/49763436-b3cb-445f-809b-332c550f549c" />

**정상 실행 확인.**

---

## 8. 정리

### 원인

| 원인 | 설명 |
| --- | --- |
| Windows 사용자명이 한글 | 임시 파일 경로에 한글이 포함되어 실행 명령어 길이 초과 |
| Shorten command line 기본값 부적절 | `@argfile` 방식이 한글 경로 환경에서 정상 동작하지 않음 |

### 해결

`Run Configuration → Shorten command line → JAR manifest` 로 변경

### 재발 방지

Windows 개발 환경 세팅 시 **사용자명을 영문으로 설정**하는 것을 권장한다. 한글 사용자명은 IntelliJ 외에도 다양한 도구에서 경로 인코딩 문제를 유발할 수 있다.