# Vibe Coding MCP 소개: AI 코딩 세션 자동 문서화 도구

*설계 결정을 잃어버리지 마세요. 자동으로 문서화하세요.*

---

## 바이브 코딩의 문제점

Claude와 함께하는 바이브 코딩은 정말 생산적입니다. 원하는 것을 설명하고, 솔루션을 반복하며, 그 어느 때보다 빠르게 기능을 배포합니다. 하지만 문제가 있습니다:

**문서화가 뒤처집니다.**

- 설계 결정이 채팅 기록에 묻힙니다
- 아키텍처 다이어그램은 만들어지지 않습니다
- README는 오래되었거나 없습니다
- 새로운 팀원이 코드베이스를 이해하기 어렵습니다

익숙하신가요?

---

## Vibe Coding MCP 소개

Vibe Coding MCP는 AI 코딩 세션의 모든 것을 자동으로 캡처하고, 분석하고, 문서화하는 MCP 서버입니다.

### 주요 기능

**1. 코드 컨텍스트 수집**
모든 코드 블록, 모든 파일 변경, 모든 대화 요약을 자동으로 캡처하고 구조화합니다.

**2. 설계 결정 추출 (AI 지원)**
코드의 "왜"는 "무엇"만큼 중요합니다. Vibe Coding MCP는 아키텍처 결정, 라이브러리 선택, 디자인 패턴을 식별하고 기록합니다.

🆕 **v2.4 AI 모드**: Claude AI를 활용한 스마트 분석으로 더 정확한 설계 결정 추출과 인사이트를 제공합니다.

**3. 문서 생성**
README가 필요하신가요? API 문서? 튜토리얼? 그냥 물어보세요. 6가지 문서 유형 중 선택하세요:
- README
- DESIGN (설계 문서)
- TUTORIAL (튜토리얼)
- CHANGELOG (변경 이력)
- API Reference (API 참조)
- ARCHITECTURE (아키텍처 문서)

**4. 다이어그램 생성**
AST 기반 코드 분석으로 아름다운 Mermaid 다이어그램을 생성합니다:
- 클래스 다이어그램
- 플로우차트
- 시퀀스 다이어그램
- ER 다이어그램
- 아키텍처 다이어그램

**5. 어디서나 발행**
원클릭 발행:
- Notion
- GitHub Wiki
- Obsidian
- Confluence
- Slack
- Discord

---

## 시작하기

### 설치

Claude Code 사용 시:
```bash
claude mcp add vibe-coding-mcp npx vibe-coding-mcp
```

Claude Desktop 사용 시 설정 파일에 추가:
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

### 사용 예시

**README 생성 후 Notion에 발행:**
> "오늘 작성한 코드를 수집하고, README를 생성해서 Notion에 올려줘."

**설계 결정 문서화:**
> "이번 세션의 설계 결정을 요약해서 GitHub Wiki에 저장해줘."

**아키텍처 다이어그램 생성:**
> "인증 모듈을 분석하고 아키텍처 다이어그램을 생성해줘."

---

## 기능 요약

| 기능 | 설명 |
|------|------|
| 7개 도구 | 완전한 문서화 워크플로우 |
| 🆕 AI 분석 | Claude AI 기반 스마트 설계 결정 추출 |
| 3개 언어 | TypeScript, Python, Go 분석 |
| 5개 다이어그램 | Mermaid 기반 시각화 |
| 6개 플랫폼 | 어디서나 발행 |
| 2개 언어 | 한국어 & 영어 지원 |

---

## 보안 & 품질

- **경로 탐색 방지**: 안전한 파일 작업
- **SSRF 보호**: 검증된 웹훅 URL
- **입력 검증**: Zod 스키마 검증
- **테스트 커버리지**: 81개 테스트, 85%+ 커버리지

---

## 오픈소스

Vibe Coding MCP는 MIT 라이선스 오픈소스입니다.

- **GitHub**: https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp
- **npm**: https://www.npmjs.com/package/vibe-coding-mcp
- **Wiki**: https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp/wiki

---

## 커뮤니티 참여

AI 코딩 시대를 위한 문서화 도구를 만들고 있습니다. 기여, 피드백, 기능 요청을 환영합니다!

⭐ GitHub에서 스타 누르기
🐛 이슈 리포트
🤝 PR 제출

---

## 홍보 채널

### 한국 개발자 커뮤니티

1. **GeekNews** (https://news.hada.io)
   - 제목: "Vibe Coding MCP - AI 코딩 세션 자동 문서화 MCP 서버"
   - 투고하기 클릭 후 GitHub URL 입력

2. **Velog** (https://velog.io)
   - 이 블로그 글을 그대로 포스팅

3. **커리어리** (https://careerly.co.kr)
   - 개발자 탭에 공유

4. **디스콰이엇** (https://disquiet.io)
   - 프로덕트 등록

5. **카카오 오픈채팅**
   - "Claude AI", "개발자 모임" 등 검색하여 공유

---

*즐거운 바이브 코딩 되세요!* 🎵
