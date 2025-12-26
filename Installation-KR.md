# 설치

## Claude Code (권장)

Vibe Coding MCP를 설치하는 가장 쉬운 방법은 Claude Code를 사용하는 것입니다:

```bash
claude mcp add vibe-coding-mcp npx github:MUSE-CODE-SPACE/vibe-coding-mcp
```

이 명령은 stdio 트랜스포트를 사용하여 MCP 서버를 Claude Code에 등록합니다.

## Claude Desktop

`claude_desktop_config.json`에 다음을 추가하세요:

### macOS
위치: `~/Library/Application Support/Claude/claude_desktop_config.json`

### Windows
위치: `%APPDATA%\Claude\claude_desktop_config.json`

### 설정

```json
{
  "mcpServers": {
    "vibe-coding-mcp": {
      "command": "npx",
      "args": ["github:MUSE-CODE-SPACE/vibe-coding-mcp"],
      "env": {
        "NOTION_API_KEY": "your_notion_api_key_here",
        "NOTION_DATABASE_ID": "your_database_id_here"
      }
    }
  }
}
```

## npm 설치

로컬 개발이나 커스텀 연동을 위해:

```bash
npm install vibe-coding-mcp
```

직접 실행:

```bash
npx vibe-coding-mcp
```

## 확인

설치 후, Claude에게 다음과 같이 물어보세요:

> "vibe-coding-mcp 서버에서 사용 가능한 도구가 뭐야?"

Claude가 7개의 MUSE 도구를 모두 나열해야 합니다.

## 다음 단계

- [플랫폼 설정](Platform-Configuration-KR) - Notion, GitHub Wiki 또는 다른 플랫폼 설정
- [기능](Features-KR) - 사용 가능한 모든 기능 알아보기
- [API 레퍼런스](API-Reference-KR) - 상세 도구 문서
