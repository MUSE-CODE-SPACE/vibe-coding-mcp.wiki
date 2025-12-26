# GitHub Wiki 연동 가이드

GitHub Repository의 Wiki에 문서를 자동으로 발행합니다.

## 설정 방법

### 1. GitHub Token 생성

1. [GitHub Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens) 접속
2. **Generate new token (classic)** 클릭
3. 설정:
   - Note: `Vibe Coding MCP`
   - Expiration: 원하는 기간
   - Scopes: `repo` 체크 (전체)
4. **Generate token** 클릭
5. 토큰 복사 (한 번만 표시됨!)

### 2. Repository Wiki 활성화

1. GitHub Repository 접속
2. **Settings** 탭
3. **Features** 섹션에서 **Wikis** 체크
4. Wiki 탭에서 첫 페이지 생성 (Home)

### 3. 환경변수 설정

```env
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
GITHUB_REPO=username/repository-name
```

## 사용 예시

### Claude에게 요청

```
"설계 결정 문서 만들어서 GitHub Wiki에 올려줘"
```

### 직접 호출

```typescript
await publishDocument({
  document: "# Architecture\n\nContent here...",
  title: "Architecture",
  platform: "github-wiki"
});
```

## 결과

- Wiki에 새 페이지 생성 (또는 업데이트)
- 파일명: `{title}.md`
- 발행 후 Wiki 페이지 URL 반환

## 지원 기능

| 기능 | 지원 |
|------|------|
| 페이지 생성 | ✅ |
| 페이지 업데이트 | ✅ |
| 마크다운 | ✅ |
| Wiki 링크 변환 | ✅ |
| 커스텀 경로 | ✅ |

## 옵션

```typescript
{
  wikiPath: "docs/guide"  // 하위 경로 지정
}
```

## 문제 해결

### "Bad credentials"
- Token이 만료되지 않았는지 확인
- `repo` 권한이 있는지 확인

### "Not Found"
- Repository 이름이 정확한지 확인 (`owner/repo` 형식)
- Wiki가 활성화되어 있는지 확인
- Private repo면 token에 접근 권한 있는지 확인

### "Wiki is empty"
- Wiki 탭에서 Home 페이지를 먼저 생성해야 함
