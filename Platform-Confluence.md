# Confluence 연동 가이드

Atlassian Confluence에 문서를 자동으로 발행합니다.

## 설정 방법

### 1. API Token 생성

1. [Atlassian API Tokens](https://id.atlassian.com/manage-profile/security/api-tokens) 접속
2. **Create API token** 클릭
3. Label: `Vibe Coding MCP` 입력
4. **Create** 클릭
5. 토큰 복사

### 2. Space Key 확인

1. Confluence 접속
2. 발행할 Space로 이동
3. URL에서 Space Key 확인:
   ```
   https://your-domain.atlassian.net/wiki/spaces/SPACEKEY/...
                                              ^^^^^^^^
                                              이 부분이 SPACE_KEY
   ```

### 3. 환경변수 설정

```env
CONFLUENCE_BASE_URL=https://your-domain.atlassian.net
CONFLUENCE_USERNAME=your.email@example.com
CONFLUENCE_API_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxx
CONFLUENCE_SPACE_KEY=SPACEKEY
```

## 사용 예시

### Claude에게 요청

```
"API 문서 만들어서 Confluence에 올려줘"
```

### 직접 호출

```typescript
await publishDocument({
  document: "# API Reference\n\nContent here...",
  title: "API Reference",
  platform: "confluence"
});
```

## 결과

- Space에 새 페이지 생성
- 마크다운이 Confluence Storage Format으로 변환
- 발행 후 페이지 URL 반환

## 지원 기능

| 기능 | 지원 |
|------|------|
| 페이지 생성 | ✅ |
| 페이지 업데이트 | ✅ |
| 마크다운 변환 | ✅ |
| 코드 블록 (매크로) | ✅ |
| 부모 페이지 지정 | ✅ |
| 테이블 | ✅ |

## 옵션

```typescript
{
  parentPageId: "123456789"  // 부모 페이지 ID
}
```

## 마크다운 변환 예시

입력:
```markdown
## 제목
**볼드** 텍스트와 `코드`

```javascript
console.log('hello');
```
```

출력 (Confluence Storage Format):
```html
<h2>제목</h2>
<strong>볼드</strong> 텍스트와 <code>코드</code>
<ac:structured-macro ac:name="code">
  <ac:parameter ac:name="language">javascript</ac:parameter>
  <ac:plain-text-body><![CDATA[console.log('hello');]]></ac:plain-text-body>
</ac:structured-macro>
```

## 문제 해결

### "401 Unauthorized"
- Username이 이메일 주소인지 확인
- API Token이 올바른지 확인

### "404 Not Found"
- BASE_URL이 올바른지 확인 (`/wiki` 제외)
- Space Key가 존재하는지 확인

### "403 Forbidden"
- 해당 Space에 쓰기 권한이 있는지 확인
