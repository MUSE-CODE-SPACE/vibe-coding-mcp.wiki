# API 레퍼런스

10개 MUSE 도구에 대한 상세 문서입니다.

## muse_collect_code_context

코드 블록과 대화 요약을 구조화된 컨텍스트로 수집합니다.

### 파라미터

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| `codeBlocks` | array | 예 | 코드 블록 객체 배열 |
| `conversationSummary` | string | 아니오 | 대화 요약 |
| `tags` | string[] | 아니오 | 분류용 태그 |

### 코드 블록 객체

```typescript
{
  language: string;    // 예: "typescript", "python"
  code: string;        // 실제 코드
  filename?: string;   // 선택적 파일명
  description?: string; // 선택적 설명
}
```

### 예시

```json
{
  "codeBlocks": [
    {
      "language": "typescript",
      "code": "function hello() { return 'world'; }",
      "filename": "hello.ts"
    }
  ],
  "conversationSummary": "인사 함수 구현",
  "tags": ["기능", "인사"]
}
```

---

## muse_summarize_design_decisions

대화 로그에서 설계 결정을 추출합니다. 패턴 기반 및 AI 기반 분석을 모두 지원합니다.

### 파라미터

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|----------|------|------|--------|------|
| `conversationLog` | string | 예 | - | 대화 로그 텍스트 |
| `projectContext` | string | 아니오 | - | 추가 프로젝트 컨텍스트 |
| `language` | string | 아니오 | "auto" | "en", "ko", 또는 "auto" |
| `includeImportanceScore` | boolean | 아니오 | true | 중요도 점수 포함 |
| `extractRelatedCode` | boolean | 아니오 | true | 관련 코드 블록 추출 |
| `maxDecisions` | number | 아니오 | 20 | 추출할 최대 결정 수 (1-50) |
| `useAI` | boolean | 아니오 | false | AI 기반 분석 활성화 |

### AI 모드 (v2.4)

`useAI: true` 사용 시:
- `ANTHROPIC_API_KEY` 환경변수 필요
- Claude AI를 사용한 깊은 의미 분석
- 추가 `aiInsights` 및 `aiRecommendations` 필드 반환
- AI 사용 불가시 패턴 기반 분석으로 자동 폴백

### 응답

```typescript
{
  decisions: Array<{
    id: string;
    title: string;
    description: string;
    rationale: string;
    alternatives: string[];
    category: "architecture" | "library" | "pattern" | "implementation" | "other";
    timestamp: string;
    importanceScore?: number;  // 0-1, includeImportanceScore: true 시
    relatedCode?: string[];    // extractRelatedCode: true 시
  }>;
  stats: {
    totalDecisions: number;
    byCategory: Record<string, number>;
    byImportance: Record<string, number>;
    topKeywords: string[];
  };
  summary: string;
  usedAI: boolean;
  aiInsights?: string[];        // useAI: true 시
  aiRecommendations?: string[]; // useAI: true 시
}
```

---

## muse_generate_dev_document

다양한 형식의 개발 문서를 생성합니다.

### 파라미터

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| `documentType` | string | 예 | 생성할 문서 타입 |
| `title` | string | 예 | 문서 제목 |
| `description` | string | 아니오 | 간략한 설명 |
| `language` | string | 아니오 | "ko" 또는 "en" (기본: "en") |

### 문서 타입

- `README` - 프로젝트 소개
- `DESIGN` - 설계 결정
- `TUTORIAL` - 단계별 가이드
- `CHANGELOG` - 버전 히스토리
- `API` - API 문서
- `ARCHITECTURE` - 시스템 아키텍처

### 타입별 추가 파라미터

**README:**
- `projectName`, `features`, `installation`, `apiReference`, `faq`, `contributors`

**DESIGN:**
- `designDecisions`

**CHANGELOG:**
- `changes` (버전 변경 사항 배열)

---

## muse_normalize_for_platform

특정 플랫폼에 맞게 Markdown 문서를 변환합니다.

### 파라미터

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| `document` | string | 예 | Markdown 문서 내용 |
| `platform` | string | 예 | 대상 플랫폼 |

### 플랫폼

- `notion` - Notion 블록 구조로 변환
- `github-wiki` - Wiki 형식으로 링크 변환
- `obsidian` - 프론트매터 및 위키 링크 추가

---

## muse_publish_document

외부 플랫폼에 문서를 발행합니다.

### 파라미터

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| `document` | string | 예 | 문서 내용 |
| `platform` | string | 예 | 대상 플랫폼 |
| `title` | string | 아니오 | 문서 제목 |
| `webhookUrl` | string | 아니오 | Slack/Discord용 웹훅 URL |

### 플랫폼

- `notion` - NOTION_API_KEY 필요
- `github-wiki` - GITHUB_TOKEN 필요
- `obsidian` - 로컬 볼트에 저장
- `confluence` - CONFLUENCE_* 환경변수 필요
- `slack` - 웹훅 URL 필요
- `discord` - 웹훅 URL 필요

