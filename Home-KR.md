# Vibe Coding MCP (MUSE)

Vibe Coding MCP 문서에 오신 것을 환영합니다! 이 MCP 서버는 바이브 코딩 세션 중에 생성된 코드와 설계 결정을 자동으로 수집, 요약, 문서화, 발행합니다.

## 빠른 링크

- [설치](Installation-KR) - Claude Code 또는 Claude Desktop으로 시작하기
- [기능](Features-KR) - 모든 기능과 도구 개요
- [API 레퍼런스](API-Reference-KR) - 각 도구의 상세 문서
- [플랫폼 설정](Platform-Configuration-KR) - Notion, GitHub Wiki, Confluence 등 설정
- [보안](Security-KR) - 보안 기능 및 모범 사례

## 개요

Vibe Coding MCP는 바이브 코딩 문서화를 위한 7가지 강력한 도구를 제공합니다:

| 도구 | 설명 |
|------|------|
| `muse_collect_code_context` | 코드 블록과 대화 요약을 구조화된 컨텍스트로 수집 |
| `muse_summarize_design_decisions` | 대화 로그에서 주요 아키텍처 및 설계 결정 추출 |
| `muse_generate_dev_document` | README, DESIGN, TUTORIAL, CHANGELOG, API, ARCHITECTURE 문서 생성 |
| `muse_normalize_for_platform` | Markdown 문서를 Notion, GitHub Wiki, Obsidian용으로 변환 |
| `muse_publish_document` | 생성된 문서를 외부 플랫폼에 발행 |
| `muse_create_session_log` | 일별 또는 세션별 바이브 코딩 세션 로그 생성 |
| `muse_analyze_code` | AST 기반 코드 분석 및 Mermaid 다이어그램 생성 |

## 버전 히스토리

### v2.3 - 품질 향상
- JSON 출력을 포함한 구조화된 로깅
- 시작 시 설정 검증
- 6개 플랫폼 완전 지원
- 성능을 위한 AST 메모이제이션
- 81개 테스트, 85%+ 커버리지

### v2.2 - 보안
- 경로 탐색(Path Traversal) 방지
- 웹훅 SSRF 보호
- AbortController를 통한 네트워크 타임아웃
- 지수 백오프를 사용한 재시도 로직

### v2.1 - 코드 품질
- Zod 스키마 검증
- 구조화된 에러 클래스
- 커맨드 인젝션 방지
- LRU 캐시 및 메모이제이션

### v2.0 - 핵심 기능
- TypeScript, Python, Go AST 파싱
- Mermaid 다이어그램 생성
- 다국어 지원 (한국어/영어)
- 6가지 문서 타입
- 6개 발행 플랫폼

## 지원

- [GitHub Issues](https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp/issues)
- [GitHub Repository](https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp)
