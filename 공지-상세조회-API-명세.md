## 2. 공지 상세조회

#### HTTP 메서드 & URL

```java
GET /api/notices/{noticeId}
```

#### RequestBody

- 없음

#### Response Body

> 공지사항 요약 성공한 공지의 경우
> 

```json
{
  "noticeId": 10,
  "category": "장학",
  "title": "[학생지원팀] 2026년 2학기 삼성드림클래스 대학생멘토 선발",
  "department": "학생지원팀",
  "publishedAt": "2026-05-19",
  "aiSummary": "[\"2026년 2학기 '삼성드림클래스 대학생 멘토' 선발 공고\",\"멘토링 프로그램 내용 (방문 멘토링, 방학 캠프) 및 활동 기간 안내\",\"멘토 혜택 (장학금, 활동증서, 취업 멘토링, 온라인 강좌, 문화 혜택 등) 및 지원 자격 안내\"]",
  "aiSummaryStatus": "SUCCESS",
  "url": "https://www.catholic.ac.kr/ko/campuslife/notice.do?mode=view&articleNo=271799&article.offset=0&articleLimit=10",
  "isBookmarked": false,
  "dDay": 20
}
```

#### Response Body

> 공지사항 요약 실패한 공지의 경우
> 

```json
{
  "noticeId": 62,
  "category": "학과공지",
  "title": "★중요★2026-1학기 졸업종합시험 공지",
  "department": "생명공학과",
  "publishedAt": "2026-05-06",
  "aiSummary": null,
  "aiSummaryStatus": "FAILED",
  "url": "https://biotech.catholic.ac.kr/biotech/community/notice.do?mode=view&articleNo=271344&article.offset=0&articleLimit=9",
  "isBookmarked": false,
  "dDay": null
}
```

#### Response Body

> 존재하지 않는 공지의 경우
> 

```json
{
  "code": "NOTICE_NOT_FOUND",
  "message": "존재하지 않는 공지입니다"
}
```