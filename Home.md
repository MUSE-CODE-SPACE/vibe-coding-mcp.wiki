# Vibe Coding MCP (MUSE)

Welcome to the Vibe Coding MCP documentation! This MCP server automatically collects, summarizes, documents, and publishes code and design decisions created during vibe coding sessions.

## Quick Links

- [[Installation]] - Get started with Claude Code or Claude Desktop
- [[Features]] - Overview of all features and tools
- [[API Reference]] - Detailed documentation for each tool
- [[Platform Configuration]] - Configure Notion, GitHub Wiki, Confluence, etc.
- [[Security]] - Security features and best practices

## Overview

Vibe Coding MCP provides 7 powerful tools for managing your vibe coding documentation:

| Tool | Description |
|------|-------------|
| `muse_collect_code_context` | Collects code blocks and conversation summaries into structured context |
| `muse_summarize_design_decisions` | Extracts key architectural and design decisions from conversation logs |
| `muse_generate_dev_document` | Generates README, DESIGN, TUTORIAL, CHANGELOG, API, or ARCHITECTURE documents |
| `muse_normalize_for_platform` | Converts Markdown documents for Notion, GitHub Wiki, or Obsidian |
| `muse_publish_document` | Publishes generated documents to external platforms |
| `muse_create_session_log` | Creates daily or session-based vibe coding session logs |
| `muse_analyze_code` | AST-based code analysis with Mermaid diagram generation |

## Version History

### v2.3 - Enhanced Quality
- Structured logging with JSON output
- Configuration validation on startup
- Full 6 platform support
- AST memoization for performance
- 81 tests with 85%+ coverage

### v2.2 - Security
- Path traversal prevention
- SSRF protection for webhooks
- Network timeout with AbortController
- Retry logic with exponential backoff

### v2.1 - Code Quality
- Zod schema validation
- Structured error classes
- Command injection prevention
- LRU cache and memoization

### v2.0 - Core Features
- AST parsing for TypeScript, Python, Go
- Mermaid diagram generation
- Multi-language support (Korean/English)
- 6 document types
- 6 publishing platforms

## Support

- [GitHub Issues](https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp/issues)
- [GitHub Repository](https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp)
