# 1. 📋 기능정의

사용자는 메인 피드 또는 공지 상세 화면에서 즐겨찾기(북마크) 아이콘을 탭하여 공지를 즐겨찾기에 추가하거나 해제한다. 프론트엔드에서 낙관적 업데이트를 적용하여 즉각적인 UI 반응을 제공한다.

# 2. 🔌 API 설계

---

## 즐겨찾기 추가

### HTTP 메서드 & URL

`POST /api/notices/{id}/bookmark`

### Path Parameters

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `id` | string | ✅ | 공지 고유 ID |

### Request Body

없음 (인증 토큰으로 사용자 식별)

### Request Headers

```
Authorization: Bearer {accessToken}
```

### Response Body (201 Created)

```json
{
  "message": "즐겨찾기에 추가되었습니다"
}
```

### Response Body (이미 즐겨찾기된 공지 — 409 Conflict)

```json
{
  "code": "BOOKMARK_ALREADY_EXISTS",
  "message": "이미 즐겨찾기에 추가된 공지입니다"
}
```

### Response Body (존재하지 않는 공지 — 404)

```json
{
  "code": "NOTICE_NOT_FOUND",
  "message": "해당 공지를 찾을 수 없습니다"
}
```

---

## 즐겨찾기 해제

### HTTP 메서드 & URL

`DELETE /api/notices/{id}/bookmark`

### Path Parameters

| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| `id` | string | ✅ | 공지 고유 ID |

### Request Headers

```
Authorization: Bearer {accessToken}
```

### Response Body (200 OK)

```json
{
  "message": "즐겨찾기가 해제되었습니다"
}
```

### Response Body (즐겨찾기에 없는 공지 — 404)

```json
{
  "code": "BOOKMARK_NOT_FOUND",
  "message": "즐겨찾기에 등록되지 않은 공지입니다"
}
```

---

# 3. ⚙️ 서비스 로직

### 즐겨찾기 추가 (POST)
- JWT에서 사용자 ID 추출
- 공지 존재 여부 확인 → 없으면 `NOTICE_NOT_FOUND`
- 이미 즐겨찾기 존재 여부 확인 → 있으면 `BOOKMARK_ALREADY_EXISTS`
- bookmark 테이블에 INSERT
- 201 응답

### 즐겨찾기 해제 (DELETE)
- JWT에서 사용자 ID 추출
- bookmark 테이블에서 해당 사용자 + 공지 조합 조회 → 없으면 `BOOKMARK_NOT_FOUND`
- bookmark 테이블에서 DELETE
- 200 응답

# 4. 🗄️ DB 쿼리 (쿼리는 참고만)

```sql
-- 즐겨찾기 추가
INSERT INTO bookmark (user_id, notice_id, created_at) 
VALUES (:userId, :noticeId, NOW());

-- 즐겨찾기 해제
DELETE FROM bookmark 
WHERE user_id = :userId AND notice_id = :noticeId;

-- 중복 체크
SELECT COUNT(*) FROM bookmark 
WHERE user_id = :userId AND notice_id = :noticeId;
```

# 5. 🔍 구현 상세

### 프론트엔드 연동 전략 — 낙관적 업데이트

```typescript
// useMutation + onMutate 패턴
const bookmarkMutation = useMutation({
  mutationFn: (noticeId: string) => axios.post(`/api/notices/${noticeId}/bookmark`),
  onMutate: async (noticeId) => {
    // 1. 진행 중인 쿼리 취소
    await queryClient.cancelQueries({ queryKey: ['notices'] });
    // 2. 이전 데이터 저장 (롤백용)
    const previousNotices = queryClient.getQueryData(['notices']);
    // 3. 캐시에서 낙관적으로 isBookmarked 토글
    queryClient.setQueryData(['notices'], (old) => /* toggle */);
    return { previousNotices };
  },
  onError: (err, noticeId, context) => {
    // 실패 시 이전 데이터로 롤백
    queryClient.setQueryData(['notices'], context?.previousNotices);
  },
});
```

### 주의사항

- Sprint 1에서는 인증 미구현 → Mock에서 `isBookmarked` 토글로 대체
- 실제 API 연동 시 JWT 인증 필수 (비로그인 사용자 즐겨찾기 불가)
- 낙관적 업데이트 시 메인 피드와 상세 화면의 캐시를 동시에 invalidate 해야 함
