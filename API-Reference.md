# API Reference

Detailed documentation for all 8 MUSE tools.

## muse_collect_code_context

Collects code blocks and conversation summaries into structured context.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `codeBlocks` | array | Yes | Array of code block objects |
| `conversationSummary` | string | No | Summary of the conversation |
| `tags` | string[] | No | Tags for categorization |

### Code Block Object

```typescript
{
  language: string;    // e.g., "typescript", "python"
  code: string;        // The actual code
  filename?: string;   // Optional filename
  description?: string; // Optional description
}
```

### Example

```json
{
  "codeBlocks": [
    {
      "language": "typescript",
      "code": "function hello() { return 'world'; }",
      "filename": "hello.ts"
    }
  ],
  "conversationSummary": "Implemented greeting function",
  "tags": ["feature", "greeting"]
}
```

---

## muse_summarize_design_decisions

Extracts design decisions from conversation logs. Supports both pattern-based and AI-powered analysis.

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `conversationLog` | string | Yes | - | The conversation log text |
| `projectContext` | string | No | - | Additional project context |
| `language` | string | No | "auto" | "en", "ko", or "auto" |
| `includeImportanceScore` | boolean | No | true | Include importance scoring |
| `extractRelatedCode` | boolean | No | true | Extract related code blocks |
| `maxDecisions` | number | No | 20 | Maximum decisions to extract (1-50) |
| `useAI` | boolean | No | false | Enable AI-powered analysis |

### AI Mode (v2.4)

When `useAI: true`:
- Requires `ANTHROPIC_API_KEY` environment variable
- Uses Claude AI for deep semantic analysis
- Returns additional `aiInsights` and `aiRecommendations` fields
- Automatically falls back to pattern-based analysis if AI unavailable

### Response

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
    importanceScore?: number;  // 0-1, when includeImportanceScore: true
    relatedCode?: string[];    // when extractRelatedCode: true
  }>;
  stats: {
    totalDecisions: number;
    byCategory: Record<string, number>;
    byImportance: Record<string, number>;
    topKeywords: string[];
  };
  summary: string;
  usedAI: boolean;
  aiInsights?: string[];        // when useAI: true
  aiRecommendations?: string[]; // when useAI: true
}
```

---

## muse_generate_dev_document

Generates development documents in various formats.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `documentType` | string | Yes | Type of document to generate |
| `title` | string | Yes | Document title |
| `description` | string | No | Brief description |
| `language` | string | No | "ko" or "en" (default: "en") |

### Document Types

- `README` - Project introduction
- `DESIGN` - Design decisions
- `TUTORIAL` - Step-by-step guide
- `CHANGELOG` - Version history
- `API` - API documentation
- `ARCHITECTURE` - System architecture

### Additional Parameters by Type

**README:**
- `projectName`, `features`, `installation`, `apiReference`, `faq`, `contributors`

**DESIGN:**
- `designDecisions`

**CHANGELOG:**
- `changes` (array of version changes)

---

## muse_normalize_for_platform

Converts Markdown documents for specific platforms.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `document` | string | Yes | Markdown document content |
| `platform` | string | Yes | Target platform |

### Platforms

- `notion` - Converts to Notion block structure
- `github-wiki` - Converts links to wiki format
- `obsidian` - Adds frontmatter and wiki links

---

## muse_publish_document

Publishes documents to external platforms.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `document` | string | Yes | Document content |
| `platform` | string | Yes | Target platform |
| `title` | string | No | Document title |
| `webhookUrl` | string | No | Webhook URL for Slack/Discord |

### Platforms

- `notion` - Requires NOTION_API_KEY
- `github-wiki` - Requires GITHUB_TOKEN
- `obsidian` - Saves to local vault
- `confluence` - Requires CONFLUENCE_* env vars
- `slack` - Requires webhook URL
- `discord` - Requires webhook URL

---

## muse_create_session_log

Creates session-based log files.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sessionData` | object | Yes | Session data object |
| `logType` | string | No | "daily" or "session" |
| `outputPath` | string | No | Custom output path |

