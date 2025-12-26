# Features

## Tools Overview

Vibe Coding MCP provides 8 tools for complete documentation workflow:

### 1. Code Context Collection (`muse_collect_code_context`)

Collects and structures code blocks with conversation context.

**Use Cases:**
- Gathering code snippets from a coding session
- Creating structured context for documentation
- Building a code history for the session

### 2. Design Decision Summary (`muse_summarize_design_decisions`)

Extracts architectural and design decisions from conversation logs.

**Captured Information:**
- Decision title and description
- Rationale for the decision
- Alternative options considered
- Category (architecture, library, pattern, etc.)

**AI-Powered Mode (v2.4):**
- Enable with `useAI: true` parameter
- Uses Claude AI for enhanced analysis
- Provides AI-generated insights and recommendations
- Automatic fallback to pattern-based analysis when AI unavailable

### 3. Document Generation (`muse_generate_dev_document`)

Generates various types of development documents.

**Document Types:**
| Type | Description |
|------|-------------|
| README | Project introduction and quick start |
| DESIGN | Design decisions and architecture overview |
| TUTORIAL | Step-by-step guides |
| CHANGELOG | Version history and changes |
| API | API reference documentation |
| ARCHITECTURE | System architecture documentation |

### 4. Platform Normalization (`muse_normalize_for_platform`)

Converts Markdown to platform-specific formats.

**Supported Conversions:**
- Notion: Block-based structure
- GitHub Wiki: Wiki links and syntax
- Obsidian: Frontmatter and wiki links

### 5. Document Publishing (`muse_publish_document`)

Publishes documents to external platforms.

**Supported Platforms:**
- Notion
- GitHub Wiki
- Obsidian
- Confluence
- Slack
- Discord

### 6. Session Logging (`muse_create_session_log`)

Creates comprehensive session logs.

**Log Types:**
- Daily logs
- Session-based logs
- Feature-specific logs

### 7. Code Analysis (`muse_analyze_code`)

AST-based code analysis with diagram generation.

**Supported Languages:**
- TypeScript/JavaScript
- Python
- Go

**Diagram Types:**
- Class diagrams
- Flowcharts
- Sequence diagrams
- ER diagrams
- Architecture diagrams

**AI-Powered Mode (v2.5):**
- Enable with `useAI: true` parameter
- AI-powered code quality analysis
- Security vulnerability detection
- Performance issue identification
- AI-generated improvement suggestions

### 8. Session History (`muse_session_history`) - v2.6

Manages vibe coding session history for persistent storage and retrieval.

**Actions:**
- `save` - Create and store a new session
- `get` - Retrieve a session by ID
- `update` - Modify an existing session
- `delete` - Remove a session
- `list` - List all sessions with filtering and pagination
- `search` - Search sessions by keyword
- `stats` - Get storage statistics

**Features:**
- Persistent JSON file storage (~/.vibe-coding-mcp/sessions/)
- Store code contexts and design decisions together
- Tag-based filtering and search
- Pagination and sorting support
- Storage statistics and insights

## Additional Features

### Multi-language Support
- Korean
- English

### Performance Optimizations
- LRU cache for repeated operations
- Regex cache for pattern matching
- AST memoization for code analysis

### Security Features
- Path traversal prevention
- SSRF protection
- Command injection prevention
- Network timeout and retry

### AI-Powered Analysis (v2.4+)
- **Claude AI Integration**: Uses Anthropic Claude API for enhanced analysis
- **Smart Summarization**: AI extracts design decisions with deep understanding
- **Insights & Recommendations**: Generates actionable insights from conversations
- **Fallback Support**: Automatic fallback to pattern-based analysis when AI unavailable
- **Optional Feature**: Enable with `useAI: true` parameter (requires ANTHROPIC_API_KEY)

### AI Code Analysis (v2.5)
- **AI-Powered Code Review**: Deep code analysis for quality, security, and performance
- **Issue Detection**: Identify potential bugs, security vulnerabilities, and code smells
- **Improvement Suggestions**: AI-generated recommendations for better code
- **Combined Analysis**: Works alongside AST analysis for comprehensive results

### Session History (v2.6)
- **Persistent Storage**: Save coding sessions to local JSON files
- **Full Session Data**: Store code contexts, design decisions, and metadata together
- **Search & Filter**: Find past sessions by keyword, tags, or date
- **Statistics**: Track total sessions, code contexts, and design decisions
- **Cross-Session Learning**: Reference past sessions for consistent development

## Demo Scenarios

### Generate README and Publish to Notion

```
User: Collect the code we wrote today and create a README, then publish to Notion.

Claude: [Uses collect_code_context → generate_dev_document → normalize_for_platform → publish_document]
```

### Create Design Decision Docs

```
User: Summarize our design decisions and publish to GitHub Wiki.

Claude: [Uses summarize_design_decisions → generate_dev_document → normalize_for_platform → publish_document]
```

### Daily Vibe Coding Log

```
User: Create a session log for today's work.

Claude: [Uses collect_code_context → create_session_log]
```

### Save and Search Session History (v2.6)

```
User: Save today's session for future reference.

Claude: [Uses collect_code_context → summarize_design_decisions → session_history(save)]
```

```
User: Find all sessions related to authentication.

Claude: [Uses session_history(search, keyword="authentication")]
```
