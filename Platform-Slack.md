# Slack 연동 가이드

Slack 채널에 문서 알림을 자동으로 전송합니다.

## 설정 방법

### 1. Slack App 생성

1. [Slack API](https://api.slack.com/apps) 접속
2. **Create New App** 클릭
3. **From scratch** 선택
4. App Name: `Vibe Coding MCP`
5. Workspace 선택 후 **Create App**

### 2. Incoming Webhooks 활성화

1. 좌측 메뉴 **Incoming Webhooks** 클릭
2. **Activate Incoming Webhooks** → **On**
3. 하단 **Add New Webhook to Workspace** 클릭
4. 채널 선택 후 **Allow**
5. **Webhook URL** 복사

### 3. 환경변수 설정 (선택)

```env
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/T.../B.../xxx...
```

또는 호출 시 직접 전달할 수도 있습니다.

## 사용 예시

### Claude에게 요청

```
"오늘 작업 요약해서 Slack에 알려줘"
```

### 직접 호출

```typescript
// 환경변수 사용
await publishDocument({
  document: "# 오늘의 작업 요약\n\n- 기능 A 완료\n- 버그 B 수정",
  title: "작업 요약",
  platform: "slack"
});

// 또는 webhook URL 직접 전달
await publishDocument({
  document: "# 알림\n\n새 문서가 발행되었습니다.",
  title: "알림",
  platform: "slack",
  options: {
    webhookUrl: "https://hooks.slack.com/services/T.../B.../xxx"
  }
});
```

## 결과

- 지정된 채널에 메시지 전송
- 마크다운이 Slack mrkdwn 형식으로 변환
- 전송 성공/실패 반환

## Slack 메시지 형식

입력:
```markdown
## 제목
**볼드** 텍스트와 `코드`

- 항목 1
- 항목 2
```

출력 (Slack mrkdwn):
```
*제목*
*볼드* 텍스트와 `코드`

• 항목 1
• 항목 2
```

## 지원 기능

| 기능 | 지원 |
|------|------|
| 텍스트 메시지 | ✅ |
| 마크다운 변환 | ✅ |
| 코드 블록 | ✅ |
| 링크 | ✅ |
| 커스텀 채널 | ✅ |
| 커스텀 사용자명 | ✅ |
| 이모지 아이콘 | ✅ |

## 보안

- **SSRF 보호**: `hooks.slack.com` 호스트만 허용
- **타임아웃**: 30초 제한
- **재시도**: 실패 시 3회 재시도 (지수 백오프)

## 문제 해결

### "SLACK_WEBHOOK_URL is not set"
- 환경변수를 설정하거나 options에 webhookUrl 전달

### "Slack webhook error: 404"
- Webhook URL이 올바른지 확인
- Slack App이 삭제되지 않았는지 확인

### "Invalid webhook URL"
- URL이 `https://hooks.slack.com/services/`로 시작하는지 확인
- SSRF 보호로 다른 도메인은 차단됨
