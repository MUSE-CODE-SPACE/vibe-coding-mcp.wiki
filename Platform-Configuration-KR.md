# 플랫폼 설정

문서 발행을 위한 외부 플랫폼 설정 방법입니다.

## Notion

### 설정

1. [Notion Developers](https://www.notion.so/my-integrations)에서 Notion 통합 생성
2. API 키 복사
3. 데이터베이스를 생성하고 통합과 공유
4. URL에서 데이터베이스 ID 복사

### 환경 변수

```env
NOTION_API_KEY=secret_xxxxxxxxxxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

### 데이터베이스 ID

다음과 같은 데이터베이스 URL에서:
```
https://www.notion.so/myworkspace/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx?v=...
```

데이터베이스 ID는: `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

---

## GitHub Wiki

### 설정

1. `repo` 스코프로 Personal Access Token 생성
2. 리포지토리에 wiki가 활성화되어 있는지 확인
3. 환경 변수 설정

### 환경 변수

```env
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
GITHUB_REPO=owner/repository-name
```

---

## Obsidian

### 설정

Obsidian 통합은 로컬 파일 저장소를 사용합니다. 볼트 경로를 설정하세요.

### 환경 변수

```env
OBSIDIAN_VAULT_PATH=/path/to/your/obsidian/vault
```

### 기능

- 자동 프론트매터 생성
- 위키 스타일 내부 링크
- Markdown 파일 생성

---

## Confluence

### 설정

1. [Atlassian API Tokens](https://id.atlassian.com/manage-profile/security/api-tokens)에서 API 토큰 생성
2. Confluence 스페이스 URL에서 스페이스 키 확인

### 환경 변수

```env
CONFLUENCE_BASE_URL=https://your-domain.atlassian.net
CONFLUENCE_USERNAME=your.email@example.com
CONFLUENCE_API_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxx
CONFLUENCE_SPACE_KEY=YOURSPACE
```

### 참고

- Confluence REST API v2 사용
- 지정된 스페이스에 페이지 생성
- Confluence 저장 형식 지원

---

## Slack

### 설정

1. [Slack API](https://api.slack.com/apps)에서 Slack App 생성
2. Incoming Webhooks 활성화
3. 채널용 웹훅 생성

### 사용법

도구 호출 시 웹훅 URL을 직접 전달:

```json
{
  "platform": "slack",
  "document": "# 업데이트\n\n새 기능이 배포되었습니다!",
  "webhookUrl": "https://hooks.slack.com/services/T.../B.../xxx"
}
```

### 보안

- 웹훅 URL이 `hooks.slack.com`을 가리키는지 검증
- SSRF 보호 활성화

---

## Discord

### 설정

1. Discord 서버 설정으로 이동
2. 통합 > 웹훅으로 이동
3. 새 웹훅 생성 후 URL 복사

### 사용법

도구 호출 시 웹훅 URL을 직접 전달:

```json
{
  "platform": "discord",
  "document": "# 업데이트\n\n새 기능이 배포되었습니다!",
  "webhookUrl": "https://discord.com/api/webhooks/xxx/yyy"
}
```

### 보안

- 웹훅 URL이 `discord.com` 또는 `discordapp.com`을 가리키는지 검증
- SSRF 보호 활성화

---

## 설정 검증

시작 시 MCP 서버가 모든 플랫폼 설정을 검증하고 상태를 로깅합니다:

```
[INFO] Configuration validation complete
  - valid: true
  - configuredPlatforms: ["notion", "github-wiki"]

[WARN] confluence: Missing required env vars: CONFLUENCE_BASE_URL, CONFLUENCE_USERNAME
```

`isPlatformConfigured(platform)`을 사용하여 플랫폼이 사용 준비되었는지 확인할 수 있습니다.
