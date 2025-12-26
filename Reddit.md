# Reddit 홍보 글

## 추천 서브레딧

| 서브레딧 | 구독자 | 적합도 | 규칙 |
|----------|--------|--------|------|
| r/ClaudeAI | ~50k | ⭐⭐⭐⭐⭐ | Claude 관련 필수 |
| r/LocalLLaMA | ~200k | ⭐⭐⭐⭐ | AI 도구 관심 높음 |
| r/SideProject | ~100k | ⭐⭐⭐⭐ | 사이드 프로젝트 환영 |
| r/opensource | ~50k | ⭐⭐⭐⭐ | 오픈소스 필수 |
| r/programming | ~6M | ⭐⭐⭐ | 자기홍보 규칙 엄격 |
| r/webdev | ~2M | ⭐⭐⭐ | Showoff Saturday만 |

---

## r/ClaudeAI (최우선!)

### 제목
```
I built an MCP server to auto-document vibe coding sessions - Vibe Coding MCP
```

### 본문
```
Hey everyone!

I've been vibe coding with Claude a lot lately, and kept running into the same problem: the code comes out great, but I never document anything.

- Design decisions? Lost in chat history
- README? "I'll write it later"
- Diagrams? What diagrams?

So I built **Vibe Coding MCP** to solve this.

## What it does

It's an MCP server with 7 tools that automate documentation:

1. **Collect code context** - Gathers all code from your session
2. **Extract design decisions** - Captures the "why" behind your choices
3. **Generate documents** - README, API docs, tutorials, changelog, architecture
4. **Create diagrams** - Mermaid diagrams from AST analysis
5. **Publish anywhere** - Notion, GitHub Wiki, Confluence, Slack, Discord

## Example usage

Just tell Claude:
> "Collect today's code, generate a README, and publish to Notion"

And it handles everything automatically.

## Install (30 seconds)

```bash
claude mcp add vibe-coding-mcp npx github:MUSE-CODE-SPACE/vibe-coding-mcp
```

## Links

- GitHub: https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp
- Wiki docs: https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp/wiki

It's MIT licensed and open source. Would love to hear your feedback and feature requests!
```

### Flair
`MCP` 또는 `Project`

---

## r/LocalLLaMA

### 제목
```
[Project] Vibe Coding MCP - Auto-generate documentation from Claude coding sessions
```

### 본문
```
Been working on an MCP server that solves the "I'll document it later" problem when coding with Claude.

**The problem:** Vibe coding is productive, but documentation never happens. Design decisions get lost, READMEs don't get written, architecture isn't captured.

**The solution:** An MCP server that integrates with Claude Desktop/Claude Code and automates the documentation workflow.

## Features

- 📝 7 documentation tools (collect, summarize, generate, analyze, publish)
- 📊 AST-based code analysis (TypeScript, Python, Go)
- 🎨 Mermaid diagram generation (class, flowchart, sequence, ER, architecture)
- 🚀 Publish to Notion, GitHub Wiki, Obsidian, Confluence, Slack, Discord
- 🔒 Security: path traversal prevention, SSRF protection, input validation

## Tech stack

- TypeScript
- Zod for validation
- 81 tests, 85%+ coverage
- MIT license

## Quick install

```bash
claude mcp add vibe-coding-mcp npx github:MUSE-CODE-SPACE/vibe-coding-mcp
```

GitHub: https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp

Curious if others have the same documentation problem with AI coding. Any feedback welcome!
```

---

## r/SideProject

### 제목
```
I built an MCP server that auto-documents your AI coding sessions
```

### 본문
```
**Problem I was solving:**

I love vibe coding with Claude - it's incredibly productive. But I noticed I was building up massive documentation debt. Design decisions lost in chat, no READMEs, no diagrams.

**What I built:**

Vibe Coding MCP - an MCP server that automates documentation for AI coding sessions.

**Features:**
- Collects code and context from sessions
- Extracts design decisions automatically
- Generates README, API docs, tutorials
- Creates Mermaid diagrams from code analysis
- Publishes to Notion, GitHub Wiki, Slack, etc.

**Tech:** TypeScript, Zod, 81 tests

**Example:**
Just tell Claude "collect today's code and generate a README" - it handles everything.

**Links:**
- GitHub: https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp
- Install: `claude mcp add vibe-coding-mcp npx github:MUSE-CODE-SPACE/vibe-coding-mcp`

MIT licensed, open source. Feedback welcome!
```

---

## r/opensource

### 제목
```
Vibe Coding MCP - Open source MCP server for auto-documenting AI coding sessions [TypeScript, MIT]
```

### 본문
```
Just released an open source MCP server for automating documentation when coding with Claude.

## Why I built it

Vibe coding is great for productivity, terrible for documentation. I kept losing design decisions and never writing READMEs.

## What it does

7 tools for documentation workflow:
- Collect code context
- Summarize design decisions
- Generate docs (README, API, tutorials, architecture)
- AST-based code analysis with diagram generation
- Publish to multiple platforms

## Tech

- TypeScript (~3k LOC)
- Zod validation
- 81 tests, 85%+ coverage
- Supports: Notion, GitHub Wiki, Obsidian, Confluence, Slack, Discord

## Links

- **Repo:** https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp
- **License:** MIT
- **Docs:** https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp/wiki

Looking for contributors and feedback! Issues and PRs welcome.
```

---

## r/programming (주의: 규칙 엄격)

### 제목
```
Vibe Coding MCP: Automating documentation for AI-assisted coding sessions
```

### 본문
```
I've been exploring ways to solve the documentation gap in AI-assisted coding workflows.

When using Claude for coding, the code generation is great, but documentation tends to get neglected - design decisions stay in chat history, READMEs don't get written, architecture isn't captured.

I built an MCP (Model Context Protocol) server that integrates with Claude to automate this:

- Captures code context and design decisions from sessions
- Generates various document types (README, API docs, architecture)
- Uses AST analysis to create Mermaid diagrams
- Publishes to Notion, GitHub Wiki, Confluence, etc.

Technical details:
- TypeScript implementation
- AST-based analysis for TS/Python/Go
- Zod for input validation
- Path traversal & SSRF protection

GitHub: https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp

Interested to hear thoughts on documentation workflows with AI coding tools.
```

---

## 투고 팁

### 시간
- **미국 기준**: 화~목, 오전 9-11시 (EST)
- **한국 기준**: 밤 10시~자정

### 규칙
1. 각 서브레딧 규칙 먼저 확인
2. r/programming은 자기홍보 10% 규칙 있음 (다른 활동도 해야 함)
3. 중복 포스팅 간격 두기 (같은 날 여러 곳 X)
4. 댓글에 정중히 답변

### 순서 추천
1. **r/ClaudeAI** (오늘) - 가장 관련성 높음
2. **r/SideProject** (1-2일 후)
3. **r/opensource** (3-4일 후)
4. **r/LocalLLaMA** (1주 후)

### 하지 말 것
- 같은 날 여러 서브레딧 동시 투고
- Upvote 요청
- 스팸처럼 보이는 행동
