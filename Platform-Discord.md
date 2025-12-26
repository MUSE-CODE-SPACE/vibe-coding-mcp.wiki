# Discord 연동 가이드

Discord 채널에 문서 알림을 자동으로 전송합니다.

## 설정 방법

### 1. Discord 서버 준비

서버가 없다면:
1. Discord 접속
2. 좌측 하단 **+** 버튼
3. **직접 만들기** → 서버 생성

### 2. Webhook 생성

1. 알림 받을 채널 우클릭
2. **채널 편집** (또는 ⚙️ 아이콘)
3. 좌측 메뉴 **연동** 클릭
4. **웹후크** → **새 웹후크**
5. 이름: `Vibe Coding MCP`
6. 아바타: (선택사항)
7. **웹후크 URL 복사**

### 3. 환경변수 설정 (선택)

```env
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/xxx/yyy...
```

또는 호출 시 직접 전달할 수도 있습니다.

## 사용 예시

### Claude에게 요청

```
"배포 완료 알림 Discord로 보내줘"
```

### 직접 호출

```typescript
// 환경변수 사용
await publishDocument({
  document: "# 배포 완료 🚀\n\n- 버전: v2.3.0\n- 환경: Production",
  title: "배포 알림",
  platform: "discord"
});

// 또는 webhook URL 직접 전달
await publishDocument({
  document: "# 알림\n\n새 문서가 발행되었습니다.",
  title: "알림",
  platform: "discord",
  options: {
    webhookUrl: "https://discord.com/api/webhooks/xxx/yyy"
  }
});
```

## 결과

- 지정된 채널에 메시지 전송
- 마크다운 형식 유지
- 전송 성공/실패 반환

## Discord 메시지 예시

```
🎉 **Vibe Coding MCP 테스트**

✅ Discord 연동이 정상적으로 작동합니다!

• 플랫폼: Discord
• 상태: 연결 성공
• 시간: 2024. 1. 15. 오후 3:00:00
```

## 지원 기능

| 기능 | 지원 |
|------|------|
| 텍스트 메시지 | ✅ |
| 마크다운 | ✅ |
| 임베드 메시지 | ✅ |
| 커스텀 사용자명 | ✅ |
| 커스텀 아바타 | ✅ |
| 코드 블록 | ✅ |

## 고급 기능: 임베드 메시지

내부적으로 임베드 메시지도 지원합니다:

```typescript
// 문서 발행 알림 (구조화된 임베드)
await sendDocumentPublishedNotificationDiscord(
  "API Reference",           // 제목
  "https://example.com/doc", // URL
  "Notion",                  // 플랫폼
  "새 API 문서가 발행됨",      // 설명
  { webhookUrl: "..." }
);
```

결과: 예쁜 임베드 카드로 표시됨

## 보안

- **SSRF 보호**: `discord.com`, `discordapp.com` 호스트만 허용
- **타임아웃**: 30초 제한
- **재시도**: 실패 시 3회 재시도 (지수 백오프)

## 문제 해결

### "DISCORD_WEBHOOK_URL is not set"
- 환경변수를 설정하거나 options에 webhookUrl 전달

### "Discord webhook error: 404"
- Webhook이 삭제되지 않았는지 확인
- URL이 올바른지 확인

### "Invalid webhook URL"
- URL이 `https://discord.com/api/webhooks/`로 시작하는지 확인
- SSRF 보호로 다른 도메인은 차단됨

### 메시지가 안 보임
- 채널에 웹훅 권한이 있는지 확인
- 봇이 채널에서 차단되지 않았는지 확인
