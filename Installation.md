# Installation

## Claude Code (Recommended)

The easiest way to install Vibe Coding MCP is using Claude Code:

```bash
claude mcp add vibe-coding-mcp npx github:MUSE-CODE-SPACE/vibe-coding-mcp
```

This command registers the MCP server with Claude Code using the stdio transport.

## Claude Desktop

Add the following to your `claude_desktop_config.json`:

### macOS
Location: `~/Library/Application Support/Claude/claude_desktop_config.json`

### Windows
Location: `%APPDATA%\Claude\claude_desktop_config.json`

### Configuration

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

## npm Installation

For local development or custom integrations:

```bash
npm install vibe-coding-mcp
```

Then run directly:

```bash
npx vibe-coding-mcp
```

## Verification

After installation, you can verify the MCP server is working by asking Claude:

> "What tools are available in the vibe-coding-mcp server?"

Claude should list all 7 MUSE tools.

## Next Steps

- [[Platform Configuration]] - Set up Notion, GitHub Wiki, or other platforms
- [[Features]] - Learn about all available features
- [[API Reference]] - Detailed tool documentation
