# GitHub Wiki Integration Guide

Automatically publish documents to your GitHub Repository Wiki.

## Setup

### 1. Create GitHub Token

1. Go to [GitHub Settings > Developer settings > Personal access tokens](https://github.com/settings/tokens)
2. Click **Generate new token (classic)**
3. Configure:
   - Note: `Vibe Coding MCP`
   - Expiration: Choose your preference
   - Scopes: Check `repo` (full)
4. Click **Generate token**
5. Copy token (shown only once!)

### 2. Enable Repository Wiki

1. Go to your GitHub Repository
2. **Settings** tab
3. Check **Wikis** in **Features** section
4. Create first page (Home) in Wiki tab

### 3. Set Environment Variables

```env
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
GITHUB_REPO=username/repository-name
```

## Usage

### Ask Claude

```
"Create a design document and publish to GitHub Wiki"
```

### Direct Call

```typescript
await publishDocument({
  document: "# Architecture\n\nContent here...",
  title: "Architecture",
  platform: "github-wiki"
});
```

## Result

- New page created (or updated) in Wiki
- Filename: `{title}.md`
- Returns Wiki page URL after publishing

## Supported Features

| Feature | Support |
|---------|---------|
| Page creation | ✅ |
| Page update | ✅ |
| Markdown | ✅ |
| Wiki link conversion | ✅ |
| Custom path | ✅ |

## Options

```typescript
{
  wikiPath: "docs/guide"  // Specify subdirectory
}
```

## Troubleshooting

### "Bad credentials"
- Check if token is not expired
- Verify `repo` permission is granted

### "Not Found"
- Verify repository name is correct (`owner/repo` format)
- Check if Wiki is enabled
- For private repos, verify token has access

### "Wiki is empty"
- Must create Home page in Wiki tab first
