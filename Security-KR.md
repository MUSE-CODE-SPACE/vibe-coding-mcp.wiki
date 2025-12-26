# 보안

Vibe Coding MCP의 보안 기능 및 모범 사례입니다.

## 보안 기능 (v2.2)

### 경로 탐색 방지

모든 파일 작업은 디렉토리 탐색 공격을 방지하기 위해 경로를 검증합니다.

```typescript
// filePath가 allowedDir 내에 있는지 검증
validatePathWithinDirectory(filePath, allowedDir)
```

**보호 대상:**
- `../` 경로 탐색
- 절대 경로 인젝션
- 심볼릭 링크 공격 (경로 정규화를 통해)

### SSRF 보호

웹훅 URL은 허용된 호스트에 대해 검증됩니다.

```typescript
// 허용된 호스트에 대해 URL 검증
validateWebhookUrl(url, SLACK_ALLOWED_HOSTS)  // ["hooks.slack.com"]
validateWebhookUrl(url, DISCORD_ALLOWED_HOSTS) // ["discord.com", "discordapp.com"]
```

**보호 대상:**
- 내부 네트워크 접근
- 클라우드 메타데이터 엔드포인트
- 무단 외부 호스트

### 네트워크 타임아웃

모든 외부 요청은 AbortController 기반 타임아웃을 사용합니다.

```typescript
// 기본 30초 타임아웃
fetchWithRetry(url, options, {
  timeout: 30000,
  retries: 3,
  retryDelay: 1000
})
```

**기능:**
- 설정 가능한 타임아웃 (기본 30초)
- 자동 요청 취소
- 멈춤 연결 방지

### 재시도 로직

네트워크 실패는 지수 백오프로 처리됩니다.

```typescript
// 지수 백오프: 1초, 2초, 4초
fetchWithRetry(url, options, {
  retries: 3,
  retryDelay: 1000,
  retryOn: [502, 503, 504]
})
```

**기능:**
- 설정 가능한 재시도 횟수
- 지수 지연
- 특정 상태 코드에서만 재시도

---

## 보안 기능 (v2.1)

### 커맨드 인젝션 방지

외부 명령은 `exec` 대신 `spawn`을 사용합니다:

```typescript
// 안전: 인수가 배열로 전달됨
spawn('git', ['push', 'origin', 'main'])

// 안전하지 않음: 문자열 연결을 사용한 exec
exec(`git push origin ${branch}`)  // 사용하지 않음
```

### 입력 검증

모든 도구 입력은 Zod 스키마로 검증됩니다:

```typescript
const schema = z.object({
  platform: z.enum(['notion', 'github-wiki', 'obsidian']),
  document: z.string().min(1),
  title: z.string().optional()
});
```

### 파일명 살균

파일명은 인젝션을 방지하기 위해 살균됩니다:

```typescript
sanitizeFilename(filename, maxLength)
// 제거: null 바이트, 경로 구분자, 제어 문자
// 제한: 최대 길이 (기본 200)
```

---

## 모범 사례

### 환경 변수

1. **시크릿을 절대 커밋하지 마세요** - `.env` 파일 사용 (`.gitignore`에 추가)
2. **최소 권한 사용** - API 토큰에 필요한 스코프만 부여
3. **정기적으로 교체** - API 키와 토큰을 주기적으로 교체

### API 키

| 플랫폼 | 필요한 권한 |
|--------|-------------|
| Notion | 콘텐츠 읽기/쓰기, 사용자 정보 읽기 |
| GitHub | wiki 접근을 위한 `repo` 스코프 |
| Confluence | 대상 스페이스에 페이지 생성 |

### 웹훅 보안

1. **URL을 비밀로 유지** - 웹훅 URL을 시크릿처럼 취급
2. **HTTPS만 사용** - HTTP 웹훅 사용 금지
3. **호스트 검증** - URL이 허용된 호스트에 대해 검증됨

---

## 보안 문제 보고

보안 취약점을 발견한 경우:

1. 공개 GitHub 이슈를 **생성하지 마세요**
2. 보안 문제를 유지 관리자에게 이메일로 보내세요
3. 자세한 재현 단계를 제공하세요

48시간 이내에 응답하고 수정 작업을 진행합니다.
