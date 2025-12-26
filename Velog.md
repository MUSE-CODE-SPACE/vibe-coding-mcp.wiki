# Velog 블로그 글

## 메타 정보
- **제목**: Claude와 바이브 코딩할 때 문서화 자동으로 하는 법 (Vibe Coding MCP)
- **태그**: MCP, Claude, AI코딩, 문서화, 오픈소스, TypeScript, Notion
- **시리즈**: (선택) AI 개발 도구

---

## 본문 (복사해서 사용)

```markdown
# Claude와 바이브 코딩할 때 문서화 자동으로 하는 법

## 🤔 이런 경험 있으신가요?

Claude랑 몇 시간 동안 신나게 코딩했습니다.
기능도 완성했고, 버그도 잡았고, 리팩토링도 했습니다.

그런데...

- README는 언제 쓰지?
- 아까 그 설계 결정 뭐였더라?
- 새로 들어온 팀원한테 어떻게 설명하지?
- 다이어그램 그려야 하는데...

**바이브 코딩의 가장 큰 문제: 문서화가 안 된다.**

저도 같은 문제를 겪다가, 직접 해결책을 만들었습니다.

---

## 🎵 Vibe Coding MCP 소개

**Vibe Coding MCP**는 AI 코딩 세션을 자동으로 문서화하는 MCP(Model Context Protocol) 서버입니다.

> MCP가 뭔가요?
> Anthropic이 만든 프로토콜로, Claude가 외부 도구와 연동할 수 있게 해줍니다.
> Claude Desktop이나 Claude Code에서 사용할 수 있어요.

### 주요 기능

| 기능 | 설명 |
|------|------|
| 📝 코드 수집 | 세션의 모든 코드 블록 자동 수집 |
| 💡 설계 결정 추출 | "왜 이렇게 했는지" 자동 정리 |
| 🤖 AI 분석 | 🆕 Claude AI 기반 스마트 설계 결정 추출 |
| 📄 문서 생성 | README, API 문서, 튜토리얼 등 6종 |
| 📊 다이어그램 | Mermaid로 클래스/플로우차트/ER 다이어그램 |
| 🚀 발행 | Notion, GitHub Wiki, Slack 등 6개 플랫폼 |

---

## ⚡ 설치 (30초)

### Claude Code 사용자

```bash
claude mcp add vibe-coding-mcp npx vibe-coding-mcp
```

끝입니다. 진짜로.

### Claude Desktop 사용자

`claude_desktop_config.json`에 추가:

```json
{
  "mcpServers": {
    "vibe-coding-mcp": {
      "command": "npx",
      "args": ["github:MUSE-CODE-SPACE/vibe-coding-mcp"]
    }
  }
}
```

---

## 🎬 실제 사용 예시

### 예시 1: README 자동 생성

바이브 코딩 끝나고 이렇게 말하면:

> "오늘 작성한 코드 수집해서 README 만들고 Notion에 올려줘"

Claude가 알아서:
1. `muse_collect_code_context` - 코드 수집
2. `muse_generate_dev_document` - README 생성
3. `muse_publish_document` - Notion에 발행

### 예시 2: 설계 결정 문서화

> "이번 세션에서 내린 설계 결정들 정리해서 GitHub Wiki에 저장해줘"

### 예시 3: 아키텍처 다이어그램

> "인증 모듈 분석해서 클래스 다이어그램 만들어줘"

결과:

```mermaid
classDiagram
    class AuthService {
        +login(email, password)
        +logout()
        +refreshToken()
    }
    class UserRepository {
        +findByEmail(email)
        +save(user)
    }
    AuthService --> UserRepository
```

---

## 🔧 7가지 도구

1. **muse_collect_code_context** - 코드 블록과 대화 요약 수집
2. **muse_summarize_design_decisions** - 설계 결정 추출 (🆕 AI 모드 지원)
3. **muse_generate_dev_document** - 문서 생성 (6종)
4. **muse_normalize_for_platform** - 플랫폼별 포맷 변환
5. **muse_publish_document** - 외부 플랫폼 발행
6. **muse_create_session_log** - 세션 로그 생성
7. **muse_analyze_code** - AST 분석 + 다이어그램

---

## 📊 지원하는 것들

### 코드 분석
- TypeScript / JavaScript
- Python
- Go

### 다이어그램
- 클래스 다이어그램
- 플로우차트
- 시퀀스 다이어그램
- ER 다이어그램
- 아키텍처 다이어그램

### 발행 플랫폼
- Notion
- GitHub Wiki
- Obsidian
- Confluence
- Slack
- Discord

### 문서 타입
- README
- DESIGN (설계 문서)
- API Reference
- TUTORIAL
- CHANGELOG
- ARCHITECTURE

---

## 🔒 보안

오픈소스라서 코드 다 공개되어 있고, 보안도 신경썼습니다:

- ✅ 경로 탐색(Path Traversal) 방지
- ✅ SSRF 보호 (웹훅 URL 검증)
- ✅ 입력값 검증 (Zod 스키마)
- ✅ 테스트 커버리지 85%+

---

## 🌟 마무리

바이브 코딩의 생산성은 유지하면서, 문서화 부채는 줄이고 싶다면 한번 써보세요.

**GitHub**: https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp
**Wiki 문서**: https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp/wiki

MIT 라이선스 오픈소스입니다.
스타⭐ 눌러주시면 개발에 큰 힘이 됩니다!

질문이나 피드백은 GitHub Issues에 남겨주세요.

---

*Happy Vibe Coding!* 🎵
```

---

## Velog 발행 방법

1. https://velog.io 로그인
2. 우측 상단 "새 글 작성" 클릭
3. 위 본문 복사하여 붙여넣기
4. 태그 추가: `MCP`, `Claude`, `AI코딩`, `문서화`, `오픈소스`, `TypeScript`
5. 썸네일 이미지 설정 (선택)
6. "출간하기" 클릭
