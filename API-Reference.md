# API Reference

Detailed documentation for all 10 MUSE tools.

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

---

## muse_export_session

Exports sessions to Markdown, JSON, or HTML formats. (v2.7)

### Parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `sessionIds` | string[] | No | all | Specific session IDs to export |
| `format` | string | Yes | - | Export format (markdown/json/html) |
| `outputPath` | string | No | - | File path to save export |
| `includeMetadata` | boolean | No | true | Include session metadata |
| `includeCodeBlocks` | boolean | No | true | Include code blocks |
| `includeDesignDecisions` | boolean | No | true | Include design decisions |
| `template` | string | No | "default" | Template style |
| `title` | string | No | - | Custom export title |
| `bundleMultiple` | boolean | No | true | Bundle multiple sessions |

### Templates

| Template | Description |
|----------|-------------|
| `default` | Balanced format with key information |
| `minimal` | Concise output without extras |
| `detailed` | Full information including all metadata |
| `report` | Formal report format with table of contents |

### Example: Export as Markdown

```json
{
  "format": "markdown",
  "template": "detailed",
  "includeCodeBlocks": true,
  "includeDesignDecisions": true,
  "title": "My Coding Sessions"
}
```

### Example: Export to JSON File

```json
{
  "format": "json",
  "outputPath": "/path/to/export.json",
  "includeMetadata": true
}
```

### Response

```typescript
{
  success: boolean;
  format: string;
  sessionCount: number;
  content?: string;       // Exported content
  filePath?: string;      // When outputPath is provided
  error?: string;
}
```

---

## muse_project_profile

Manages project-specific configurations and settings. (v2.7)

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `action` | string | Yes | Action to perform |
| `profileId` | string | Conditional | Profile ID (for get/update/delete/setActive/clone) |
| `name` | string | Conditional | Profile name (for create, or get by name) |
| `newName` | string | Conditional | New name for cloned profile |
| `description` | string | No | Profile description |
| `projectPath` | string | No | Path to project directory |
| `repository` | string | No | Repository URL |
| `version` | string | No | Project version |
| `publishing` | object | No | Publishing configuration |
| `codeAnalysis` | object | No | Code analysis configuration |
| `documentation` | object | No | Documentation configuration |
| `defaultTags` | string[] | No | Default tags for sessions |
| `team` | object | No | Team information |
| `limit` | number | No | Max results for list (default: 50) |
| `offset` | number | No | Skip results for list (default: 0) |
| `sortBy` | string | No | Sort field (name/createdAt/updatedAt) |
| `sortOrder` | string | No | Sort order (asc/desc) |

### Actions

| Action | Required Params | Description |
|--------|-----------------|-------------|
| `create` | name | Create a new profile |
| `get` | profileId or name | Retrieve a profile |
| `update` | profileId | Update profile settings |
| `delete` | profileId | Delete a profile |
| `list` | - | List all profiles with pagination |
| `setActive` | profileId | Set the active profile |
| `getActive` | - | Get the current active profile |
| `clone` | profileId, newName | Clone an existing profile |

### Configuration Objects

**Publishing Configuration:**
```typescript
{
  defaultPlatform?: "notion" | "github-wiki" | "obsidian" | "confluence" | "slack" | "discord";
  autoPublish?: boolean;
  notionDatabaseId?: string;
  obsidianVaultPath?: string;
  slackWebhookUrl?: string;
  discordWebhookUrl?: string;
}
```

**Code Analysis Configuration:**
```typescript
{
  defaultLanguage?: "typescript" | "python" | "go" | "javascript";
  defaultDiagramTypes?: ("class" | "flowchart" | "sequence" | "er" | "architecture")[];
  useAI?: boolean;
}
```

**Documentation Configuration:**
```typescript
{
  defaultDocType?: "README" | "DESIGN" | "TUTORIAL" | "CHANGELOG" | "API" | "ARCHITECTURE";
  language?: "en" | "ko";
  author?: string;
  includeTableOfContents?: boolean;
}
```

### Example: Create Profile

```json
{
  "action": "create",
  "name": "My Project",
  "description": "Main project profile",
  "projectPath": "/path/to/project",
  "publishing": {
    "defaultPlatform": "notion",
    "autoPublish": false
  },
  "codeAnalysis": {
    "defaultLanguage": "typescript",
    "useAI": true
  },
  "documentation": {
    "language": "en",
    "author": "Developer"
  }
}
```

### Example: Set Active Profile

```json
{
  "action": "setActive",
  "profileId": "profile-123"
}
```

### Response

```typescript
{
  success: boolean;
  action: string;
  profile?: ProjectProfile;     // For create/get/update/setActive/getActive/clone
  profiles?: ProjectProfile[];  // For list
  total?: number;               // For list
  message?: string;
  error?: string;
}
```

### Storage Location

Profiles are stored in `~/.vibe-coding-mcp/profiles/` as JSON files.