---

## muse_create_session_log

세션 기반 로그 파일을 생성합니다.

### 파라미터

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| `sessionData` | object | 예 | 세션 데이터 객체 |
| `logType` | string | 아니오 | "daily" 또는 "session" |
| `outputPath` | string | 아니오 | 커스텀 출력 경로 |

### 세션 데이터 객체

```typescript
{
  title: string;
  summary: string;
  codeContexts: CodeContext[];
  designDecisions: DesignDecision[];
  tags?: string[];
}
```

---

## muse_analyze_code

다이어그램 생성이 포함된 AST 기반 코드 분석.

### 파라미터

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| `code` | string | 예 | 분석할 소스 코드 |
| `language` | string | 아니오 | 프로그래밍 언어 |
| `generateDiagram` | boolean | 아니오 | Mermaid 다이어그램 생성 |
| `diagramType` | string | 아니오 | 다이어그램 타입 |

### 지원 언어

- `typescript` / `javascript`
- `python`
- `go`

### 다이어그램 타입

- `class` - 클래스 다이어그램
- `flowchart` - 플로우 다이어그램
- `sequence` - 시퀀스 다이어그램
- `er` - 엔티티 관계 다이어그램
- `architecture` - 아키텍처 다이어그램

### 응답

```typescript
{
  language: string;
  functions: FunctionInfo[];
  classes: ClassInfo[];
  imports: ImportInfo[];
  exports: ExportInfo[];
  complexity: ComplexityInfo;
  diagram?: string;  // Mermaid 문법
}
```

---

## muse_session_history

바이브 코딩 세션 히스토리를 관리합니다 - 저장, 조회, 검색, 관리. (v2.6)

### 파라미터

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| `action` | string | 예 | 수행할 액션 |
| `sessionId` | string | 조건부 | 세션 ID (get/update/delete용) |
| `title` | string | 조건부 | 세션 제목 (save용) |
| `summary` | string | 조건부 | 세션 요약 (save용) |
| `tags` | string[] | 아니오 | 분류용 태그 |
| `codeContexts` | array | 아니오 | 코드 컨텍스트 객체 배열 |
| `designDecisions` | array | 아니오 | 설계 결정 객체 배열 |
| `metadata` | object | 아니오 | 추가 메타데이터 |
| `limit` | number | 아니오 | 최대 결과 수 (기본: 50) |
| `offset` | number | 아니오 | 건너뛸 결과 수 (기본: 0) |
| `filterTags` | string[] | 아니오 | 태그로 필터 (list용) |
| `sortBy` | string | 아니오 | 정렬 필드 (createdAt/updatedAt/title) |
| `sortOrder` | string | 아니오 | 정렬 순서 (asc/desc) |
| `keyword` | string | 조건부 | 검색 키워드 (search용) |
| `searchIn` | string[] | 아니오 | 검색 대상 필드 (title/summary/tags) |

### 액션

| 액션 | 필수 파라미터 | 설명 |
|------|---------------|------|
| `save` | title, summary | 새 세션 생성 |
| `get` | sessionId | ID로 세션 조회 |
| `update` | sessionId | 기존 세션 수정 |
| `delete` | sessionId | 세션 삭제 |
| `list` | - | 페이지네이션으로 모든 세션 목록 |
| `search` | keyword | 키워드로 세션 검색 |
| `stats` | - | 스토리지 통계 조회 |

### 예시: 세션 저장

```json
{
  "action": "save",
  "title": "인증 기능 구현",
  "summary": "JWT 기반 인증 및 리프레시 토큰 구현",
  "tags": ["인증", "보안", "기능"],
  "codeContexts": [
    {
      "sessionId": "ctx-1",
      "timestamp": "2025-12-26T10:00:00Z",
      "codeBlocks": [
        { "language": "typescript", "code": "class AuthService {...}" }
      ],
      "conversationSummary": "인증 서비스 구현"
    }
  ]
}
```

### 예시: 세션 검색

```json
{
  "action": "search",
  "keyword": "인증",
  "searchIn": ["title", "summary"],
  "limit": 5
}
```

### 응답

```typescript
{
  success: boolean;
  action: string;
  session?: SessionData;      // save/get/update 시
  sessions?: StoredSession[]; // list/search 시
  total?: number;             // list/search 시
  stats?: {                   // stats 액션 시
    totalSessions: number;
    totalCodeContexts: number;
    totalDesignDecisions: number;
    storageDir: string;
    oldestSession?: string;
    newestSession?: string;
  };
  message?: string;
  error?: string;
}
```

### 저장 위치

세션은 `~/.vibe-coding-mcp/sessions/`에 JSON 파일로 저장됩니다.

---

## muse_export_session

세션을 Markdown, JSON, HTML 형식으로 내보내기합니다. (v2.7)

### 파라미터

