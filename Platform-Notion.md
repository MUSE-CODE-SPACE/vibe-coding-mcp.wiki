# Notion 연동 가이드

Notion API를 통해 문서를 자동으로 발행합니다.

## 설정 방법

### 1. Notion Integration 생성

1. [Notion Developers](https://www.notion.so/my-integrations) 접속
2. **+ New integration** 클릭
3. 정보 입력:
   - Name: `Vibe Coding MCP`
   - Associated workspace: 본인 워크스페이스 선택
   - Logo: (선택사항)
4. **Submit** 클릭
5. **Internal Integration Secret** 복사 → `NOTION_API_KEY`

### 2. 데이터베이스 생성 및 연결

1. Notion에서 새 데이터베이스 생성 (Table 또는 Board)
2. 데이터베이스 페이지 우측 상단 **···** 클릭
3. **Add connections** → 방금 만든 Integration 선택
4. URL에서 데이터베이스 ID 복사:
   ```
   https://www.notion.so/myworkspace/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx?v=...
                                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                      이 부분이 DATABASE_ID
   ```

### 3. 환경변수 설정

```env
NOTION_API_KEY=secret_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

## 사용 예시

### Claude에게 요청

```
"오늘 작성한 코드로 README 만들고 Notion에 올려줘"
```

### 직접 호출

```typescript
await publishDocument({
  document: "# My Document\n\nContent here...",
  title: "My Document Title",
  platform: "notion"
});
```

## 결과

- 데이터베이스에 새 페이지 생성
- 마크다운이 Notion 블록으로 자동 변환
- 발행 후 페이지 URL 반환

## 지원 기능

| 기능 | 지원 |
|------|------|
| 페이지 생성 | ✅ |
| 마크다운 변환 | ✅ |
| 코드 블록 | ✅ |
| 테이블 | ✅ |
| 이미지 (URL) | ✅ |
| 부모 페이지 지정 | ✅ |

## 문제 해결

### "API token is invalid"
- Integration Secret이 올바른지 확인
- `secret_`으로 시작하는지 확인

### "Could not find database"
- 데이터베이스에 Integration이 연결되었는지 확인
- Database ID가 올바른지 확인 (32자리 hex)

### "Insufficient permissions"
- Integration의 Capabilities 확인 (Read/Write content 필요)