### Session Data Object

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

AST-based code analysis with diagram generation.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `code` | string | Yes | Source code to analyze |
| `language` | string | No | Programming language |
| `generateDiagram` | boolean | No | Generate Mermaid diagram |
| `diagramType` | string | No | Type of diagram |

### Supported Languages

- `typescript` / `javascript`
- `python`
- `go`

### Diagram Types

- `class` - Class diagram
- `flowchart` - Flow diagram
- `sequence` - Sequence diagram
- `er` - Entity relationship
- `architecture` - Architecture diagram

### Response

```typescript
{
  language: string;
  functions: FunctionInfo[];
  classes: ClassInfo[];
  imports: ImportInfo[];
  exports: ExportInfo[];
  complexity: ComplexityInfo;
  diagram?: string;  // Mermaid syntax
}
```

---

## muse_session_history

Manages vibe coding session history - save, retrieve, search, and manage past sessions. (v2.6)

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `action` | string | Yes | Action to perform |
| `sessionId` | string | Conditional | Session ID (for get/update/delete) |
| `title` | string | Conditional | Session title (for save) |
| `summary` | string | Conditional | Session summary (for save) |
| `tags` | string[] | No | Tags for categorization |
| `codeContexts` | array | No | Array of code context objects |
| `designDecisions` | array | No | Array of design decision objects |
| `metadata` | object | No | Additional metadata |
| `limit` | number | No | Max results (default: 50) |
| `offset` | number | No | Skip results (default: 0) |
| `filterTags` | string[] | No | Filter by tags (for list) |
| `sortBy` | string | No | Sort field (createdAt/updatedAt/title) |
| `sortOrder` | string | No | Sort order (asc/desc) |
| `keyword` | string | Conditional | Search keyword (for search) |
| `searchIn` | string[] | No | Fields to search (title/summary/tags) |

### Actions

| Action | Required Params | Description |
|--------|-----------------|-------------|
| `save` | title, summary | Create a new session |
| `get` | sessionId | Retrieve a session by ID |
| `update` | sessionId | Update an existing session |
| `delete` | sessionId | Delete a session |
| `list` | - | List all sessions with pagination |
| `search` | keyword | Search sessions by keyword |
| `stats` | - | Get storage statistics |

### Example: Save Session

```json
{
  "action": "save",
  "title": "Authentication Feature Implementation",
  "summary": "Implemented JWT-based authentication with refresh tokens",
  "tags": ["auth", "security", "feature"],
  "codeContexts": [
    {
      "sessionId": "ctx-1",
      "timestamp": "2025-12-26T10:00:00Z",
      "codeBlocks": [
        { "language": "typescript", "code": "class AuthService {...}" }
      ],
      "conversationSummary": "Implemented auth service"
    }
  ],
  "designDecisions": [
    {
      "id": "dd-1",
      "title": "JWT over Sessions",
      "description": "Chose JWT for stateless authentication",
      "rationale": "Better scalability for microservices",
      "category": "architecture",
      "timestamp": "2025-12-26T10:00:00Z"
    }
  ]
}
```

### Example: List Sessions

```json
{
  "action": "list",
  "limit": 10,
  "filterTags": ["auth"],
  "sortBy": "updatedAt",
  "sortOrder": "desc"
}
```

### Example: Search Sessions

```json
{
  "action": "search",
  "keyword": "authentication",
  "searchIn": ["title", "summary"],
  "limit": 5
}
```

### Response

```typescript
{
  success: boolean;
  action: string;
  session?: SessionData;      // For save/get/update
  sessions?: StoredSession[]; // For list/search
  total?: number;             // For list/search
  stats?: {                   // For stats action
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

### Storage Location

Sessions are stored in `~/.vibe-coding-mcp/sessions/` as JSON files.
