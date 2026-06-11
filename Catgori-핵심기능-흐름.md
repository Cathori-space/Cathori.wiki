# Cathori 핵심 기능 흐름

> 공지 수집부터 푸시 알림 발송까지의 전체 파이프라인  
> 스케줄러가 매일 0시·12시 자동으로 크롤링을 트리거한다.

---

## 전체 흐름 (개요)

```mermaid
graph TB
    classDef done fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;
    classDef done fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;
    classDef trigger fill:#e2d9f3,stroke:#6f42c1,stroke-width:2px,color:#3d1f7a;
    classDef user fill:#cfe2ff,stroke:#0d6efd,stroke-width:2px,color:#084298;

    SCH["🕐 스케줄러<br/>매일 0시 · 12시 자동 트리거"]
    STEP1["① 크롤링<br/>Jsoup"]
    STEP2["② DB 저장<br/>PostgreSQL"]
    STEP3["③ AI 요약<br/>Gemini API"]
    STEP4["④ 알림 매칭 · 발송<br/>FCM"]
    STEP5["⑤ 사용자 인터랙션<br/>Cathori App"]

    SCH --> STEP1 --> STEP2 --> STEP3 --> STEP4 --> STEP5

    class SCH trigger;
    class STEP1,STEP2 done;
    class STEP1,STEP2,STEP3,STEP4 done;
    class STEP5 user;
```

| 색상 | 의미 |
|------|------|
| 🟢 초록 | 구현 완료 |
| 🟣 보라 | 스케줄러 트리거 |
| 🔵 파랑 | 사용자 인터랙션 |

---

## ① 크롤링 ✅

```mermaid
graph LR
    classDef done fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;
    classDef trigger fill:#e2d9f3,stroke:#6f42c1,stroke-width:2px,color:#3d1f7a;

    SCH["🕐 스케줄러<br/>매일 0시 · 12시"]
    C1["메인 공지 수집<br/>1회"]
    C2["학과별 공지 수집<br/>48개 순차"]
    C3["공지 목록 데이터<br/>(제목·링크·날짜)"]

    SCH -->|"크롤링 트리거"| C1
    SCH -->|"크롤링 트리거"| C2
    C1 -->|"수집 완료"| C3
    C2 -->|"수집 완료"| C3

    class SCH trigger;
    class C1,C2,C3 done;
```

- **도구:** Jsoup (HTML 파싱)
- **대상:** 가톨릭대 메인 공지 + 48개 학과 게시판
- **수집 항목:** 공지 제목, 링크(URL), 등록일

---

## ② DB 저장 ✅

```mermaid
graph LR
    classDef done fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;

    IN["공지 목록 데이터<br/>(① 크롤링 결과)"]
    B1{"신규 공지?<br/>(중복 판별)"}
    B2["공지 INSERT<br/>PostgreSQL"]
    B3["스킵<br/>(중복 제외)"]

    IN --> B1
    B1 -->|"신규"| B2
    B1 -->|"기존"| B3

    class IN,B1,B2,B3 done;
```

- **도구:** JPA + PostgreSQL
- **중복 기준:** 공지 URL 또는 고유 ID
- **저장 항목:** 제목, 링크, 등록일, 학과 구분

---

## ③ AI 요약 ✅

```mermaid
graph LR
    classDef done fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;

    IN["신규 공지<br/>(② DB 저장 완료)"]
    G1["상세 페이지 크롤링<br/>본문 + 이미지 수집"]
    G2["Gemini API 요약 요청<br/>본문 + 이미지 전송"]
    G3["요약 결과 수신<br/>3줄 bullet<br/>+ 마감일 (YYYY-MM-DD)"]
    G4["요약 결과 저장<br/>PostgreSQL"]

    IN --> G1 --> G2 --> G3 --> G4

    class IN,G1,G2,G3,G4 done;
```

- **도구:** Gemini API
- **입력:** 공지 본문 텍스트 + 첨부 이미지
- **출력:** 3줄 bullet 요약 + 마감일 추출 (YYYY-MM-DD)
- **비고:** 공지 원본 본문은 DB 저장 안 함 → 링크 제공

---

## ④ 알림 매칭 · 발송 ✅

```mermaid
graph LR
    classDef done fill:#d4edda,stroke:#28a745,stroke-width:2px,color:#155724;

    IN["요약 저장 완료<br/>(③ AI 요약 결과)"]
    D1["사용자 키워드 ↔<br/>신규 공지 매칭"]
    D2["매칭 사용자<br/>목록 조회"]
    D3["FCM 푸시 발송<br/>아침 11시"]

    IN --> D1 --> D2 --> D3

    class IN,D1,D2,D3 done;
```

- **매칭 기준:** 사용자 설정 키워드 ↔ 공지 제목·요약 내용
- **발송 시각:** 매일 아침 11시
- **도구:** Firebase Cloud Messaging (FCM)

---

## ⑤ 사용자 인터랙션 📱

```mermaid
graph LR
    classDef user fill:#cfe2ff,stroke:#0d6efd,stroke-width:2px,color:#084298;

    U1["📱 푸시 알림 수신<br/>(FCM → Cathori App)"]
    U2["알림 탭<br/>GET /api/notices/{id}"]
    U3["Spring Boot API<br/>공지 조회 + 북마크 여부"]
    U4["공지 상세 화면<br/>AI 요약 + D-Day 표시"]

    U1 -->|"사용자 탭"| U2
    U2 -->|"API 호출"| U3
    U3 -->|"응답"| U4

    class U1,U2,U3,U4 user;
```

- **클라이언트:** React Native (Cathori App)
- **API:** `GET /api/notices/{id}`
- **응답 데이터:** 공지 제목, AI 요약(3줄), D-Day, 북마크 여부