| 파라미터 | 타입 | 필수 | 기본값 | 설명 |
|----------|------|------|--------|------|
| `sessionIds` | string[] | 아니오 | 전체 | 내보낼 특정 세션 ID |
| `format` | string | 예 | - | 내보내기 형식 (markdown/json/html) |
| `outputPath` | string | 아니오 | - | 저장할 파일 경로 |
| `includeMetadata` | boolean | 아니오 | true | 세션 메타데이터 포함 |
| `includeCodeBlocks` | boolean | 아니오 | true | 코드 블록 포함 |
| `includeDesignDecisions` | boolean | 아니오 | true | 설계 결정 포함 |
| `template` | string | 아니오 | "default" | 템플릿 스타일 |
| `title` | string | 아니오 | - | 커스텀 제목 |
| `bundleMultiple` | boolean | 아니오 | true | 여러 세션 번들 |

### 템플릿

| 템플릿 | 설명 |
|--------|------|
| `default` | 주요 정보가 균형있게 포함된 형식 |
| `minimal` | 부가 정보 없이 간결한 출력 |
| `detailed` | 모든 메타데이터를 포함한 전체 정보 |
| `report` | 목차가 포함된 공식 보고서 형식 |

### 예시: Markdown으로 내보내기

```json
{
  "format": "markdown",
  "template": "detailed",
  "includeCodeBlocks": true,
  "includeDesignDecisions": true,
  "title": "내 코딩 세션"
}
```

### 응답

```typescript
{
  success: boolean;
  format: string;
  sessionCount: number;
  content?: string;       // 내보낸 콘텐츠
  filePath?: string;      // outputPath 제공시
  error?: string;
}
```

---

## muse_project_profile

프로젝트별 설정 및 구성을 관리합니다. (v2.7)

### 파라미터

| 파라미터 | 타입 | 필수 | 설명 |
|----------|------|------|------|
| `action` | string | 예 | 수행할 액션 |
| `profileId` | string | 조건부 | 프로필 ID (get/update/delete/setActive/clone용) |
| `name` | string | 조건부 | 프로필 이름 (create용, 또는 이름으로 조회) |
| `newName` | string | 조건부 | 복제할 프로필 새 이름 |
| `description` | string | 아니오 | 프로필 설명 |
| `projectPath` | string | 아니오 | 프로젝트 디렉토리 경로 |
| `repository` | string | 아니오 | 저장소 URL |
| `version` | string | 아니오 | 프로젝트 버전 |
| `publishing` | object | 아니오 | 발행 설정 |
| `codeAnalysis` | object | 아니오 | 코드 분석 설정 |
| `documentation` | object | 아니오 | 문서화 설정 |
| `defaultTags` | string[] | 아니오 | 세션 기본 태그 |
| `team` | object | 아니오 | 팀 정보 |

### 액션

| 액션 | 필수 파라미터 | 설명 |
|------|---------------|------|
| `create` | name | 새 프로필 생성 |
| `get` | profileId 또는 name | 프로필 조회 |
| `update` | profileId | 프로필 설정 업데이트 |
| `delete` | profileId | 프로필 삭제 |
| `list` | - | 페이지네이션으로 모든 프로필 목록 |
| `setActive` | profileId | 활성 프로필 설정 |
| `getActive` | - | 현재 활성 프로필 가져오기 |
| `clone` | profileId, newName | 기존 프로필 복제 |

### 설정 객체

**발행 설정:**
```typescript
{
  defaultPlatform?: "notion" | "github-wiki" | "obsidian" | "confluence" | "slack" | "discord";
  autoPublish?: boolean;
  notionDatabaseId?: string;
  obsidianVaultPath?: string;
}
```

**코드 분석 설정:**
```typescript
{
  defaultLanguage?: "typescript" | "python" | "go" | "javascript";
  defaultDiagramTypes?: ("class" | "flowchart" | "sequence" | "er" | "architecture")[];
  useAI?: boolean;
}
```

**문서화 설정:**
```typescript
{
  defaultDocType?: "README" | "DESIGN" | "TUTORIAL" | "CHANGELOG" | "API" | "ARCHITECTURE";
  language?: "en" | "ko";
  author?: string;
  includeTableOfContents?: boolean;
}
```

### 예시: 프로필 생성

```json
{
  "action": "create",
  "name": "내 프로젝트",
  "description": "메인 프로젝트 프로필",
  "publishing": {
    "defaultPlatform": "notion",
    "autoPublish": false
  },
  "codeAnalysis": {
    "defaultLanguage": "typescript",
    "useAI": true
  },
  "documentation": {
    "language": "ko",
    "author": "개발자"
  }
}
```

### 응답

```typescript
{
  success: boolean;
  action: string;
  profile?: ProjectProfile;     // create/get/update/setActive/getActive/clone 시
  profiles?: ProjectProfile[];  // list 시
  total?: number;               // list 시
  message?: string;
  error?: string;
}
```

### 저장 위치

프로필은 `~/.vibe-coding-mcp/profiles/`에 JSON 파일로 저장됩니다.
