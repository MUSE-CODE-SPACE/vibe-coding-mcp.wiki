# 기능

## 도구 개요

Vibe Coding MCP는 완전한 문서화 워크플로우를 위한 7가지 도구를 제공합니다:

### 1. 코드 컨텍스트 수집 (`muse_collect_code_context`)

코드 블록을 대화 컨텍스트와 함께 수집하고 구조화합니다.

**사용 사례:**
- 코딩 세션에서 코드 스니펫 수집
- 문서화를 위한 구조화된 컨텍스트 생성
- 세션의 코드 히스토리 구축

### 2. 설계 결정 요약 (`muse_summarize_design_decisions`)

대화 로그에서 아키텍처 및 설계 결정을 추출합니다.

**캡처되는 정보:**
- 결정 제목 및 설명
- 결정의 근거
- 고려된 대안 옵션
- 카테고리 (아키텍처, 라이브러리, 패턴 등)

**AI 기반 모드 (v2.4):**
- `useAI: true` 파라미터로 활성화
- Claude AI를 사용한 향상된 분석
- AI가 생성한 인사이트와 권장사항 제공
- AI 사용 불가시 패턴 기반 분석으로 자동 폴백

### 3. 문서 생성 (`muse_generate_dev_document`)

다양한 유형의 개발 문서를 생성합니다.

**문서 타입:**
| 타입 | 설명 |
|------|------|
| README | 프로젝트 소개 및 빠른 시작 |
| DESIGN | 설계 결정 및 아키텍처 개요 |
| TUTORIAL | 단계별 가이드 |
| CHANGELOG | 버전 히스토리 및 변경 사항 |
| API | API 레퍼런스 문서 |
| ARCHITECTURE | 시스템 아키텍처 문서 |

### 4. 플랫폼 정규화 (`muse_normalize_for_platform`)

Markdown을 플랫폼별 형식으로 변환합니다.

**지원 변환:**
- Notion: 블록 기반 구조
- GitHub Wiki: Wiki 링크 및 문법
- Obsidian: 프론트매터 및 위키 링크

### 5. 문서 발행 (`muse_publish_document`)

문서를 외부 플랫폼에 발행합니다.

**지원 플랫폼:**
- Notion
- GitHub Wiki
- Obsidian
- Confluence
- Slack
- Discord

### 6. 세션 로깅 (`muse_create_session_log`)

종합적인 세션 로그를 생성합니다.

**로그 타입:**
- 일별 로그
- 세션 기반 로그
- 기능별 로그

### 7. 코드 분석 (`muse_analyze_code`)

다이어그램 생성이 포함된 AST 기반 코드 분석.

**지원 언어:**
- TypeScript/JavaScript
- Python
- Go

**다이어그램 타입:**
- 클래스 다이어그램
- 플로우차트
- 시퀀스 다이어그램
- ER 다이어그램
- 아키텍처 다이어그램

**AI 기반 모드 (v2.5):**
- `useAI: true` 파라미터로 활성화
- AI 기반 코드 품질 분석
- 보안 취약점 탐지
- 성능 이슈 식별
- AI 생성 개선 제안

## 추가 기능

### 다국어 지원
- 한국어
- 영어

### 성능 최적화
- 반복 작업을 위한 LRU 캐시
- 패턴 매칭을 위한 정규식 캐시
- 코드 분석을 위한 AST 메모이제이션

### 보안 기능
- 경로 탐색 방지
- SSRF 보호
- 커맨드 인젝션 방지
- 네트워크 타임아웃 및 재시도

### AI 기반 분석 (v2.4+)
- **Claude AI 통합**: Anthropic Claude API를 사용한 향상된 분석
- **스마트 요약**: AI가 깊은 이해로 설계 결정 추출
- **인사이트 & 권장사항**: 대화에서 실행 가능한 인사이트 생성
- **폴백 지원**: AI 사용 불가시 패턴 기반 분석으로 자동 폴백
- **선택적 기능**: `useAI: true` 파라미터로 활성화 (ANTHROPIC_API_KEY 필요)

### AI 코드 분석 (v2.5)
- **AI 기반 코드 리뷰**: 품질, 보안, 성능을 위한 심층 코드 분석
- **이슈 탐지**: 잠재적 버그, 보안 취약점, 코드 스멜 식별
- **개선 제안**: AI가 생성한 더 나은 코드를 위한 권장사항
- **통합 분석**: AST 분석과 함께 작동하여 종합적인 결과 제공

## 데모 시나리오

### README 생성 후 Notion에 발행

```
사용자: 오늘 작성한 코드 수집해서 README 만들고 Notion에 올려줘.

Claude: [collect_code_context → generate_dev_document → normalize_for_platform → publish_document 사용]
```

### 설계 결정 문서 생성

```
사용자: 우리 설계 결정 요약해서 GitHub Wiki에 올려줘.

Claude: [summarize_design_decisions → generate_dev_document → normalize_for_platform → publish_document 사용]
```

### 일별 바이브 코딩 로그

```
사용자: 오늘 작업 세션 로그 만들어줘.

Claude: [collect_code_context → create_session_log 사용]
```
