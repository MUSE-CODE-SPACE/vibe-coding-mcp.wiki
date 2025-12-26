# Notion Integration Guide

Automatically publish documents via the Notion API.

## Setup

### 1. Create Notion Integration

1. Go to [Notion Developers](https://www.notion.so/my-integrations)
2. Click **+ New integration**
3. Fill in:
   - Name: `Vibe Coding MCP`
   - Associated workspace: Select your workspace
   - Logo: (optional)
4. Click **Submit**
5. Copy **Internal Integration Secret** → `NOTION_API_KEY`

### 2. Create and Connect Database

1. Create a new database in Notion (Table or Board)
2. Click **···** at the top right of the database page
3. **Add connections** → Select the integration you just created
4. Copy Database ID from URL:
   ```
   https://www.notion.so/myworkspace/xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx?v=...
                                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                      This part is DATABASE_ID
   ```

### 3. Set Environment Variables

```env
NOTION_API_KEY=secret_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
NOTION_DATABASE_ID=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

## Usage

### Ask Claude

```
"Create a README from today's code and publish to Notion"
```

### Direct Call

```typescript
await publishDocument({
  document: "# My Document\n\nContent here...",
  title: "My Document Title",
  platform: "notion"
});
```

## Result

- New page created in database
- Markdown auto-converted to Notion blocks
- Returns page URL after publishing

## Supported Features

| Feature | Support |
|---------|---------|
| Page creation | ✅ |
| Markdown conversion | ✅ |
| Code blocks | ✅ |
| Tables | ✅ |
| Images (URL) | ✅ |
| Parent page | ✅ |

## Troubleshooting

### "API token is invalid"
- Check if Integration Secret is correct
- Verify it starts with `secret_`

### "Could not find database"
- Check if Integration is connected to database
- Verify Database ID is correct (32 hex characters)

### "Insufficient permissions"
- Check Integration Capabilities (Read/Write content required)
