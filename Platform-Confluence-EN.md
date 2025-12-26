# Confluence Integration Guide

Automatically publish documents to Atlassian Confluence.

## Setup

### 1. Create API Token

1. Go to [Atlassian API Tokens](https://id.atlassian.com/manage-profile/security/api-tokens)
2. Click **Create API token**
3. Label: `Vibe Coding MCP`
4. Click **Create**
5. Copy the token

### 2. Find Space Key

1. Go to Confluence
2. Navigate to target Space
3. Find Space Key in URL:
   ```
   https://your-domain.atlassian.net/wiki/spaces/SPACEKEY/...
                                              ^^^^^^^^
                                              This is SPACE_KEY
   ```

### 3. Set Environment Variables

```env
CONFLUENCE_BASE_URL=https://your-domain.atlassian.net
CONFLUENCE_USERNAME=your.email@example.com
CONFLUENCE_API_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxx
CONFLUENCE_SPACE_KEY=SPACEKEY
```

## Usage

### Ask Claude

```
"Create an API document and publish to Confluence"
```

### Direct Call

```typescript
await publishDocument({
  document: "# API Reference\n\nContent here...",
  title: "API Reference",
  platform: "confluence"
});
```

## Result

- New page created in Space
- Markdown converted to Confluence Storage Format
- Returns page URL after publishing

## Supported Features

| Feature | Support |
|---------|---------|
| Page creation | ✅ |
| Page update | ✅ |
| Markdown conversion | ✅ |
| Code blocks (macro) | ✅ |
| Parent page | ✅ |
| Tables | ✅ |

## Options

```typescript
{
  parentPageId: "123456789"  // Parent page ID
}
```

## Markdown Conversion Example

Input:
```markdown
## Title
**Bold** text and `code`

```javascript
console.log('hello');
```
```

Output (Confluence Storage Format):
```html
<h2>Title</h2>
<strong>Bold</strong> text and <code>code</code>
<ac:structured-macro ac:name="code">
  <ac:parameter ac:name="language">javascript</ac:parameter>
  <ac:plain-text-body><![CDATA[console.log('hello');]]></ac:plain-text-body>
</ac:structured-macro>
```

## Troubleshooting

### "401 Unauthorized"
- Verify username is your email address
- Check if API Token is correct

### "404 Not Found"
- Verify BASE_URL is correct (without `/wiki`)
- Check if Space Key exists

### "403 Forbidden"
- Verify write permissions for the Space
