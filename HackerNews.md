# Hacker News 투고 자료

## 투고 URL
https://news.ycombinator.com/submit

---

## 제목 (Show HN 형식)

```
Show HN: Vibe Coding MCP – Auto-document your AI coding sessions
```

**대안 제목들:**
```
Show HN: MCP server that documents Claude coding sessions automatically
Show HN: Vibe Coding MCP – Generate docs, diagrams from AI pair programming
Show HN: I built an MCP server to solve the "no documentation" problem in AI coding
```

---

## 링크
```
https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp
```

---

## 첫 댓글 (Creator's Comment)

HN에서는 첫 댓글로 프로젝트 배경과 기술적 세부사항을 설명하는 게 관례입니다.

```
Hi HN, I built this to solve a problem I kept running into: when vibe coding with Claude, the code turns out great, but documentation gets lost.

The Problem:
- Design decisions are buried in chat history
- READMEs never get written
- Architecture diagrams don't exist
- Onboarding new team members becomes painful

The Solution:
Vibe Coding MCP is an MCP (Model Context Protocol) server that integrates with Claude Desktop and Claude Code. It provides 7 tools:

1. collect_code_context - Captures code blocks and conversation context
2. summarize_design_decisions - Extracts the "why" behind decisions (NEW: AI mode with Claude)
3. generate_dev_document - Creates README, API docs, tutorials, etc.
4. analyze_code - AST-based analysis with Mermaid diagram generation
5. normalize_for_platform - Converts to Notion/GitHub Wiki/Obsidian format
6. publish_document - One-click publishing to 6 platforms
7. create_session_log - Generates session logs

Technical details:
- TypeScript, ~3k LOC
- AST parsing for TypeScript, Python, Go
- Zod for input validation
- 81 tests, 85%+ coverage on core modules
- Security: path traversal prevention, SSRF protection, input sanitization

Install:
  claude mcp add vibe-coding-mcp npx vibe-coding-mcp

Would love feedback on the approach and any feature requests. Happy to answer questions about the implementation.
```

---

## 짧은 버전 (첫 댓글)

```
Hi HN, creator here.

I kept losing design decisions and skipping documentation when coding with Claude. So I built this MCP server to automate it.

It captures code context, extracts design decisions, generates docs (README, API, tutorials), creates Mermaid diagrams via AST analysis, and publishes to Notion/GitHub Wiki/Slack.

Tech: TypeScript, Zod validation, 81 tests. MIT licensed.

Happy to answer any questions about the implementation.
```

---

## 예상 질문과 답변

**Q: Why MCP instead of a standalone tool?**
```
MCP integrates directly into Claude's conversation flow. The AI can call these tools contextually - it knows what code was just written and what decisions were made. A standalone tool would require manual copy-paste or file watching, losing the conversational context.
```

**Q: How does AST analysis work?**
```
We parse TypeScript/Python/Go using regex-based patterns (not full AST libraries to keep it lightweight). It extracts functions, classes, imports, and generates Mermaid diagrams. For more complex analysis, a proper AST parser could be added, but this covers 80% of use cases.
```

**Q: Privacy concerns with sending code to external platforms?**
```
The MCP server runs locally. Code only leaves your machine when you explicitly publish to a platform (Notion, etc.). You control what gets published. For Slack/Discord, we validate webhook URLs against allowed hosts to prevent SSRF.
```

**Q: How is this different from Cursor's docs feature?**
```
This focuses on the documentation workflow specifically - not just generating a single doc, but the full pipeline: collect context → extract decisions → generate multiple doc types → convert for platform → publish. It's also platform-agnostic (works with Claude Desktop, Claude Code).
```

---

## HN 투고 팁

1. **최적 시간**: 화~목, 오전 9-11시 (US Eastern)
   - 한국 시간으로 밤 10시~자정

2. **제목 규칙**:
   - "Show HN:" 접두사 필수 (본인 프로젝트)
   - 과장 금지, 사실적으로
   - 이모지 사용 X

3. **첫 댓글**:
   - 투고 직후 바로 작성
   - 기술적 세부사항 포함
   - 겸손하게, 피드백 요청

4. **참여**:
   - 모든 댓글에 정중히 답변
   - 비판도 건설적으로 수용
   - 기술적 질문에 상세히 답변

5. **하지 말 것**:
   - 친구들에게 upvote 요청 (감지되면 ban)
   - 과도한 마케팅 톤
   - 경쟁 제품 비하

---

## 투고 방법

1. https://news.ycombinator.com 로그인
2. 상단 "submit" 클릭
3. title: `Show HN: Vibe Coding MCP – Auto-document your AI coding sessions`
4. url: `https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp`
5. 제출 후 즉시 첫 댓글 작성
