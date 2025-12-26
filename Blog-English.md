# Introducing Vibe Coding MCP: Automatic Documentation for AI Coding Sessions

*Stop losing your design decisions. Start documenting automatically.*

---

## The Problem with Vibe Coding

Vibe coding with Claude is incredibly productive. You describe what you want, iterate through solutions, and ship features faster than ever. But there's a catch:

**Documentation gets left behind.**

- Design decisions are buried in chat history
- Architecture diagrams never get created
- READMEs are outdated or missing
- New team members struggle to understand the codebase

Sound familiar?

---

## Introducing Vibe Coding MCP

Vibe Coding MCP is an MCP server that automatically captures, analyzes, and documents everything from your AI coding sessions.

### What It Does

**1. Collects Code Context**
Every code block, every file change, every conversation summary - captured and structured automatically.

**2. Extracts Design Decisions (AI-Powered)**
The "why" behind your code is just as important as the "what". Vibe Coding MCP identifies and catalogs architectural decisions, library choices, and design patterns.

🆕 **v2.4 AI Mode**: Leverage Claude AI for smart analysis - get more accurate design decision extraction with AI-generated insights and recommendations.

**3. Generates Documentation**
Need a README? API docs? Tutorial? Just ask. Choose from 6 document types:
- README
- DESIGN
- TUTORIAL
- CHANGELOG
- API Reference
- ARCHITECTURE

**4. Creates Diagrams**
AST-based code analysis generates beautiful Mermaid diagrams:
- Class diagrams
- Flowcharts
- Sequence diagrams
- ER diagrams
- Architecture diagrams

**5. Publishes Everywhere**
One-click publishing to:
- Notion
- GitHub Wiki
- Obsidian
- Confluence
- Slack
- Discord

---

## Getting Started

### Installation

With Claude Code:
```bash
claude mcp add vibe-coding-mcp npx vibe-coding-mcp
```

With Claude Desktop, add to your config:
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

### Usage Examples

**Generate a README and publish to Notion:**
> "Collect the code we wrote today, generate a README, and publish it to Notion."

**Document design decisions:**
> "Summarize our design decisions from this session and save to GitHub Wiki."

**Create architecture diagram:**
> "Analyze the authentication module and generate an architecture diagram."

---

## Features at a Glance

| Feature | Description |
|---------|-------------|
| 7 Tools | Complete documentation workflow |
| 🆕 AI Analysis | Claude AI-powered smart design decision extraction |
| 3 Languages | TypeScript, Python, Go analysis |
| 5 Diagram Types | Mermaid-based visualization |
| 6 Platforms | Publish anywhere |
| 2 Languages | Korean & English support |

---

## Security & Quality

- **Path Traversal Prevention**: Secure file operations
- **SSRF Protection**: Validated webhook URLs
- **Input Validation**: Zod schema validation
- **Test Coverage**: 81 tests, 85%+ coverage

---

## Open Source

Vibe Coding MCP is MIT licensed and open source.

- **GitHub**: https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp
- **npm**: https://www.npmjs.com/package/vibe-coding-mcp
- **Wiki**: https://github.com/MUSE-CODE-SPACE/vibe-coding-mcp/wiki

---

## Join the Community

We're building documentation tools for the AI coding era. Contributions, feedback, and feature requests are welcome!

⭐ Star us on GitHub
🐛 Report issues
🤝 Submit PRs

---

*Happy vibe coding!* 🎵
